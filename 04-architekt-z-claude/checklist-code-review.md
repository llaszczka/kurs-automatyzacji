# Checklist code review workflow n8n — 10 punktów

> Skopiuj ten plik / wklej do notatek przy każdym nowym workflow. Pełne wyjaśnienia każdego punktu w `lekcja-02-code-review-workflow.md`.

**Workflow:** _(nazwa)_
**Data auditu:** _(YYYY-MM-DD)_
**Źródło:** _(Claude / własny / cudzy)_

---

## Skala oceny

- ✅ — punkt spełniony.
- ⚠️ — wymaga drobnej poprawki, nie blokuje testu.
- ❌ — krytyczne, wymaga rewrite lub iteracji z Claude.

## Lista

- [ ] **1. Trigger pasuje do scenariusza** — Schedule / Webhook / Manual zgodne z intencją.
- [ ] **2. Brak niejawnych pętli** — listy N itemów nie wpadają w drogi node bez Limit/Filter/Aggregate.
- [ ] **3. Error handling** — Retry on Fail dla HTTP; opcjonalnie Error Trigger + alert.
- [ ] **4. Sekrety w Credentials** — żadnych `sk-...`, `Bearer ...`, haseł w polach noda.
- [ ] **5. Ekspresje czyste** — `=` na początku, poprawne `$node["X"]`, brak literówek w nazwach.
- [ ] **6. Nazwy nodów czytelne** — opisowe, mówią co node robi (nie „HTTP Request 3”).
- [ ] **7. Idempotencja na operacjach z efektem** — Sheets Append / Gmail Send mają deduplikację, gdy potrzebna.
- [ ] **8. Kontrola kosztów (LLM)** — limit itemów przed LLM; logowanie tokens; cache hit przez stały system prompt.
- [ ] **9. Dokumentacja w nodach** — Note (💬) na każdym nietrywialnym nodzie.
- [ ] **10. Wykonalność z darmowymi zasobami** — bez płatnych integracji nieujętych w budżecie, bez self-host przed M8.

## Wynik

**Ocena:** _ / 10

**Decyzja:**
- 9–10 → test.
- 6–8 → iteracja (L4.3).
- < 6 → pełen rewrite (nowy prompt z innym podejściem, ewentualnie eskalacja do Opusa, L4.4).

## Notatki z auditu

_(Wypełnij — co konkretnie wymaga poprawki, co rzuciło się w oczy.)_
