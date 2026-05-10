# L7.4 · Human-in-the-loop: Telegram callback + Wait

**Czas:** ~90 min · **Wymagania:** L7.3 ukończone (klasyfikator + walidator + 5-mail eval ≥80%).

---

## 1. Cel + diagram

**Cel:** wpiąć **człowieka w pętlę**. Po decyzji LLM workflow zatrzymuje się na **Wait**, Ty dostajesz Telegram z propozycją + 4 przyciskami inline, klikasz, callback budzi workflow, akcja się wykonuje (albo nie). Po lekcji workflow v2 robi pełen cykl OODA na 1 mailu testowym z realnym Twoim potwierdzeniem.

```mermaid
flowchart LR
    D[Decyzja LLM<br/>+walidator] --> N[Telegram<br/>send+inline buttons]
    N --> W[Wait node<br/>Resume on Webhook<br/>timeout 60min]
    W -->|callback| R[Route by callback_data]
    R --> A1[Approve<br/>→ wykonaj akcję]
    R --> A2[Modify<br/>→ wybierz inną akcję]
    R --> A3[Reject<br/>→ FLAG_REVIEW]
    R --> A4[Block<br/>→ dodaj nadawcę do blocklist]
    W -.timeout.-> T[default: nic<br/>label Agent/Timeout]
```

---

## 2. Koncepcja

### 2.1 Telegram inline buttons + callback_data

Telegram Bot API wspiera `inline_keyboard` z `callback_data`. Każdy przycisk niesie krótki string, który Telegram wysyła z powrotem jako `callbackQuery` na webhook bota.

W n8n:
- Wysłanie: Telegram node, „Send Message", `replyMarkup: inlineKeyboard` z 4 przyciskami.
- Odbiór: **osobny workflow** (`inbox-agent-callback.json`) z **Webhook Trigger**, na który Telegram wysyła update.

### 2.2 Wait node — „Resume on Webhook"

n8n Wait node ma 3 tryby:
- `interval` (pauza X sekund) — bezużyteczne tutaj.
- `dateTime` (wstrzymaj do konkretnego czasu).
- **`webhook`** ← to nasze. Workflow zatrzymuje wykonanie i czeka, aż POST trafi na unikalny URL `webhook/wait/<execution_id>`. Wtedy resume z `$json` z webhooka.

### 2.3 Architektura: 2 workflow w komunikacji

```
[Workflow A — inbox-agent.json]
Gmail trigger → ... → DeepSeek → Walidator
   ↓
Generate unique callback_id (uuid)
   ↓
Sheets: zapis {callback_id, mail_id, proposed_action, status: 'WAITING'}
   ↓
Telegram: send message z inline buttons (callback_data zawiera callback_id)
   ↓
Wait (resumeOnWebhook, URL = $execution.resumeUrl, timeout 60min)
   ↓
Receive resume payload
   ↓
Switch po payload.user_action
   ↓
Wykonaj akcję / Skip / Update Sheets

[Workflow B — inbox-agent-callback.json]
Webhook Trigger (Telegram bot setWebhook → ten URL)
   ↓
Code: parse callbackQuery, znajdź callback_id, znajdź resumeUrl w Sheets
   ↓
HTTP Request POST resumeUrl z {user_action, callback_id}
   ↓
Telegram answerCallbackQuery (zniknie spinner)
```

Trzeba mostek przez Sheets (lub NocoDB / pamięć agenta z L7.5), bo workflow A nie zna swojego `resumeUrl` zanim go wygeneruje, a B musi wiedzieć, do którego execution wracać.

### 2.4 Format wiadomości Telegram

```
🤖 *Inbox Agent — propozycja*

📬 *Od:* jan.kowalski@example.com
📌 *Temat:* Faktura nr 2026/05/001

*Decyzja:* `FORWARD → ksiegowa` (conf: 0.91)
*Powód:* Standardowa faktura, rutynowo idzie do księgowej.

📝 _Snippet:_ "W załączeniu faktura za maj..."
```
Z 4 przyciskami:
```
[✅ Approve] [✏️ Modify] [❌ Reject] [🚫 Block sender]
```

### 2.5 4 typy callback

