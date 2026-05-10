# L9.3 · Dashboard 360° w NocoDB

**Czas:** ~60 min · **Wymagania:** L9.2 ukończone (3 agenty piszą do Hub).

---

## 1. Cel + diagram

**Cel:** zbudować **dashboard** w NocoDB — 1 widok, 5 wykresów, na który patrzysz raz dziennie i wiesz, jak ekosystem żyje. Po lekcji `https://nocodb.example.com/dashboards/kurs` pokazuje zdrowy obraz.

```mermaid
flowchart LR
    HUB[(Hub<br/>4 tabele)] --> V1[Widok briefingi]
    HUB --> V2[Widok UC]
    HUB --> V3[Widok decyzje agenta]
    HUB --> V4[Widok koszty]
    HUB --> V5[Widok errors]
    V1 & V2 & V3 & V4 & V5 --> D[Dashboard 360°]
```

---

## 2. Koncepcja

### 2.1 NocoDB views vs natywne dashboardy

NocoDB ma:
- **Grid view** — tabela jak Excel.
- **Gallery / Kanban / Calendar** — alternatywne widoki tej samej tabeli.
- **Form** — formularz zewnętrzny.
- **Dashboards** (od v0.205+) — kompozycja wielu wykresów + KPI z wielu źródeł.

W M9: 5 wykresów na **1 dashboard**. Jeśli masz starszą wersję NocoDB bez dashboardu, alternatywa: **Grafana** czytająca Postgres bezpośrednio (więcej setup, ładniejszy UI). Decyzja: **NocoDB** jeśli `>= v0.205`, **Grafana** w innym przypadku.

### 2.2 5 wykresów — dokładna specyfikacja

#### W1 · Briefingi/tydzień
- Źródło: `daily_briefings`.
- Typ: line chart.
- X: tydzień ISO (`date_trunc('week', date)`).
- Y: COUNT(*).
- Cel widoczny: czy briefing leci codziennie? Spadek = bug w cronie / DeepSeek.

#### W2 · UC wygenerowane (kategoria)
- Źródło: `uc_patterns`.
- Typ: bar chart.
- X: kategoria (auth/crud/workflow/payment/comms/reports).
- Y: COUNT(*).
- Cel: rozkład biblioteki wzorców. Brakujące kategorie = zadanie do dodania.

#### W3 · Akcje agenta
- Źródło: `agent_decisions`.
- Typ: pie chart.
- Slice: `final_action` (IGNORE/REPLY_TEMPLATE/FLAG_REVIEW/FORWARD/BLOCKED/TIMEOUT).
- Cel: skąd presja na Twoją uwagę. Dużo FLAG_REVIEW = LLM się nie radzi / Ty prokrastynujesz przeglądy.

#### W4 · Koszty
- Źródło: UNION wszystkich tabel z `cost_usd`.
- Typ: line chart, multi-series.
- X: data.
- Y: SUM(cost_usd) per source (M5/M6/M7).
- Cel: monitoring budżetu. Anomalia = zielona flaga „coś nie tak".

#### W5 · Errors (top 20)
- Źródło: `notification_log` WHERE level='error'.
- Typ: tabela ostatnich 20.
- Kolumny: ts, source, title, body.
- Cel: szybki rzut oka, czy są dymy.

### 2.3 KPI nad wykresami (paski numeryczne)

Cztery liczby na górze dashboardu:

| KPI | Formuła | Zdrowo |
|---|---|---|
| Briefingów w tym tygodniu | COUNT z M5 WHERE date >= week_start | 5–7 |
| UC w bibliotece | COUNT z M6 | rośnie powoli |
| Maile/dzień (avg, 7d) | COUNT z M7 / 7 | zależy od skrzynki |
| Koszt 7d ($) | SUM cost_usd WHERE date >= now()-7d | < $1 |

### 2.4 Filtry czasowe

Dashboard ma 3 presety:
- **Dziś** — domyślny.
- **7 dni** — typowy przegląd.
- **30 dni** — trendy.

Przełącznik góra dashboardu, cascade do wszystkich wykresów (jeśli NocoDB to wspiera; jeśli nie — robisz 3 osobne dashboardy: today/week/month).

### 2.5 Reguła „dashboard musi się czytać w 30 sekund"

Test akceptacji L9.3: pokażesz dashboard koleżance niezwiązanej z kursem. **Czy w 30 sekund powie, czy dziś jest „dobrze" czy „źle"?** Jeśli nie — uprość. Mniej wykresów, większe KPI, krótsze tytuły.

### 2.6 Backup Telegram digest

Dashboard wymaga otwarcia w przeglądarce. **Na telefonie codziennie rano** wolisz krótki digest na Telegramie:

```
📊 Daily snapshot 2026-05-07
M5: 1 briefing OK
M6: 0 nowych UC
M7: 23 maile, 18 IGNORE / 2 FORWARD / 3 FLAG / 0 errors
Koszt 7d: $0.42
```

To workflow `daily-snapshot.json` w n8n, schedule 08:00, query do Hub, format → Telegram.

---

## 3. Tryb architekta

### 3.1 Sprawdź wersję NocoDB

```
docker compose exec nocodb /bin/sh -c 'cat /usr/app/package.json | grep version'
```

