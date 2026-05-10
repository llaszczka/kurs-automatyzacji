# L3.3 · Prompty: system vs user, temperatura, max_tokens

**Czas:** ~75 min · **Wymagania:** L3.1, L3.2 ukończone.

---

## 1. Cel + diagram

**Cel:** opanować pisanie promptów na poziomie **automatyzacji** (a nie czatu). Po lekcji wiesz, jak zaprojektować `system` + `user` prompt, dobrać `temperature` i `max_tokens`, i kiedy potrzebujesz „few-shot examples”.

```mermaid
flowchart LR
    SYS[System prompt<br/>rola, format, ograniczenia<br/>= cache hit] --> CALL[DeepSeek API]
    USER[User prompt<br/>konkretne dane<br/>= zmienne] --> CALL
    PARAMS[Parametry:<br/>temperature, max_tokens] --> CALL
    CALL --> OUT[Odpowiedź]
```

---

## 2. Koncepcja

### 2.1 System vs user — separacja stałego i zmiennego

**Reguła kciuka:** wszystko, co stałe między wywołaniami → **system**. Wszystko, co zmienne (dane konkretnego itemu) → **user**.

**Konsekwencje:**
1. **Cache hit** — system prompt jest cache'owany przy DeepSeek (75% taniej od 2. wywołania).
2. **Czytelność** — szybko widzisz, gdzie jest „logika” promptu, a gdzie „dane”.
3. **Testowalność** — modyfikujesz system raz, testujesz na różnych userach.

**Przykład:**

System (stały):
```
Jesteś klasyfikatorem treści. Otrzymujesz tekst i zwracasz JSON
o schemacie:
{ "kategoria": "tech" | "biznes" | "kultura" | "inne",
  "confidence": 0.0-1.0,
  "uzasadnienie": "krótko, max 1 zdanie" }
Nie pisz nic poza JSON.
```

User (zmienny):
```
Tekst: {{ $json.tresc }}
```

### 2.2 Anatomia dobrego system promptu

5 elementów, w tej kolejności:

1. **Rola.** „Jesteś X.”
2. **Cel.** „Twoim zadaniem jest Y.”
3. **Format wyjścia.** „Zwracasz Z (np. JSON o strukturze...).”
4. **Ograniczenia.** „Nie wykraczasz poza X. Pomijaj Y. Nie tłumacz, dlaczego.”
5. **Tone.** „Odpowiadasz po polsku, krótko, bez emoji.”

**Anty-wzorzec:** „Zachowaj się jak ekspert i odpowiedz najlepiej jak potrafisz.” → bez konkretu, model improwizuje.

### 2.3 Temperatura — kalibracja determinizmu

| Temperatura | Charakterystyka | Kiedy stosować |
|---|---|---|
| **0.0–0.2** | Bardzo deterministyczna, powtarzalna | Klasyfikacja, ekstrakcja, walidacja, structured output |
| **0.3–0.5** | Lekko zmienna, zachowuje styl | Streszczenia, parafrazy, prosty content |
| **0.7–1.0** | Kreatywna | Twórczy content, brainstorming, hasła reklamowe |
| **1.5+** | Chaotyczna | Eksperymenty (rzadko praktyczne) |

**Reguła:** w automatyzacji **prawie zawsze 0.0–0.3**. Wyższa temperatura = niedeterministyczne wyjście = problem dla parserów.

### 2.4 max_tokens — limit, nie rekomendacja

`max_tokens` to **maksimum**, nie cel. Model pisze tyle, ile potrzebuje (do tego limitu).

**Przeszacowanie kosztuje 0**: jeśli model napisze 50 tokenów przy `max_tokens=2000`, płacisz za 50, nie 2000.

**Niedoszacowanie kosztuje wiele**: model urywa odpowiedź, JSON jest niekompletny, parser pada.

**Heurystyka:**
- Klasyfikacja (krótka odpowiedź): 200–500.
- Streszczenia: 500–1500.
- Generacja długich tekstów: 2000–4000.
- Reasoning: 4000+.

### 2.5 Few-shot examples — gdy prompt nie wystarczy

Czasem prompt + opis nie produkują tego, co chcesz. Wtedy **dodaj 2-3 przykłady „input → output”** w system prompcie.

```
System:
Klasyfikuj maile jako spam/notspam. Zwracaj JSON {is_spam: bool, conf: 0-1}.

Przykłady:
Input: "Wygraj iPhone! Kliknij teraz..."
Output: {"is_spam": true, "conf": 0.95}

Input: "Cześć, czy możemy spotkać się o 15?"
Output: {"is_spam": false, "conf": 0.98}
```

**Zysk:** model „rozumie” zadanie z przykładów. **Koszt:** dłuższy system prompt (ale cache hit od 2. wywołania amortyzuje).

### 2.6 Anty-wzorce promptu (z M1.4 + nowe)

| Anty-wzorzec | Naprawa |
|---|---|
| **Prompt zwraca prozę dla automatyzacji** | Wymuszaj JSON + schemat. |
| **Mieszasz zmienne w system promptcie** | Zmienne → user. System bez zmiennych. |
| **Temperatura 1.0 dla klasyfikacji** | 0.0–0.2. |
| **Brak ograniczeń („Nie pisz nic poza JSON”)** | Zawsze dorzuć. |
| **Niedoszacowany max_tokens** | Lepiej za dużo niż za mało. |

---

## 3. Tryb architekta

**Co tu robi Claude:** świetny ko-projektant promptów.

