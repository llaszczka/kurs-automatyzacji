# L7.5 · Pamięć agenta: log decyzji + lookup

**Czas:** ~75 min · **Wymagania:** L7.4 ukończone (HITL działa, 4 typy callback przetestowane).

---

## 1. Cel + diagram

**Cel:** dać agentowi **pamięć**, żeby nie zaczynał od zera przy każdym mailu. Po lekcji workflow v3 robi **lookup top-3 podobnych historycznych maili** przed klasyfikacją + uczy się z Twoich `MODIFY/REJECT` (te decyzje wagą wyżej).

```mermaid
flowchart LR
    M[Nowy mail] --> L[Lookup similar<br/>top-3 z Sheets]
    L --> P[Build LLM input<br/>+ history]
    P --> D[DeepSeek decyduje<br/>z kontekstem]
    D --> A[Akcja po HITL] --> S[Sheets append<br/>+ embeddings?]
```

---

## 2. Koncepcja

### 2.1 Czym jest „pamięć agenta" w M7

Pamięć ≠ baza wektorowa (jeszcze). Tutaj: **prosty Sheet** + **2 strategie lookup**:

| Strategia | Jak | Plus | Minus |
|---|---|---|---|
| **Po nadawcy (`from`)** | `WHERE from = '...' ORDER BY ts DESC LIMIT 3` | 0 kosztu, deterministyczne | Tylko gdy ktoś już pisał |
| **Po podobieństwie tekstowym** | TF-IDF / keyword w n8n / DeepSeek embeddings | Wyłapuje wzorce treści | Koszt embeddingu, +1 wywołanie API |

**Decyzja M7:** **strategia 1 (po nadawcy)** + opcjonalnie keyword w `subject`. Embeddings w M9 jako rozszerzenie.

### 2.2 Schema Sheeta `agent-memory`

| Kolumna | Typ | Opis |
|---|---|---|
| ts | datetime | timestamp decyzji |
| mail_id | string | Gmail message id |
| from | string | nadawca |
| subject | string | temat |
| snippet | string | pierwsze 200 znaków body |
| proposed_action | enum | co LLM zaproponował |
| proposed_confidence | float | confidence LLM |
| proposed_reason | string | uzasadnienie LLM |
| user_action | enum | co Ty zatwierdziłeś |
| status | enum | APPROVED/MODIFIED/REJECTED/BLOCKED/TIMEOUT |
| final_action | enum | co naprawdę wykonano |
| modified_to | enum | jeśli MODIFY — na co zmieniłeś |
| callback_id | uuid | klucz do mostkowania workflow A↔B |

To samo, co w L7.4 do mostka — po prostu rozszerzone. **Jeden Sheet do dwóch celów.**

### 2.3 Lookup do prompta — co i jak ważymy

Top-3 historyczne wpisy → wkładamy do `history_top_3` w input do LLM (z L7.3 sekcja 2.2 input format):

```json
{
  "from": "...",
  "subject": "...",
  "body": "...",
  "history_top_3": [
    {
      "subject": "Faktura nr 2026/04/...",
      "prev_proposed": "FORWARD",
      "prev_status": "APPROVED",
      "prev_user_action": "FORWARD"
    },
    ...
  ]
}
```

Co ważne:
- Pokazujemy `prev_status` — żeby LLM wiedział, że poprzednio Łukasz **zaaprobował** (high signal) albo **zmodyfikował** (LLM się mylił).
- W prompcie L7.3 dodajemy zasadę: „Jeśli `history_top_3` istnieje i `prev_status: APPROVED`, ufaj poprzedniej akcji jako baseline. Jeśli `MODIFIED` — popraw się w stronę `prev_user_action`."

### 2.4 Uczenie z modyfikacji (lekkie)

To nie jest fine-tuning. To **prompt context learning**. Schemat:

1. Łukasz `MODIFY`-uje 3× decyzję dla nadawcy X (LLM mówił REPLY, Łukasz zmienia na FORWARD).
2. Następny mail od X → lookup zwraca 3 historyczne, wszystkie z `prev_user_action: FORWARD`.
3. LLM widzi pattern → proponuje FORWARD od razu.

Bez nauki maszynowej, bez rerank, bez embeddingów. **Kontekst jako pamięć.**

### 2.5 Limit historycznych

3 to nie magia. Powody:
- Każdy historyczny = ~200 tokenów dodatkowo. 3 = ~600 tokenów. Akceptowalne.
- Powyżej 5 LLM zaczyna się mylić, który jest „najnowszy".
- Top-3 wystarcza, by uchwycić wzorzec (jeśli jest stabilny).

Sortowanie: `ORDER BY ts DESC` (najnowsze) — bo Twoje preferencje się zmieniają.

---

## 3. Tryb architekta

### 3.1 Sheets setup

1. Nowy Sheet „InboxAgent-Memory" + zakładka `decisions` z kolumnami z 2.2.
2. n8n credentials Google Sheets OAuth (analogicznie do M5 monitoring kosztów).
3. Test: ręcznie wpisz 5 wierszy historycznych dla nadawcy `test@example.com` → `proposed_action: REPLY`, `user_action: FORWARD`. Po L7.5 lookup powinien je zwrócić.

### 3.2 Lookup node

W workflow A, **przed budowaniem inputu LLM**:

```
Code „lookup-history":
1. Odczytaj $json.from.
2. Sheets API: zapytanie filtrujące rows where from == X, sort ts DESC, limit 3.
   (W n8n: Sheets node „Get Many" z filter, lub Code z googleapis biblioteką, lub HTTP do Sheets API.)
3. Map result → tablica {subject, prev_proposed, prev_status, prev_user_action}.
4. Return [{json: {history_top_3: [...]}}].

Code „build-llm-input":
- merge nowy mail + history_top_3 → input dla DeepSeek (z L7.3).
```

