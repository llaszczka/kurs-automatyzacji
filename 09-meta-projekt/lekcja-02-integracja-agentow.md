# L9.2 · Integracja: 3 agenty rozmawiają przez Hub

**Czas:** ~90 min · **Wymagania:** L9.1 ukończone (Hub działa, NocoDB pokazuje tabele).

---

## 1. Cel + diagram

**Cel:** wpiąć 3 agenty (M5/M6/M7) do Knowledge Hub jako **producenci** zdarzeń + uruchomić jedno **konsumenckie** użycie (M7 czyta szablony / blocklist z Hub zamiast plików). Po lekcji: każdy agent na T630 po wykonaniu swojego cyklu robi append do odpowiedniej tabeli Hub + jeden test cross-agent gdzie M5 publikuje, M7 czyta.

```mermaid
flowchart LR
    M5[research-assistant<br/>cron 7:00] -->|append daily_briefings| HUB[(Hub)]
    M5 -->|append notification_log| HUB
    M6[uc-generator<br/>per notatka] -->|append uc_patterns| HUB
    M7[inbox-agent<br/>per mail] -->|append agent_decisions| HUB
    HUB -->|read szablony reply| M7
    HUB -->|read blocklist + reguły| M7
```

---

## 2. Koncepcja

### 2.1 Pattern: append po cyklu, nie w środku

Każdy agent ma **już** zamknięty cykl (M5: cron-briefing, M6: jeden run, M7: jeden mail). Append do Hub robisz **na końcu cyklu**, w epilogu workflow. Jeden node, jeden insert. Żadnego rozpychania logiki agenta.

### 2.2 M5 — append `daily_briefings`

Po L5.6 epilog Twojego workflow ma już zapis do Sheets. Dodajesz **równoległą** gałąź:

```
[Format briefingu MD] → [Telegram send] → [Obsidian Write] → [Sheets append]
                                                              ↓
                                                   [Hub append daily_briefings]  ← NOWE
                                                   [Hub append notification_log] ← NOWE
```

Drugi append daje wpis do `notification_log` z `source='M5', level='info', title='Daily briefing 2026-05-07', body='12 wpisów, koszt $0.04'`.

### 2.3 M6 — append `uc_patterns` per UC

W L6.4–L6.6 workflow generuje 3 artefakty na UC. Po Google Docs Create + zapisie pliku MD dodajesz:

```
[GDocs Create] → [Hub append uc_patterns]  ← NOWE
                  fields: uc_id, nazwa, kategoria (z wejścia / z aktor_glowny mapy),
                  status='zatwierdzony' (lub null gdy auto, do późniejszej review),
                  md_path, docs_url, cost_usd (sum z 3 etapów)
```

W batch run z biblioteki 30 wzorców (L6.5) — każdy wzorzec leci do Hub osobno.

### 2.4 M7 — append `agent_decisions` (już masz, tylko bridge)

W L7.5 wpisujesz do Sheets. Decyzja z L9.1 — **bridge B**: zapisz tu i tu, monitoruj 2 tygodnie. Konkretnie: po `Sheets update` (po HITL) dodajesz `Hub append agent_decisions` z tym samym payloadem.

### 2.5 M7 czyta z Hub: szablony + blocklist

To pierwsza **konsumencka** integracja. Zamiast czytać `szablony-odpowiedzi/*.md` z dysku i `blocklist.md` z lokalnego pliku — agent pobiera z Hub przy starcie cyklu.

Dlaczego:
- **Aktualizacja w czasie rzeczywistym:** zmieniasz szablon w NocoDB UI → agent używa nowego od następnego maila.
- **Single source of truth:** szablon dostępny też dla researcha (np. M9 dashboard pokazuje, ile razy każdy szablon użyty).
- **Bezpieczeństwo:** blocklist na T630 w pliku nie jest backupowany do Drive; w Hub — jest (bo Postgres backup).

#### Tabele konsumpcyjne (dodaj do schema z L9.1)

```sql
CREATE TABLE reply_templates (
  id      text PRIMARY KEY,         -- t1-podziekuj, ...
  body    text NOT NULL,
  active  boolean NOT NULL DEFAULT true,
  ts_updated timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE blocklist (
  pattern   text PRIMARY KEY,        -- exact email / @domain / regex
  type      text NOT NULL CHECK (type IN ('exact','domain','subject_regex')),
  reason    text,
  ts_added  timestamptz NOT NULL DEFAULT now()
);
```

