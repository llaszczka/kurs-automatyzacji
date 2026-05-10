# L3.1 · DeepSeek API — anatomia żądania i odpowiedzi

**Czas:** ~60 min · **Wymagania:** M2 ukończone, klucz DeepSeek w Credentials.

---

## 1. Cel + diagram

**Cel:** zrozumieć, **co dokładnie się dzieje**, gdy n8n wysyła zapytanie do DeepSeek. Każde pole w żądaniu, każde pole w odpowiedzi, każda kolumna kosztu.

```mermaid
flowchart LR
    Workflow[n8n workflow] -->|POST<br/>JSON body| API[api.deepseek.com<br/>/chat/completions]
    API -->|JSON response<br/>+ usage tokens| Workflow
    Workflow -->|parsing| Result[choices[0].message.content]
    API --> Cost[Saldo DeepSeek<br/>obciążone]
```

---

## 2. Koncepcja

### 2.1 Endpoint i format

DeepSeek API jest **kompatybilne z OpenAI API** — to znaczy, że ten sam format request/response co `api.openai.com`. To ułatwia migrację i naukę.

| Parametr | Wartość |
|---|---|
| **Endpoint** | `https://api.deepseek.com/chat/completions` |
| **Method** | `POST` |
| **Auth** | `Authorization: Bearer sk-...` (header) |
| **Content-Type** | `application/json` (header) |

### 2.2 Body żądania — anatomia

Minimalne, działające body:

```json
{
  "model": "deepseek-chat",
  "messages": [
    { "role": "user", "content": "Powiedz po polsku: cześć!" }
  ]
}
```

**Wszystkie kluczowe pola:**

| Pole | Typ | Domyślnie | Co znaczy |
|---|---|---|---|
| `model` | string | — (wymagane) | `deepseek-chat` (ogólny) lub `deepseek-reasoner` (reasoning, droższy) |
| `messages` | array | — (wymagane) | Lista wiadomości, każda ma `role` + `content` |
| `temperature` | number | 1.0 | 0.0–2.0; im niższa, tym bardziej deterministyczne wyjście |
| `max_tokens` | int | 4096 | Limit długości odpowiedzi |
| `top_p` | number | 1.0 | Alternatywa dla `temperature` (zostaw domyślnie) |
| `response_format` | object | brak | `{ "type": "json_object" }` wymusza JSON wyjścia (L3.4) |
| `stream` | bool | false | Streaming odpowiedzi (nie używamy w n8n) |
| `stop` | array | brak | Lista stringów, na których model przestaje generować |

### 2.3 Role w `messages`

| Rola | Po co |
|---|---|
| `system` | Ustawia rolę / persona / ograniczenia. Idzie zawsze pierwszy. |
| `user` | Pytanie / instrukcja od użytkownika. |
| `assistant` | Odpowiedź modelu (używana, gdy budujesz konwersację z historią). |

**Typowe ułożenie:**

```json
{
  "model": "deepseek-chat",
  "messages": [
    { "role": "system", "content": "Jesteś klasyfikatorem maili. Odpowiadasz tylko JSON." },
    { "role": "user",   "content": "Sklasyfikuj: 'Hej Łukaszu, faktura w załączniku...'" }
  ]
}
```

### 2.4 Format odpowiedzi

```json
{
  "id": "chatcmpl-abc123",
  "object": "chat.completion",
  "created": 1714992000,
  "model": "deepseek-chat",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Cześć! Jak mogę pomóc?"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 45,
    "completion_tokens": 12,
    "total_tokens": 57,
    "prompt_cache_hit_tokens": 0,
    "prompt_cache_miss_tokens": 45
  }
}
```

**Najważniejsze pola dla Ciebie:**

| Pole | Co z nim zrobić |
|---|---|
| `choices[0].message.content` | **Treść odpowiedzi.** To jest to, co Cię interesuje. |
| `choices[0].finish_reason` | `stop` (OK), `length` (osiągnął max_tokens), `content_filter` (cenzura) |
| `usage.prompt_tokens` | Tokeny wejścia (zlicz do kosztu wejścia). |
| `usage.completion_tokens` | Tokeny wyjścia (zlicz do kosztu wyjścia). |
| `usage.total_tokens` | Suma — przydatna do logowania. |
| `usage.prompt_cache_hit_tokens` | Tokeny złapane z cache (50% taniej). |

### 2.5 Cennik (stan 2026)

DeepSeek ma 3 stawki dla `deepseek-chat`:

| Typ | Cena za 1 mln tokenów |
|---|---|
| Wejście (cache miss) | **$0.27** |
| Wejście (cache hit) | **$0.07** (75% taniej!) |
| Wyjście | **$1.10** |

**Cache:** DeepSeek automatycznie cache'uje początek długich promptów. Identyczny `system` prompt w 100 wywołaniach = 99 hitów = ogromne oszczędności. **Zaprojektuj swoje prompty, by `system` był stały** dla danej automatyzacji.

### 2.6 Modele

| Model | Po co | Cena (in/out) |
|---|---|---|
| `deepseek-chat` | Ogólny, większość zadań | $0.27 / $1.10 |
| `deepseek-reasoner` | Reasoning (długie myślenie), trudne problemy | wyższe |

W kursie używamy **wyłącznie `deepseek-chat`** — wystarcza w 99% naszych przypadków i jest taniej.

