# L3.5 · Mini-projekt: Kategoryzator + dashboard kosztów

**Czas:** ~90 min · **Wymagania:** L3.1–L3.4 ukończone.

---

## 1. Cel + diagram

**Cel:** zbudować pełny mini-projekt łączący wszystko z M3 — DeepSeek przez HTTP, structured output, walidację, **monitoring kosztów w Google Sheets**.

```mermaid
flowchart LR
    T[Manual Trigger<br/>parametr: tekst] --> S1[Set: prompty + tekst]
    S1 --> H[HTTP DeepSeek<br/>response_format json]
    H --> S2[Set: parse + extract]
    S2 --> V[Code: walidacja]
    V --> IF{IF: valid?}
    IF -->|tak| LOG[Sheets: Append<br/>kategoria, confidence, koszt]
    IF -->|nie| ALERT[Telegram: alert]
    LOG --> TG[Telegram: wynik]
```

---

## 2. Specyfikacja

**Nazwa projektu:** „Kategoryzator z monitoringiem”.

**Wymagania funkcjonalne:**
1. Trigger: ręczny (Manual Trigger), z możliwością przekazania `tekst` jako parametr (dla testów).
2. DeepSeek klasyfikuje tekst jako jedną z 5 kategorii (`tech`, `biznes`, `kultura`, `nauka`, `inne`).
3. Wyjście walidowane (Code node, jak w L3.4).
4. **Każde wywołanie loguje się do Google Sheets** z kolumnami:
   - `czas` (ISO),
   - `tekst` (skrócony do 100 znaków),
   - `kategoria`,
   - `confidence`,
   - `prompt_tokens`,
   - `completion_tokens`,
   - `cache_hit_tokens`,
   - `koszt_usd`,
   - `valid` (bool).
5. Telegram dostaje wynik (lub alert, jeśli walidacja zawiodła).

**Wymagania niefunkcjonalne:**
- HTTP node z retry 3×.
- Workflow oznaczony tagiem `M3-kategoryzator`.
- Plik wynikowy: `03-deepseek/workflows/02-kategoryzator.json`.

---

## 3. Krok po kroku

### Krok 1 — Przygotuj Sheets

1. Wejdź na **https://sheets.new**.
2. Nazwij arkusz: **„DeepSeek Logs”**.
3. Pierwszy wiersz (nagłówki): `czas | tekst | kategoria | confidence | prompt_tokens | completion_tokens | cache_hit_tokens | koszt_usd | valid`.
4. Skopiuj URL arkusza (potrzebny do n8n).

### Krok 2 — Credential Google Sheets w n8n

1. n8n → Credentials → **Add Credential** → wyszukaj **„Google Sheets OAuth2 API”**.
2. Postępuj wg kreatora (autoryzacja przez Google). Wymaga włączonego Sheets API w Google Cloud Console — **n8n prowadzi** przez ten proces, kreator w UI.

> **Alternatywa:** **Google Service Account** (bez OAuth, bardziej deweloperskie). Na M3 wystarczy OAuth2.

### Krok 3 — Skopiuj „DeepSeek Strict JSON” jako bazę

W n8n: workflow „DeepSeek Strict JSON” (z L3.4) → menu „⋮” → **Duplicate**. Nazwij **„M3 Kategoryzator”**.

### Krok 4 — Dostosuj prompt do 5 kategorii

**System prompt:**
```
Jesteś klasyfikatorem treści po polsku.

Klasyfikujesz tekst do jednej z 5 kategorii:
- "tech" (programowanie, software, IT, AI, hardware)
- "biznes" (firmy, finanse, marketing, sprzedaż)
- "kultura" (sztuka, literatura, film, muzyka, podróże)
- "nauka" (medycyna, fizyka, biologia, astronomia, chemia)
- "inne" (gdy nie pasuje do powyższych)

Zwracasz JEDNO obiekt JSON o schemacie:
{
  "kategoria": "tech" | "biznes" | "kultura" | "nauka" | "inne",
  "confidence": liczba 0.0-1.0,
  "uzasadnienie": string (max 100 znaków po polsku)
}

Nie pisz nic poza JSON.
```

**User prompt:** `=Tekst do klasyfikacji:\n{{ $json.tekst }}`