Jeśli `>= 0.205` — używamy natywnych dashboardów. Jeśli niżej — `docker compose pull nocodb && docker compose up -d nocodb` (update do najnowszej).

### 3.2 Stwórz Dashboard

W NocoDB:
1. Sidebar → Dashboards → New Dashboard → name `Kurs 360°`.
2. Add Widget → Number → KPI „Briefingi/tydz" → Source `daily_briefings`, Aggregate COUNT, Filter `date >= week_start`.
3. Powtórz dla 4 KPI.
4. Add Widget → Chart → wybierz typ + źródło per W1–W5 z 2.2.
5. Layout: KPI na górze, W1 + W4 na środku, W2 + W3 + W5 niżej.

### 3.3 Workflow `daily-snapshot.json`

```
Schedule Trigger 08:00 daily.
Postgres SELECT (5 zapytań w paraleli):
  - briefingi today
  - uc count today
  - decisions group by final_action today
  - cost sum 7d
  - errors today
Code „compose-message" → string z 2.6.
Telegram send do głównego kanału (z prefiksem [📊]).
Hub append notification_log.
```

### 3.4 Dostęp publiczny / prywatny

Dashboard ma być **prywatny** — to Twoje dane (decyzje agenta, koszty, treść maili w errorach).

W NocoDB → Dashboard settings → wyłącz public sharing, włącz tylko zalogowanym userom z workspace.

W Cloudflare Tunnel: rozważ **Cloudflare Access** dla `nocodb.example.com` — Google SSO + 1 user (Ty). Wtedy nawet jak ktoś zna URL — nie wejdzie. Konfig: 5 minut w Zero Trust → Applications.

---

## 4. Hands-on

### Ćwiczenie A — Update NocoDB (jeśli trzeba)
Wykonaj 3.1.

### Ćwiczenie B — Buduj Dashboard
Wykonaj 3.2. **Test 30 sekund:** pokaż drugiej osobie, czy rozumie? Iteruj uproszczenia.

### Ćwiczenie C — Daily snapshot workflow
Wykonaj 3.3. Manual run → digest na Telegram.

### Ćwiczenie D — Cloudflare Access
1. Cloudflare → Zero Trust → Access → Applications → Add → Self-hosted.
2. Subdomain `nocodb.example.com`.
3. Identity provider: Google.
4. Policy: tylko Twój email.
5. Test z incognito → przekierowanie do logowania Google.

### Ćwiczenie E — Stress test dashboardu
Wczytaj dashboard po 1 tygodniu działania ekosystemu (z 50+ wpisami w każdej tabeli).
- Czas ładowania < 3s? OK. > 5s? Dodaj indeksy w Postgres.
- W `notatki-m9.md`: jakie wnioski? Co zmieniłbyś?

---

## 5. Checkpoint

**Pytanie 1.** Po co Telegram digest 08:00 skoro masz dashboard?

> _Odpowiedź:_ Telefon → Telegram → 5 sekund. Dashboard → laptop → przeglądarka → 30 sekund. Digest dla codziennego rzutu oka, dashboard dla tygodniowego głębszego przeglądu. Komplementarne, nie konkurencyjne.

**Pytanie 2.** Test 30 sekund — co znaczy dla designu dashboardu?

> _Odpowiedź:_ Mniej > więcej. KPI > wykres. Wykres > tabela. Kolory: zielone = OK, czerwone = nie. Tytuły jako zdania, nie nazwy zmiennych. Domyślny filtr „dziś", nie „all time".

**Pytanie 3.** Cloudflare Access vs auth NocoDB. Po co dwie warstwy?

> _Odpowiedź:_ Defense in depth. Cloudflare Access = bramka **przed** dotarciem do NocoDB (jeśli Access pad­nie/nie blokuje, NocoDB i tak wymaga login). Plus: Access pozwala na SSO Google → wygodniej niż drugi password.

**Pytanie 4.** W4 (koszty) pokazuje $1.50 dziś, średnia 7d to $0.10. Co robisz?

> _Odpowiedź:_ Investigate. Sprawdź `notification_log` na dziś — czy któryś agent zrobił spam? Sprawdź M7 — czy ktoś zalewa skrzynkę i każdy mail to LLM call? Sprawdź M6 — czy nie odpalił batch run 30 wzorców. Anomalia kosztów = pierwsza linia obrony.

**Mikro-zadanie.** Dashboard `Kurs 360°` z 4 KPI + 5 wykresami + filtrem czasowym; daily-snapshot wysyła digest 08:00; Cloudflare Access przed NocoDB; stress test.

---

## 6. Cheat box

- 📊 **Test 30 sekund** — niezwiązana osoba czyta status. Mniej > więcej.
- 📊 **KPI nad wykresami** — 4 liczby zamiast 4 wykresów.
- 📊 **Telegram digest 08:00** — telefon, 5 sekund.
- 📊 **Cloudflare Access** dla NocoDB — defense in depth.
- 📊 **Anomalia kosztów = pierwsza linia obrony.**

➡️ **Następna lekcja:** [`lekcja-04-portfolio.md`](./lekcja-04-portfolio.md) — pakujemy w portfolio.
