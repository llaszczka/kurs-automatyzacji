# L6.6 · Walidacja struktury + error handling + Checkpoint M6

**Czas:** ~90 min · **Wymagania:** L6.5 ukończone (`REGULAMIN.md`, biblioteka 30 wzorców, ≥25 zatwierdzonych).

---

## 1. Cel + diagram

**Cel:** zamknąć moduł — formalna walidacja JSON Schema + error handling + Error Trigger workflow + commit do publicznej części repo. Po lekcji M6 jest „produkcyjnie zamknięty" i Checkpoint M6 jest spełniony 10/10.

```mermaid
flowchart LR
    P[Pipeline 3-etapowy] --> V1[Walidator 1<br/>JSON Schema]
    V1 -->|ok| V2[Walidator 2]
    V2 -->|ok| V3[Walidator 3]
    V1 -.invalid.-> ET[Error Trigger<br/>workflow]
    V2 -.invalid.-> ET
    V3 -.invalid.-> ET
    ET --> TG[Telegram alert<br/>+ log]
    V3 -->|ok| OUT[Outputy + Docs]
```

---

## 2. Koncepcja

### 2.1 JSON Schema vs Code-walidator z `throw`

W L6.2 użyliśmy prostych Code nodów rzucających `throw new Error(...)`. To działa, ale:
- nie raportuje **który klucz** brakuje,
- nie waliduje typów ani enumów,
- trudne w utrzymaniu, gdy kontrakt rośnie.

**Krok dalej:** AJV (lub `Object.entries` ręcznie) z konkretną informacją o naruszeniu.

Wzorzec Code noda walidatora:

```javascript
const schema = {
  required: ['uc_id', 'nazwa', 'aktor_glowny', 'cel', 'warunki_wstepne', 'wyzwalacz'],
  types: {
    uc_id: 'string',
    nazwa: 'string',
    aktorzy_wspierajacy: 'array',
    warunki_wstepne: 'array'
  },
  patterns: {
    uc_id: /^UC-\d{3}$/
  }
};

const data = $input.first().json;
const errors = [];
for (const k of schema.required) {
  if (data[k] === undefined || data[k] === null) errors.push(`MISSING:${k}`);
}
for (const [k, t] of Object.entries(schema.types)) {
  if (data[k] === undefined) continue;
  const actual = Array.isArray(data[k]) ? 'array' : typeof data[k];
  if (actual !== t) errors.push(`TYPE:${k}=${actual}≠${t}`);
}
for (const [k, p] of Object.entries(schema.patterns)) {
  if (data[k] && !p.test(data[k])) errors.push(`PATTERN:${k}`);
}
if (errors.length) {
  throw new Error(`ETAP_1_INVALID|${errors.join(',')}|input=${JSON.stringify(data).slice(0,200)}`);
}
return [{ json: data }];
```

Zaleta: error message niesie pełen kontekst — Error Trigger może go bezpośrednio wrzucić w Telegram.

### 2.2 Error Trigger — osobny workflow

W M5 (L5.6) widziałeś już wzorzec. Tutaj:
1. Workflow 2: `uc-generator-error-trigger.json`.
2. Trigger: **Error Trigger** node.
3. W settings głównego workflow: „Error Workflow" → wskaż ten.
4. Treść alertu (Telegram):
   ```
   🚨 UC-Generator FAIL
   Workflow: {{ $json.workflow.name }}
   Node: {{ $json.execution.error.node.name }}
   Error: {{ $json.execution.error.message }}
   Time: {{ $json.execution.startedAt }}
   ```

### 2.3 Strategia retry

Nie wszystkie błędy są równe:

| Klasa błędu | Retry? | Strategia |
|---|---|---|
| DeepSeek 5xx (chwilowe) | TAK | 2 retry, 5s/30s backoff |
| DeepSeek 429 (rate limit) | TAK | 1 retry, 60s |
| DeepSeek 4xx (zły body) | NIE | Eskalacja do Telegram |
| `ETAP_X_INVALID` (zły JSON) | TAK 1× z `temperature: 0` | Czasem niska temp łapie strukturę |
| Google Docs 401 | NIE | Re-auth potrzebny — manual |
| Write Binary File EACCES | NIE | Problem permissions, manual |

W n8n: w HTTP Request → „Retry on Fail" + „Continue on Fail" (do alertu) + osobny IF po próbach.

### 2.4 Monitoring kosztów (z M3.5)

Każdy etap loguje:
```javascript
const usage = $input.first().json.usage;  // {prompt_tokens, completion_tokens}
const cost = (usage.prompt_tokens * 0.27 + usage.completion_tokens * 1.10) / 1_000_000;
return [{json: {
  etap, prompt_tokens: usage.prompt_tokens,
  completion_tokens: usage.completion_tokens, cost_usd: cost.toFixed(6)
}}];
```

