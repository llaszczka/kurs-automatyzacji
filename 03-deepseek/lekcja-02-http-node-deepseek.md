# L3.2 · HTTP node + DeepSeek — pierwsze wywołanie z n8n

**Czas:** ~75 min · **Wymagania:** L3.1 ukończona.

---

## 1. Cel + diagram

**Cel:** zbudować workflow „DeepSeek Hello” — pełna integracja DeepSeek API w n8n przez HTTP node, z parsowaniem odpowiedzi i logowaniem kosztów.

```mermaid
flowchart LR
    T[Manual Trigger] --> Set1[Set: prompt + model]
    Set1 --> HTTP[HTTP: api.deepseek.com<br/>chat/completions]
    HTTP --> Set2[Set: extract content + tokens]
    Set2 --> TG[Telegram: pokaż wynik]
    Set2 --> Log[Log: console / Sheets]
```

---

## 2. Konfiguracja krok po kroku

### Krok 1 — Nowy workflow

1. n8n → Workflows → **+ Add workflow**.
2. Nazwa: **„DeepSeek Hello”**.
3. Tag: `M3-deepseek`.

### Krok 2 — Manual Trigger

Standardowo, jak w M2.

### Krok 3 — Set node z promptem (ułatwia eksperymentowanie)

**Set / Edit Fields:**
- Mode: Manual Mapping.
- Add Field:
  - `prompt_user` = `=Wymień 3 zalety automatyzacji w formie listy z myślnikami. Odpowiedź po polsku, krótko.`
  - `prompt_system` = `=Jesteś asystentem mentorskim odpowiadającym po polsku, krótko i konkretnie.`
  - `model` = `=deepseek-chat`
  - `temperature` = `=0.3` (number)
  - `max_tokens` = `=300` (number)
- Keep all other fields: ON.

> **Po co Set:** centralizujesz parametry, łatwo zmieniać bez grzebania w nodzie HTTP.

### Krok 4 — HTTP Request node

**Konfiguracja podstawowa:**
- **Method:** POST.
- **URL:** `https://api.deepseek.com/chat/completions`.
- **Authentication:** Generic Credential Type → Header Auth → Credential: `DeepSeek API`.

**Send Headers:** ON.
- Header 1: Name `Content-Type`, Value `application/json`.

**Send Body:** ON.
- **Body Content Type:** JSON.
- **Specify Body:** Using JSON.
- **JSON:** (tryb expression — pole zaczyna się od `=`)
  ```
  ={
    "model": "{{ $json.model }}",
    "messages": [
      { "role": "system", "content": "{{ $json.prompt_system }}" },
      { "role": "user",   "content": "{{ $json.prompt_user }}" }
    ],
    "temperature": {{ $json.temperature }},
    "max_tokens": {{ $json.max_tokens }}
  }
  ```

> **Pułapka:** liczby (`temperature`, `max_tokens`) wstawiamy **bez cudzysłowów** — w JSON-ie muszą być liczbą, nie stringiem. Jeśli wstawisz `"{{ $json.temperature }}"`, dostaniesz błąd lub niespodziewane zachowanie.

> **Alternatywa:** możesz użyć trybu „Body Content Type: JSON” → „Specify Body: Using Fields Below” i budować JSON z tabeli. Mniej elastyczne, ale czytelniejsze.

**Settings (zakładka u dołu noda):**
- **Retry On Fail:** ON.
- **Max Tries:** 3.
- **Wait Between Tries:** 2000 ms.

### Krok 5 — Set node parsujący odpowiedź

Po HTTP odpowiedź ląduje w `$json`. Wyciągamy interesujące pola:

**Set / Edit Fields:**
- Add Field:
  - `odpowiedz` = `={{ $json.choices[0].message.content }}`
  - `prompt_tokens` = `={{ $json.usage.prompt_tokens }}` (number)
  - `completion_tokens` = `={{ $json.usage.completion_tokens }}` (number)
  - `total_tokens` = `={{ $json.usage.total_tokens }}` (number)
  - `cache_hit_tokens` = `={{ $json.usage.prompt_cache_hit_tokens || 0 }}` (number)
  - `koszt_usd` = `={{ ( ($json.usage.prompt_tokens - ($json.usage.prompt_cache_hit_tokens || 0)) * 0.27 + ($json.usage.prompt_cache_hit_tokens || 0) * 0.07 + $json.usage.completion_tokens * 1.10 ) / 1000000 }}` (number)
  - `model_uzyty` = `={{ $json.model }}`
  - `czas` = `={{ $now.toFormat('yyyy-MM-dd HH:mm:ss') }}`
- Keep all other fields: **OFF** (chcemy tylko te pola, oryginał już niepotrzebny).

> **Wzór kosztu:** `(input_miss × 0.27 + input_hit × 0.07 + output × 1.10) / 1_000_000`.

### Krok 6 — Telegram Send Message

**Text** (expression):
```
=🤖 DeepSeek odpowiada:

{{ $json.odpowiedz }}

📊 Tokeny: in {{ $json.prompt_tokens }} (cache hit: {{ $json.cache_hit_tokens }}), out {{ $json.completion_tokens }}
💰 Koszt: ${{ $json.koszt_usd.toFixed(6) }}
```

### Krok 7 — Test

