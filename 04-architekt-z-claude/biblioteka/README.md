# Biblioteka 10 meta-promptów do pracy z Claude/Sonnetem

> Reużywalne szablony promptów do generowania, ocenia i poprawiania workflow n8n.
> Każdy = `## Cel`, `## Kiedy używać`, `## Prompt do skopiowania`, `## Wskazówki`.
>
> **Jak używać:** kopiuj prompt, podstaw zmienne `{{...}}`, wklej do Claude/Sonneta.

## Lista

### Generowanie i wsparcie projektu
- [`szablon-prompta.md`](./szablon-prompta.md) — master template (7 elementów). Punkt wyjścia.
- [`generuj-workflow-od-zera.md`](./generuj-workflow-od-zera.md) — pełna generacja nowego workflow.
- [`prompt-do-deepseek.md`](./prompt-do-deepseek.md) — meta-prompt do generowania **system promptu** dla nodów HTTP DeepSeek.

### Ocena
- [`audit-workflow.md`](./audit-workflow.md) — Claude jako auditor (10-punktowa checklist + sanity check).
- [`wyjasnij-jsona.md`](./wyjasnij-jsona.md) — eksplikacja cudzego / starego workflow.

### Poprawa
- [`szablon-iteracji.md`](./szablon-iteracji.md) — feedback po audicie (3 elementy).
- [`dodaj-error-handling.md`](./dodaj-error-handling.md) — retrofit Retry / Error Trigger / walidacja.
- [`dodaj-monitoring.md`](./dodaj-monitoring.md) — dorzucenie logowania tokens + kosztu.
- [`refaktoruj-workflow.md`](./refaktoruj-workflow.md) — czytelność (nazwy, Notes, struktura).

### Eskalacja
- [`szablon-eskalacji.md`](./szablon-eskalacji.md) — brief do Opusa (5 elementów).

## Konwencja zmiennych

- `{{KONTEKST}}` — Twój stały blok (stack, profil, środowisko). Skopiuj raz z `szablon-prompta.md`.
- `{{ZADANIE}}` — co konkretnie ma robić workflow.
- `{{JSON}}` — wklej cały JSON workflow (z eksportu n8n).
- `{{AUDIT}}` — wklej Twoje oceny z `checklist-code-review.md`.
- `{{BLAD}}` — literalny komunikat błędu z n8n.
- `{{...}}` — zmienne specyficzne dla danego prompta.