Sumę 3 etapów + retry idzie do Sheets (workflow z M3.5) jako 1 wiersz na uruchomienie.

### 2.5 Wyniki testowania na 5 notatkach + 30 wzorcach

Po L6.5 masz w sumie **35 przebiegów** end-to-end. To zestaw testowy. Sprawdź:
- Ile przebiegów padło w Etapie 1 / 2 / 3?
- Jakie błędy walidacji najczęstsze?
- Ile $ poszło w sumie?

Ten retro to **dane wejściowe** do dalszej iteracji promptów (L6.3).

---

## 3. Tryb architekta

### 3.1 Generowanie 3 walidatorów ze schemą

Prompt do Claude:

```markdown
Wygeneruj 3 Code nody n8n (modus „Run Once for Each Item") - walidatory
Etapów 1, 2, 3. Każdy ma:

- Schemat z required[], types{}, patterns{}, enums{} (gdzie aplikowalne).
- Pętlę walidacji ze zbieraniem błędów (nie throw na pierwszym).
- Końcowy throw z `ETAP_X_INVALID|<lista_blędów>|input=<200_chars>`.
- Pass-through danych jeśli ok.

Schematy:
[ETAP 1] required: uc_id (regex UC-\d{3}), nazwa, aktor_glowny, cel,
warunki_wstepne (array, 1..4), wyzwalacz; aktorzy_wspierajacy (array, 0..3).
[ETAP 2] required: scenariusz_glowny (array, 5..12), alternatywne (array, ≥2),
wyjatki (array, ≥2), warunki_koncowe (array). Każdy krok scenariusza:
{krok:int, strona:'aktor'|'system', tekst:string}.
[ETAP 3] required: ekrany (array, 1..3). Każdy ekran: {nazwa, cel, pola[],
akcje[], komunikaty[]}. Każde pole: {etykieta, typ:'text'|'date'|'select'|
'checkbox'|'number', walidacja, obowiazkowe:bool, domyslne}.
Każda akcja: {etykieta, wariant:'primary'|'secondary'|'destructive', efekt}.
```

Po wstawieniu do workflow — testuj na celowo zepsutym JSON (zmień jeden klucz w outputu Etapu 1, sprawdź, czy walidator łapie).

### 3.2 Error Trigger workflow

1. New workflow → Error Trigger node.
2. Telegram node z wzorcem 2.2.
3. Code „log" → Append do `wyniki/_errors.csv`:
   ```
   timestamp,workflow,node,error_class,error_msg,input_preview
   ```
4. Save jako `workflows/uc-generator-error-trigger.json`.
5. W głównym workflow → Settings → Error Workflow → wskaż ten.

### 3.3 Test celowo zły input

Test 1: usuń klucz z JSON Etapu 1.
Test 2: zepsuj DeepSeek API key (wpisz `xxx`).
Test 3: usuń permissions z folderu `wyniki/`.

Każdy test → masz alert na Telegram + wpis w `_errors.csv`.

---

## 4. Hands-on

### Ćwiczenie A — 3 walidatory ze schemą
1. Wykonaj 3.1.
2. Podmień stare Code „validate-etap-X" w workflow.
3. Test (3.3, Test 1) — sprawdź message.

### Ćwiczenie B — Error Trigger workflow
1. Wykonaj 3.2.
2. Test 2 (zły API key) — czy dostajesz alert na Telegram?

### Ćwiczenie C — Strategia retry
1. W każdym HTTP Request DeepSeek: ustaw „Retry on Fail" → 2× → 5000ms.
2. „Continue on Fail" — ON, żeby walidator dostał `error` field i mógł rzucić własny.
3. Test 2 ponownie. Czy widać 2 retry w execution log?

### Ćwiczenie D — Monitoring kosztów
1. Po każdym Etap N HTTP Request: Code „cost-N" wg 2.4.
2. Code „cost-sum" przed Google Docs: agreguje 3 etapy.
3. Append do Sheets (z M3.5) — 1 wiersz: `ts, uc_id, prompt_tokens, completion_tokens, cost_usd, status`.

### Ćwiczenie E — Retro 35 przebiegów
1. Otwórz Sheets monitoringu — odfiltruj 35 wpisów (5 notatek + 30 wzorców).
2. W `notatki.md`:
   - Łączny koszt: $X
   - Średni koszt per UC: $Y
   - Liczba retry: N
   - 3 najczęstsze błędy walidacji.
