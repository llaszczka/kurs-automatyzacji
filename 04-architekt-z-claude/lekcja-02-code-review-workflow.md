# L4.2 · Code review JSON-a workflow — checklist 10 punktów

**Czas:** ~60 min · **Wymagania:** L4.1 ukończona.

---

## 1. Cel + diagram

**Cel:** systematycznie ocenić workflow wygenerowany przez Claude (lub własny). 10-punktowa checklist do każdego nowego workflow przed pierwszym Execute.

```mermaid
flowchart LR
    JSON[Wygenerowany workflow] --> CL[10-punktowa checklist]
    CL --> SCORE{Ocena}
    SCORE -->|9-10/10| READY[Gotowe do testu]
    SCORE -->|6-8/10| FIX[Poprawki — L4.3]
    SCORE -->|< 6/10| REWRITE[Pełen rewrite]
```

---

## 2. 10-punktowa checklist

> Pełna wersja w pliku [`checklist-code-review.md`](./checklist-code-review.md). Tu rozszerzone wyjaśnienie każdego punktu.

### Punkt 1 — Trigger pasuje do scenariusza

**Pytanie:** czy trigger jest właściwego typu?
- Cykliczne zadanie → Schedule.
- Reakcja na zdarzenie zewnętrzne → Webhook lub poll trigger.
- Test/demo → Manual.

**Częsta wpadka Claude'a:** webhook tam, gdzie powinien być Cron. Lub odwrotnie. Sprawdź.

### Punkt 2 — Brak niejawnych pętli

**Pytanie:** czy któryś node dostanie listę N itemów, na której **nieintencjonalnie** wykona się N razy?

Klasyczny case: RSS Read zwraca 20 itemów, dalej HTTP DeepSeek = 20 wywołań API. Czy chcesz 20, czy 1 (z agregatem)?

**Sprawdź:** Limit / Filter / Aggregate przed nodem kosztownym?

### Punkt 3 — Error handling

**Pytanie:** co stanie się, gdy:
- HTTP padnie? (Retry on Fail powinien być ON.)
- LLM zwróci nie-JSON? (Walidator Code powinien być.)
- Webhook duplikat? (Klucz idempotencji w bazie.)

**Minimum:** Retry on Fail dla HTTP. **Optimum:** + Error Trigger + alert na Telegram.

### Punkt 4 — Sekrety w Credentials, nie w polach

**Pytanie:** czy któryś node ma `sk-...`, `Bearer ...`, hasło w polu URL/Header/Body, zamiast referencji do Credentials?

**Anty-wzorzec AW3 z M1.** Najczęstsza wpadka Claude'a: wpisuje placeholder `"YOUR_API_KEY_HERE"` w polu — **dosypujesz Credentials, nie wartość w polu.**

### Punkt 5 — Ekspresje czyste

**Pytanie:** czy ekspresje:
- Zaczynają się od `=`?
- Mają poprawne nazwy nodów w `$node["X"]`?
- Nie używają kropki dla pól z myślnikiem?

**Test:** kliknij każde pole z `{{ }}` w UI — n8n inline-preview pokaże, czy jest błąd.

### Punkt 6 — Nazwy nodów czytelne

**Pytanie:** czy nazwy mówią, co node robi?

❌ „HTTP Request”, „HTTP Request 1”, „Code”, „Set”
✅ „HTTP - DeepSeek classify”, „Set - Parametry promptu”, „Code - Walidator JSON”

**Konsekwencja czytelnego nazewnictwa:** ekspresje cross-node (`$node["X"]`) są zrozumiałe, debug łatwiejszy.

### Punkt 7 — Idempotencja na operacjach z efektem

**Pytanie:** czy operacje **modyfikujące zewnętrzny stan** (Telegram, Sheets, Gmail) są **idempotentne**?

- Telegram nieidempotentny domyślnie. **Akceptujemy** dla powiadomień.
- Sheets Append nieidempotentne. **Dla maili odpowiedzi** — wymaga deduplikacji (lookup po ID).

### Punkt 8 — Kontrola kosztów (gdy LLM w grze)

**Pytanie:** ile będzie kosztować workflow uruchomiony 1× vs 100× vs 1000×?

Claude często **nie myśli o tym**. Ty musisz:
- Limit itemów przed LLM (Aggregate / Limit / Filter).
- Logowanie tokens (Sheets z M3.5).
- Cache hit przez stały system prompt.

### Punkt 9 — Dokumentacja w nodach

**Pytanie:** czy każdy nietrywialny node ma **Note** (dymek 💬)?

**Konsekwencja:** za miesiąc, gdy wrócisz do workflow, rozumiesz w 3 minuty zamiast w 30.

