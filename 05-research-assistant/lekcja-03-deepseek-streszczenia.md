# L5.3 · DeepSeek streszcza, kategoryzuje, ocenia istotność

**Czas:** ~90 min · **Wymagania:** L5.2 ukończona, masz workflow z Schedule + dedup + listę nowych wpisów.

---

## 1. Cel + diagram

**Cel:** każdy nowy wpis przechodzi przez DeepSeek, który zwraca **structured JSON**: 3-zdaniowe streszczenie po polsku + kategoria + ocena istotności (1–5) + 2–3 słowa kluczowe. Walidator odrzuca odpowiedzi malformed. Trafiamy do L5.4 z `IZbioru { tytul, link, streszczenie, kategoria, istotnosc, slowa_kluczowe }`.

```mermaid
flowchart LR
    NEW[Lista nowych wpisów<br/>z L5.2] --> SET[Set: param promptu<br/>title + snippet]
    SET --> HTTP[HTTP DeepSeek<br/>streszczacz]
    HTTP --> CODE[Code: walidator JSON<br/>+ schema check]
    CODE --> SPLIT{_valid?}
    SPLIT -->|tak| OK[Dodaj do listy<br/>do L5.4]
    SPLIT -->|nie| ERR[Log błędu<br/>do error sheet]
```

---

## 2. Koncepcja

### 2.1 Schemat wyjścia

DeepSeek ma zwrócić **dla każdego wpisu osobno** JSON:
```json
{
  "streszczenie": "string (3 zdania, polski, max 400 znaków)",
  "kategoria": "n8n" | "llm" | "automation" | "engineering" | "biznes" | "inne",
  "istotnosc": 1 | 2 | 3 | 4 | 5,
  "slowa_kluczowe": ["string", "string", "string"]
}
```

**Decyzje schematu:**
- **Streszczenie 3 zdania** — krótkie, czytelne na Telegramie. Nie 1 (za mało), nie 5+ (za długo).
- **Kategoria z enum** — łatwo filtrować; LLM nie wymyśli „misc-stuff".
- **Istotność 1–5** — 5 = „muszę przeczytać dziś", 1 = „spam, ignoruj". Ocena subiektywna LLM, ale kalibrowalna przez prompt.
- **Słowa kluczowe** — do tagów w Obsidianie (L5.5).

### 2.2 System prompt — anatomia

Stały (= cache hit w DeepSeek), max 200-300 słów:

```
Jesteś analitykiem wpisów blogowych dla codziennego briefingu w domenie:
automatyzacja + LLM + analityka IT.

Dla podanego wpisu (tytuł + snippet) zwracasz JEDEN obiekt JSON:
{
  "streszczenie": string (DOKŁADNIE 3 zdania po polsku, max 400 znaków),
  "kategoria": "n8n" | "llm" | "automation" | "engineering" | "biznes" | "inne",
  "istotnosc": 1-5 (skala: 1 = spam/clickbait, 2 = marginalne, 3 = ciekawe, 4 = ważne dla branży, 5 = must-read dziś),
  "slowa_kluczowe": tablica 2-3 stringów (lowercase, po polsku lub angielsku, bez emoji)
}

Reguły oceny istotności:
- 5: nowa wersja / breaking change w n8n, DeepSeek, OpenAI, Anthropic.
- 4: tutorial / case study z reużywalną techniką.
- 3: ciekawe spostrzeżenie autorskie.
- 2: powtórzenie czegoś, co już było N razy.
- 1: clickbait, sponsored content, lista „top 10 X".

Nie pisz nic poza JSON. Bez markdown, bez komentarzy, bez wstępu.
```

### 2.3 User prompt — template

```
Tytuł: {{ $json.title }}
Snippet: {{ $json.contentSnippet || $json.content || "" }}
```

**Pułapka:** snippet bywa pusty (Substack itp.). Fallback na `content`. Jeśli oba puste — przekaż item dalej z `istotnosc: 1` bez wywołania DeepSeek (oszczędność).

### 2.4 Parametry HTTP