---

## 3. Tryb architekta

**Co tu robi Claude:** wyjaśnia parametry promptu („dlaczego temperature 0.2?”) i pomaga projektować strukturę `messages` dla konkretnego use case'u.

Prompt:
```
Mam zadanie: [opis 2-3 zdania].
Zaproponuj strukturę messages dla DeepSeek API:
- system prompt (ustaw rolę i ograniczenia),
- user prompt (instrukcja konkretna).
Powiedz, jakie temperature i max_tokens ustawić, i uzasadnij.
```

**Co decydujesz Ty:** ostateczny kształt promptów. Claude jest dobry w ogólnym zarysie, ale często **zbyt wielosłowny**. Krótszy system prompt = niższy koszt × 1000 wywołań.

---

## 4. Tryb hands-on

### Ćwiczenie A — Test API z PowerShell (przed wejściem do n8n)

Żeby **dokładnie zrozumieć**, co dzieje się pod spodem, zrób ręczny test:

```powershell
$headers = @{
  "Authorization" = "Bearer sk-...twój_klucz..."
  "Content-Type"  = "application/json"
}
$body = @{
  model       = "deepseek-chat"
  messages    = @(
    @{ role = "system"; content = "Odpowiadasz krótko, po polsku." }
    @{ role = "user";   content = "Wymień 3 zalety automatyzacji." }
  )
  temperature = 0.3
  max_tokens  = 200
} | ConvertTo-Json -Depth 5

$response = Invoke-RestMethod -Uri "https://api.deepseek.com/chat/completions" -Method POST -Headers $headers -Body $body

# Treść odpowiedzi
$response.choices[0].message.content

# Tokeny
"Wejście: $($response.usage.prompt_tokens), wyjście: $($response.usage.completion_tokens), suma: $($response.usage.total_tokens)"
```

**Sprawdź:**
- Pole `content` zawiera tekst.
- `usage` pokazuje, ile tokenów zużyłeś.
- Koszt: `prompt_tokens × 0.27 / 1_000_000 + completion_tokens × 1.10 / 1_000_000` USD.

### Ćwiczenie B — Wpływ temperatury

Powtórz wywołanie 3 razy z `temperature = 0.0`. Powtórz 3 razy z `temperature = 1.5`. Porównaj odpowiedzi.

**Wniosek:** niska temperatura → odpowiedzi **bardzo podobne** między wywołaniami. Wysoka → kreatywne, ale niedeterministyczne.

### Ćwiczenie C — Kalkulator kosztów

W `03-deepseek/notatki.md` zrób mini-tabelkę:
```
Wywołanie 1 — temperature 0.0
  prompt_tokens: ___
  completion_tokens: ___
  koszt: ___ USD

Wywołanie 2 — temperature 1.5
  prompt_tokens: ___
  completion_tokens: ___
  koszt: ___ USD
```

Cel: oswoić się z **realnymi** liczbami.

---

## 5. Checkpoint

**Pytanie 1.** Wymień 3 typowe role w `messages` i powiedz, co każda znaczy.

> _Odpowiedź:_ `system` — ustawia rolę / ograniczenia / format. `user` — pytanie / instrukcja. `assistant` — wcześniejsza odpowiedź modelu (gdy budujesz historię konwersacji).

**Pytanie 2.** Co znaczy `finish_reason: "length"`?

> _Odpowiedź:_ Model osiągnął limit `max_tokens` i przestał generować, **prawdopodobnie nie dokończył myśli**. Trzeba zwiększyć `max_tokens` lub poprosić o krótszą odpowiedź.

**Pytanie 3.** Mam `system` prompt 1000 tokenów, używam go w 100 wywołaniach. Ile zaoszczędzę dzięki cache vs bez cache?

> _Odpowiedź:_ Bez cache: 100 × 1000 × $0.27/mln = $0.027. Z cache (po pierwszym): 1 × 1000 × $0.27/mln + 99 × 1000 × $0.07/mln = $0.0072. **Oszczędność ~73%.**

**Pytanie 4.** Dlaczego w workflow lepszy jest **stały** system prompt niż zmienny?

> _Odpowiedź:_ Stały system prompt jest cache'owany i wszystkie kolejne wywołania korzystają z niskiej stawki cache hit. Zmienny zabija cache.

**Mikro-zadanie.** Wykonaj ćwiczenie A i B, wynik wklej do `03-deepseek/notatki.md`.

---

## 6. Cheat box

- 📡 **Endpoint:** `https://api.deepseek.com/chat/completions` (POST).
- 📡 **Auth:** `Authorization: Bearer sk-...`.
- 📡 **Minimalny body:** `model` + `messages`.
- 🎚️ **Parametry:** `temperature` (0.0–2.0), `max_tokens`, `response_format`.
- 💰 **Cennik:** in $0.27/mln (cache miss), $0.07/mln (cache hit), out $1.10/mln.
- 💰 **Zaprojektuj stały system prompt** = oszczędność 50–75% na kolejnych wywołaniach.
- 📊 **Z odpowiedzi czytasz:** `choices[0].message.content` + `usage.*`.

➡️ **Następna lekcja:** [`lekcja-02-http-node-deepseek.md`](./lekcja-02-http-node-deepseek.md) — DeepSeek w n8n.