**Set 1** (parametry, początek workflow):
- `tekst` = `=W weekend wybieramy się na koncert Patti Smith do Warszawy, a potem na wystawę monumentalnych malarzy.`
- `prompt_system` = (powyższy)
- `prompt_user_template` = `=Tekst do klasyfikacji:\n{{ $json.tekst }}`
- `model` = `=deepseek-chat`
- `temperature` = `0.1` (number)
- `max_tokens` = `300` (number)

### Krok 5 — Code: walidacja (jak w L3.4, dostosowana)

```javascript
const item = $input.item.json;
const validKategorie = ["tech", "biznes", "kultura", "nauka", "inne"];
const errors = [];

let parsed;
try {
  parsed = JSON.parse(item.choices[0].message.content);
} catch (e) {
  errors.push(`JSON parse failed: ${e.message}`);
  parsed = {};
}

if (!validKategorie.includes(parsed.kategoria)) {
  errors.push(`Nieprawidłowa kategoria: ${parsed.kategoria}`);
}
if (typeof parsed.confidence !== "number" || parsed.confidence < 0 || parsed.confidence > 1) {
  errors.push(`Nieprawidłowy confidence: ${parsed.confidence}`);
}
if (typeof parsed.uzasadnienie !== "string" || parsed.uzasadnienie.length > 100) {
  errors.push(`Złe uzasadnienie`);
}

const usage = item.usage || {};
const promptIn = usage.prompt_tokens || 0;
const cacheHit = usage.prompt_cache_hit_tokens || 0;
const promptMiss = promptIn - cacheHit;
const completion = usage.completion_tokens || 0;
const cost = (promptMiss * 0.27 + cacheHit * 0.07 + completion * 1.10) / 1_000_000;

return [{
  json: {
    czas: new Date().toISOString(),
    tekst_short: ($node["Set - Parametry"]?.json?.tekst || "").slice(0, 100),
    kategoria: parsed.kategoria || null,
    confidence: parsed.confidence || null,
    uzasadnienie: parsed.uzasadnienie || null,
    prompt_tokens: promptIn,
    completion_tokens: completion,
    cache_hit_tokens: cacheHit,
    koszt_usd: Number(cost.toFixed(8)),
    valid: errors.length === 0,
    errors: errors
  }
}];
```

> **Uwaga:** w Code node `$node["Set - Parametry"]` — zamień nazwę na faktyczną nazwę Twojego pierwszego Set node.

### Krok 6 — IF: valid?

Condition: `={{ $json.valid }}` equals `true`.

### Krok 7 — Google Sheets node (gałąź TRUE)

- Operation: **Append**.
- Document: wybierz „DeepSeek Logs”.
- Sheet: Sheet1.
- Mapping (każde pole → kolumna):
  - czas → `={{ $json.czas }}`
  - tekst → `={{ $json.tekst_short }}`
  - kategoria → `={{ $json.kategoria }}`
  - confidence → `={{ $json.confidence }}`
  - prompt_tokens → `={{ $json.prompt_tokens }}`
  - completion_tokens → `={{ $json.completion_tokens }}`
  - cache_hit_tokens → `={{ $json.cache_hit_tokens }}`
  - koszt_usd → `={{ $json.koszt_usd }}`
  - valid → `={{ $json.valid }}`

### Krok 8 — Telegram (gałąź TRUE i FALSE)

**TRUE:**
```
=✅ Kategoryzacja:
Kategoria: {{ $json.kategoria }} (conf: {{ $json.confidence }})
Uzasadnienie: {{ $json.uzasadnienie }}

📊 Tokeny: in {{ $json.prompt_tokens }} (cache hit: {{ $json.cache_hit_tokens }}), out {{ $json.completion_tokens }}
💰 Koszt: ${{ $json.koszt_usd.toFixed(6) }}
```

**FALSE (alert):**
```
=⚠️ Walidacja FAILED!
Błędy: {{ $json.errors.join('; ') }}
Tekst: {{ $json.tekst_short }}
```

### Krok 9 — Test 5 wywołań na różnych tekstach

Edytuj `tekst` w Set 1 i uruchamiaj. Sugestie:
1. „Pierwsze testy DeepSeek API w n8n.” (tech)
2. „Roczny raport finansowy spółki XYZ pokazał 15% wzrost EBITDA.” (biznes)
3. „Wystawa van Gogha w Muzeum Narodowym przyciągnęła rekordową liczbę zwiedzających.” (kultura)
4. „Naukowcy z MIT odkryli nowy szczep bakterii odporny na antybiotyki.” (nauka)
5. „Kupiłem dziś pomidory na bazarze i zrobiłem zupę.” (inne)

