# L9.1 · Architektura ekosystemu (Hub + Bus + Dashboard)

**Czas:** ~75 min · **Wymagania:** M0–M8 ukończone, T630 działa, NocoDB stoi na Postgresie.

---

## 1. Cel + diagram

**Cel:** zaprojektować **kontrakt** integracji 3 agentów. Po lekcji masz: schema 4 tabel w NocoDB Knowledge Hub + decyzję, jak wygląda Notification Bus + szkic dashboardu — wszystko w `schemat-hub.md` zanim wpięliśmy choć jeden agent.

```mermaid
flowchart LR
    M5[M5 research-assistant] -->|append| HUB[(NocoDB<br/>Knowledge Hub)]
    M6[M6 uc-generator] -->|append| HUB
    M7[M7 inbox-agent] -->|read+append| HUB
    HUB --> DASH[Dashboard<br/>NocoDB views]
    M5 --> BUS[Notification Bus<br/>Telegram channel]
    M6 --> BUS
    M7 --> BUS
```

---

## 2. Koncepcja

### 2.1 Knowledge Hub — czym jest, czym nie jest

**Jest:** wspólna baza danych (Postgres przez NocoDB UI) z 4 tabelami, do której agenty piszą i z której czytają. Jeden punkt prawdy o tym, co się dzieje w ekosystemie.

**Nie jest:**
- ~~Backupem maili~~ (Gmail to Twój source of truth dla maili).
- ~~Pełnym datawarehousem~~ (no-code, prosty schema, zero ETL).
- ~~Vector DB~~ (M9 nie wymaga embeddings; możliwe rozszerzenie).

### 2.2 4 tabele Hub — schema

#### Tabela `daily_briefings` (M5)
| Kolumna | Typ | Opis |
|---|---|---|
| id | uuid PK | |
| ts | timestamptz | data i czas briefingu |
| date | date | dzień (do widoków) |
| total_items | int | ile wpisów w briefingu |
| top_items | jsonb | top-5 wpisów {title, link, score} |
| categories | jsonb | rozkład kategorii |
| cost_usd | numeric | koszt DeepSeek tego briefingu |
| md_path | text | ścieżka do plik MD w Obsidian Vault |

#### Tabela `uc_patterns` (M6)
| Kolumna | Typ | Opis |
|---|---|---|
| id | uuid PK | |
| ts | timestamptz | |
| uc_id | text | np. UC-014 |
| nazwa | text | |
| kategoria | text | enum: auth/crud/workflow/payment/comms/reports |
| status | text | enum: zatwierdzony/wymaga-poprawy/do-regen |
| md_path | text | |
| docs_url | text | Google Docs link |
| cost_usd | numeric | |

#### Tabela `agent_decisions` (M7) — już istnieje z M7.5
Migrujemy ją z Sheets do NocoDB (lub trzymamy w Sheets, a Hub robi bridge — decyzja w 2.5).

#### Tabela `notification_log` (wszystkie)
| Kolumna | Typ | Opis |
|---|---|---|
| id | uuid PK | |
| ts | timestamptz | |
| source | text | enum: M5/M6/M7/M8 |
| level | text | enum: info/warn/error |
| title | text | |
| body | text | |
| sent_to | text | telegram channel id |

### 2.3 Notification Bus — 1 kanał, prefiksy

**Decyzja:** **jeden** kanał Telegram dla wiadomości operacyjnych z agentów (M5/M6/M7) + osobny dla alertów infra (M8 Uptime Kuma).

Każda wiadomość zaczyna się prefiksem:
```
[M5] 📰 Daily briefing — 12 wpisów, top: ...
[M6] 📋 UC-014 wygenerowany — Zatwierdz wniosek urlopowy
[M7] 📬 Propozycja FORWARD — od jan@example.com
```

Plus każdy event leci do `notification_log` w Hub. Telegram = warstwa UX, Hub = warstwa danych.

Czemu 1 kanał, nie 3? Bo Twój focus = jeden strumień, nie 3 ekrany. Skala (3 agenty / 30–50 wiadomości dziennie) na to pozwala.

### 2.4 Architektura zapisów — append-only

Wszystkie 4 tabele = **append-only**. Powody:
- **Prostota:** brak update logic, brak race conditions.
- **Audyt:** widzisz historię wszystkiego.
- **Recovery:** stare wpisy są historyczną wartością, nie kosztem.

