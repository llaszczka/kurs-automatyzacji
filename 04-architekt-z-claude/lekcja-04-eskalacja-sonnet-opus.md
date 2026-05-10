# L4.4 · Eskalacja Sonnet → Opus + Checkpoint M4 + Decision Point

**Czas:** ~60 min · **Wymagania:** L4.1, L4.2, L4.3 ukończone. Masz min. 1 workflow zaprojektowany w dialogu z Claude.

---

## 1. Cel + diagram

**Cel:** wiesz, kiedy zatrzymać Sonneta i poprosić o sesję z Opusem. Masz protokół eskalacji. **Po lekcji bierzesz udział w Decision Point M4** — decydujesz, czy filozofia „delegacja + ocena" Ci pasuje, lub modyfikujesz plan dalszych modułów.

```mermaid
flowchart LR
    SONNET[Sesja z Sonnetem] --> SIG{Sygnał<br/>eskalacji?}
    SIG -->|nie| CONT[Kontynuuj]
    SIG -->|tak| PREP[Przygotuj brief eskalacji]
    PREP --> OPUS[Sesja z Opusem]
    OPUS --> DEC[Decyzja architekta]
    DEC --> SONNET2[Powrót do Sonneta z planem]
```

---

## 2. Koncepcja

### 2.1 Po co dwa modele

**Sonnet** — szybki, tani, dobry do egzekucji znanych zadań. Codzienna praca.

**Opus** — wolniejszy, droższy, lepszy w **rozumowaniu na poziomie meta** i nawigowaniu sprzecznościami. Projektowanie, sesje strategiczne.

**Analogia:** Sonnet = wykonawca, Opus = architekt. W tym kursie Opus zaprojektował syllabus i materiały, Sonnet prowadzi codzienne lekcje. **Ta sama filozofia obowiązuje Cię w pracy z workflow.**

### 2.2 Pięć sygnałów do eskalacji

#### Sygnał 1 — Po 2 iteracjach Sonnet wciąż < 9/10

Twoja iteracja z L4.3 nie przynosi efektu. Możliwe przyczyny:
- Problem ma **głębszy konflikt projektowy** (np. wymagasz idempotencji + skalowania bez statefull store).
- Sonnet się zacina w lokalnym minimum.

**Działanie:** zatrzymaj iterację, brief do Opusa.

#### Sygnał 2 — Sprzeczne wymagania

Workflow musi być (a) idempotentny, (b) bez bazy danych, (c) działać dla 1000 wpisów dziennie. **Te trzy nie idą razem** w prosty sposób. Sonnet wymyśli kompromis losowo. Opus pomoże świadomie wybrać, co odpuszczasz.

#### Sygnał 3 — Wykraczanie poza zakres modułu

Pojawił się temat „self-host n8n + monitoring + backup", a jesteś w M4. Sonnet zacznie improwizować. Opus zadecyduje: czy to zmienia plan modułów, czy idzie do P4 (po-kursie).

#### Sygnał 4 — Konflikt z Twoją filozofią uczenia

Sonnet sugeruje rozwiązanie wymagające ręcznego pisania logiki w Code node przez 100 linii. Twoja filozofia: „delegacja + ocena, nie ręczne klepanie". **Opus pomoże znaleźć alternatywę zgodną z filozofią** lub świadomie ją zmodyfikować.

#### Sygnał 5 — Decyzje na poziomie kursu, nie pojedynczej lekcji

„Czy w ogóle używać Telegramu jako głównego kanału?" „Czy M5 powinno być przed M6?". **To są decyzje architekta kursu**, nie Sonneta-mentora.

### 2.3 Czego eskalacja **nie zastępuje**

❌ Lenistwo. Jeśli iteracja z Sonnetem działa — używaj jej. Opus jest droższy.
❌ Brak własnego osądu. Opus pomaga **myśleć**, nie decyduje za Ciebie.
❌ Stała komunikacja. Opus → 1–3 razy na moduł, nie codziennie.

### 2.4 Brief eskalacji — anatomia

Dobra sesja z Opusem zaczyna się od briefu o 5 elementach:

#### 1. Kontekst kursu i miejsce w nim
*„Jestem w M4 kursu n8n + DeepSeek. Filozofia: architekt + AI. POSTĘP: [skopiuj 3 ostatnie wpisy]."*