Sprawdź:
- Każdy wynik ląduje w Sheets jako wiersz.
- Telegram dostaje 5 wiadomości.
- Suma kosztów < $0.005.

### Krok 10 — Eksport

```powershell
git add 03-deepseek/
git commit -m "M3: Kategoryzator z monitoringiem kosztów"
git push
```

---

## 4. Tryb architekta — audit po fakcie

Wklej JSON workflow do Claude:
```
Oto mój M3 Kategoryzator [paste].

Audit:
1. Czy walidator pokrywa wszystkie sensowne błędy?
2. Czy kalkulator kosztów jest poprawny?
3. Co stanie się przy 1000 wywołaniach naraz (race conditions w Sheets)?
4. Czy są ekspresje, które warto przepisać czytelniej?
5. Co byś dodał z myślą o produkcji?
```

W `notatki.md` zapisz 3 najważniejsze uwagi.

---

## 5. Checkpoint M3 — kontrola końcowa

**Pytanie 1.** W jaki nagłówek HTTP wstawiamy klucz DeepSeek i jak?

> _Odpowiedź:_ `Authorization: Bearer sk-...`. W n8n przez **Generic Credential Type → Header Auth → Credential „DeepSeek API”** (klucz nie wpisywany w polu HTTP).

**Pytanie 2.** Co musi pojawić się w prompcie, żeby `response_format: json_object` zadziałało?

> _Odpowiedź:_ Słowo **„JSON”** w treści (system lub user). DeepSeek wyrzuci błąd, jeśli go nie znajdzie.

**Pytanie 3.** Wzór na koszt wywołania DeepSeek (jeden wzór).

> _Odpowiedź:_ `(prompt_tokens_miss × 0.27 + prompt_tokens_hit × 0.07 + completion_tokens × 1.10) / 1_000_000` USD. Albo prościej (bez cache): `(prompt × 0.27 + completion × 1.10) / 1mln`.

**Pytanie 4.** Workflow w produkcji wykonuje 1000 wywołań DeepSeek dziennie. Jaką część kosztów pochłania **system prompt** o długości 500 tokenów, a jaką **user prompt** o średniej długości 200 tokenów?

> _Odpowiedź:_ Bez cache: 1000 × (500 + 200) × 0.27/mln = $0.189/dzień. Z cache (po pierwszym): 1 × 500 × 0.27/mln + 999 × 500 × 0.07/mln + 1000 × 200 × 0.27/mln = $0.0001 + $0.035 + $0.054 = $0.089/dzień. **Cache obniża koszt o ~53%.**

**Pytanie 5.** Twój model zwraca `kategoria: "biznes "` (ze spacją na końcu). Walidator pada. Co poprawiasz?

> _Odpowiedź:_ Dwie opcje: (a) **trim** w Code node przed walidacją: `parsed.kategoria.trim()`. (b) **dorzuć w prompcie** „bez whitespace przed/po wartości”. Preferuję (a) — defensywne kodowanie zawsze.

---

## ✅ Kryteria zaliczenia M3

- [ ] Wszystkie 5 lekcji M3 (L3.1–L3.4) przeczytane.
- [ ] `01-deepseek-hello.json` działa i jest w repo.
- [ ] `strict-json-classifier.json` działa i jest w repo.
- [ ] `02-kategoryzator.json` działa, loguje do Sheets, alarmuje przez Telegram.
- [ ] Google Sheets „DeepSeek Logs” zawiera **min. 5 wpisów** z różnymi tekstami.
- [ ] Audit z Claude wykonany, wnioski w `notatki.md`.
- [ ] Wszystko scommitowane.

**Wszystko zaznaczone?** Otwórz `POSTĘP.md`, zaktualizuj M3 i przechodzimy do **M4 — Praca z Claude jako współ-architekt**. To jest moduł, w którym Twoja filozofia kursu („architekt + AI”) staje się explicite uczonym mięśniem.

---

## 6. Cheat box

- 🎯 **Mini-projekt M3** = pierwszy workflow z LLM + monitoring + walidacja + log.
- 🎯 **3 ścieżki obrony:** retry HTTP + walidacja Code + IF na valid.
- 🎯 **Sheets jako tani dashboard kosztów** — w M9 wzbogacimy o wykresy.
- 🎯 **Cache hit** dla stałego system promptu = **~50–75% mniejszy koszt** w skali.
- 🎯 **Suma kosztów testów M3:** rzędu $0.001–0.005. Spokojnie.
