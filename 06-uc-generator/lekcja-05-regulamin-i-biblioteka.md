# L6.5 · Regulamin + biblioteka 30 wzorców UC

**Czas:** ~60 min · **Wymagania:** L6.4 ukończone (workflow generuje 3 artefakty z 5 notatek end-to-end).

---

## 1. Cel + diagram

**Cel:** zamknąć **prawnie i etycznie** pętlę użytkowania M6 (sekcja regulaminowa) + zbudować **bibliotekę 30 typowych wzorców UC** jako prywatną ściągę. Po lekcji masz: `REGULAMIN.md` (Twoja deklaracja granic) + `biblioteka-uc/` z 30 wzorcami w Markdown + (opcjonalnie) PDF do druku.

```mermaid
flowchart LR
    R[REGULAMIN.md<br/>granice + podpis] --> B[Generowanie<br/>30 wzorców]
    B --> S[Sortowanie<br/>+ przegląd]
    S --> P[PDF lub MD<br/>do druku]
```

---

## 2. Koncepcja

### 2.1 Granica „prywatne / służbowe" — kiedy narzędzie z kursu jest legalne

Twój `PROFIL_UCZNIA.md` mówi: domena B = wyłącznie dane syntetyczne, narzędzia używane **poza pracą** lub jako **szablony / cheat-sheety**. Z M6 wynika konkretna macierz:

| Sytuacja | Legalna? | Dlaczego |
|---|---|---|
| Generowanie UC z prawdziwej notatki ze spotkania w pracy | ❌ NIE | Dane służbowe poza laptopem służbowym + DeepSeek = prywatny dostawca bez DPA. |
| Generowanie UC z notatki **fikcyjnej**, prywatnie po godzinach | ✅ TAK | Dane syntetyczne, sprzęt prywatny, czas prywatny. |
| Wzięcie wygenerowanego wzorca jako prywatnej ściągi i ręczne pisanie UC w pracy w EA | ✅ TAK | Wzorzec = wiedza (jak struktura UC), nie dane. |
| Pokazanie szefowi „patrz, mam workflow który robi UC, używamy go w pracy" | ⚠️ ZAWSZE NAJPIERW REGULAMIN + ZGODA | Decyzja IT/Security pracodawcy, nie Twoja. |
| Repo publiczne na GitHubie z workflow + 5 syntetycznych notatek | ✅ TAK | Brak danych pracodawcy. Sprawdź regulamin pracy zdalnej / projektów pobocznych. |
| Zarobienie na narzędziu (sprzedaż, freelance) | ⚠️ Sprawdź klauzulę „własności intelektualnej" w umowie pracy | Często umowy zabraniają konkurencji w obszarze pokrewnym. |

### 2.2 Co MUSI być w `REGULAMIN.md`

Plik **Twojej deklaracji** — nie regulaminu pracodawcy. Cel: jeśli kiedyś ktoś (HR, IT-Security, audytor) zapyta „co to za projekt", masz spisany kontrakt sam ze sobą.

Minimum:
1. **Data utworzenia** + **kontekst** (kurs, cel: nauka).
2. **Zakres danych:** wyłącznie syntetyczne, fikcyjne nazwy/branże, brak przeniesień z pracy.
3. **Sprzęt:** wyłącznie prywatny (Windows laptop + T630).
4. **Czas:** wyłącznie poza godzinami pracy.
5. **API:** prywatne klucze DeepSeek / Google, opłacane prywatnie.
6. **Repo:** publiczne, bez wzmianek o pracodawcy / klientach.
7. **Reguła czerwonej linii:** „Jeśli kiedykolwiek użyję narzędzia w pracy etatowej, zrobię to dopiero po pisemnej zgodzie IT/Security pracodawcy."
8. **Twój podpis** (imię + data).

### 2.3 Biblioteka 30 wzorców — czemu jest legalna

Wzorzec UC to **abstrakcja** — schemat „Zaloguj użytkownika hasłem", „Zatwierdz wniosek", „Eksportuj raport". Nie ma w nim nic o Twoim pracodawcy. Podobnie jak wzorce projektowe w GoF — wiedza ogólnobranżowa.

**Kluczowa zasada budowy biblioteki:**
- **TAK:** abstrakcyjna nazwa + abstrakcyjne pola („pole identyfikujące", „status enum"),
- **NIE:** konkretne pola z Twojego projektu („nip", „kod_klienta_ABC123").

### 2.4 Kategorie 30 wzorców