W workflow M7:
- Code „load-templates": query `SELECT id, body FROM reply_templates WHERE active = true` → cache w localnym Code.
- Code „load-blocklist": query `SELECT pattern, type FROM blocklist`.

Cache na żywo w workflow (jeden run = jeden refresh). Częstotliwość M7 ~co 5 min, więc query co 5 min. Dla 5–20 wpisów blocklist to nic.

### 2.6 Cross-agent test — M5 → M7

Pomysł testu: M5 wykrywa, że dziś jeden z briefingów dotyczy bezpieczeństwa (np. nowe zagrożenie phishing) → publikuje do Hub do tabeli `security_alerts` (nowa). M7 przed klasyfikacją sprawdza, czy są aktywne `security_alerts` z dnia, i jeśli tak — **podnosi czujność** (próg confidence FLAG_REVIEW z 0.6 do 0.75 dla maili wymagających akcji).

Implementacja minimalna na M9:
- Nowa tabela `security_alerts` (id, ts, source, message, severity, expires_at).
- M5 prompt rozszerzony: „Jeśli któryś z briefingu dotyczy ataku/phishingu, wygeneruj entry do `security_alerts`".
- M7 Code „check-security-alerts" przed klasyfikacją: pobierz aktywne (`expires_at > now()`).
- Jeśli aktywne — w prompt M7 dodajesz `[ALERT BEZPIECZEŃSTWA]: <message>`. LLM widzi i mocniej skłania się do FLAG_REVIEW.

To pierwszy real **cross-agent intelligence sharing**. Nie magia — prosty bridge przez tabelę.

### 2.7 Idempotencja zapisów

Co, gdy n8n powtórzy execution (retry) i agent zrobi append 2× ten sam briefing?

Dla M5: pole `date` + indeks unikalny → drugi insert pada na constraint, workflow loguje warn, kontynuuje.
Dla M6: `uc_id` + indeks unikalny.
Dla M7: `mail_id` + indeks unikalny (lub `callback_id`).

Wszędzie: `INSERT ... ON CONFLICT DO NOTHING` w SQL (lub w n8n: HTTP do PG REST, sprawdź response, jeśli 409 — ignoruj).

---

## 3. Tryb architekta

### 3.1 Dodaj 2 tabele konsumpcyjne

`migrations/002_consumption.sql` (z 2.5).

### 3.2 Migracja istniejących plików → Hub

Skrypt jednorazowy `seed-hub.sh` (Python lub Node):

1. Czyta `07-inbox-agent/szablony-odpowiedzi/*.md`.
2. Każdy plik = jeden insert do `reply_templates` (id z nazwy pliku, body z treści).
3. Czyta `07-inbox-agent/blocklist.md` (parse 3 sekcji).
4. Każdy wpis = jeden insert do `blocklist`.

### 3.3 Wpięcie M5 do Hub

W workflow M5 (L5.6 epilog):
1. Code „build-hub-payload": z briefingu utwórz `{date, total_items, top_items: [...5], categories: {...}, cost_usd, md_path}`.
2. HTTP Request POST do Postgres przez NocoDB API (lub przez n8n Postgres node — preferowane). Insert do `daily_briefings`.
3. Drugi HTTP / Postgres insert do `notification_log` z meta.
4. Branch error: jeśli insert pada → label workflow execution z `hub_failed=true`, ale **nie blokuje** wysyłki Telegramu (Telegram przed Hub).

### 3.4 Wpięcie M6 do Hub

W workflow M6 (L6.4–L6.6):
1. Po Google Docs Create node → Code „build-uc-hub" → Postgres insert do `uc_patterns`.
2. Także jeden wpis do `notification_log` z prefiksem `[M6]`.

### 3.5 Wpięcie M7 — bridge + konsumpcja

Bridge:
1. Po `Sheets update` w workflow A (M7) → Postgres insert do `agent_decisions` (te same pola).
2. Konflikt na `mail_id`? `ON CONFLICT (mail_id) DO UPDATE SET ...`. (Bo M7 robi update statusu po HITL.)

Konsumpcja:
1. Code „load-templates" przed wysyłką REPLY: zamiast `fs.readFileSync` → Postgres SELECT.
2. Code „check-blocklist" (z L7.6) → Postgres SELECT zamiast plik. Migracja blocklist do tabeli przez seed-script (3.2).
3. Code „check-security-alerts" przed DeepSeek (z 2.6).

### 3.6 Test integracji