Wyjątek: `agent_decisions.status` (z M7) update przy callback HITL — ten zostawiamy jak jest (z M7.5), bo callback **musi** zaktualizować ten sam wiersz.

### 2.5 Migracja z Sheets do NocoDB — decyzja

Trzy ścieżki:

| Wariant | Plus | Minus |
|---|---|---|
| **A. Migracja pełna** — Sheets historyczne archiwizujesz, agent M7 pisze tylko do NocoDB | Spójność | Konieczność przepisania Code nodów |
| **B. Bridge** — agent pisze i tu, i tam (dla pewności) | Bezpieczne, łagodne | Podwójny zapis = potencjalny rozjazd |
| **C. Hub czyta Sheets, agent zostaje na Sheets** | 0 zmian w M7 | Latencja, dual source of truth |

**Rekomendacja M9:** **B (bridge)** przez 2 tygodnie, potem **A**. Koszt: 1 dodatkowy node Sheets→NocoDB w workflow M7.

### 2.6 Dashboard 360° — co pokazuje

5 widgetów:
1. **Briefingi/tydzień** — line chart: `daily_briefings` GROUP BY week.
2. **UC wygenerowane** — bar chart: `uc_patterns` GROUP BY kategoria.
3. **Akcje agenta** — pie chart: `agent_decisions` GROUP BY final_action.
4. **Koszty** — line chart: SUM(cost_usd) GROUP BY date, źródło.
5. **Errors** — table: `notification_log` WHERE level='error' ORDER BY ts DESC LIMIT 20.

NocoDB ma natywne widoki + plugin Charts (lub: Grafana czytający Postgres bezpośrednio — opcja na potem).

### 2.7 Kontrakty — co się NIE psuje przy zmianie