**Execute workflow.** Sprawdź:
- Telegram dostał odpowiedź DeepSeeka.
- Pokazane są tokeny i koszt.

Koszt powinien być rzędu **$0.0001–0.0005** (ułamek grosza).

### Krok 8 — Eksport

Save → menu „⋮” → Download → `03-deepseek/workflows/01-deepseek-hello.json`.

---

## 3. Tryb architekta

**Co tu robi Claude:** świetny do **debugowania błędów HTTP**.

Najczęstsze błędy i jak je czytać:

| Status HTTP | Znaczenie | Diagnoza |
|---|---|---|
| **200 OK** | Wszystko gra | — |
| **400 Bad Request** | Niepoprawny body | Sprawdź JSON, zwłaszcza cudzysłowy wokół liczb |
| **401 Unauthorized** | Klucz nieprawidłowy | Sprawdź Credential, regeneruj klucz |
| **402 Payment Required** | Brak salda | Doładuj DeepSeek |
| **429 Too Many Requests** | Rate limit | Włącz retry z backoff (już masz) |
| **500/502/503** | Awaria DeepSeek | Retry załatwi (już masz) |

**Prompt do debug:**
```
Mój HTTP node do DeepSeek wyrzucił status [XXX] z body:
[wklej body]

Co to oznacza i jak naprawić?
```

**Co decydujesz Ty:** czy retry/error handling jest wystarczający dla Twojego scenariusza. W produkcji: zawsze + alerting.

---

## 4. Hands-on — wariacje

### Ćwiczenie A — Eksperyment z temperaturą

W „DeepSeek Hello” zmień `temperature` w Set:
- 0.0 → execute 3× → porównaj odpowiedzi (powinny być prawie identyczne).
- 1.0 → execute 3× → różne odpowiedzi.
- 2.0 → execute 3× → bardzo różne, czasem dziwne.

### Ćwiczenie B — Eksperyment z max_tokens

Ustaw `max_tokens = 50`. Execute. Sprawdź `finish_reason` w odpowiedzi pełnej (możesz dodać do Set: `={{ $json.choices[0].finish_reason }}` — w nodzie parsującym).

**Spodziewany wynik:** `length` zamiast `stop`. Odpowiedź urwana.

### Ćwiczenie C — Cache hit obserwacja

Wykonaj „DeepSeek Hello” **5 razy z rzędu** z **tym samym promptem**. Sprawdź `cache_hit_tokens`:
- Wywołanie 1: 0 (pierwsze wywołanie, cache pusty).
- Wywołanie 2–5: > 0 (cache trafił).

**Wniosek:** stały system prompt → cache działa → koszt spada.

---

## 5. Checkpoint

**Pytanie 1.** Pole JSON w HTTP node ma wartość `"temperature": "{{ $json.temperature }}"`. Co źle?

> _Odpowiedź:_ Liczba w cudzysłowach = string. DeepSeek API może zwrócić błąd 400 lub potraktować jako 0. Powinno być **bez cudzysłowów**: `"temperature": {{ $json.temperature }}`.

**Pytanie 2.** Wywołanie zwraca `finish_reason: "length"`. Co zrobić?

> _Odpowiedź:_ Zwiększyć `max_tokens` (np. z 300 na 1000) lub poprosić w prompcie o krótszą odpowiedź. Inaczej tracisz część odpowiedzi.

**Pytanie 3.** Chcesz logować koszty wszystkich wywołań DeepSeek do Sheets, by mieć dashboard miesięczny. Jaką architekturę proponujesz?

> _Odpowiedź:_ Po każdym wywołaniu DeepSeek dodaj **Google Sheets node** (Append Row) z polami: `czas`, `workflow_name`, `prompt_tokens`, `completion_tokens`, `koszt_usd`. Alternatywa: lokalny plik CSV przez Code node. W mini-projekcie M3.5 zrobimy.

**Pytanie 4.** Zaprojektuj system prompt tak, by maksymalnie korzystał z cache. Co jest kluczowe?

> _Odpowiedź:_ System prompt **identyczny** w każdym wywołaniu (ten sam tekst, ta sama kolejność, brak wstawek dynamicznych). Dynamiczne dane idą do `user` prompt. Wówczas system prompt jest cache'owany i koszt spada.

**Mikro-zadanie.** Eksportuj „DeepSeek Hello” jako `03-deepseek/workflows/01-deepseek-hello.json`. W `notatki.md` wpisz wynik ćwiczenia C (5 wywołań, cache hits per wywołanie).

---

## 6. Cheat box

- 🔧 **Body JSON:** liczby bez cudzysłowów (`{{ $json.temperature }}`, nie `"{{ $json.temperature }}"`).
- 🔧 **Authentication:** Header Auth → Credential `DeepSeek API`.
- 🔧 **Settings: Retry On Fail ON, Max Tries 3** — zawsze.
- 🔧 **Po HTTP — Set parsujący:** content, prompt_tokens, completion_tokens, cache_hit, koszt.
- 🔧 **Wzór kosztu:** `(in_miss×0.27 + in_hit×0.07 + out×1.10) / 1mln` USD.
- 🔧 **Status 429** → już obsłużone przez retry; **402** → dosypać saldo.

➡️ **Następna lekcja:** [`lekcja-03-prompty-i-parametry.md`](./lekcja-03-prompty-i-parametry.md) — sztuka system/user promptu.
