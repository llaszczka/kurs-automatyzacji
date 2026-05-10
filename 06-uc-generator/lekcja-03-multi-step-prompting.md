# L6.3 · Multi-step prompting: aktorzy → scenariusz → GUI

**Czas:** ~90 min · **Wymagania:** L6.2 ukończone (workflow zaimportowany, dummy run zaliczony).

---

## 1. Cel + diagram

**Cel:** napisać 3 system prompty, każdy zwracający **walidowany JSON** zgodny z kontraktem z L6.2. Po lekcji masz: `prompty/01-aktorzy.md`, `prompty/02-scenariusz.md`, `prompty/03-gui.md` + workflow generujący end-to-end pierwszy szkic UC z notatki `01-ecommerce-zwroty.md`.

```mermaid
flowchart LR
    P1[Prompt 1<br/>Aktorzy + cel] --> O1[JSON: aktorzy, cel,<br/>warunki wstępne]
    O1 --> P2[Prompt 2<br/>Scenariusz UC]
    P2 --> O2[JSON: kroki, A, E,<br/>warunki końcowe]
    O2 --> P3[Prompt 3<br/>GUI]
    P3 --> O3[JSON: ekrany,<br/>pola, akcje]
```

---

## 2. Koncepcja

### 2.1 Anatomia system prompta dla strukturyzowanego wyjścia

Każdy z 3 promptów ma tę samą **anatomię** (z M4.1):

```
[ROLA]                — kim jest model w tej rozmowie
[KONTEKST]            — fragment konwencji + co dostaje na wejściu
[ZADANIE]             — wąsko, co ma zrobić (jeden etap)
[KONTRAKT WYJŚCIA]    — pełny JSON Schema (klucze + typy + opisy)
[PRZYKŁAD]            — 1-shot z poprawnym JSON-em
[ANTY-WZORCE]         — czego unikać (z `konwencje-uc.md`)
[INSTRUKCJA WYJŚCIA]  — „Zwróć WYŁĄCZNIE poprawny JSON, bez markdown, bez komentarza."
```

### 2.2 Kluczowe decyzje promptowania

| Decyzja | Wybór dla M6 | Dlaczego |
|---|---|---|
| `temperature` | 0.2 | Strukturyzowany output, niski dryf. |
| `response_format` | `{"type":"json_object"}` | DeepSeek wymusza poprawny JSON. |
| `max_tokens` | 1500 (E1, E3) / 3000 (E2) | E2 (scenariusz) jest najdłuższy. |
| Język outputu | polski (klucze ENG, wartości PL) | Klucze jak w kontrakcie. |
| 1-shot? | tak, krótki | Stabilizuje strukturę bez wzdęcia kontekstu. |

### 2.3 Prompt 1 — Aktorzy + cel (skrót)

```
[ROLA]
Jesteś analitykiem systemowym. Z notatki ze spotkania biznesowego
wyodrębniasz aktorów, cel i warunki wstępne Use Case.

[KONTEKST]
Fragment konwencji `konwencje-uc.md`:
- UC-XXX · [Czasownik + dopełnienie]
- Aktor główny: pojedyncza rola (osoba/system).
- Aktorzy wspierający: 0–3 systemy/role.
- Cel: 1 zdanie biznesowe.
- Warunki wstępne: 1–4 fakty, które MUSZĄ być prawdą przed startem.
- Wyzwalacz: zdarzenie inicjujące.

[ZADANIE]
Z poniższej notatki wyodrębnij JEDEN główny Use Case.
Zignoruj inne procesy poboczne wspomniane na marginesie.

[KONTRAKT WYJŚCIA]
{
  "uc_id": string (zawsze "UC-XXX", X wybierz losowo z 001..999),
  "nazwa": string (czasownik + dopełnienie, max 60 znaków),
  "aktor_glowny": string,
  "aktorzy_wspierajacy": string[] (0..3),
  "cel": string (1 zdanie, max 200 znaków),
  "warunki_wstepne": string[] (1..4),
  "wyzwalacz": string
}

[PRZYKŁAD]
Notatka: "Pracownik chce wziąć urlop. Wniosek idzie do szefa. Szef akceptuje."
Wyjście:
{"uc_id":"UC-042","nazwa":"Złóż wniosek urlopowy","aktor_glowny":"Pracownik",
 "aktorzy_wspierajacy":["Manager","System HR"],"cel":"Pracownik składa wniosek
 urlopowy do akceptacji przełożonego.","warunki_wstepne":["Pracownik zalogowany",
 "Saldo urlopowe > 0"],"wyzwalacz":"Pracownik klika 'Nowy wniosek'"}

[ANTY-WZORCE]
- Nazwa rzeczownikowa („System urlopowy") — ZAWSZE czasownik.
- Aktor główny zbiorowy („Użytkownicy") — ZAWSZE pojedyncza rola.
- Cel typu „Obsługuje proces X" — ZAWSZE biznesowy, mierzalny.

[INSTRUKCJA WYJŚCIA]
Zwróć WYŁĄCZNIE poprawny JSON. Bez markdown, bez komentarzy, bez tekstu wstępnego.
```