| Callback | Co robi workflow |
|---|---|
| `APPROVE` | Wykonuje proponowaną akcję, log do Sheets `status: APPROVED`, label `Agent/<status>` |
| `MODIFY` | Wraca do TG z 4 przyciskami akcji `[IGNORE][REPLY][FLAG][FORWARD]`; po wybraniu wykonuje, label, log `status: MODIFIED`, oryginalna akcja w meta |
| `REJECT` | Akcja → FLAG_REVIEW, label `Agent/Review`, log `status: REJECTED` |
| `BLOCK` | Dodaj `from` do `blocklist.md` (L7.6), akcja → FLAG_REVIEW, log `status: BLOCKED` |

### 2.6 Timeout 60 min — co potem

Jeśli nikt nie kliknął:
- Wait node throwuje timeout exception.
- Catch w workflow: label `Agent/Timeout`, log `status: TIMEOUT`, **NIE wykonuje proponowanej akcji**.
- Notyfikacja Telegram (zwykła, bez przycisków): „⏰ Mail X przetimeoutował, czeka na ręczny przegląd w `Agent/Timeout`".

To kluczowe: timeout = **nic się nie dzieje**, nie default approve.

---

## 3. Tryb architekta

### 3.1 Workflow B (callback)

Generuj prompt do Claude:

```markdown
Wygeneruj n8n workflow „inbox-agent-callback":

1. Webhook Trigger (POST), path = `/inbox-agent-callback`.
2. Code „parse-update":
   - input: $json.body (Telegram update)
   - if (!body.callback_query) → return [] (ignoruj zwykłe wiadomości)
   - parse callback_data: format `<callback_id>:<user_action>`
     gdzie user_action ∈ APPROVE/MODIFY/REJECT/BLOCK/IGNORE/REPLY/FLAG/FORWARD
   - return {callback_id, user_action, telegram_chat_id, telegram_message_id, callback_query_id}
3. Sheets „lookup": find row where callback_id = ... → returns resume_url, mail_id, original_proposal.
4. HTTP Request POST resume_url body={user_action, callback_id, mail_id, original_proposal}.
5. Telegram „answerCallbackQuery" z text="✅ Zarejestrowano".
6. Telegram „editMessageReplyMarkup" → usuń przyciski (zapobiega podwójnemu kliknięciu).
7. Save jako `workflows/inbox-agent-callback.json`.
```

Po imporcie:
- Wstaw URL webhooka do Telegram bota:
  `curl -X POST https://api.telegram.org/bot<TOKEN>/setWebhook -d "url=<n8n-url>/webhook/inbox-agent-callback"`
- W lokalnym n8n potrzebujesz **publicznego URL** — Cloudflare Tunnel albo n8n.io tunelowanie. Na M7 wystarczy `cloudflared tunnel --url http://localhost:5678`.

### 3.2 Wstawienie Wait + Telegram do workflow A

Sekcja po walidatorze decyzji:

1. **Code „callback-id":** generate uuid, dopisz do `$json.callback_id`.
2. **Sheets „log-pending":** append row `{callback_id, mail_id, from, subject, proposed_action, status: 'WAITING', resume_url: $execution.resumeUrl, ts}`.
3. **Telegram „propose":** send message z formatem 2.4 + 4 inline buttons z `callback_data: <callback_id>:APPROVE` etc.
4. **Wait „await-decision":** mode `webhook`, timeout 60 min, on timeout → branch.
5. **Switch „route-action":** po `$json.user_action` → 4 ścieżki + ścieżka MODIFY (która wraca do TG z drugim setem przycisków).

### 3.3 Akcje per kategoria

Każda akcja kończy się **wspólnym epilogiem**:
- removeLabel `INBOX/Pending-Agent`.
- addLabel `Agent/<status>`.
- Sheets update row → `status: APPROVED|REJECTED|MODIFIED|BLOCKED|TIMEOUT`, `final_action: <co_naprawde_wykonano>`.

Per akcja:
- `IGNORE`: tylko epilog (label Ignored).
- `REPLY_TEMPLATE`: read template z `szablony-odpowiedzi/<id>.md` → Gmail Send (in_reply_to header) → label Replied.
- `FLAG_REVIEW`: tylko label Review.
- `FORWARD`: lookup adres z mapy → Gmail Forward → label Forwarded.

---

## 4. Hands-on

