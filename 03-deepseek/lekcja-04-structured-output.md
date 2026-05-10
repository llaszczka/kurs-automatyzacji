# L3.4 · Structured output — JSON, walidacja, parsing

**Czas:** ~75 min · **Wymagania:** L3.3 ukończona.

---

## 1. Cel + diagram

**Cel:** wymusić na LLM, by zwracał **deterministyczny JSON** zgodny ze schematem, walidować go w n8n, i mieć fallback na wypadek, gdy mimo wszystko się sypnie.

```mermaid
flowchart LR
    P[Prompt z opisem schematu] --> API[DeepSeek<br/>response_format: json_object]
    API --> JSON[JSON odpowiedź]
    JSON --> V{Walidacja:<br/>czy zgodny?}
    V -->|tak| OK[Continue]
    V -->|nie| FB[Fallback:<br/>retry / log / skip]
```

---

## 2. Koncepcja

### 2.1 Dwa mechanizmy wymuszenia JSON

#### Mechanizm A — `response_format` (rekomendowany)

DeepSeek (jak OpenAI) wspiera parametr w żądaniu:
```json
{
  "response_format": { "type": "json_object" },
  ...
}
```

**Co to robi:** model **gwarantuje** zwrócenie poprawnego składniowo JSON-a (parser nie padnie). Pierwszy bajt odpowiedzi to zawsze `{` lub `[`.

**Wymóg:** w prompcie **musi pojawić się słowo „JSON”** (system lub user). Inaczej DeepSeek wyrzuci błąd.

#### Mechanizm B — sam prompt + walidacja

Zostawiasz `response_format` puste, ale w prompcie wymuszasz ścisły format. Walidujesz w n8n. **Mniej niezawodne**, ale działa wszędzie.

**Rekomendacja:** **A**, gdy DeepSeek wspiera. **B** jako fallback i dla edukacji.

### 2.2 Schema w prompcie — kluczowy element

Schema NIE jest jeszcze ścisła w DeepSeek (w odróżnieniu od OpenAI Structured Outputs). Definiujemy ją **w treści promptu**:

```
System:
Klasyfikujesz tekst. Zwracasz JEDNO obiekt JSON o schemacie:
{
  "kategoria": "tech" | "biznes" | "kultura" | "inne",
  "confidence": liczba 0.0-1.0,
  "uzasadnienie": string (max 100 znaków),
  "slowa_kluczowe": [string, string, string]
}

Nie pisz nic poza JSON. Bez ` ` ` ` ani komentarzy.
```

**Reguły dobrego schemu:**
- Pokaż **typy** każdego pola.
- Pokaż **enumy** dla kategorii (`"a" | "b" | "c"`).
- Określ **długość/zakres** (np. „max 100 znaków”).
- Wymagaj **wszystkich** pól (nie zostawiaj „opcjonalnych”).
- **Nazwy pól po angielsku LUB polsku, ale spójnie**. Mieszanka prowadzi do błędów.

### 2.3 Parsowanie JSON w n8n

Po HTTP node z DeepSeek `$json.choices[0].message.content` jest **stringiem zawierającym JSON**. Trzeba go **parsować**.

**Wariant A — JSON.parse w expression:**

W Set node: `={{ JSON.parse($json.choices[0].message.content) }}`

To zwraca **obiekt** (a nie string). Możesz potem sięgać `={{ $json.kategoria }}` itp.

**Wariant B — Code node:**

```javascript
const items = $input.all();
return items.map(item => {
  const raw = item.json.choices[0].message.content;
  let parsed;
  try {
    parsed = JSON.parse(raw);
  } catch (e) {
    parsed = { _error: "JSON parse failed", _raw: raw };
  }
  return { json: { ...item.json, parsed } };
});
```

Wariant B daje **obsługę błędu**, A nie.

### 2.4 Walidacja schemu

Nawet z `response_format: json_object` model **może zwrócić JSON o złym schemacie** (np. dodatkowe pole, brakujące pole, nie-enum w kategorii).

**Strategie:**

| Strategia | Kiedy stosować |
|---|---|
| **IF na obecność kluczowych pól** | Proste schemy, kilka pól |
| **Code node z walidacją** | Złożone schemy, enumy |
| **Zewnętrzny walidator** (np. AJV) | Produkcja, krytyczne dane |

**Przykład Code node z walidacją:**

```javascript
const item = $input.item.json;
const data = item.parsed;
const errors = [];

const validKategorie = ["tech", "biznes", "kultura", "inne"];

if (!data) errors.push("brak parsed");
else {
  if (!validKategorie.includes(data.kategoria)) errors.push(`zła kategoria: ${data.kategoria}`);
  if (typeof data.confidence !== "number" || data.confidence < 0 || data.confidence > 1) errors.push("zła confidence");
  if (typeof data.uzasadnienie !== "string" || data.uzasadnienie.length > 100) errors.push("złe uzasadnienie");
  if (!Array.isArray(data.slowa_kluczowe)) errors.push("slowa_kluczowe nie jest tablicą");
}

return [{ json: { ...item, _validation: { ok: errors.length === 0, errors } } }];
```

### 2.5 Fallback strategies — co jeśli model się sypie

| Sytuacja | Strategia |
|---|---|
| **Parser pada (nie-JSON)** | Retry HTTP, logujesz `_raw` |
| **Walidacja pada (zła struktura)** | Retry z bardziej rygorystycznym promptem; po 2 retry — log + manual review |
| **Walidacja pada na konkretnym polu** | Próba „naprawy” w Code (np. nieznana kategoria → „inne”) |
| **Cisza / timeout** | Retry HTTP (już ustawione), 3 × bezskuteczne → alert Telegram |

---

## 3. Tryb architekta