Reguła **kontraktów stabilnych**:
- **NIE usuwasz kolumn** z tabel Hub. Tylko dodajesz.
- **NIE zmieniasz typów** istniejących kolumn.
- **NIE zmieniasz semantyki** wartości enum (np. `IGNORE` = nic nie robi; nie zmienisz na „IGNORE = label only").

Jeśli musisz zmienić — nowa kolumna obok, stara zostaje na N tygodni jako deprecated, agentów po kolei migruje się.

---

## 3. Tryb architekta

### 3.1 Stwórz schemat w `schemat-hub.md`

Plik `09-meta-projekt/schemat-hub.md`:

```markdown
# Knowledge Hub — schema (v1)

> Wspólna baza ekosystemu. Postgres + NocoDB UI.
> 4 tabele append-only. Migracja z Sheets w 2 fazach (bridge → migration).

## Database
- Host: postgres (kursnet)
- DB: knowledge_hub (osobne DB obok n8n + nocodb)
- User: hub_writer (osobne credentials, scope: 4 tabele)

## Tabele
### daily_briefings
[skopiuj 2.2]

### uc_patterns
...

## Konwencje kolumn
- ts: ZAWSZE timestamptz, default now() po stronie DB.
- cost_usd: numeric(10,6), zawsze dodatnie.
- enum: TEXT z CHECK constraint (NocoDB pokazuje jako select).

## Reguły zmian
1. NIE usuwasz kolumn.
2. NIE zmieniasz typów.
3. Migracje przez plik DDL w `09-meta-projekt/migrations/NNN_*.sql`.

## ER diagram
[Mermaid lub PlantUML — pokaż relacje między tabelami]
```

### 3.2 Stwórz DB i tabele

W Postgresie (przez `docker exec`):
```sql
CREATE DATABASE knowledge_hub;
CREATE USER hub_writer WITH PASSWORD '<long-random>';
GRANT ALL PRIVILEGES ON DATABASE knowledge_hub TO hub_writer;
```

Migracja `001_init.sql`:
```sql
\c knowledge_hub;

CREATE TABLE daily_briefings (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  ts          timestamptz NOT NULL DEFAULT now(),
  date        date NOT NULL,
  total_items int NOT NULL,
  top_items   jsonb NOT NULL DEFAULT '[]'::jsonb,
  categories  jsonb NOT NULL DEFAULT '{}'::jsonb,
  cost_usd    numeric(10,6) NOT NULL DEFAULT 0,
  md_path     text
);
CREATE INDEX idx_db_date ON daily_briefings(date);

-- (analogicznie pozostałe 3 tabele)
```

Apply: `docker exec -i kurs-postgres psql -U postgres < 001_init.sql`.

### 3.3 NocoDB połączenie

W NocoDB (z L8.4):
- New Project → External Database → host `postgres`, db `knowledge_hub`, user `hub_writer`.
- Po połączeniu widzisz 4 tabele. Każdą oznacz jako Active.
- Zmień typ enum na „SingleSelect" (NocoDB → Field Settings).
- Sprawdź, czy widzisz append uprawnienia — wpisz testowy wiersz w `notification_log`.

---

## 4. Hands-on

### Ćwiczenie A — `schemat-hub.md`
1. Wykonaj 3.1.
2. Pod każdą tabelą dopisz **3 zapytania**, których będziesz używać (np. „top 10 wpisów z briefingu na dziś", „UC wygenerowane w tym tygodniu").
3. Zapytania będą blueprintem dla widoków NocoDB w L9.3.

### Ćwiczenie B — DB + tabele
Wykonaj 3.2.

### Ćwiczenie C — NocoDB
Wykonaj 3.3. Wpisz przez UI 5 dummy wpisów do `notification_log`.

### Ćwiczenie D — Decision Point: bridge czy full migration?
W `decyzje-m9.md` zapisz wybór z 2.5 (rekomendowane B → A).

### Ćwiczenie E — Diagram ekosystemu w Mermaid
W `architektura-ekosystemu.md`: rozszerzony diagram z sekcji 1, dopisz wszystkie nazwy tabel + kierunki strzałek (kto pisze, kto czyta).

---

## 5. Checkpoint

**Pytanie 1.** Dlaczego Hub jest append-only?

> _Odpowiedź:_ Prostota (brak update-race), audyt (historia jest wartością), recovery (mogę wrócić do dowolnego punktu czasu). Wyjątek: `agent_decisions.status` z M7 update'uje się po HITL — to świadoma decyzja zaprojektowana w M7.5.

**Pytanie 2.** Jeden kanał Telegram dla M5/M6/M7. Kiedy to przestanie skalować?

> _Odpowiedź:_ Gdy >100 wiadomości dziennie albo gdy zaczynasz potrzebować różnych wzorców akceptacji per agent (np. M7 wymaga callback, M5/M6 nie). Wtedy split. Dla 30–50/dzień — 1 kanał z prefiksami wystarczy.

**Pytanie 3.** Wybrałeś bridge (B). Co byś monitorował przez 2 tygodnie, by mieć pewność przed migracją na A?

> _Odpowiedź:_ Spójność — czy każdy wpis w Sheets ma odpowiednik w Hub? Diff codzienny `COUNT(*) GROUP BY date`. Jeśli rozjeżdża się — bug w bridgeu. Sukces = identyczne countsy przez 7 dni z rzędu.

**Pytanie 4.** Reguły stabilnych kontraktów: nie usuwaj kolumn. Co byś zrobił, gdyby okazało się, że kolumna `categories` w `daily_briefings` nigdy nie jest używana?

> _Odpowiedź:_ Zostawiasz, ale przestajesz w nią pisać (tylko `'{}'`). Po 6 miesiącach, jeśli nadal niepotrzebna — DDL migracja `001_drop_categories.sql` z notatką, że żaden agent jej nie czyta.

**Mikro-zadanie.** `schemat-hub.md` z 4 tabelami + 12 zapytań, DB `knowledge_hub` utworzona, NocoDB pokazuje tabele, decyzja bridge/A w `decyzje-m9.md`, diagram ekosystemu w `architektura-ekosystemu.md`.

---

## 6. Cheat box

- 🌐 **Hub = wspólna prawda** (4 tabele, append-only, Postgres+NocoDB).
- 🌐 **Bus = 1 kanał Telegram** z prefiksami `[M5][M6][M7]` + osobny `[infra]`.
- 🌐 **Stable contracts:** nie usuwasz kolumn, nie zmieniasz typów.
- 🌐 **Migracja Sheets→Hub:** bridge 2 tygodnie → full migration.
- 🌐 **Dashboard ma 5 widgetów** — briefingi / UC / akcje / koszty / errors.

➡️ **Następna lekcja:** [`lekcja-02-integracja-agentow.md`](./lekcja-02-integracja-agentow.md) — wpinamy 3 agenty do Hub.