Procedura:
1. Wymuś run M5 (Manual). Sprawdź NocoDB → `daily_briefings` ma nowy wiersz.
2. Wymuś run M6. Sprawdź `uc_patterns`.
3. Wyślij sobie mail testowy. Po HITL → `agent_decisions` ma wiersz z `status: APPROVED/MODIFIED/REJECTED`.
4. Edytuj `reply_templates.t1` w NocoDB UI — zmień ostatnie zdanie. Następny mail z REPLY → szablon z nową treścią?
5. Dodaj `cross-agent-test@example.com` do `blocklist`. Wyślij sobie mail. Workflow → `Agent-Blocked` bez LLM.

---

## 4. Hands-on

### Ćwiczenie A — Migracje SQL
1. Wykonaj 3.1.
2. `docker exec -i kurs-postgres psql -U postgres -d knowledge_hub < migrations/002_consumption.sql`.
3. Sprawdź w NocoDB.

### Ćwiczenie B — Seed Hub
1. Wykonaj 3.2.
2. Po skrypcie: `reply_templates` ma 5 wpisów, `blocklist` minimum 5.

### Ćwiczenie C — Wpięcie 3 agentów
Wykonaj 3.3, 3.4, 3.5. Każdy agent po jednym.

### Ćwiczenie D — Cross-agent (M5 → M7)
1. Dodaj tabelę `security_alerts` (DDL).
2. Rozszerz prompt M5 o wykrywanie alertów.
3. Code „check-security-alerts" w M7.
4. Test: ręcznie wstaw alert do tabeli. Wyślij mail. Czy prompt M7 widzi alert? Czy LLM podnosi czujność?

### Ćwiczenie E — Test integracyjny pełen
Wykonaj 3.6.

### Ćwiczenie F — Decision point bridge
W `decyzje-m9.md`: kiedy zaczynasz monitoring rozjazdu Sheets vs Hub. Sugestia: skrypt `verify-bridge.sh` codziennie 22:00, raportuje diff do `notification_log`.

---

## 5. Checkpoint

**Pytanie 1.** Po append do Hub, M5 wciąż musi pisać do Sheets? Dlaczego nie tylko Hub?

> _Odpowiedź:_ Bridge przez 2 tygodnie (z L9.1). Pełna migracja Sheets → Hub po sprawdzeniu spójności. Plus: Sheets jest UX dla Ciebie (proste edycje, mobilne), Hub to backend.

**Pytanie 2.** `INSERT ... ON CONFLICT DO NOTHING` na `mail_id` w `agent_decisions`. Co robi M7 callback (HITL update)?

> _Odpowiedź:_ Callback to UPDATE, nie INSERT. M7 ma 2 operacje na ten sam wiersz: insert przy WAITING + update po HITL. ON CONFLICT chroni tylko przed retry insertu (np. n8n retry). Update idzie normalnie.

**Pytanie 3.** Cross-agent test: M5 dodaje `security_alert`, M7 reaguje. Co jeśli M5 padnie (DeepSeek down) i nie doda alertu?

> _Odpowiedź:_ M7 nie widzi alertu, klasyfikuje normalnie. Akceptowalne na M9 — alert to **bonus signal**, nie krytyczna ścieżka. Gdyby był krytyczny, wymagałby manualnego SOP („włącz tryb paranoid"), nie LLM.

**Pytanie 4.** Edytujesz `reply_templates.t1` w NocoDB UI. Następny mail z REPLY używa starej czy nowej wersji?

> _Odpowiedź:_ Nowej — workflow M7 czyta `reply_templates` per cykl (per mail). Cache trwa tylko w obrębie 1 execution. To jedna z głównych korzyści przeniesienia szablonów do Hub.

**Mikro-zadanie.** Migracje 002 zaapplied, seed-script wpisał szablony+blocklist, 3 agenty wpięte do Hub, cross-agent test M5→M7 zaliczony, test integracyjny 5-pkt zaliczony.

---

## 6. Cheat box

- 🔗 **Append po cyklu, nie w środku** — epilog workflow.
- 🔗 **`ON CONFLICT DO NOTHING`** chroni przed retry-induced duplicates.
- 🔗 **M7 czyta szablony/blocklist z Hub** — UI w NocoDB jest UX.
- 🔗 **Cross-agent przez tabelę** (security_alerts) = prosty intelligence sharing.
- 🔗 **Bridge → migration:** 2 tygodnie spójności, potem cut Sheets dla M7.

➡️ **Następna lekcja:** [`lekcja-03-dashboard.md`](./lekcja-03-dashboard.md) — widok 360° w NocoDB.
