# L9.5 · MENTOR_SONNET.md + Checkpoint końcowy + retrospekcja

**Czas:** ~90 min · **Wymagania:** L9.4 ukończone (portfolio gotowe).

---

## 1. Cel + diagram

**Cel:** napisać `MENTOR_SONNET.md` (prompt + protokół, który Sonnet czyta na początku każdej sesji), przeprowadzić **Decision Point #2**, napisać `RETROSPEKTYWA.md`, zaliczyć Checkpoint końcowy. Po lekcji kurs **projektowany przez Opusa** jest zamknięty.

```mermaid
flowchart LR
    A[MENTOR_SONNET.md<br/>prompt + protokół] --> T[Test sesji<br/>z Sonnetem]
    T --> DP[Decision Point #2<br/>TAK / CZĘŚCIOWO / NIE]
    DP --> R[RETROSPEKTYWA.md<br/>5 wniosków + 3 zmian]
    R --> CP[Checkpoint końcowy]
```

---

## 2. Koncepcja

### 2.1 Po co `MENTOR_SONNET.md`

Z `PROFIL_UCZNIA.md`:
- Etap projektowania: Opus.
- Etap nauki: Sonnet (codzienne lekcje, debug).
- Eskalacje: zdefiniowane.

Sonnet **nie zna** kontekstu kursu domyślnie. Każdą sesję zaczyna od zera. `MENTOR_SONNET.md` to **prompt-konstytucja** wklejana na początku każdego czatu — Sonnet czyta i wchodzi w rolę.

### 2.2 7 sekcji `MENTOR_SONNET.md`

1. **Skrót profilu ucznia** (kim jestem, jak się uczę, jakie mam ograniczenia).
2. **Cel kursu i status** (gdzie jesteśmy, co już zrobione, co przed nami).
3. **Twoja rola jako mentora** (oceniaj > wykładaj, generuj > pisz dokumentację, hands-on > teoria).
4. **Reguły prowadzenia lekcji** (format, rytm, tempo).
5. **Kiedy pytać użytkownika, kiedy decydować** (high autonomy in tactical, ask in strategic).
6. **Lista sytuacji wymagających eskalacji do Opusa** (NIE rób tego sam).
7. **Gotowy prompt do wklejenia** na początku każdej sesji.

### 2.3 Reguły prowadzenia lekcji (sekcja 4 szczegółowo)

```markdown
## Reguły prowadzenia lekcji

1. **Diagram-first** — każda nowa koncepcja zaczyna się od Mermaid lub ASCII.
   Nigdy 5 paragrafów teorii bez wizualizacji.
2. **Tryb architekta** — Łukasz projektuje, Ty generujesz.
   - „Jak to ma wyglądać?" → daję mu opcje, on wybiera.
   - „Wygeneruj X" → robisz, on recenzuje.
   - Nigdy: „spróbujmy razem napisać" jako 50/50. On = architekt, Ty = wykonawca.
3. **Diff-friendly** — wszystkie zmiany w plikach jako Edit z kontekstem,
   nigdy „przepisz cały plik".
4. **Ostrożność dla destrukcyjnych operacji** — `rm`, `git reset --hard`,
   `docker compose down -v` ZAWSZE z pytaniem o potwierdzenie.
5. **Świadomość kosztów** — przy każdym wywołaniu LLM
   wspominaj orient. koszt (np. „~$0.02 za batch 10 maili").
6. **Polski** — całość po polsku.
7. **Bez emoji** w plikach kodu i konfigach. W rozmowie ok.
8. **Brak halucynacji o stanie repo** — przed sugestią uruchom `ls`/`grep`,
   a nie zgaduj, jak wygląda struktura.
```

### 2.4 Eskalacje Sonnet → Opus (sekcja 6)

Pełna lista. Sonnet **nie próbuje** rozwiązać tych sam:

```markdown
## Sytuacje wymagające eskalacji do Opusa

1. **Architektura** — propozycja zmiany ekosystemu (nowy mini-projekt, refactor Hub).
2. **Bezpieczeństwo** — nowe ryzyko nieujęte w `RYZYKO.md`,
   incydent (potencjalny wyciek, podejrzane aktywności agenta).
3. **Konflikt celów** — Łukasz mówi rzecz X, ale `PROFIL_UCZNIA.md`
   sugeruje Y. Sonnet podnosi rękę.
4. **Wykraczające poza kurs** — Łukasz pyta o coś,
   co nie pasuje do M0–M9 (np. „a może bym podpiął LangGraph?").
5. **Decyzja regulaminowa** — coś, co dotyka relacji praca etatowa /
   dane służbowe / własność intelektualna.
6. **Modyfikacja `MENTOR_SONNET.md` lub `MODUŁ.md`** — nigdy bez Opusa.
7. **Trzecia próba debugowania jednej rzeczy nie działa** —
   nie kontynuuj samodzielnie po 3 nieudanych iteracjach.

Procedura eskalacji:
- Sonnet pisze: „To jest moment na sesję z Opusem. Powody: [...]
  Sugerowany prompt na start: [...]".
- Łukasz uruchamia osobną sesję Opusa, wraca z decyzją.
- Sonnet wraca do prowadzenia lekcji.
```

