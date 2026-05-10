# L7.2 · Gmail w n8n: OAuth, polling, label-based filtering

**Czas:** ~90 min · **Wymagania:** L7.1 ukończone (`RYZYKO.md`, decyzje, szablony).

---

## 1. Cel + diagram

**Cel:** podłączyć n8n do Twojego prywatnego Gmaila + zbudować label-based filtering, czyli „wąską bramę", przez którą agent może działać. Po lekcji masz: Gmail OAuth credentials w n8n + label `INBOX/Pending-Agent` z 3 ręcznie przeniesionymi mailami testowymi + workflow szkielet, który **czyta** te 3 maile.

```mermaid
flowchart LR
    G[Gmail<br/>label INBOX/Pending-Agent] -->|polling 5min| T[Gmail Trigger node]
    T --> R[Read body + meta]
    R --> NEXT[L7.3 — DeepSeek decyduje]
```

---

## 2. Koncepcja

### 2.1 Dlaczego label-based, nie cały INBOX

Wąska brama = wąskie ryzyko:
- **Cały INBOX:** każdy mail jest kandydatem; pomyłka agenta = zła akcja na czymś, czego nie chciałeś dotknąć.
- **`INBOX/Pending-Agent`:** Ty ręcznie/regułą filtra przenosisz tam to, co AGENT MA OBSŁUŻYĆ. Reszta INBOX pozostaje nietknięta.

