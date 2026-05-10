# M4 Cheat Sheet — Praca z Claude jako współ-architekt

## 7 elementów dobrego prompta (L4.1)

1. **Kontekst projektu** — stack, środowisko, cele.
2. **Konkretne zadanie** — 3–7 punktów, co ma robić workflow.
3. **Wymagania techniczne** — nodes, error handling, sekrety, retry.
4. **Format wyjścia** — A) diagram, B) JSON, C) tabela nodów, D) pytania.
5. **Przykłady** — input/output dla najmniej oczywistych części.
6. **Anty-wzorce** — czego nie robić (Code zamiast Set, sekrety w polach).
7. **Kryteria akceptacji** — jak ocenisz, że gotowe.

## Dwa style prompta (L4.1)

- **Styl A** — pełny brief (5-10 min pisania, 1 iteracja). Gdy specyfikacja jasna.
- **Styl B** — konwersacyjny. Gdy eksplorujesz, brainstorming.

Mix: zaczynasz B, kończysz A.

## 10-punktowa checklist code review (L4.2)

1. Trigger pasuje do scenariusza
2. Brak niejawnych pętli
3. Error handling
4. Sekrety w Credentials, nie w polach
5. Ekspresje czyste (`=`, poprawne `$node["X"]`)
6. Nazwy nodów czytelne
7. Idempotencja na operacjach z efektem
8. Kontrola kosztów (LLM)
9. Dokumentacja w nodach (Note 💬)
10. Wykonalność z darmowymi zasobami

**Próg:** 9–10/10 → test. 6–8 → iteracja. < 6 → rewrite.

## Iteracyjne poprawki (L4.3)

**3 elementy feedbacku:**
1. Konkretny punkt z auditu (numer + co źle).
2. Pożądany efekt (nie „popraw").
3. Wymuszony format odpowiedzi.

**Reguły:**
- Maks 2 iteracje. Trzecia = rewrite albo eskalacja.
- ≤ 4 problemy → all-at-once. > 4 → po jednym (lub rewrite).
- Iteracja w tym samym wątku, nie w nowej rozmowie.
- Błąd z n8n: 4 elementy (komunikat + JSON + środowisko + pytanie).

## 5 sygnałów eskalacji do Opusa (L4.4)

1. Po 2 iteracjach Sonnet wciąż < 9/10.
2. Sprzeczne wymagania (konflikt projektowy).
3. Wykraczanie poza zakres modułu.
4. Konflikt z Twoją filozofią uczenia.
5. Decyzje na poziomie kursu, nie lekcji.

**Brief eskalacji — 5 elementów:** kontekst kursu / problem / co próbowałeś / **pytanie strategiczne** / format odpowiedzi.

**Opus 1–3× na moduł.** Nie codziennie.

## Anty-wzorce promptowania

- ❌ „Zrób mi workflow który..." (zbyt ogólne)
- ❌ „Najlepszy workflow do X" (subiektywne)
- ❌ „Popraw to" (bez wskazania co)
- ❌ „A teraz zrób lepiej" (vs co?)
- ❌ Iteracja w nowej rozmowie (Claude zapomina kontekst)
- ❌ Eskalacja z pytaniem taktycznym („daj działający X") — taktyka to robota Sonneta

## Sygnały alarmowe w wygenerowanym workflow

- Placeholdery `"YOUR_API_KEY_HERE"` w polu (zamiast Credentials).
- Ekspresje bez `=` na początku.
- Brak Notes na nodach nietrywialnych.
- `typeVersion` przestarzały.
- Ten sam node 3× ten sam, gdy wystarczy 1 z iteracją po liście.

## Skrót decyzyjny

| Sytuacja | Co robisz |
|---|---|
| Workflow jeszcze nie istnieje, masz pomysł | Prompt Styl A do Sonneta (7 elementów) |
| Workflow istnieje, audit 9–10/10 | Test |
| Workflow istnieje, audit 6–8/10 | Iteracja z Sonnetem (1×, max 2×) |
| Workflow istnieje, audit < 6/10 | Rewrite (nowy prompt, inne podejście) |
| Po 2 iteracjach < 9/10 | Eskalacja do Opusa |
| Sprzeczne wymagania | Eskalacja do Opusa |
| Decyzja „czy w ogóle robić to" | Eskalacja do Opusa |

## Pliki w bibliotece (`biblioteka/`)

- `szablon-prompta.md` — master template (7 elementów).
- `generuj-workflow-od-zera.md` — pełna generacja workflow.
- `audit-workflow.md` — Claude jako auditor (sanity check).
- `szablon-iteracji.md` — feedback po audicie.
- `dodaj-error-handling.md` — retrofit error handling.
- `refaktoruj-workflow.md` — refactoring czytelności.
- `wyjasnij-jsona.md` — eksplikacja cudzego workflow.
- `prompt-do-deepseek.md` — meta-prompt do generowania promptów do M3-style HTTP node.
- `dodaj-monitoring.md` — dorzucenie token usage / kosztu.
- `szablon-eskalacji.md` — brief do Opusa.
