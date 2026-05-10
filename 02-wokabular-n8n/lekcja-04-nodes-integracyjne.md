# L2.4 · Nody integracyjne — Webhook + Schedule Trigger

**Czas:** ~60 min · **Wymagania:** L2.1–L2.3 ukończone.

> 🧭 **Tryb architekta:** koncepcję czytasz, hands-on przez delegację. **Mikro-zadanie delegacyjne:** poproś Claude o workflow „Schedule Trigger co 5 min → losowa ciekawostka z API → Telegram”. Zrecenzuj wg 3 kryteriów: (1) sensowność cron expression, (2) idempotencja (czy wielokrotne odpalenie nie psuje stanu), (3) brak twardo zaszytych sekretów. Zaimportuj, obserwuj 2 odpalenia, wyłącz. Webhook ćwicz analogicznie — Claude generuje workflow z Webhook trigger + odpowiedź; Ty wywołujesz endpoint z PowerShell `Invoke-RestMethod`.

---

## 1. Cel + diagram

**Cel:** zrozumieć dwa kluczowe typy triggerów, dzięki którym Twoje workflow przestają być uruchamiane manualnie. **Schedule Trigger** = czas. **Webhook** = zdarzenie zewnętrzne. Razem pokrywają 90% scenariuszy autonomicznych.

```mermaid
flowchart LR
    A[Schedule Trigger<br/>Cron] -->|np. codziennie 7:00| W1[Workflow A]
    B[Webhook<br/>POST URL] -->|np. formularz| W2[Workflow B]
    B -.->|publiczny URL<br/>od M8| Internet
```

---

## 2. Koncepcja

### 2.1 Schedule Trigger — Cron w n8n

**Po co:** uruchamiać workflow w określonych chwilach czasu. Codzienny briefing o 7:00, raporty co poniedziałek, pingowanie usług co 15 minut.

**Tryby konfiguracji:**

| Tryb | Co robisz | Kiedy używać |
|---|---|---|
| **Trigger Interval** | „every 5 minutes / hours / days” | Proste cykliczne |
| **Trigger at Time** | „each day at 7:00” | Dzienne / tygodniowe rytmy |
| **Cron Expression** | klasyczna składnia cron | Skomplikowane (np. „pn–pt o 8:30”) |

**Składnia cron — top 5 wzorców:**

| Wzorzec | Znaczenie |
|---|---|
| `0 7 * * *` | Codziennie o 7:00. |
| `*/15 * * * *` | Co 15 minut. |
| `0 9 * * 1-5` | Pn–Pt o 9:00. |
| `0 0 1 * *` | Pierwszego dnia miesiąca o 0:00. |
| `30 18 * * 5` | Każdy piątek o 18:30. |

**Pułapka:** strefa czasowa. n8n używa systemowej strefy maszyny, na której działa. Jeśli n8n na Twoim Windowsie → Polska CET. Jeśli na T630 → ustal w `TZ` env. Sprawdzaj czas w Output.

### 2.2 Webhook — zewnętrzne zdarzenie

**Po co:** zewnętrzny system (formularz, GitHub, IoT, inny workflow) wysyła HTTP POST/GET → n8n natychmiast uruchamia workflow.

**Konfiguracja:**

| Pole | Co znaczy |
|---|---|
| **HTTP Method** | GET / POST / PUT / DELETE / HEAD |
| **Path** | `/my-webhook` — fragment URL'a |
| **Authentication** | None / Header Auth / Basic Auth |
| **Respond** | „Immediately” / „When Last Node Finishes” / „Using Respond to Webhook Node” |
| **Response Code** | domyślnie 200 |

**Test vs Production URL:**
- **Test URL** — działa, gdy klikniesz „Listen for Test Event” (tymczasowy, pojedynczy event).
- **Production URL** — działa, gdy workflow jest **aktywny** (toggle ACTIVE w prawym górnym rogu).

**Lokalność (M2 ograniczenie):** webhooki **lokalne** (`http://localhost:5678/webhook/...`) działają tylko z innych urządzeń w tej samej sieci. **Z internetu** zadziałają dopiero w M8 (T630 + Cloudflare Tunnel). W M2 testujemy lokalnie.

### 2.3 Inne nody triggerowe (kontekst)

Zostają na M5+:
- **Gmail Trigger** — nowy mail (poll).
- **Telegram Trigger** — wiadomość do bota (poll lub long-poll).
- **RSS Feed Read** (jako trigger przez Schedule + RSS) — w M5.
- **Error Trigger** — workflow uruchamia się, gdy inny pada — w M5+.

---

## 3. Tryb architekta

**Co tu robi Claude:** świetnie konstruuje cron-y oraz radzi, jaki tryb triggera wybrać.

Prompt:
```
Mam scenariusz: [opis].
Jaki trigger wybrać: Manual / Schedule / Webhook / inny?
Jeśli Schedule — podaj wyrażenie cron i uzasadnij.
Jeśli Webhook — podaj sugestię ścieżki i metody.
Wskaż 1-2 ryzyka tego wyboru.
```

**Co decydujesz Ty:** częstotliwość (anty-wzorzec AW5 z M1!), strefa czasowa, autentykacja webhooka (open vs zabezpieczony).

---

## 4. Tryb hands-on

### Ćwiczenie A — Schedule Trigger codziennie o 7:00