#### 2. Konkretny problem
*„Workflow X ma sprzeczność: idempotencja + brak DB + skala 1000/dzień."*

#### 3. Co już próbowałeś
*„Iteracja z Sonnetem: 2× — wynik załączam (oba JSON-y). Próby: A, B, C."*

#### 4. Pytanie strategiczne (nie taktyczne)
*„Czy mam zmodyfikować wymaganie B (idempotencja), czy plan M5–M9 (dodać moduł storage)?"*

#### 5. Format oczekiwanej odpowiedzi
*„Daj: (a) analizę 3 możliwych ścieżek, (b) rekomendacja z uzasadnieniem, (c) update do `POSTĘP.md` jeśli plan się zmienia."*

### 2.5 Gdzie Opus tak naprawdę pomaga

| Zadanie | Sonnet | Opus |
|---|---|---|
| Generowanie JSON workflow | ✅ | overkill |
| Code review pojedynczego workflow | ✅ | overkill |
| Iteracja na lokalny problem | ✅ | overkill |
| Wybór: webhook czy poll trigger | ✅ | — |
| Wybór: czy w ogóle robić ten projekt | — | ✅ |
| Re-projekt ścieżki uczenia | — | ✅ |
| Mediacja między 3 sprzecznymi wymaganiami | — | ✅ |
| Decyzja, czy zmienić filozofię kursu | — | ✅ |

---

## 3. Tryb architekta

### Twój szablon eskalacji (do `biblioteka/szablon-eskalacji.md`)

```markdown
## Brief eskalacji do Opusa

### 1. Kontekst
- Aktualny moduł: [Mx Lekcja Lx.y]
- Filozofia: architekt + AI (delegacja + ocena)
- POSTĘP (3 ostatnie wpisy): [skopiuj]

### 2. Problem
[1-3 zdania, konkret]

### 3. Co próbowałem
- Iteracja 1 z Sonnetem: [JSON / link / opis]
- Iteracja 2 z Sonnetem: [JSON / link / opis]
- Próbowane podejścia: A, B, C

### 4. Pytanie strategiczne
[NIE „popraw to" — TAK „która z 3 ścieżek lepsza i dlaczego"]

### 5. Format odpowiedzi
A) Analiza 3 ścieżek (każda: koszt / korzyść / ryzyko).
B) Rekomendacja z uzasadnieniem.
C) Co zmienić w `POSTĘP.md` / `SYLLABUS.md`, jeśli decyzja zmienia plan.
```

---

## 4. Hands-on

### Ćwiczenie A — Symulacja eskalacji

Weź jeden ze swoich workflow z M3 lub M4. Wymyśl scenariusz, w którym **trzeba by go eskalować**:
- Dorzuć 3. wymaganie, które jest sprzeczne z istniejącymi.
- Wypełnij szablon eskalacji.

**Cel ćwiczenia:** ćwiczysz **rozpoznawanie sygnałów eskalacji** i **formatowanie pytania strategicznego**, **bez** rzeczywistego wywołania Opusa (oszczędzamy tokeny).

### Ćwiczenie B — „Test 30 sekund"

Po każdej iteracji z Sonnetem (od teraz, w M5+) zadaj sobie pytanie: **„Czy któryś z 5 sygnałów eskalacji się zapalił?"** Jeśli tak — STOP, brief.

Test ma trwać 30 s. Nie więcej. To instynkt, nie analiza.

### Ćwiczenie C — Re-czytanie filozofii

Otwórz `PROFIL_UCZNIA.md`. Przeczytaj sekcję „Filozofia uczenia się" (architekt + AI). Zadaj sobie:
- Czy po 4 modułach faktycznie tak pracuję?
- Czy nie spadam w tryb „kopiuj-wklej z Sonneta bez oceny"?
- Czy nie spadam w tryb „klepie ręcznie, bo szybciej"?

**Notatka 5 zdań** w `notatki.md`. To input do Decision Point.

---

## 5. Checkpoint M4

Sprawdź każdy punkt **kryteriów zaliczenia** z `MODUŁ.md`:

1. ✅ **Importowalny JSON od Claude** — masz workflow z L4.1.B (pogoda 3 miasta).
2. ✅ **Audit przez 10-punktową checklistę z min. 2 problemami** — z L4.2.A.
3. ✅ **Iteracja przez dialog do akceptowalnej wersji** — z L4.3.A.
4. ✅ **10 meta-promptów w `biblioteka/`** — patrz [`biblioteka/`](./biblioteka/).
5. ✅ **Decision Point** — sekcja 6 tej lekcji.

### Pytania kontrolne

**Pytanie 1.** Wymień 5 sygnałów eskalacji do Opusa.

> _Odpowiedź:_ (1) Po 2 iteracjach Sonnet wciąż < 9/10, (2) sprzeczne wymagania, (3) wykraczanie poza zakres modułu, (4) konflikt z filozofią uczenia, (5) decyzje na poziomie kursu, nie lekcji.

**Pytanie 2.** Co eskalacja **nie zastępuje**?

> _Odpowiedź:_ Twojego osądu, własnej iteracji z Sonnetem, codziennej rutyny. Opus to 1–3× na moduł, nie codziennie.

**Pytanie 3.** Anatomia briefu eskalacji — 5 elementów?

> _Odpowiedź:_ (1) kontekst kursu, (2) problem, (3) co próbowałeś, (4) **pytanie strategiczne**, (5) format odpowiedzi.

**Pytanie 4.** Sonnet nie umie czegoś, więc eskalujesz. Pytanie do Opusa: „Daj mi działający workflow X". Co źle?

> _Odpowiedź:_ To pytanie taktyczne (jakie umie Sonnet), nie strategiczne (na które warto wydać czas Opusa). Pytanie strategiczne brzmi: „Która z 3 ścieżek architektonicznych lepiej spełnia wymaganie, biorąc pod uwagę X, Y, Z?"

---

## 6. Decision Point — filozofia kursu

> **Po L4.4 ZATRZYMAJ SIĘ.** Decision Point to świadoma chwila refleksji. Odpowiedz pisemnie w `notatki-decision-point.md`. Następna sesja zaczyna się od **rozmowy z Opusem** o Twoich odpowiedziach.

### 5 pytań

**Pytanie 1.** Po 4 modułach — czy filozofia „**architekt + AI**" Ci pasuje?
- Odczuwasz, że rozumiesz, projektujesz, recenzujesz, poprawiasz — i to Ci pomaga uczyć się?
- Czy częściej masz odruch „robię ręcznie, bo szybciej"?

**Pytanie 2.** Czy podział „Opus projektuje, Sonnet wykonuje" — działa dla Ciebie?
- Czy „kontynuuj kurs" + Sonnet daje spójne lekcje?
- Czy brakowało Ci sesji z Opusem? Kiedy?

**Pytanie 3.** Najmocniejszy moment z M0–M4 (co najbardziej Ci dało)?

**Pytanie 4.** Najsłabszy moment z M0–M4 (co byś zmienił)?

**Pytanie 5.** Plan M5–M9 (`SYLLABUS.md`) — czy chcesz coś **dodać, usunąć, zamienić**?
- Personal Research Assistant (M5)
- Email Triage (M6)
- Newsletter Generator (M7)
- Self-host (M8)
- Meta-projekt + retrospektywa (M9)

### Co dalej

- Zapisz odpowiedzi w `notatki-decision-point.md`.
- W `POSTĘP.md` zaznacz „Decision Point M4 — gotowy do sesji z Opusem".
- W kolejnej sesji odpalasz Opusa frazą **„decision point M4"** — Opus przeczyta odpowiedzi i przeprowadzi rozmowę 30 min, w której zatwierdzicie / zmodyfikujecie plan M5–M9.

---

## 7. Cheat box

- 🚦 **5 sygnałów eskalacji** — 2 nieudane iteracje / sprzeczne wymagania / poza zakres modułu / konflikt z filozofią / decyzja na poziomie kursu.
- 🚦 **Brief eskalacji = 5 elementów** — kontekst, problem, próby, **pytanie strategiczne**, format odpowiedzi.
- 🚦 **Opus 1–3× na moduł.** Nie codziennie.
- 🚦 **Decision Point M4** — 5 pytań, odpowiedzi w `notatki-decision-point.md`, sesja z Opusem przy starcie M5.

➡️ **Po Decision Point** → przejście do **M5 — Personal Research Assistant**. Aktualizujemy `POSTĘP.md`.