### 3.3 Update prompta `klasyfikator.md` v1.1

Dodaj sekcję:

```
[REGUŁY HISTORYCZNE]
Jeśli `history_top_3` zawiera wpisy:
- prev_status=APPROVED i prev_user_action zgodne → mocny sygnał, używaj tej akcji.
- prev_status=MODIFIED → użytkownik poprzednio zmienił. Twoja propozycja powinna być
  zgodna z `prev_user_action`, NIE z `prev_proposed`.
- prev_status=BLOCKED → nadawca w blocklist; w workflow już byłbyś odsiany. Jeśli to widzisz, oznacz FLAG_REVIEW.
- prev_status=REJECTED → użytkownik nie zaakceptował → FLAG_REVIEW.

Brak history_top_3 lub pusta tablica = pierwszy raz od tego nadawcy. Bądź ostrożny.
```

Bumpuj `version: 1.1`.

### 3.4 Append decyzji po HITL

W workflow A, w epilogu (po wykonaniu akcji, przed labelami):

```
Code „log-decision-final":
- Update row WHERE callback_id = $json.callback_id
- SET status, user_action, final_action, modified_to (jeśli MODIFY).
```

Sheets API node „Update Row" z filtrem.

---

## 4. Hands-on

### Ćwiczenie A — Setup Sheeta + 5 ręcznych historycznych
1. Zrób Sheet wg 3.1.
2. Wstaw 5 ręcznych wierszy dla 2 nadawców (po 2-3 wpisy każdy), zróżnicowane statusy (APPROVED, MODIFIED).

### Ćwiczenie B — Lookup node
1. Wstaw `lookup-history` przed `build-llm-input` (z L7.3).
2. Test: wyślij sobie mail z `from` = jednego z 2 nadawców z Ćw. A.
3. Run workflow → w outpucie node lookup widzisz 2-3 wpisy?

### Ćwiczenie C — Update prompta v1.1
1. Wykonaj 3.3.
2. Wymień system_prompt w HTTP Request DeepSeek na wersję 1.1.
3. Test: czy LLM dla maila z historycznym `MODIFIED → FORWARD` proponuje `FORWARD` (zamiast np. `REPLY`)?

### Ćwiczenie D — Append po HITL
1. Wykonaj 3.4.
2. Run end-to-end mail. Po klikinięciu Approve / Modify, sprawdź wpis w Sheets:
   - Wiersz dodany przy WAITING (z L7.4).
   - Update do APPROVED/MODIFIED z `user_action`, `final_action`.

### Ćwiczenie E — Test pętli uczenia
1. Wyślij sobie 5 maili od tego samego fikcyjnego nadawcy `test-uczenie@example.com`.
2. Mail 1: LLM proponuje REPLY. Ty MODIFY → FORWARD.
3. Mail 2: LLM proponuje REPLY (jeszcze tylko 1 historyczny). Ty MODIFY → FORWARD.
4. Mail 3: LLM ma 2 historyczne MODIFIED→FORWARD. **Czy LLM teraz proponuje FORWARD?**
5. Mail 4: LLM ma 3 historyczne. **Powinno być FORWARD z confidence ≥0.85.**
6. W `notatki.md` opisz wynik. Jeśli LLM się nie uczy — dopracuj `[REGUŁY HISTORYCZNE]`.

---

## 5. Checkpoint

**Pytanie 1.** Dlaczego pamięć po nadawcy, a nie po embeddings tekstowych?

> _Odpowiedź:_ Prostota (zero infra, zero kosztów embeddingowych) + 80% wartości (Twoje preferencje są mocno per-nadawca). Embeddings dają więcej, ale to optymalizacja na M9, nie na M7.

**Pytanie 2.** Top-3, nie top-5 ani top-1. Dlaczego?

> _Odpowiedź:_ Top-1 = za mało sygnału (jednorazowa modyfikacja może być przypadkowa). Top-5 = +400 tokenów, LLM się gubi w kolejności. Top-3 to balans.

**Pytanie 3.** `prev_status: REJECTED` → LLM proponuje FLAG_REVIEW. Dlaczego nie powtórzyć poprzedniej propozycji LLM?

> _Odpowiedź:_ Bo poprzednia propozycja **została odrzucona**. Powtórzenie jej to ignorowanie sygnału użytkownika. FLAG_REVIEW eskaluje do człowieka — bezpieczne, gdy nie wiadomo, czego user oczekuje.

**Pytanie 4.** Co byś zrobił, gdyby Sheet z pamięcią urósł do 10 000 wierszy?

> _Odpowiedź:_ Sheets staje się wolny, lookup po `from` może trwać sekundy. Migracja do NocoDB / Postgres (M8) z indeksem na `from`. Albo agresywna retencja (np. tylko ostatnie 90 dni + agregaty per nadawca jako 2. zakładka).

**Mikro-zadanie.** Sheet skonfigurowany, lookup działa, prompt v1.1 uwzględnia historyczne, append po HITL działa, test pętli uczenia z 5 maili w `notatki.md`.

---

## 6. Cheat box

- 🧠 **Pamięć = Sheet + lookup po nadawcy** (M7); embeddings = M9.
- 🧠 **Top-3 historyczne** w prompcie — balans sygnał/koszt.
- 🧠 **`MODIFIED` → LLM uczy się Twojej preferencji** (kontekst, nie fine-tuning).
- 🧠 **`REJECTED` → następnym razem FLAG_REVIEW.**
- 🧠 **Sheet > 10k wierszy** → migracja do NocoDB/Postgres w M8.

➡️ **Następna lekcja:** [`lekcja-06-bezpieczniki.md`](./lekcja-06-bezpieczniki.md) — blocklist, daily cap, rate limit.