- `temperature`: **0.2** (klasyfikacja chce determinizmu).
- `max_tokens`: **300** (wystarcza na schema).
- `response_format`: `{ "type": "json_object" }`.
- **System prompt stały** = cache hit ratio ~0.7 po kilku dniach (oszczędność 30-50%).

### 2.5 Walidator (Code node)

```javascript
const item = $input.item.json;
const validKategorie = ["n8n", "llm", "automation", "engineering", "biznes", "inne"];
const errors = [];
let parsed = {};

try {
  parsed = JSON.parse(item.choices[0].message.content);
} catch (e) {
  errors.push(`JSON parse: ${e.message}`);
}

if (typeof parsed.streszczenie !== "string" || parsed.streszczenie.length === 0 || parsed.streszczenie.length > 400) {
  errors.push(`streszczenie: "${parsed.streszczenie}"`);
}
if (!validKategorie.includes(parsed.kategoria)) {
  errors.push(`kategoria: ${parsed.kategoria}`);
}
if (!Number.isInteger(parsed.istotnosc) || parsed.istotnosc < 1 || parsed.istotnosc > 5) {
  errors.push(`istotnosc: ${parsed.istotnosc}`);
}
if (!Array.isArray(parsed.slowa_kluczowe) || parsed.slowa_kluczowe.length < 2 || parsed.slowa_kluczowe.length > 3) {
  errors.push(`slowa_kluczowe: ${JSON.stringify(parsed.slowa_kluczowe)}`);
}

return [{
  json: {
    ...parsed,
    title: item.title,
    link: item.link,
    isoDate: item.isoDate,
    _valid: errors.length === 0,
    _errors: errors,
    _usage: item.usage  // do monitoring kosztów (L5.6)
  }
}];
```

### 2.6 Kontrola kosztów

Dla 5 źródeł × 4 nowych wpisów/dzień × 30 dni:
- **Tokens prompt**: 200 system + 100 user = 300 × 600 wywołań = 180k tokens.
- **Tokens completion**: 150 × 600 = 90k tokens.
- **Koszt**: ~$0.03 / mc przy stałym system prompcie (z cache hit ~0.7).

**Tani jak chleb.** Ale tylko dlatego, że dedup z L5.2 wycina powtórki.

---

## 3. Tryb architekta

### Prompt do Claude — generuj system prompt

Użyj `biblioteka/prompt-do-deepseek.md` z M4. Wklej:
- Zadanie: streszczanie + klasyfikacja + ocena istotności wpisów RSS.
- Wejście: tytuł + snippet.
- Wyjście: schema z 4 polami (streszczenie, kategoria, istotność, słowa_kluczowe).
- Reguły oceny: kalibracja 1-5.
- Antywzorce: markdown, długie odpowiedzi, „top 10" istotności.

Output Claude → wklej do `prompty/briefing-streszczacz.md` (Twoja produkcyjna wersja).

### Prompt do Claude — generuj sekcję workflow

Iteracyjnie z `biblioteka/szablon-iteracji.md` na bazie tego, co masz po L5.2. Cel: dodanie nodów Set (parametry promptu) → HTTP DeepSeek → Code (walidator).

---

## 4. Hands-on

### Ćwiczenie A — Prompt w `prompty/`
1. W `05-research-assistant/prompty/briefing-streszczacz.md` skopiuj treść z sekcji 2.2 + 2.3 + parametry z 2.4.
2. Plik to **Twoja referencja** — gdy Claude generuje workflow, mówisz „użyj system prompta z `prompty/briefing-streszczacz.md`".

### Ćwiczenie B — Implementacja w n8n

W workflow po dedup z L5.2 dodaj:
1. **Set** node „Param promptu":
   - `system_prompt` = treść z `prompty/briefing-streszczacz.md`.
   - `user_prompt` = `{{ "Tytuł: " + $json.title + "\nSnippet: " + ($json.contentSnippet || $json.content || "") }}`.
2. **HTTP Request** „DeepSeek streszczacz":
   - URL: `https://api.deepseek.com/v1/chat/completions`.
   - Method: POST. Auth: Header Auth Credentials.
   - Body: `{ "model": "deepseek-chat", "messages": [...], "temperature": 0.2, "max_tokens": 300, "response_format": {"type": "json_object"} }`.
