# L6.2 · Architektura workflow: pipeline 3-etapowy

**Czas:** ~75 min · **Wymagania:** L6.1 ukończone (`konwencje-uc.md` + 5 notatek + ręczny szkic UC).

---

## 1. Cel + diagram

**Cel:** zaprojektować pipeline **bez kodowania jeszcze ani jednego prompta**. Po lekcji masz: (a) diagram architektury workflow, (b) kontrakty I/O każdego etapu (JSON), (c) szkielet `uc-generator.json` z węzłami w n8n bez wypełnionych body, (d) decyzję, czy idziesz w jeden monolityczny workflow czy 3 osobne sub-workflow.

```mermaid
flowchart LR
    IN[Notatka MD<br/>z notatki-syntetyczne] --> P1[Etap 1<br/>Aktorzy + cel + role]
    P1 --> P2[Etap 2<br/>Scenariusz UC<br/>kroki + A + E]
    P2 --> P3[Etap 3<br/>GUI: ekrany + pola]
    P3 --> AGG[Agregacja<br/>jeden obiekt wynikowy]
    AGG --> OUT[L6.4 — Docs/Mermaid/MD]
```

---

## 2. Koncepcja

### 2.1 Dlaczego 3 etapy, nie 1 mega-prompt

**Pokusa:** „daj DeepSeekowi notatkę i poproś o cały UC + GUI naraz". To źle, bo:

| Problem | Konsekwencja |
|---|---|
| Długi prompt + długi output | DeepSeek miesza etapy, gubi wątek (zwłaszcza GUI) |
| Trudne debugowanie | Jeden błąd → cały rerun, cały koszt |
| Niezdolność do walidacji | Nie wiesz, czy „aktorzy" są ok, dopóki nie czytasz całości |
| Brak modularności | Nie możesz zmienić tylko części GUI bez przegenerowania UC |

**Pipeline 3-etapowy** = każdy etap ma **wąskie zadanie**, **walidowany kontrakt I/O** i **niezależną cenę**.

### 2.2 Kontrakty I/O każdego etapu

#### Etap 1 — Ekstrakcja aktorów i celu

**Wejście:**
```json
{
  "notatka_md": "# Notatka: ...\n[treść 200–400 słów]"
}
```

**Wyjście (kontrakt):**
```json
{
  "uc_id": "UC-001",
  "nazwa": "Zatwierdz wniosek urlopowy",
  "aktor_glowny": "Pracownik",
  "aktorzy_wspierajacy": ["System HR", "Manager"],
  "cel": "Pracownik składa wniosek urlopowy z propozycją zastępcy.",
  "warunki_wstepne": ["Pracownik zalogowany", "Saldo urlopowe > 0"],
  "wyzwalacz": "Pracownik klika 'Nowy wniosek' w panelu HR"
}
```

#### Etap 2 — Scenariusz UC

**Wejście:** wyjście z Etapu 1 + oryginalna notatka (do kontekstu).

**Wyjście:**
```json
{
  "scenariusz_glowny": [
    { "krok": 1, "strona": "aktor", "tekst": "..." },
    { "krok": 2, "strona": "system", "tekst": "..." }
  ],
  "alternatywne": [
    { "id": "A1", "od_kroku": 3, "tekst": "..." }
  ],
  "wyjatki": [
    { "id": "E1", "od_kroku": 2, "tekst": "..." }
  ],
  "warunki_koncowe": ["Wniosek w stanie 'Złożony'", "Manager dostał notyfikację"]
}
```

#### Etap 3 — Opis GUI

**Wejście:** wyjście Etapu 1 + Etapu 2 (Etap 2 daje akcje, z których wynikają przyciski).

**Wyjście:**
```json
{
  "ekrany": [
    {
      "nazwa": "Nowy wniosek urlopowy",
      "cel": "...",
      "pola": [
        { "etykieta": "Data od", "typ": "date", "walidacja": ">= dzisiaj", "obowiazkowe": true, "domyslne": null }
      ],
      "akcje": [
        { "etykieta": "Zatwierdz", "wariant": "primary", "efekt": "POST /wnioski → ekran potwierdzenia" }
      ],
      "komunikaty": [
        { "warunek": "Data od < dzisiaj", "tekst": "Data nie może być z przeszłości", "typ": "error" }
      ]
    }
  ]
}
```