| # | Kategoria | Przykładowe wzorce |
|---|---|---|
| 1–5 | **Auth & sesja** | Zaloguj hasłem, Zaloguj 2FA, Wyloguj, Resetuj hasło, Odśwież token |
| 6–10 | **CRUD + lista** | Utwórz rekord, Edytuj rekord, Usuń rekord, Wyświetl listę paginowaną, Filtruj listę |
| 11–15 | **Workflow zatwierdzania** | Złóż wniosek, Zatwierdź wniosek, Odrzuć wniosek, Eskaluj decyzję, Cofnij wniosek |
| 16–20 | **Płatności / księgowość** | Przyjmij płatność, Zwróć płatność, Wystaw fakturę, Storno faktury, Pobierz raport finansowy |
| 21–25 | **Komunikacja** | Wyślij notyfikację, Czat asynchroniczny, Eskalacja do supportu, Subskrybuj kanał, Wypisz się |
| 26–30 | **Operacje masowe / raporty** | Eksportuj CSV, Importuj CSV, Generuj PDF, Zaplanuj raport cykliczny, Audyt operacji |

---

## 3. Tryb architekta

### 3.1 Generowanie biblioteki — batch run

Strategia: **30 fikcyjnych nazw → batch w workflow → batch generacja**.

1. **Plik źródłowy** `biblioteka-uc/_lista-30.md`:
   ```markdown
   # 30 wzorców UC — lista źródłowa
   1. Zaloguj użytkownika hasłem
   2. Zaloguj użytkownika 2FA
   ...
   30. Audytuj historię operacji
   ```

2. **Mini-notatki dla każdego wzorca** (po 50 słów, abstrakcyjne):
   ```markdown
   # Notatka: Zaloguj użytkownika hasłem
   System uwierzytelnia użytkownika po podaniu loginu (email lub login alfa)
   i hasła. Po sukcesie tworzy sesję, po porażce zwiększa licznik prób.
   Po 5 błędach blokuje konto na 15 minut. Po sukcesie redirect do dashboardu.
   ```
   Generuje Claude jednym promptem na całą listę (input: 30 nazw).

3. **Workflow w n8n:** Read directory `biblioteka-uc/_zrodla/` → SplitInBatches (1) → istniejący pipeline UC-generatora → Write Binary File `biblioteka-uc/{nr}-{slug}.md`.

4. **Run:** ~30 minut (rate-limit DeepSeek + ~3 wywołania per wzorzec). Koszt: ~$0.20–0.40.

### 3.2 Przegląd jakości — 3-stopniowa ocena

Dla każdego z 30 wzorców, zaznaczasz status:

| Status | Co to znaczy | Akcja |
|---|---|---|
| ✅ `zatwierdzony` | Czyta się jak wzorzec z podręcznika analitycy | Dodaj do PDF |
| 🟡 `wymaga-poprawy` | Drobne błędy struktury / 1–2 anty-wzorce | Ręczna 5-min edycja |
| ❌ `do-regen` | Zła struktura, halucynacje | Re-generuj z dopracowaniem promptu / notatki źródłowej |

Cel: 25/30 zatwierdzonych po pierwszym przejściu. Reszta — 1 godzina ręcznej edycji.

### 3.3 PDF do druku (opcjonalne)

Jeśli chcesz wersję drukowalną:
- **Wariant A:** `pandoc biblioteka-uc/*.md -o biblioteka-uc.pdf --toc` (potrzebny LaTeX, na Windowsie MiKTeX).
- **Wariant B:** Otwórz wszystkie MD w VS Code → extension „Markdown PDF" → eksport.
- **Wariant C:** Skleić w Obsidian Vault → Print to PDF.

Cheat-sheet 1-stronicowy (tylko nagłówki + cele, bez scenariuszy) — bardzo użyteczny przy biurku.

---

## 4. Hands-on

### Ćwiczenie A — Napisz `REGULAMIN.md`
1. W `06-uc-generator/REGULAMIN.md` skopiuj szkielet z 2.2.
2. Wypełnij **swoimi słowami** (nie copy-paste — niech to jest Twoje).
3. Podpisz (imię + data).
4. **Przeczytaj raz na głos.** Czy potrafiłbyś to obronić w rozmowie z IT-Security pracodawcy? Jeśli nie — popraw.

### Ćwiczenie B — Wygeneruj 30 notatek źródłowych
1. Prompt do Claude: „Wygeneruj 30 mini-notatek (każda 40–60 słów) dla 30 wzorców UC z listy poniżej. Abstrakcyjne — bez konkretnych klientów / NIP-ów / branż. Format: `# Notatka: <nazwa>`."
2. Wklej listę 30 z 2.4.
3. Output → `biblioteka-uc/_zrodla/{01..30}-{slug}.md`.