**Co tu robi Claude:** świetny w pisaniu schemów i walidatorów.

Prompt:
```
Mam zadanie: [opis 2-3 zdania].
Zaproponuj:
1. Schema JSON wyjścia (z typami, enumami, ograniczeniami).
2. System prompt zwracający dokładnie ten schemat.
3. Code node walidujący w n8n (JS).
4. Strategię fallback dla 3 najczęstszych błędów schemy.
```

**Co decydujesz Ty:** **enumy** (Claude dorzuca często „inne” jako zaślepkę — czasem warto, czasem nie). **Nazwy pól** — spójność z resztą Twojego kodu.

---

## 4. Hands-on

### Ćwiczenie A — Strict JSON output

Skopiuj „DeepSeek Hello” → zmień nazwę na „DeepSeek Strict JSON”.

**Set 1 (parametry):**
- `prompt_system` = `=Jesteś klasyfikatorem wpisów blogowych. Zwracasz JEDNO obiekt JSON:\n{"kategoria": "dev"|"devops"|"security"|"ai"|"inne", "confidence": liczba 0-1, "uzasadnienie": string max 80 znaków}.\nNie pisz nic poza JSON.`
- `prompt_user` = `=Tytuł: Pierwsze testy DeepSeek API w n8n`

**HTTP body** — dodaj `response_format`:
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

**Po HTTP** dodaj **Set node** parsujący:
- `parsed` = `={{ JSON.parse($json.choices[0].message.content) }}`
- `kategoria` = `={{ JSON.parse($json.choices[0].message.content).kategoria }}`
- `confidence` = `={{ JSON.parse($json.choices[0].message.content).confidence }}`
- `uzasadnienie` = `={{ JSON.parse($json.choices[0].message.content).uzasadnienie }}`

Execute. Sprawdź w Output, że `parsed` jest **obiektem**, a `kategoria` jest **stringiem**.

### Ćwiczenie B — Walidator w Code node

Po Set parsującym dodaj **Code node**:

```javascript
const item = $input.item.json;
const validKategorie = ["dev", "devops", "security", "ai", "inne"];
const errors = [];

if (!validKategorie.includes(item.kategoria)) {
  errors.push(`Nieprawidłowa kategoria: ${item.kategoria}`);
}
if (typeof item.confidence !== "number" || item.confidence < 0 || item.confidence > 1) {
  errors.push(`Nieprawidłowy confidence: ${item.confidence}`);
}
if (typeof item.uzasadnienie !== "string" || item.uzasadnienie.length > 80) {
  errors.push(`Złe uzasadnienie: ${item.uzasadnienie?.slice(0, 50)}…`);
}

return [{
  json: {
    ...item,
    _valid: errors.length === 0,
    _errors: errors
  }
}];
```

Execute. Sprawdź pola `_valid` i `_errors`.

### Ćwiczenie C — IF i fallback

Po Code node dodaj **IF**: `={{ $json._valid }}` `equals` `true`.

- True → Telegram „klasyfikacja OK: {{ $json.kategoria }}”.
- False → Telegram „⚠️ błąd walidacji: {{ $json._errors.join('; ') }}”.

Eksport jako `03-deepseek/workflows/strict-json-classifier.json`.

---

## 5. Checkpoint

**Pytanie 1.** Co robi `response_format: { "type": "json_object" }`?

> _Odpowiedź:_ Wymusza na DeepSeek/OpenAI zwrócenie **poprawnego składniowo** JSON-a (parser nie padnie). Wymaga obecności słowa „JSON” w prompcie.

**Pytanie 2.** Czy `response_format` gwarantuje zgodność ze schematem?

> _Odpowiedź:_ **Nie.** Gwarantuje tylko **składnię JSON**. Schema (pola, typy, enumy) walidujesz osobno w n8n. To jest punkt, w którym n8n robi „IF” i kieruje na fallback w razie problemu.

**Pytanie 3.** Pole `parsed` w Set zwraca string, a Ty chcesz obiekt. Co źle?

> _Odpowiedź:_ Zapomniałeś `JSON.parse()`. Bez niego wyciągniesz `choices[0].message.content`, który jest stringiem reprezentującym JSON, ale technicznie wciąż stringiem. Z `JSON.parse()` zamienia się w obiekt.

**Pytanie 4.** Walidator wykrył, że model zwrócił `kategoria: "ai/ml"`, której nie ma w enumie. Co robisz?

> _Odpowiedź:_ Trzy opcje: (a) **retry** z bardziej rygorystycznym promptem („wybierz dokładnie jedną z: ...”). (b) **mapowanie naprawcze** w Code: jeśli zawiera „ai” → ustaw `ai`. (c) **fallback** do `inne` + log do manual review. Wybór zależy od kosztu vs ryzyka.

**Mikro-zadanie.** Eksportuj `strict-json-classifier.json`. W `notatki.md` zapisz wynik 3 wywołań z różnymi tytułami i czy walidator je zaakceptował.

---

## 6. Cheat box

- 🧱 **Wymuszenie JSON:** `response_format: { type: "json_object" }`. Wymaga słowa „JSON” w prompcie.
- 🧱 **Schema w prompcie:** typy, enumy (`"a" | "b" | "c"`), ograniczenia długości.
- 🧱 **Parsing w n8n:** `JSON.parse($json.choices[0].message.content)` w Set lub Code.
- 🧱 **Walidator** w Code node — sprawdza enumy, typy, zakresy.
- 🧱 **Fallback:** retry → mapping → manual review. Wybór zależy od ryzyka.

➡️ **Następna lekcja:** [`lekcja-05-mini-projekt-kategoryzator.md`](./lekcja-05-mini-projekt-kategoryzator.md) — pełny mini-projekt z dashboardem kosztów + Checkpoint M3.
