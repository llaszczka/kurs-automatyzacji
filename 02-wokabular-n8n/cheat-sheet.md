# 🃏 Cheat sheet — M2 Wokabular n8n

Jednostronicowa ściąga do wracania w trakcie kursu.

---

## Anatomia workflow

- **JSON workflow:** `nodes: [...]` + `connections: {...}`.
- **3 klasy nodów:** Trigger / Action / Logic.
- **Workflow ma 1 trigger** (zwykle).
- **Porty wyjściowe:** 1 zwykle, 2 dla IF, N dla Switch.
- **Notes** w nodzie = wbudowana dokumentacja, eksportowana w JSON.

## Model danych — items

```json
[
  { "json": { "field1": "value1" } },
  { "json": { "field2": "value2" } }
]
```

- **Każdy node przetwarza listę itemów.**
- **N itemów na wejściu = N wywołań noda.** (niejawna pętla)
- **Output Panel:** Table / JSON / Schema. **Zawsze sprawdzaj** po pierwszym Execute.
- **Code node:** alternatywa dla Set, gdy potrzebna logika JS-owa.

## Top 4 nody operacyjne

### HTTP Request
- Method + URL + Authentication (**zawsze Credential**) + Headers + Body.
- Body type **JSON**: tryb „Using JSON” (z `{{ }}`) lub „Using Fields Below”.
- **Retry On Fail:** ON dla produkcji.

### Set / Edit Fields
- **Manual Mapping** (najczęściej) lub JSON.
- **Keep all other fields** — sprawdzaj zawsze, czy jest tak jak chcesz.
- Pola w trybie **Expression** zaczynają się od `=`.

### IF
- 2 porty: **true / false**.
- Combinator AND / OR.
- Condition: leftValue + operator + rightValue.

### Switch
- N portów. Mode: **Rules** (najczęściej).
- **Pierwsza pasująca reguła wygrywa.**
- **Fallback Output:** -1 (odrzuć), 0..N (skieruj).

## Top 2 nody integracyjne

### Schedule Trigger (Cron)
- Tryby: Interval / At Time / Cron Expression.
- Cron top 5: `0 7 * * *`, `*/15 * * * *`, `0 9 * * 1-5`, `0 0 1 * *`, `30 18 * * 5`.
- **Strefa czasowa:** systemowa. Sprawdzaj.
- **Workflow musi być ACTIVE**, żeby Schedule odpalał.

### Webhook
- HTTP Method + Path + Authentication.
- **Test URL** (klikasz „Listen for Test Event”) vs **Production URL** (workflow ACTIVE).
- **Lokalny webhook** (localhost) — niedostępny z internetu. Cloudflare Tunnel w M8.

## Ekspresje — top 10

```
{{ $json.field }}                                    // pole bieżącego itemu
{{ $json["pole-z-myslnikiem"] }}                     // pole z znakiem specjalnym
{{ $json.a.b.c }}                                    // zagnieżdżone
{{ $node["Nazwa Noda"].json.x }}                     // cross-node
{{ $now.toFormat("yyyy-MM-dd HH:mm") }}              // format daty
{{ $now.minus({ days: 7 }).toISO() }}                // arytmetyka dat
{{ $json.tablica.length }}                           // długość tablicy
{{ $json.kwota * 1.23 }}                             // arytmetyka
{{ $json.text.toLowerCase().trim() }}                // operacje stringowe
{{ $json.list.map(x => x.name).join(", ") }}         // transformacja JS-style
```

## Specjalne zmienne globalne

- `$json` — bieżący item.
- `$node["X"]` — node X (pełen).
- `$items()` — lista wszystkich na wejściu.
- `$itemIndex` — index bieżącego itemu.
- `$now`, `$today` — DateTime.
- `$workflow.id`, `$execution.id` — metadane.

## 5 najczęstszych pułapek

1. **Brak `=` na początku pola** → dosłowny tekst.
2. **Zła nazwa noda w `$node["X"]`** → undefined.
3. **Pole z myślnikiem przez `.`** → użyj `$json["x-y"]`.
4. **Spacja w kropce** → błąd syntaktyczny.
5. **`$node["X"]` przed wykonaniem X** → undefined.

## Heurystyka

- Ekspresja > 80 znaków → **Code node** (czytelność).
- Każdy nietrywialny node → **Notes** (dokumentacja).
- Każde HTTP w produkcji → **Retry On Fail: ON**.
- Każdy workflow autonomiczny → **3 mechanizmy obronne** (M1.3): retry + error trigger + alerting.

## Kontrola liczności (anty-niejawna pętla)

- **Limit** w nodzie źródłowym (RSS: max 5).
- **Filter / IF** — odrzuć zbędne.
- **Aggregate** — zlepić listę w 1 item.
- **Split In Batches** — świadome partie.

## Workflow „Pogoda Daily” (mini-projekt M2)

```
Schedule Trigger (codziennie 7:00)
  → HTTP (Warszawa)
  → HTTP (Lokalna)
  → Set (temp_warszawa, temp_lokalna, data)
  → Switch (4 strefy pogodowe)
  → 4 × Telegram (różne komunikaty)
```

API: `https://api.open-meteo.com/v1/forecast?latitude={X}&longitude={Y}&current_weather=true` (bez klucza).