### Ćwiczenie A — Workflow B
1. Wykonaj 3.1.
2. Postaw cloudflared tunnel.
3. setWebhook na Telegram → test: napisz coś bota → czy webhook strzela do n8n? (Sprawdź n8n executions.)

### Ćwiczenie B — Wait + Telegram w workflow A
1. Wykonaj 3.2.
2. Run end-to-end na 1 mailu testowym (nowsletter):
   - Workflow startuje → DeepSeek → walidator → Sheets log → Telegram → **pauza**.
   - W telefonie widzisz wiadomość z 4 przyciskami.
   - Klikasz **Approve**.
   - Workflow resume → akcja IGNORE wykonuje się (label Ignored).
   - Sheets row → `status: APPROVED`.

### Ćwiczenie C — 4 typy callback
Test każdego:
- **Approve** na newsletterze → label Ignored.
- **Modify** na fakturze → po Modify wybierz REPLY → wysyła t1.
- **Reject** na maili od ważnej osoby → FLAG_REVIEW.
- **Block** na spamie → dodano do blocklist.md (manualnie lub przez workflow).

### Ćwiczenie D — Timeout
1. Wyślij mail testowy.
2. Pojawi się na Telegramie. **Nic nie klikaj.**
3. Po 60 min: Wait timeout → label Agent/Timeout, notyfikacja TG.

(W praktyce: zmniejsz timeout w Wait do 2 minut tylko dla testu. Po przejściu — przywróć 60 min.)

### Ćwiczenie E — Sanity-check podwójnego kliknięcia
1. Wyślij mail. TG → 2× szybko klik Approve.
2. Pierwszy klik wykonuje akcję, edytuje wiadomość (przyciski znikają). Drugi klik trafia na webhook, ale `status` w Sheets już = APPROVED → workflow B robi `answerCallbackQuery: "Już obsłużono"`. Bez double-action.

---

## 5. Checkpoint

**Pytanie 1.** Dlaczego potrzebujesz **2 workflow** (A i B), a nie jednego?

> _Odpowiedź:_ Telegram callback to webhook od zewnątrz — wymaga osobnego Webhook Trigger (workflow B). Workflow A czeka (Wait/resumeOnWebhook), B odbiera klik i POSTuje do `resumeUrl` A. Mostek przez Sheets (lub pamięć), bo B musi znaleźć właściwy execution_id A.

**Pytanie 2.** Co się dzieje, gdy timeout 60 min upłynie bez klika?

> _Odpowiedź:_ NIC akcyjnego — label `Agent/Timeout`, log status TIMEOUT, notyfikacja TG „czeka na ręczny przegląd". **Nie domyślnie Approve.** Bezpieczna domyślna = nieinwazyjna.

**Pytanie 3.** Po `Approve`, n8n edytuje wiadomość Telegram, by usunąć przyciski. Po co?

> _Odpowiedź:_ Zapobiega podwójnemu kliknięciu (UX + sanity-check). Plus wizualny sygnał „już obsłużone" — w historii czatu od razu widzisz, co już zatwierdzone.

**Pytanie 4.** `MODIFY` to drugi krok HITL — Ty wybierasz inną akcję. Po co taki UX?

> _Odpowiedź:_ Bo czasem widzisz, że LLM się myli, ale nie chcesz `REJECT` (FLAG_REVIEW = ręczna robota potem). Modify pozwala szybko poprawić: „nie REPLY, dawaj FORWARD". Bez tego musiałbyś robić w Gmail UI manualnie. Modify = niska tarcie.

**Mikro-zadanie.** Workflow B działający z setWebhook + workflow A z Wait + Sheets-mostek + 4 testy callback (Approve/Modify/Reject/Block) + test timeout (nawet z 2-min skróconym).

---

## 6. Cheat box

- 🤝 **2 workflow:** A (Wait) + B (Webhook od TG) sprzęgnięte przez Sheets.
- 🤝 **`Wait → resumeOnWebhook`** to serce HITL.
- 🤝 **Timeout = NIC**, nie default approve.
- 🤝 **4 callbacks:** Approve / Modify / Reject / Block.
- 🤝 **editMessageReplyMarkup** po klikinięciu — anti-double-click.

➡️ **Następna lekcja:** [`lekcja-05-pamiec-agenta.md`](./lekcja-05-pamiec-agenta.md) — pamięć i lookup historycznych decyzji.