**Anty-wzorzec AW8 z M1.**

### Punkt 10 — Wykonalność z darmowymi zasobami

**Pytanie:** czy workflow nie wymaga:
- Płatnych integracji nieujętych w budżecie.
- Self-host przed M8 (T630).
- API z limitami niespasowanymi do skali.

Jeśli tak — **przeprojektuj** lub odłóż na po-kursie.

---

## 3. Hands-on

### Ćwiczenie A — Audit przykładu z L4.1

Weź workflow „pogoda 3 miast” wygenerowany w L4.1.B. Przejdź przez 10-punktową checklist. Każdy punkt:
- ✅ OK.
- ⚠️ Wymaga poprawki.
- ❌ Krytyczne, wymaga rewrite.

**Zapisz wynik** w `notatki.md`:
```
## Audit: pogoda 3 miasta
1. Trigger: ✅ Schedule, OK.
2. Niejawne pętle: ⚠️ HTTP wywoła się 3× — to OK, ale udokumentowane?
3. Error handling: ⚠️ brak retry on fail.
...
```

### Ćwiczenie B — Audit „M3 Kategoryzator”

Twój własny workflow z M3.5 — przejdź przez tę samą checklistę. Zwróć uwagę: **w trakcie projektowania** już zadbałeś o większość punktów. Świadomość projektowa rośnie.

### Ćwiczenie C — Audit cudzego workflow

W internecie znajdź jakiś workflow n8n (np. https://n8n.io/workflows/). Pobierz JSON, importuj. Przejdź checklistę. **Zapisz w notatkach** 3 rzeczy, które byś zrobił inaczej.

---

## 4. Tryb architekta

W tej lekcji rola Claude'a się **odwraca**: Ty oceniasz Claude'a.

Prompt do walidacji własnego auditu:
```
Oto workflow [paste JSON].
Oto mój audit przez 10-punktową checklistę:
[wklej Twoje oceny]

Sprawdź mój audit:
1. Czy moje oceny są spójne?
2. Czy przeoczyłem coś istotnego?
3. Czy któraś moja ocena jest zbyt surowa lub zbyt łagodna?
```

Claude jest dobry w „sanity check” — ale nie zastępuje Twojego osądu.

---

## 5. Checkpoint

**Pytanie 1.** Workflow ma `"Authorization": "Bearer sk-abc123"` w nagłówku HTTP. Co źle?

> _Odpowiedź:_ Punkt 4 — sekret w polu, a powinien być w Credentials. Klucz wycieknie przy commicie.

**Pytanie 2.** Workflow z RSS (20 wpisów) → DeepSeek → Telegram nie ma żadnego limitu. Ile wywołań DeepSeek, ile Telegramów?

> _Odpowiedź:_ 20 / 20. Punkt 2 (niejawna pętla) i punkt 8 (koszty). Dorzuć Filter (np. tylko z dziś) lub Limit, lub Aggregate (1 wywołanie z 20 itemami w jednym promptcie).

**Pytanie 3.** Audit zwraca 5/10. Co robisz?

> _Odpowiedź:_ Iteracja z Claude (L4.3) — komunikujesz konkretne braki, prosisz o poprawioną wersję. Jeśli po 2 iteracjach wciąż 5/10 → pełen rewrite z innym podejściem.

**Pytanie 4.** Wszystkie 10 punktów ✅. Czy workflow jest gotowy do produkcji?

> _Odpowiedź:_ **Nie automatycznie.** Checklist eliminuje **typowe** problemy. Realny test = uruchomienie w środowisku zbliżonym do produkcji, z prawdziwymi danymi (lub syntetycznymi blisko produkcji), monitoring 1–2 dni. Dopiero wtedy „produkcja”.

**Mikro-zadanie.** Stwórz plik `04-architekt-z-claude/checklist-code-review.md` zawierający czystą wersję 10-punktowej listy do skopiowania przy każdym nowym workflow.

---

## 6. Cheat box

- ✔️ **10 punktów:** trigger, niejawne pętle, error handling, sekrety, ekspresje, nazwy, idempotencja, koszty, dokumentacja, wykonalność.
- ✔️ **Sygnały alarmowe:** placeholdery typu „YOUR_KEY”, długie ekspresje bez `=`, brak Notes.
- ✔️ **Próg akceptacji:** 9-10/10 → test. 6-8/10 → poprawki. <6 → rewrite.
- ✔️ **Audit własny + Claude jako sanity check** = silne kombo.

➡️ **Następna lekcja:** [`lekcja-03-iteracyjne-poprawki.md`](./lekcja-03-iteracyjne-poprawki.md) — jak skutecznie poprawiać.