To zgodne z konstytucją z L7.1 („nie czytam z `INBOX/Personal`").

### 2.2 Strategia napełniania labelu

Trzy sposoby — wybierz 1+:

| Sposób | Kiedy | Plus | Minus |
|---|---|---|---|
| **Ręcznie** | Pierwszy tydzień | Pełna kontrola | Czasochłonne |
| **Filtr Gmail** | Stałe wzorce (np. „od noreply@") | Auto, bezpieczne | Trzeba zdefiniować reguły |
| **Cron Sweep** | Codziennie 7:00, przenoś maile z INBOX starsze niż 12h | Półauto | Ryzyko — szeroka brama |

**Rekomendacja M7:** ręcznie + 2–3 filtry Gmail dla typowych klas (newslettery, paczki, banki).

### 2.3 OAuth scopes — minimum konieczne

Gmail node w n8n żąda scopes. Wybieraj **najwęższe**:

| Scope | Czy potrzebny | Po co |
|---|---|---|
| `gmail.readonly` | TAK | Czytanie maili |
| `gmail.modify` | TAK | Dodawanie/usuwanie labeli, oznaczanie przeczytanego |
| `gmail.send` | TAK (REPLY_TEMPLATE) | Wysyłanie odpowiedzi |
| `gmail.compose` | NIE | Mocniejszy niż `send`, niepotrzebny |
| `gmail.metadata` | NIE | Mamy `readonly` |
| `gmail.labels` | TAK | Tworzenie struktury labeli (jednorazowo) |

W praktyce n8n: wybierasz scopes `gmail.modify + send` (modify obejmuje readonly + labels).

### 2.4 Polling vs Push

**Polling (Gmail Trigger):**
- Co N minut sprawdza nowe maile z labelu.
- Prosty, działa zawsze.
- Lag: max N minut (akceptowalny).

**Push (Pub/Sub watch):**
- Gmail powiadamia n8n natychmiast.
- Wymaga Google Cloud Pub/Sub + topic + push subscription.
- Latency ~sekundy.

**Decyzja M7: polling co 5 min.** Inbox nie wymaga sub-second. Push zostawiamy ewentualnie na M9.

### 2.5 Struktura labeli

Tworzysz raz, jednorazowo:

```
INBOX/
├── Pending-Agent          ← brama wejściowa
└── (Twoje istniejące)

Agent/
├── Ignored                ← po IGNORE
├── Review                 ← po FLAG_REVIEW (tu czeka na Twój wzrok)
├── Forwarded              ← po FORWARD
├── Replied                ← po REPLY_TEMPLATE
├── Errors                 ← gdy walidacja / API padnie
└── Dry-Run                ← w trybie testowym

Agent-Blocked/             ← lista nadawców „nigdy nie ruszaj" (z L7.6)
```

Po skończonej akcji agent **usuwa** `INBOX/Pending-Agent` i **dodaje** odpowiedni `Agent/*`.

### 2.6 Co czytamy z maila

W Gmail Trigger node:
- `id` — klucz dedup.
- `from`, `to`, `subject` — meta.
- `internalDate` — timestamp.
- `snippet` (krótki), `body` (długi, decoded base64).
- `labelIds` — które labele już są (sanity-check).
- `threadId` — wątek (przyda się w L7.3 dla kontekstu).

**Co odsiewamy w workflow przed DeepSeekiem:**
- `from` w `blocklist.md` → IGNORE bez LLM.
- `body.length` > 50_000 znaków → truncate do pierwszych 5_000 + ostatnich 1_000.
- Załączniki >10MB → nie pobieramy w M7 (tylko meta).

---

## 3. Tryb architekta

### 3.1 Setup OAuth — krok po kroku

1. **Google Cloud Console** → Nowy projekt (np. „n8n-inbox-agent").
2. APIs & Services → Library → włącz **Gmail API**.
3. OAuth consent screen → External → Test users: Twój prywatny Gmail.
4. Credentials → OAuth Client ID → Web application → redirect:
   `http://localhost:5678/rest/oauth2-credential/callback` (na czas n8n Desktop).
5. n8n → Credentials → Gmail OAuth2 → wklej Client ID/Secret → scope `gmail.modify gmail.send` → Connect → autoryzacja w Google.

Po autoryzacji: w n8n widzisz „Connected" + email. Trzymaj **client secret** poza repo (n8n trzyma go w bazie SQLite swojego profilu).

### 3.2 Tworzenie struktury labeli

Jednorazowy mini-workflow `setup-labels.json`:
- Manual Trigger.
- Code z listą labeli.
- Loop → Gmail node operation: Create Label.

Lub: **ręcznie** w Gmail UI (Settings → Labels → Create new). 7 labeli, ~5 minut.

### 3.3 Workflow szkielet — `inbox-agent.json` v0

Generuj prompt do Claude:

```markdown
Wygeneruj n8n workflow „Inbox Agent v0":

1. Gmail Trigger: filter `label:INBOX/Pending-Agent`, polling co 5 min, max 10 maili/run.
2. Set node „normalize": wyciąga {id, from, to, subject, snippet, body, internalDate, threadId}.
3. IF node „blocklist-check": jeśli `from` w blocklist (placeholder, w L7.6 wypełnimy)
   → ścieżka „BLOCKED" → Gmail label `INBOX/Pending-Agent` removeLabel + `Agent/Ignored` addLabel.
4. Else → ścieżka „PROCESS" → kończy się Set node z polem `ready_for_llm: true`.
   (Tu w L7.3 wstawimy DeepSeek.)

Credentials: gmail-oauth (placeholder dla user-mappingu).
Save jako `workflows/inbox-agent.json`.
```

### 3.4 Test — 3 maile testowe

1. Wyślij sobie 3 syntetyczne maile (z innego konta lub sam do siebie):
   - „Newsletter X — wydanie 12" (kandydat na IGNORE).
   - „Faktura nr 2026/05/001" (kandydat na FORWARD).
   - „Cześć, możemy się spotkać w czwartek?" (kandydat na FLAG_REVIEW).
2. **Ręcznie** dodaj do każdego label `INBOX/Pending-Agent`.
3. Execute workflow. Czy widzisz 3 itemy w outpucie?

---

## 4. Hands-on

### Ćwiczenie A — OAuth setup
1. Wykonaj 3.1.
2. Test: w n8n → Gmail node → Operation: „Get Many" → Limit 5. Execute. Czy widzisz 5 ostatnich maili?

### Ćwiczenie B — Tworzysz strukturę labeli
1. Wybierz: ręcznie czy `setup-labels.json`.
2. Po wykonaniu — sprawdź w Gmail UI, czy są wszystkie 7 + `INBOX/Pending-Agent`.

### Ćwiczenie C — Filtry Gmail (opcjonalnie, ale rekomendowane)
1. Settings → Filters → Create:
   - Filtr 1: `from:noreply@*` → label `INBOX/Pending-Agent` + skip inbox? **NIE** (chcemy widzieć).
   - Filtr 2: `from:*@bank.com` → NIE auto, tylko ręcznie (R1 z L7.1).
   - Filtr 3: `subject:faktur*` → label `INBOX/Pending-Agent`.

### Ćwiczenie D — Workflow v0
1. Wygeneruj wg 3.3.
2. Importuj.
3. Wstaw credentials Gmail OAuth.
4. Save.

### Ćwiczenie E — Test na 3 mailach
1. Wykonaj 3.4.
2. W `notatki.md` zapisz: czy `from`, `subject`, `body` są poprawnie sparsowane? Jakieś znaki kontrolne / encoding hell? (Polskie znaki, base64, multi-part — typowe pułapki.)

---

## 5. Checkpoint

**Pytanie 1.** Dlaczego label-based filtering, a nie cały INBOX?

> _Odpowiedź:_ Wąska brama = wąskie ryzyko. INBOX zawiera maile osobiste/banki/legal, których agent nie ma prawa tknąć. Label `Pending-Agent` to **explicit consent** — Ty (lub filtr) decydujesz, że ten mail jest w grze.

**Pytanie 2.** Wybrałeś scopes `gmail.modify + gmail.send`. Co byłoby ryzykiem przy `gmail.compose`?

> _Odpowiedź:_ `gmail.compose` to nadzbiór `send` z dostępem do drafts. Powiększasz powierzchnię ataku bez korzyści. Najwęższe scopes = mniejszy zasięg, jeśli token wycieknie.

**Pytanie 3.** Polling co 5 min vs push. Jakie 2 sytuacje skłonią Cię do migracji na push?

> _Odpowiedź:_ (1) Lag 5 min staje się problemem (np. agent powinien zareagować <60s); (2) wolumen maili rośnie do >100/dzień i polling pobiera dużo „pustych" callów do API.

**Pytanie 4.** Mail ma `body.length = 200_000` znaków. Co robisz?

> _Odpowiedź:_ Truncate (pierwsze 5k + ostatnie 1k) z markerem `[...truncated 194k chars...]`. Powód: koszt DeepSeek liniowy w tokenach + długi body to typowo automatyczne raporty / logs, gdzie esencja jest na początku.

**Mikro-zadanie.** OAuth podłączony, 7 labeli istnieje, `inbox-agent.json` v0 zaimportowany, 3 maile testowe przeszły workflow.

---

## 6. Cheat box

- 📥 **Label-based gating** — `INBOX/Pending-Agent` to świadoma brama wejściowa.
- 📥 **Najwęższe scopes** — `gmail.modify + send`, nic więcej.
- 📥 **Polling 5 min** wystarczy na M7.
- 📥 **Truncate body > 50k znaków** — koszt DeepSeek + szum.
- 📥 **Po akcji:** removeLabel `Pending-Agent`, addLabel `Agent/<status>`.

➡️ **Następna lekcja:** [`lekcja-03-deepseek-decyzja.md`](./lekcja-03-deepseek-decyzja.md) — DeepSeek klasyfikuje.
