# 🃏 Cheat sheet — M3 DeepSeek w n8n

---

## API DeepSeek

- **Endpoint:** `https://api.deepseek.com/chat/completions` (POST).
- **Auth:** `Authorization: Bearer sk-...` (header).
- **Content-Type:** `application/json`.

## Body żądania

```json
{
  "model": "deepseek-chat",
  "messages": [
    { "role": "system", "content": "..." },
    { "role": "user",   "content": "..." }
  ],
  "temperature": 0.2,
  "max_tokens": 1000,
  "response_format": { "type": "json_object" }
}
```

## Role w `messages`

- `system` — rola, format, ograniczenia (stałe → cache hit).
- `user` — konkretne dane (zmienne).
- `assistant` — wcześniejsza odpowiedź modelu (historia).

## Parametry — szybki dobór

| Parametr | Klasyfikacja / structured | Streszczenie | Twórczy content |
|---|---|---|---|
| `temperature` | 0.0–0.2 | 0.3–0.5 | 0.7–1.0 |
| `max_tokens` | 200–500 | 500–1500 | 2000+ |

## Cennik (1 mln tokenów)

- **Wejście (cache miss):** $0.27.
- **Wejście (cache hit):** $0.07 (~74% taniej).
- **Wyjście:** $1.10.

**Wzór kosztu:** `(in_miss × 0.27 + in_hit × 0.07 + out × 1.10) / 1_000_000` USD.

## Cache — jak włączyć

- **Stały system prompt** (bez wstawek dynamicznych).
- Identyczny prompt → cache hit od 2. wywołania.
- Cache TTL: ~kilka godzin.

## n8n — HTTP node konfiguracja

- Method: POST.
- URL: `https://api.deepseek.com/chat/completions`.
- Authentication: Generic → Header Auth → Credential `DeepSeek API`.
- Send Body: ON, JSON, „Using JSON”.
- Settings → **Retry On Fail: ON, Max Tries: 3**.

## Body w n8n (Using JSON, expression mode)

```
={
  "model": "{{ $json.model }}",
  "messages": [
    { "role": "system", "content": "{{ $json.prompt_system }}" },
    { "role": "user",   "content": "{{ $json.prompt_user }}" }
  ],
  "temperature": {{ $json.temperature }},
  "max_tokens": {{ $json.max_tokens }},
  "response_format": { "type": "json_object" }
}
```

⚠️ **Liczby bez cudzysłowów** w JSON-ie body.

## Parsowanie odpowiedzi

```
={{ $json.choices[0].message.content }}                      // string z odpowiedzią
={{ JSON.parse($json.choices[0].message.content) }}          // obiekt po sparsowaniu
={{ $json.usage.prompt_tokens }}                             // tokeny wejścia
={{ $json.usage.completion_tokens }}                         // tokeny wyjścia
={{ $json.usage.prompt_cache_hit_tokens || 0 }}              // cache hit
```

## Anatomia system promptu (5 elementów)

1. **Rola** („Jesteś klasyfikatorem...”).
2. **Cel** („Twoim zadaniem jest sklasyfikować...”).
3. **Format wyjścia** (JSON ze schematem).
4. **Ograniczenia** („Nie pisz nic poza JSON.”).
5. **Tone** („Po polsku, krótko.”).

## Structured output — zasady

- `response_format: { type: "json_object" }` w body → gwarancja składni JSON.
- Słowo **„JSON”** w prompcie wymagane.
- Schema **w prompcie**: typy, enumy, zakresy.
- **Walidacja** w n8n po HTTP: Code node sprawdza enumy/typy.
- **Fallback:** retry → mapping → manual review.

## Status HTTP DeepSeek

- 200 OK.
- 400 — body źle (sprawdź cudzysłowy wokół liczb).
- 401 — klucz zły / wygasły.
- 402 — brak salda → doładuj.
- 429 — rate limit → retry załatwi.
- 5xx — chwilowa awaria → retry załatwi.

## Pamiętaj

- ✅ Klucz w **Credentials**, nigdy w polu URL/Body.
- ✅ Stały **system prompt** dla cache.
- ✅ **Niska temperatura** dla automatyzacji.
- ✅ **Walidacja w n8n** mimo `response_format`.
- ✅ **Logowanie kosztów** od pierwszego wywołania.