### 2.4 Prompt 2 — Scenariusz (skrót koncepcyjny)

Wejście: output etapu 1 + oryginalna notatka.

Kontrakt:
```json
{
  "scenariusz_glowny": [{"krok": 1, "strona": "aktor|system", "tekst": "..."}],
  "alternatywne": [{"id": "A1", "od_kroku": 3, "tekst": "..."}],
  "wyjatki": [{"id": "E1", "od_kroku": 2, "tekst": "..."}],
  "warunki_koncowe": ["..."]
}
```

Reguły z `konwencje-uc.md` w prompcie:
- 5–12 kroków, naprzemiennie aktor/system.
- Min. 2 alternatywne, min. 2 wyjątki.
- Każdy krok = 1 zdanie, czas teraźniejszy.

### 2.5 Prompt 3 — GUI (skrót koncepcyjny)

Wejście: output 1 + 2.

Kontrakt:
```json
{
  "ekrany": [{
    "nazwa": "...",
    "cel": "...",
    "wejscie": "...",
    "wyjscie": "...",
    "pola": [{"etykieta":"...","typ":"text|date|select|checkbox|number","walidacja":"...","obowiazkowe":true,"domyslne":null}],
    "akcje": [{"etykieta":"...","wariant":"primary|secondary|destructive","efekt":"..."}],
    "komunikaty": [{"warunek":"...","tekst":"...","typ":"info|warn|error"}]
  }]
}
```

Reguły:
- 1–3 ekrany na UC (więcej → split do osobnego UC).
- Każde pole walidowane MUSI mieć komunikat błędu.
- Min. 1 akcja primary, 1 secondary (anuluj/wstecz).

### 2.6 Przekazywanie kontekstu między etapami

W n8n, w HTTP Request etapu N, body buduje się z poprzednich nodów. Wzór dla etapu 2:

```json
{
  "model": "deepseek-chat",
  "temperature": 0.2,
  "max_tokens": 3000,
  "response_format": {"type": "json_object"},
  "messages": [
    {"role": "system", "content": "<<system_etap_2>>"},
    {"role": "user", "content": "Etap 1 output:\n{{ JSON.stringify($node['validate-etap-1'].json) }}\n\nOryginalna notatka:\n{{ $node['Read Binary File'].json.data }}"}
  ]
}
```

**Uwaga:** `JSON.stringify` w expression — bez tego dostaniesz `[object Object]`.

---

## 3. Tryb architekta

### 3.1 Generowanie pełnego prompta 1 — pętla z Claude

Krok-po-kroku:

1. **Prompt do Claude:** „Wygeneruj system prompt do DeepSeek Etapu 1 wg anatomii z M4.1, na bazie szkicu poniżej + `konwencje-uc.md` (wklejone)." Wklej szkic z 2.3.
2. Claude zwróci pełny prompt. **Czytasz go całego** — szukasz:
   - Czy nie ma halucynacji konwencji, których nie ma w `konwencje-uc.md`?
   - Czy `[INSTRUKCJA WYJŚCIA]` jest jednoznaczna?
   - Czy 1-shot przykład trzyma kontrakt?
3. Zapisz jako `prompty/01-aktorzy.md`.
4. Powtórz dla Etapu 2 i 3.

### 3.2 Iteracyjne poprawki (M4.3)

Pierwszy run rzadko działa. Typowe poprawki:

| Symptom | Poprawka |
|---|---|
| DeepSeek zwraca markdown ```json...``` zamiast czystego JSON | Wzmocnij `[INSTRUKCJA WYJŚCIA]`: „Bez znaczników kodu". |
| Klucze po angielsku | „Klucze JSON DOKŁADNIE jak w kontrakcie powyżej. Wartości po polsku." |
| Brak alternatywnych | „MIN. 2 elementy w `alternatywne`. Jeśli notatka ich nie sugeruje — wymyśl realistyczne." |
| Wartości puste/null tam, gdzie nie powinno | Doprecyzuj typy w kontrakcie, dodaj „Nie zwracaj null. Zwróć pustą tablicę." |

---

## 4. Hands-on