### 2.3 Architektura w n8n — dwa warianty

**Wariant A — monolityczny workflow (rekomendowany na start):**
```
Manual Trigger / Form Trigger
  ↓
Read Binary File (notatka MD)
  ↓
HTTP Request → DeepSeek (Etap 1)
  ↓
Code (walidacja JSON Schema #1)
  ↓
HTTP Request → DeepSeek (Etap 2)
  ↓
Code (walidacja JSON Schema #2)
  ↓
HTTP Request → DeepSeek (Etap 3)
  ↓
Code (walidacja JSON Schema #3)
  ↓
Code (agregacja → jeden obiekt)
  ↓
[L6.4] → Google Docs + Mermaid + MD
```

**Wariant B — 3 sub-workflow** (`Execute Workflow` jako orkiestrator):
- Plus: każdy etap można testować osobno; łatwiejsza ponowna gen pojedynczego etapu.
- Minus: więcej plików, trudniejszy import/eksport, więcej overhead w n8n.

**Sugestia:** **Wariant A**. Jeśli w L6.6 okaże się, że często pojedyncze etapy się sypią — refactor do B.

### 2.4 Decyzja: trigger

| Trigger | Kiedy |
|---|---|
| Manual | Domyślny, do testów. |
| Form Trigger | Gdy chcesz wkleić notatkę przez formularz n8n. |
| Webhook | Gdy chcesz odpalać z zewnątrz (np. z Telegrama). |
| Read Binary File + Cron | Gdy notatki lądują w katalogu, batch raz dziennie. |

Na M6 — **Manual + Read Binary File** (z `notatki-syntetyczne/`). W M9 możemy podpiąć do ekosystemu.

---

## 3. Tryb architekta

### 3.1 Generowanie szkieletu workflow

W M4 mieliście prompt „generuj workflow JSON". Tutaj go używamy świadomie. Prompt:

```markdown
Wygeneruj n8n workflow JSON o następującej architekturze:

Trigger: Manual.
Następnie: Read Binary File (path z parametru workflow `notatka_path`,
default `06-uc-generator/notatki-syntetyczne/01-ecommerce-zwroty.md`).
Następnie: 3 sekcje sekwencyjne:

[Sekcja 1 — Etap 1: Aktorzy]
- HTTP Request POST do https://api.deepseek.com/chat/completions
  - Headers: Authorization: Bearer {{ $credentials.deepseek.apiKey }}
  - Body: {model: "deepseek-chat", temperature: 0.2, response_format: {type: "json_object"},
          messages: [{role:"system", content: "{{ system_etap_1 }}"},
                     {role:"user", content: "{{ $json.data }}"}]}
- Code node "validate-etap-1": parsuj JSON, sprawdź klucze (uc_id, nazwa, aktor_glowny, cel...).
  Jeśli niepoprawny → throw new Error('ETAP_1_INVALID') żeby zadziałał Error Trigger.

[Sekcja 2 — Etap 2: Scenariusz]
- HTTP Request: jak wyżej, ale prompt z "system_etap_2" + user dostaje
  output etapu 1 + oryginalną notatkę.
- Code "validate-etap-2": klucze (scenariusz_glowny[], alternatywne[], wyjatki[], warunki_koncowe[]).

[Sekcja 3 — Etap 3: GUI]
- HTTP Request: prompt "system_etap_3" + user dostaje etap 1+2.
- Code "validate-etap-3": klucze (ekrany[]).

Na końcu: Code "agregacja" zwracający {etap_1, etap_2, etap_3, meta: {tokens, cost_usd, generated_at}}.

Zostaw `system_etap_X` jako placeholder — wypełnimy w L6.3.

Format wyjścia: pełny n8n workflow JSON, gotowy do importu (Settings → Import from File).
```

**Twoja praca architekta:** weryfikujesz, czy:
- nazwy nodów są czytelne (np. „etap-1-aktorzy", nie „HTTP Request"),
- credentials DeepSeeka jest zreferencjonowany przez nazwę, nie wklejony,
- każdy etap ma swój walidator,
- `temperature: 0.2` (chcemy deterministyczność, nie kreatywność).