1. Workflows → +Add → nazwij „Daily Pogoda Test”.
2. **Schedule Trigger:**
   - Trigger Interval: „Days”.
   - Trigger at Time: 07:00.
3. **HTTP Request** (jak w L2.3): pogoda Warszawa.
4. **Telegram Send Message:**
   - Credential: `Telegram API`.
   - Chat ID: Twój.
   - Text (Expression): `=☀️ Pogoda Warszawa: {{ $json.current_weather.temperature }}°C, wiatr {{ $json.current_weather.windspeed }} km/h.`
5. **Save**, ale **nie aktywuj** jeszcze (toggle „Active” w prawym górnym).

> **Aby workflow faktycznie zadziałał o 7:00**, trzeba go **aktywować** (toggle ON) i n8n musi działać o tej godzinie. W M2 zostawiamy nieaktywny — testujemy „Execute workflow” ręcznie. W M8 aktywujemy na T630.

**Test ręczny:** kliknij „Execute workflow”. Powinieneś dostać Telegram. ✅

### Ćwiczenie B — Webhook lokalny

1. Nowy workflow „Webhook Test”.
2. **Webhook** trigger:
   - HTTP Method: POST.
   - Path: `test-incoming`.
   - Respond: Immediately.
3. **Set:** dodaj pole `received_at` = `={{ $now }}`.
4. **Telegram Send Message:**
   - Text: `=📨 Webhook odebrany! Body: {{ JSON.stringify($json.body) }}`.
5. **Save**.

**Aktywacja testowa:**
- Kliknij na node Webhook → przycisk „Listen for Test Event”.
- Skopiuj „Test URL” (coś jak `http://localhost:5678/webhook-test/test-incoming`).
- W PowerShell wykonaj:
  ```powershell
  $body = @{ message = "Hello from PowerShell"; time = (Get-Date).ToString() } | ConvertTo-Json
  Invoke-RestMethod -Uri "http://localhost:5678/webhook-test/test-incoming" -Method POST -Body $body -ContentType "application/json"
  ```
- Telegram powinien dostać wiadomość. ✅

> **Po wykonaniu testu** Webhook automatycznie wraca do trybu pasywnego (Test URL działa raz). Aby działał na stałe — Workflow ACTIVE + użycie „Production URL”.

### Ćwiczenie C — Audit anty-wzorców

Wróć do workflow „Daily Pogoda Test”. Sprawdź:
- AW5 (zbyt częsty trigger): raz dziennie = OK ✅.
- AW4 (brak error handlingu): brak retry na HTTP. **Zaznacz** w nodzie HTTP Settings → Retry On Fail: ON, Max Tries: 3. ✅
- AW3 (sekrety): Telegram używa Credential, OK. ✅

Eksportuj jako `02-wokabular-n8n/workflows/daily-pogoda-test.json`.

---

## 5. Checkpoint

**Pytanie 1.** Cron `*/15 9-17 * * 1-5` co znaczy?

> _Odpowiedź:_ Co 15 minut, w godzinach 9–17, od poniedziałku do piątku. Czyli np. 9:00, 9:15, …, 17:00 w dni robocze.

**Pytanie 2.** Workflow z Webhookiem działa, gdy klikniesz „Listen for Test Event”, ale nie działa, gdy wysyłasz request normalnie. Dlaczego?

> _Odpowiedź:_ Workflow nie jest aktywny (toggle „Active” jest OFF). Test URL działa raz po kliknięciu „Listen”. Production URL działa tylko gdy workflow jest aktywny.

**Pytanie 3.** Chcesz codziennie o 8:00 wysyłać raport, ale tylko gdy w bazie pojawiły się nowe dane. Jaki trigger?

> _Odpowiedź:_ **Schedule Trigger o 8:00**, a w workflow **IF** sprawdzający czy są nowe dane (lookup w bazie + porównanie z timestampem ostatniego raportu). Webhook tu nie pasuje — nie jesteś w stanie wymusić, by baza wysłała push.

**Pytanie 4.** Webhook lokalny `http://localhost:5678/webhook/foo` — czy ktoś z internetu może go wywołać?

> _Odpowiedź:_ Nie. Localhost = ten sam komputer. W M8 użyjemy Cloudflare Tunnel, który publikuje webhook bez otwierania portów w firewallu.

**Mikro-zadanie.** Zmień w „Webhook Test” `HTTP Method` na GET zamiast POST. Wykonaj `Invoke-WebRequest http://localhost:5678/webhook-test/test-incoming` po „Listen for Test Event”. Czy działa? Co zmienia się w polu `$json` na wejściu?

---

## 6. Cheat box

- ⏰ **Schedule Trigger:** Interval / At Time / Cron Expression. Top wzorzec: `0 7 * * *`.
- 🌍 **Webhook:** POST/GET, Path, Authentication. Test URL vs Production URL.
- 🔌 **Workflow musi być ACTIVE**, by Production URL webhooka odpowiadał.
- 🏠 **Lokalny webhook** (localhost) — niedostępny z internetu. Cloudflare Tunnel w M8.
- 🛡️ **Zawsze włączaj „Retry On Fail”** dla HTTP w workflowach autonomicznych.

➡️ **Następna lekcja:** [`lekcja-05-skladnia-ekspresji.md`](./lekcja-05-skladnia-ekspresji.md) — opanowanie `{{ }}`.