Prompt do refinement:
```
Mam taki system prompt:
[wklej]

I taki user prompt:
[wklej].

Zadanie: [opis 2-3 zdania].

1. Czy system prompt jest dobrze ułożony (rola/cel/format/ograniczenia/tone)?
2. Co jeszcze byś dodał, co usunął?
3. Czy temperature [X] jest sensowne dla zadania?
4. Czy max_tokens [Y] wystarczy?
5. Daj poprawioną wersję obu promptów.
```

**Co decydujesz Ty:**
- **Długość system promptu** — Claude nadmiarowy. Ucinaj 30%, działa równie dobrze i taniej.
- **Edge cases** — czy poprosić o przewidzenie typowych „dziwnych” inputów.

---

## 4. Hands-on

### Ćwiczenie A — Anatomia 5 punktów

Weź workflow „DeepSeek Hello” z L3.2. Przeprojektuj system prompt zgodnie z 5-punktową anatomią. Cel: model ma zawsze zwracać dokładnie 3 zalety automatyzacji w formie listy z myślnikami, po polsku, krótko.

**Twój nowy system prompt** (wpisz w Set node):
```
Jesteś asystentem mentorskim odpowiadającym na pytania o automatyzację.

Twoim zadaniem jest udzielić zwięzłej, konkretnej odpowiedzi.

Format wyjścia:
- Zawsze odpowiedź w postaci listy z myślnikami.
- Maksymalnie 3 punkty.
- Każdy punkt = 1 krótkie zdanie (max 15 słów).

Ograniczenia:
- Nie wstawiaj wstępów ani podsumowań.
- Nie używaj emoji.
- Odpowiadasz wyłącznie po polsku.
```

User prompt: `={{ $json.prompt_user }}`.

Execute. Sprawdź determinizm — uruchom 5×, każda odpowiedź **podobna**?

### Ćwiczenie B — Eksperyment z temperaturą

Ten sam workflow, zmieniaj `temperature`:
- 0.0 → 5×.
- 0.7 → 5×.

Porównaj różnice w treści odpowiedzi. **Wniosek do notatek:** dla klasyfikacji/zwięzłych odpowiedzi 0.0 wystarcza.

### Ćwiczenie C — Few-shot dla kategorii branżowej

Zmień zadanie na: „Zaklasyfikuj wpis na blogu IT do kategorii: dev / devops / security / ai / inne.”

System prompt z few-shot:
```
Jesteś klasyfikatorem wpisów blogowych z branży IT.
Otrzymujesz tytuł i ewentualnie krótki opis wpisu.
Zwracasz JEDNO słowo: dev | devops | security | ai | inne.

Przykłady:
Tytuł: "10 wzorców React do zapamiętania"
Odpowiedź: dev

Tytuł: "Konfiguracja Kubernetesa od zera"
Odpowiedź: devops

Tytuł: "Atak supply chain w npm — co się stało"
Odpowiedź: security

Tytuł: "Fine-tuning LLaMy na własnych danych"
Odpowiedź: ai
```

User prompt: `=Tytuł: {{ $json.tytul }}`.

Set z polem `tytul` = `=Pierwsze testy DeepSeek API w n8n`.

Execute. Spodziewany wynik: `ai` (lub `dev`).

---

## 5. Checkpoint

**Pytanie 1.** Co stałego, a co zmiennego w prompcie idzie do `system` vs `user`?

> _Odpowiedź:_ System: rola, cel, format wyjścia, ograniczenia, tone, few-shot przykłady. User: konkretne dane do przetworzenia (treść maila, tytuł wpisu, transkrypcja itp.).

**Pytanie 2.** Klasyfikujesz spam. Jaką temperatura ustawisz?

> _Odpowiedź:_ **0.0–0.2**. Klasyfikacja wymaga determinizmu. Dla tego samego inputu chcesz tej samej etykiety za każdym razem.

**Pytanie 3.** Workflow co dzień klasyfikuje 100 maili z tym samym system promptem (200 tokenów). Cache działa, czy nie?

> _Odpowiedź:_ Działa. Pierwsze wywołanie dnia nadpisuje cache (200 tok × $0.27/mln). Pozostałe 99 wywołań korzysta z cache (200 tok × $0.07/mln). **Oszczędność ~74%** na system promptcie.

**Pytanie 4.** Twój prompt zwraca odpowiedzi dłuższe niż chcesz. Co poprawiasz?

> _Odpowiedź:_ Dorzucasz w system promptcie konkretne ograniczenie: „maksymalnie X znaków / Y zdań / Z punktów”. Plus dorzucasz przykład krótkiej odpowiedzi w few-shot.

**Mikro-zadanie.** Stwórz nowy workflow „DeepSeek Few-Shot” na podstawie ćwiczenia C. Zapisz jako `03-deepseek/workflows/few-shot-classifier.json`. Wykonaj 3 inputy (różne tytuły) i wynik wpisz do `notatki.md`.

---

## 6. Cheat box

- 📜 **5 elementów system promptu:** rola, cel, format, ograniczenia, tone.
- 📜 **Stałe → system. Zmienne → user.** (bo cache).
- 🌡️ **Temperatura w automatyzacji:** 0.0–0.3. Wyżej tylko dla kreatywnego contentu.
- 🪙 **max_tokens** = limit, nie cel. Płacisz za faktyczne, nie maksymalne.
- 🎯 **Few-shot** (2-3 przykłady) = ratowanie sytuacji, gdy prompt teoretyczny nie działa.
- ❌ **Najczęstsze błędy:** prozą zamiast JSON, zmienne w system, zbyt wysoka temperatura.

➡️ **Następna lekcja:** [`lekcja-04-structured-output.md`](./lekcja-04-structured-output.md) — JSON ze schematem.