### 3.2 Test struktury bez promptów

Po imporcie, zanim wypełnisz prompty (L6.3), **przepuść workflow z dummy promptami** (np. system: „odpowiedz JSON `{\"test\": 1}`"). Cel: sprawdzić, że pipeline płynie, walidatory działają, agregacja zbiera output. To pomaga **odseparować błędy struktury od błędów promptów**.

---

## 4. Hands-on

### Ćwiczenie A — Diagram architektury w `architektura.md`
1. Skopiuj diagram Mermaid z 1.
2. Pod nim wpisz **3 swoje notatki**: dlaczego pipeline 3-etapowy (3 zd.), które ryzyka widzisz, co byś zmienił.

### Ćwiczenie B — Generuj szkielet workflow
1. Wklej prompt 3.1 do Claude.
2. Output zapisz jako `workflows/uc-generator.json`.
3. Zaimportuj do n8n.
4. **Code-review checklistą z M4.2** — przelicz 10/10. Notuj punkty < 8.

### Ćwiczenie C — Dummy run
1. Tymczasowo w każdym etapie ustaw system prompt: `Odpowiedz dokładnie JSONem {"test": <numer_etapu>}`.
2. User prompt: „Hello".
3. Execute. Czy walidatory rzucają błędy? Powinny — bo brak oczekiwanych kluczy. To **dobrze**, znaczy działają.
4. Obejdź walidatory tymczasowo (zmień Code node, by pozwolił na `{test:1}`).
5. Ponów. Czy agregacja zwraca `{etap_1: {test:1}, etap_2: {test:2}, etap_3: {test:3}, meta: {...}}`?
6. **Przywróć walidatory** po teście.

### Ćwiczenie D — Decyzja A vs B
W `architektura.md` napisz **2-3 zdania**: dlaczego idziesz w Wariant A teraz i jaki sygnał skłoniłby Cię do refactoru w B.

---

## 5. Checkpoint

**Pytanie 1.** Dlaczego pipeline 3-etapowy bije pojedynczy mega-prompt?

> _Odpowiedź:_ Wąskie zadania → wyższa jakość per etap, walidacja per etap, tańsze rerun pojedynczego etapu, łatwiejszy debug.

**Pytanie 2.** Dlaczego `temperature: 0.2`, nie 0.7?

> _Odpowiedź:_ Chcemy deterministycznego, strukturyzowanego output (JSON Schema). Wyższa temperatura → więcej kreatywności, więcej dryftu od kontraktu, więcej błędów walidacji.

**Pytanie 3.** Po co dummy run przed L6.3?

> _Odpowiedź:_ Odseparowanie błędów struktury workflow od błędów promptów. Jeśli pipeline płynie z prostym JSON-em, to znaczy że HTTP Request + walidacja + agregacja są poprawne. W L6.3 skupiamy się tylko na promptach.

**Pytanie 4.** Etap 2 dostaje wejście „output etapu 1 + oryginalna notatka". Po co notatka, skoro mamy już aktorów?

> _Odpowiedź:_ Bo Etap 1 wyciąga tylko aktorów + cel + warunki — szczegóły scenariusza siedzą w notatce (cytaty biznesu, sytuacje brzegowe). Bez notatki Etap 2 musiałby zmyślać szczegóły.

**Mikro-zadanie.** `architektura.md` (Ćw. A+D), `workflows/uc-generator.json` zaimportowany, dummy run zaliczony (Ćw. C).

---

## 6. Cheat box

- 🏗️ **3 etapy = 3 wąskie zadania** — aktorzy / scenariusz / GUI.
- 🏗️ **Każdy etap walidowany** — JSON Schema albo Code node z `throw`.
- 🏗️ **`temperature: 0.2`** — chcemy strukturę, nie poezję.
- 🏗️ **Etap 2/3 dostają oryginał** — żeby nie zmyślały detali.
- 🏗️ **Dummy run** — testuj strukturę przed promptami.

➡️ **Następna lekcja:** [`lekcja-03-multi-step-prompting.md`](./lekcja-03-multi-step-prompting.md) — wypełniamy prompty.