3. **Code** node „Walidator" — kod z 2.5.

Manual Execute. Cel: 100% walidnych odpowiedzi (`_valid: true`) na 5–10 testowych itemach.

### Ćwiczenie C — Pusty snippet bypass

Dla itemów bez `contentSnippet` ani `content`:
- Wariant 1: IF przed Set, wytnij takie itemy całkowicie (proste).
- Wariant 2: Set ustawia `_skip_llm: true`, pomijasz HTTP, item trafia z `istotnosc: 1` (kompletność).

**Wybierz Wariant 1** dla M5 — kompletność robisz w M9 (meta-projekt).

### Ćwiczenie D — Test kalibracji oceny istotności

Weź 5 świadomie różnych wpisów:
- 1 oczywisty must-read (np. „n8n 2.0 launched").
- 1 sponsored („Get 50% off our SaaS").
- 1 średni (autor blog post o swoim toolu).

Sprawdź, czy DeepSeek nadał `istotnosc` zgodną z Twoją intuicją. Jeśli nie — popraw reguły w system prompcie i powtórz. **Kalibracja to iteracja.**

### Ćwiczenie E — Audit
Workflow przez `checklist-code-review.md`. Spodziewane:
- Punkt 8 (koszty): musisz mieć policzone $/mc + pole `_usage` w output walidatora (do L5.6).
- Punkt 4 (sekrety): Header Auth w Credentials, nie w polu.

---

## 5. Checkpoint

**Pytanie 1.** Schemat wyjścia ma 4 pola. Dlaczego `kategoria` to enum, a nie wolny string?

> _Odpowiedź:_ LLM bez ograniczenia wymyśli „n8n-related", „n8n & friends" itp. Enum daje deterministyczne klucze do filtrowania (L5.4) i do tagów w Obsidianie (L5.5).

**Pytanie 2.** Jaką dasz `temperature` i dlaczego?

> _Odpowiedź:_ 0.2. Klasyfikacja + ocena chce determinizmu. Wyższa = ten sam wpis dostaje różne kategorie przy powtórnych wywołaniach.

**Pytanie 3.** Wpis ma pusty `contentSnippet` i `content`. Co?

> _Odpowiedź:_ Wytnij IF-em przed Set (Wariant 1) — DeepSeek nie ma czego streszczać, marnujesz tokeny + dostaniesz halucynację.

**Pytanie 4.** Test kalibracji: `istotnosc` dla wpisu „Top 10 AI tools 2026" = 4. Co źle?

> _Odpowiedź:_ Według reguł powinien być 1 (clickbait listicle). DeepSeek źle wykalibrował — popraw system prompt, dorzuć przykład: „Listicle / 'top N' / 'best of' = 1, chyba że autor podaje techniczny insight per pozycja."

**Mikro-zadanie.** `prompty/briefing-streszczacz.md` zapisany. Workflow `workflows/03-rss-streszczacz-draft.json` zaimportowany. W `notatki.md` wynik kalibracji 5 wpisów (Twoja ocena vs DeepSeek).

---

## 6. Cheat box

- 🤖 **Schemat 4 pola** — streszczenie (3 zd.) / kategoria (enum) / istotność (1-5) / słowa kluczowe (2-3).
- 🤖 **System prompt stały** = cache hit. Trzymaj w `prompty/briefing-streszczacz.md`.
- 🤖 **`temperature` 0.2** dla klasyfikacji.
- 🤖 **Walidator zawsze** — 4 pola × 4 walidacje = 100% pewności struktury.
- 🤖 **Pusty snippet → IF wytnij** zanim trafi do LLM.
- 🤖 **Kalibracja istotności = iteracja** — popraw przykłady w system prompcie po teście.

➡️ **Następna lekcja:** [`lekcja-04-filtr-i-format.md`](./lekcja-04-filtr-i-format.md) — filtrujemy po istotności, formatujemy briefing do Markdown.
