# M4 · Praca z Claude jako współ-architekt 🧭

> **Po module:** umiesz **prompttować Claude/Sonneta** tak, by generował wartościowe workflow n8n (a nie ogólniki). Czytasz wygenerowany JSON i identyfikujesz problemy w 5 minut. Iteracyjnie poprawiasz przez dialog. Wiesz dokładnie, kiedy zatrzymać Sonneta i poprosić o sesję z Opusem.

## Cel modułu

To jest **meta-moduł**. Nie uczy n8n, uczy **pracy z AI nad n8n**. Tu Twoja filozofia kursu („architekt + AI”) staje się explicite uczonym mięśniem. Po M4 stosujesz ją w M5–M9 w 3 kolejnych mini-projektach + meta-projekcie.

## Wymagania wstępne

- M0–M3 ukończone.
- Działający workflow „M3 Kategoryzator” (lub jego ekwiwalent).
- Konto Claude.ai z subskrypcją Pro (lub dostępem do Sonneta przez inną drogę).

## Diagram modułu

```mermaid
flowchart LR
    A[L4.1 Anatomia prompta<br/>do workflow n8n] --> B[L4.2 Code review<br/>JSON-a workflow]
    B --> C[L4.3 Iteracyjne<br/>poprawki]
    C --> D[L4.4 Eskalacja<br/>Sonnet → Opus]
    D --> E[Checkpoint M4<br/>+ Decision Point]
```

## Lekcje

| # | Lekcja | Czas | Plik |
|---|---|---|---|
| L4.1 | Anatomia dobrego prompta do workflow n8n | 60 min | [`lekcja-01-anatomia-prompta.md`](./lekcja-01-anatomia-prompta.md) |
| L4.2 | Code review JSON-a workflow — checklist 10 punktów | 60 min | [`lekcja-02-code-review-workflow.md`](./lekcja-02-code-review-workflow.md) |
| L4.3 | Iteracyjne poprawki — jak komunikować błędy AI | 60 min | [`lekcja-03-iteracyjne-poprawki.md`](./lekcja-03-iteracyjne-poprawki.md) |
| L4.4 | Eskalacja Sonnet → Opus + Checkpoint M4 + Decision Point | 60 min | [`lekcja-04-eskalacja-sonnet-opus.md`](./lekcja-04-eskalacja-sonnet-opus.md) |

**Łącznie:** ~4 h.

## Materiały modułu

- [`cheat-sheet.md`](./cheat-sheet.md) — ściąga.
- [`biblioteka/`](./biblioteka/) — **10 meta-promptów** do użycia w M5–M9.
- [`checklist-code-review.md`](./checklist-code-review.md) — checklist 10 punktów do każdego workflow.

## Kryteria zaliczenia (Checkpoint M4)

1. ✅ Napisałeś prompt do Claude/Sonneta, który zwrócił **importowalny JSON workflow** rozwiązujący zadane zadanie.
2. ✅ Wykonałeś code review wygenerowanego workflow przez 10-punktową checklistę. **Znalazłeś min. 2 problemy.**
3. ✅ Wprowadziłeś poprawki przez dialog (a nie ręczną edycję JSON), uzyskując satysfakcjonującą wersję.
4. ✅ Masz w `04-architekt-z-claude/biblioteka/` **10 meta-promptów** dostosowanych do Twojego stylu.
5. ✅ Wziąłeś udział w **Decision Point** (L4.4): odpowiedziałeś na 5 pytań o filozofię kursu i ewentualnie poprosiłeś o korekty M5–M9.

Po spełnieniu — `POSTĘP.md` aktualizujemy i przechodzimy do **M5 — Personal Research Assistant**.