### Ćwiczenie C — Batch run
1. Modyfikuj kopię `uc-generator.json` → wariant batch:
   - Read directory `biblioteka-uc/_zrodla/`.
   - SplitInBatches (size: 1, opcja „Reset" off).
   - Istniejący pipeline 3-etapowy.
   - Write Binary File `biblioteka-uc/{slug}.md`.
2. Execute. Monitoruj koszty (Sheets z M3.5).
3. Po ~30 min: 30 plików w `biblioteka-uc/`.

### Ćwiczenie D — Przegląd 3-stopniowy
1. Otwórz wszystkie 30 plików (najszybciej w VS Code: open folder → Ctrl+P po kolei).
2. Każdy oznacz statusem (sekcja 3.2). Dopisuj na końcu pliku: `status: zatwierdzony | wymaga-poprawy | do-regen`.
3. **Cel: 25/30 zatwierdzonych.** Jeśli mniej — zatrzymaj się i wróć do L6.3 (popraw prompty).
4. Dla 5 `wymaga-poprawy` — ręczna edycja 5–10 min/szt.
5. Dla `do-regen` — re-run pojedynczo z lepszą notatką.

### Ćwiczenie E — Cheat-sheet 1-stronicowy
1. Plik `biblioteka-uc/_cheatsheet.md`:
   ```markdown
   # 30 wzorców UC — ściąga

   | # | Nazwa | Aktor główny | Cel (1 zd.) |
   |---|---|---|---|
   | 1 | Zaloguj hasłem | Użytkownik | Uwierzytelnić sesję po podaniu credenctials. |
   | ... | ... | ... | ... |
   ```
2. Code node, który zbiera nagłówek + aktor_glowny + cel z 30 plików → renderuje tabelę. (Albo ręcznie — 30 linii to 20 minut.)
3. Eksport do PDF (opcjonalnie).

---

## 5. Checkpoint

**Pytanie 1.** Możesz użyć tego workflow w pracy do wygenerowania UC dla projektu, który prowadzisz w EA?

> _Odpowiedź:_ Nie, dopóki nie masz **pisemnej zgody IT-Security**. Powody: (a) dane służbowe na sprzęcie prywatnym + DeepSeek = ryzyko wycieku; (b) brak DPA między pracodawcą a DeepSeek; (c) regulamin pracy zwykle wymaga zgody na zewnętrzne usługi przetwarzające dane.

**Pytanie 2.** Co z **biblioteką 30 wzorców**? Mogę z niej korzystać w pracy?

> _Odpowiedź:_ Tak — bo to **wiedza ogólnobranżowa**, abstrakcja, nie dane Twojego pracodawcy. Tak samo, jak czytanie książki o UML w pracy.

**Pytanie 3.** W `REGULAMIN.md` masz „czerwoną linię": użycie w pracy = pisemna zgoda. Po co Ci ten zapis, skoro to oczywiste?

> _Odpowiedź:_ Bo „oczywiste" zaciera się pod presją terminu. Zapisany kontrakt sam ze sobą = kotwica. Jeśli ktoś (Ty albo szef) za rok powie „a może użyjemy", masz spisaną decyzję, której się trzymasz, zamiast „to było dawno, w sumie chyba można".

**Pytanie 4.** 25/30 wzorców `zatwierdzony` po pierwszym przejściu — sukces?

> _Odpowiedź:_ Tak, to dobry wskaźnik (~83% poprawności). Jeśli było < 20 — sygnał, że prompty wymagają iteracji (wracasz do L6.3). Jeśli ~30 — albo jesteś pobłażliwy w przeglądzie, albo prompty są naprawdę dobre.

**Mikro-zadanie.** `REGULAMIN.md` napisany i podpisany; 30 wzorców w `biblioteka-uc/`; ≥25 oznaczonych `zatwierdzony`; cheat-sheet 1-stronicowy.

---

## 6. Cheat box

- 🔒 **`REGULAMIN.md` = kontrakt sam ze sobą** — kotwica pod presją.
- 🔒 **Workflow z prawdziwą notatką w pracy = NIE** (chyba że pisemna zgoda IT).
- 🔒 **Biblioteka wzorców = TAK** — wiedza ogólnobranżowa.
- 📚 **30 wzorców / 6 kategorii** — Auth / CRUD / Workflow / Płatności / Komunikacja / Raporty.
- 📚 **Próg jakości: 25/30 zatwierdzonych** — niżej, popraw prompty (wróć do L6.3).

➡️ **Następna lekcja:** [`lekcja-06-walidacja-checkpoint.md`](./lekcja-06-walidacja-checkpoint.md) — walidacja struktury + error handling + Checkpoint M6.