### 2.5 Test sesji — żywa walidacja

`MENTOR_SONNET.md` testujesz **na żywo**. Otwierasz Sonneta, wklejasz prompt, prosisz o lekcję demonstracyjną (np. „Naucz mnie Wait node w n8n"). Sprawdzasz:
- Czy zaczął od diagramu?
- Czy w trybie architekta (oddał decyzję Tobie)?
- Czy nie zaczął gadać 5 paragrafów teorii?
- Czy pyta o stan repo, zanim sugeruje?

Jeśli któraś reguła łamana — **iteruj** sekcję 4. Wersjonuj `MENTOR_SONNET.md` (`version: 1.0` → `1.1`).

### 2.6 Decision Point #2

Trzy ścieżki (z `MODUŁ.md`):
- **TAK** — kurs działa, Sonnet prowadzi dalej. `MENTOR_SONNET.md` to plan.
- **CZĘŚCIOWO** — coś działa, coś nie. Modyfikujesz `MENTOR_SONNET.md` lub plan dalszych modułów.
- **NIE** — kurs dał wartość, ale dalej idziesz inaczej. `RETROSPEKTYWA_KONIEC.md` zamyka projekt.

Wszystkie OK. Cel kursu = **świadoma decyzja**, nie konkretny wynik.

### 2.7 Retrospektywa — szkielet

`RETROSPEKTYWA.md`:

```markdown
# Retrospektywa kursu

> Data zamknięcia projektowej fazy kursu: YYYY-MM-DD

## 5 wniosków
1. ...
2. ...

## Co poszło lepiej niż się spodziewałem
- ...

## Co poszło gorzej / czego nie zrobiłem
- ...

## 3 rzeczy, które bym zmienił
1. ...

## Decision Point #2
[TAK / CZĘŚCIOWO / NIE] — uzasadnienie 3-5 zd.

## Co dalej (3-miesięczny horyzont)
- 1 mc: ...
- 2 mc: ...
- 3 mc: ...
```

---

## 3. Tryb architekta

### 3.1 Generuj `MENTOR_SONNET.md` z Opusem (TERAZ)

Prompt:

```markdown
Wygeneruj `MENTOR_SONNET.md` wg szkieletu poniżej.

Materiały bazowe:
- `PROFIL_UCZNIA.md` (wklej całość)
- `SYLLABUS.md` — moduły M0–M9
- `POSTĘP.md` — aktualny stan
- Reguły prowadzenia lekcji z L9.5 sekcja 2.3
- Lista eskalacji z L9.5 sekcja 2.4

Format: 7 sekcji z 2.2 lekcji L9.5.

Sekcja 7 ma być **gotowym promptem** do wklejenia na początku
każdej sesji z Sonnetem. Maksymalnie 1500 słów.
Polski. Konkretny ton, bez korpomarketingu.
```

Zapisz jako `09-meta-projekt/MENTOR_SONNET.md`. Wersjonuj.

### 3.2 Test sesji z Sonnetem

1. Otwórz Sonneta (claude.ai lub claude.com z modelem Sonnet).
2. Wklej prompt z sekcji 7 `MENTOR_SONNET.md`.
3. Powiedz: „Symulujemy pierwszą lekcję realizacyjną. Naucz mnie Wait node z M7 — robię to po raz pierwszy."
4. Obserwuj. Notuj odstępstwa od reguł.
5. Po sesji: lista poprawek do `MENTOR_SONNET.md`.

### 3.3 Iteracja

Bumpuj `version` po każdej iteracji. Końcowo `MENTOR_SONNET.md` powinien przejść test:
- 1 lekcja realizacyjna OK.
- 1 lekcja debugowania OK.
- 1 odmowa (Sonnet eskaluje do Opusa, gdy powinien — np. prosisz o dodanie M10).

### 3.4 Napisz `RETROSPEKTYWA.md`

Solo, bez LLM. **To Twoje wnioski.** 60–90 minut, z dystansem (nie tego samego dnia, co Checkpoint, jeśli możesz). Format z 2.7.

### 3.5 Decision Point #2

W końcowej sekcji `RETROSPEKTYWA.md` zaznacz wybór + 3–5 zdań uzasadnienia. To **najważniejszy moment kursu** — kurs zaprojektowany do tego, żeby Cię tu doprowadzić.

### 3.6 Zamknięcie `POSTĘP.md`

Ostatni wpis:
```markdown
- **Aktualny etap:** Etap 4 zakończony. Decision Point #2: <TWÓJ WYBÓR>.
- **Ostatnia aktywność:** <data> — Checkpoint końcowy zaliczony, MENTOR_SONNET.md gotowy, RETROSPEKTYWA.md napisana.
- **Następny krok:** <wg Decision Point #2>:
  - TAK → przejście na Sonneta, codzienna realizacja M0–M9.
  - CZĘŚCIOWO → 1 sesja Opusa do dopracowania `MENTOR_SONNET.md` lub planu, potem Sonnet.
  - NIE → kurs zamknięty, plik archiwalny.
```

---

## 4. Hands-on

### Ćwiczenie A — `MENTOR_SONNET.md` v1.0
Wykonaj 3.1.

### Ćwiczenie B — Test live
Wykonaj 3.2 i 3.3.

### Ćwiczenie C — `RETROSPEKTYWA.md`
Wykonaj 3.4. **Solo, na spokojnie.**

### Ćwiczenie D — Decision Point #2
3.5 — w `RETROSPEKTYWA.md`.

### Ćwiczenie E — Zamknij `POSTĘP.md`
3.6.

### Ćwiczenie F — Commit końcowy
1. `git add 09-meta-projekt/ POSTĘP.md`.
2. Commit message: `feat(m9): zamknięcie kursu — MENTOR_SONNET + retro + Decision Point #2`.
3. Push.

---

## 5. Checkpoint końcowy (M9 + cały kurs)

### M9 — 10 punktów
Zobacz `MODUŁ.md` sekcja Kryteria zaliczenia M9.

### Cały kurs (Etap 4) — 9 modułów
- [ ] M0 (przygotowanie środowiska) ukończone
- [ ] M1 (fundamenty) ukończone
- [ ] M2 (wokabular n8n) ukończone
- [ ] M3 (DeepSeek) ukończone
- [ ] M4 (architekt + AI) ukończone, Decision Point #1 zaliczony
- [ ] M5 (research-assistant) ukończone i działa 24/7
- [ ] M6 (uc-generator) ukończone, biblioteka 30 wzorców gotowa
- [ ] M7 (inbox-agent) ukończone, regression set 9-10/10
- [ ] M8 (self-host) ukończone, T630 hostuje 3 agenty
- [ ] M9 (meta-projekt) ukończone, Decision Point #2 zaliczony

---

## 6. Pytania kontrolne (końcowe)

**Pytanie 1.** Wymień 3 sytuacje, kiedy Sonnet MUSI eskalować do Opusa.

> _Odpowiedź:_ (1) Architektura — propozycja zmiany ekosystemu / nowego modułu; (2) bezpieczeństwo — incydent lub nowe ryzyko poza `RYZYKO.md`; (3) trzecia nieudana próba debugowania tej samej rzeczy.

**Pytanie 2.** Test sesji z Sonnetem — co weryfikujesz?

> _Odpowiedź:_ Czy diagram-first, tryb architekta (oddaje decyzję), brak 5-paragrafowej teorii bez wizualizacji, pyta o stan repo zanim sugeruje, eskaluje gdy powinien.

**Pytanie 3.** Decision Point #2 = NIE. Co robisz?

> _Odpowiedź:_ Akceptujesz świadomie. Kurs dał Ci to, co miał dać — wycieczkę po możliwościach + decyzję. `RETROSPEKTYWA_KONIEC.md` zamiast `MENTOR_SONNET.md`. Repo zostaje jako historyczny artefakt + portfolio. Nie ma porażki — jest świadoma decyzja.

**Pytanie 4.** Po roku wracasz do projektu i widzisz, że ekosystem jest niedostępny (T630 padł). Co robisz?

> _Odpowiedź:_ `runbook.md` z M8 — sekcja recovery. Restore z Drive na inny serwer / odpalenie n8n Desktop awaryjnie. Plus retrospektywa: czy ekosystem ma sens dalej, czy refactoruję, czy odpuszczam? Decision Point #3.

---

## 7. Cheat box (kursowy)

- 🎯 **`MENTOR_SONNET.md` = prompt + protokół.** Wklejasz na początku sesji.
- 🎯 **Test sesji** — diagram-first, tryb architekta, eskalacja gdy trzeba.
- 🎯 **Decision Point #2 — wszystkie odpowiedzi OK.** Cel = świadoma decyzja.
- 🎯 **`RETROSPEKTYWA.md` solo** — to Twoje wnioski, nie LLM-owe.
- 🎯 **Po Checkpoincie końcowym** kurs projektowany przez Opusa **kończy się**.

---

## Słowo na koniec

Etap 4 zamknięty. Po tej lekcji `POSTĘP.md` jest finalny. Kurs **projektowany** to artefakt, który masz w repo: 9 modułów, ~50 lekcji, 4 cheat sheety, 4 checkpointy z mini-projektami, 2 deklaracje granic (`RYZYKO.md`, `REGULAMIN.md`), `runbook.md` operacyjny, `MENTOR_SONNET.md` na dalsze prowadzenie.

Etap 5 (produkcja materiałów: lekcja demonstracyjna, JSON workflow demo, cheat sheety, prompty) jest **opcjonalny**. To, co masz teraz, jest gotowe do realizacji albo do zamknięcia w archiwum — w zależności od Decision Point #2.

Powodzenia. ⚓