3. **Decyzja architekta:** czy są wąskie gardła? Jeśli „brakuje alternatywnych" pojawia się 8/35 razy → wzmocnić prompt L6.3 i bumpnąć wersję.

### Ćwiczenie F — Commit do repo
1. `git add 06-uc-generator/` (z `REGULAMIN.md`, workflow, prompty, biblioteka, notatki syntetyczne).
2. **Sprawdź `.gitignore`:** żaden klucz API ani chat_id nie powinien polecieć.
3. **Sprawdź wyniki:** czy w `wyniki/` lub `biblioteka-uc/` nie ma czegoś, co mogłoby przypominać prawdziwego pracodawcę / klienta?
4. Commit message: `feat(m6): generator szkiców UC + biblioteka 30 wzorców (synthetic data only)`.
5. Push.

---

## 5. Checkpoint M6 — pełna lista 10 punktów

Sprawdź każdy. **Cel: 10/10**.

- [ ] **1.** 5 fikcyjnych notatek w `notatki-syntetyczne/` (różne branże).
- [ ] **2.** `workflows/uc-generator.json` — code-review checklist M4.2 zaliczony 9–10/10.
- [ ] **3.** Pipeline 3-stopniowy z osobnym walidatorem ze schemą per etap.
- [ ] **4.** End-to-end na 5 notatkach: Docs + Mermaid + GUI MD dla każdej.
- [ ] **5.** Walidacja JSON Schema (required + types + patterns + enums) na każdym etapie.
- [ ] **6.** Error Trigger workflow alertuje na Telegram (test celowo zły input zaliczony).
- [ ] **7.** Biblioteka 30 wzorców w `biblioteka-uc/`, ≥25 oznaczonych `zatwierdzony`.
- [ ] **8.** `REGULAMIN.md` napisany własnymi słowami i podpisany.
- [ ] **9.** Monitoring kosztów: 35 wpisów w Sheets z M3.5 + retro w `notatki.md`.
- [ ] **10.** Commit do publicznej części repo bez śladów pracodawcy / klientów / kluczy.

---

## 6. Pytania kontrolne

**Pytanie 1.** Walidator Etapu 2 rzuca `ETAP_2_INVALID|MISSING:warunki_koncowe`. Co zmieniasz najpierw?

> _Odpowiedź:_ Prompt L6.3 dla Etapu 2 — sekcja `[KONTRAKT WYJŚCIA]` lub `[INSTRUKCJA WYJŚCIA]`. Często wystarczy explicit „Pole `warunki_koncowe` JEST WYMAGANE, min. 1 element". Po edycji bumpuj `version: 1.1`.

**Pytanie 2.** Retry przy `ETAP_X_INVALID` z `temperature: 0` ma sens?

> _Odpowiedź:_ Tak, w ~30% przypadków. Niska temperatura → mniej dryftu od kontraktu. Ale nie nadużywaj — jeśli 5/5 prób fail, problem jest w prompcie, nie w temperaturze.

**Pytanie 3.** Po retro: średni koszt per UC = $0.012, łącznie 35 = $0.42. To dużo czy mało?

> _Odpowiedź:_ Mało. Dla porównania: 1h pracy analityka = ~150 zł = ~$36. Workflow generujący szkic w 90s za $0.012 to **3000× tańsza** robota. Argument w `REGULAMIN.md` punkt „dlaczego prywatnie a nie w pracy" wzmocniony.

**Pytanie 4.** Co robisz, jeśli po 2 tygodniach DeepSeek wprowadzi nowe pole w response, którego walidator nie zna?

> _Odpowiedź:_ Walidator jest **liberalny dla dodatkowych** kluczy (sprawdza `required`, nie odrzuca extras). Więc nic. Ale: jeśli zmieni się **format** istniejącego klucza (np. `usage.prompt_tokens` → `usage.input_tokens`) — kalkulator kosztów się sypie. Sprawdzaj changelog DeepSeek raz na 1–2 mies.

---

## 7. Cheat box

- 🛡️ **Walidator ze schemą** — required + types + patterns + enums; zbieraj błędy do listy, throw raz.
- 🛡️ **Error Trigger workflow** — Telegram + log do CSV; test celowo zły input.
- 🛡️ **Retry: 2× / 5s+30s** — tylko 5xx i 429; 4xx → eskalacja.
- 🛡️ **Monitoring** — 35 przebiegów to dane do retro, nie szum.
- 🛡️ **Commit-time review** — ZERO śladów pracodawcy, klientów, kluczy w repo publicznym.

➡️ **Następny moduł:** **M7 — Inbox Agent** (domena F): pierwszy autonomiczny agent z human-in-the-loop. Zacznij od zaktualizowania `POSTĘP.md`.