### Ćwiczenie A — Wygeneruj 3 prompty
1. Wykonaj 3.1 dla wszystkich 3 etapów.
2. Zapisz w `prompty/01-aktorzy.md`, `prompty/02-scenariusz.md`, `prompty/03-gui.md`.
3. Ostatnia linia każdego pliku: `version: 1.0`, `last-updated: <data>` (po każdej iteracji bumpuj).

### Ćwiczenie B — Wstaw prompty do workflow
1. Otwórz `uc-generator.json` w n8n.
2. W każdym nodzie HTTP Request etapu N podstaw `<<system_etap_N>>` treścią z odpowiedniego pliku `prompty/0N-*.md`.
3. Zapisz workflow.

### Ćwiczenie C — End-to-end na notatce 1
1. Manual Trigger → Read Binary File: ścieżka `notatki-syntetyczne/01-ecommerce-zwroty.md`.
2. Execute. Sprawdź per node:
   - Etap 1: czy są wszystkie 7 kluczy?
   - Etap 2: czy `scenariusz_glowny` ma 5–12 kroków, czy strony naprzemienne?
   - Etap 3: czy każdy ekran ma min. 1 pole + min. 2 akcje?
3. Jeśli jakikolwiek walidator się rzuca → iteracja 3.2.

### Ćwiczenie D — Porównanie z ręcznym UC (z L6.1)
1. Otwórz `notatki-syntetyczne/01-rezultat-rece.md` (Twój ręczny szkic z L6.1).
2. Otwórz output workflow.
3. W `notatki.md` zapisz **3 różnice na korzyść Twojego ręcznego** i **3 różnice na korzyść LLM**.
4. **Wniosek:** czy LLM trafia w „95% jakości eksperta przy 5% czasu"? To jest decyzja architekta — czy szkic LLM jest bazą do edycji (tak — używamy), czy szumem (nie — wracamy do iteracji promptów).

---

## 5. Checkpoint

**Pytanie 1.** Dlaczego `response_format: {"type":"json_object"}` + jeszcze instrukcja wyjścia w prompcie? Jedno wystarczy.

> _Odpowiedź:_ Defense in depth. `response_format` to gwarancja składni JSON, ale nie struktury. Instrukcja w prompcie + 1-shot zapewnia, że JSON ma OCZEKIWANE klucze, nie losowe.

**Pytanie 2.** Etap 2 dostaje na wejściu JSON Etapu 1 + notatkę. Co się stanie, jeśli pominiesz notatkę?

> _Odpowiedź:_ Model będzie miał tylko abstrakty (cel, aktorzy, warunki). Scenariusz wyjdzie generyczny, oderwany od specyfiki branży z notatki. Cytaty biznesu i sytuacje brzegowe wyparują.

**Pytanie 3.** Jaka jest różnica między „prompt nie działa" a „prompt działa, ale wynik słaby"?

> _Odpowiedź:_ „Nie działa" = walidator JSON się rzuca, struktura zła → iteruj prompt. „Wynik słaby" = struktura ok, ale treść anty-wzorcowa → wzbogać `[ANTY-WZORCE]` i `[KONTEKST]` o konkretne reguły z `konwencje-uc.md`.

**Pytanie 4.** Po co `version: 1.0` na końcu każdego prompta?

> _Odpowiedź:_ Bo prompty będziesz iterował 3–10 razy. Bez wersjonowania nie wiesz, czy bug jest w workflow, czy w prompcie z prehistorii. Kiedy bumpujesz, dopisuj 1-linijkową notatkę w pliku promptu, co zmieniłeś.

**Mikro-zadanie.** 3 prompty w `prompty/`, workflow generuje end-to-end na notatce 1, porównanie z ręcznym w `notatki.md`.

---

## 6. Cheat box

- 🎯 **Anatomia prompta** — Rola / Kontekst / Zadanie / Kontrakt / Przykład / Anty-wzorce / Instrukcja wyjścia.
- 🎯 **`response_format: json_object`** — gwarancja składni; instrukcja w prompcie — gwarancja kluczy.
- 🎯 **Etap N+1 dostaje N + oryginał** — bez oryginału scenariusz robi się generyczny.
- 🎯 **Wersjonuj prompty** — bez `version:` ginie ślad iteracji.
- 🎯 **Decyzja architekta** — czy „95% jakości / 5% czasu" jest akceptowalne? Jeśli nie — iteruj.

➡️ **Następna lekcja:** [`lekcja-04-wyjscie-docs-mermaid.md`](./lekcja-04-wyjscie-docs-mermaid.md) — Google Docs + Mermaid + Markdown.
