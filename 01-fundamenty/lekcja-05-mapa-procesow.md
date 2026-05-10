# L1.5 · Mapa procesów własnych — ćwiczenie projektowe

**Czas:** ~60 min · **Wymagania:** L1.1–L1.4 ukończone. Wyniki ćwiczeń z poprzednich lekcji w `01-fundamenty/notatki.md`.

---

## 1. Cel + diagram

**Cel:** zsyntetyzować całą wiedzę z M1 w **konkretny artefakt projektowy**: plik `01-fundamenty/moja-mapa-procesow.md` zawierający 3 diagramy aktywności + analizy + propozycje. **To jest pierwszy poważny dokument projektowy w repo, zalążek portfolio.**

```mermaid
flowchart LR
    A[Lista 5 czynności<br/>z L1.1] --> B[Wybór TOP 3]
    B --> C[Diagram 1<br/>Mermaid]
    B --> D[Diagram 2<br/>Mermaid]
    B --> E[Diagram 3<br/>Mermaid]
    C --> F[Analiza:<br/>3 osie + ryzyko + anty-wzorce]
    D --> F
    E --> F
    F --> G[Propozycja workflow<br/>+ kolejność realizacji w kursie]
    G --> H[Commit do repo]
```

---

## 2. Koncepcja — co masz wyprodukować

### Struktura pliku `moja-mapa-procesow.md`

```markdown
# Moja mapa procesów — kandydaci na automatyzację

## Proces 1: [Nazwa]

### Diagram aktywności
[Mermaid]

### Analiza
- **Częstotliwość:** ...
- **Stabilność:** ...
- **Determinizm:** ...
- **Klasa ryzyka:** ...
- **Wzorzec:** pełna autonomia / autonomia + bezpieczniki / HITL / nie automatyzuj
- **Szacunkowy zysk czasu:** ... min/dzień

### Propozycja workflow w n8n
- **Trigger:** ...
- **Główne nody:** ...
- **Wyjścia:** ...

### Anty-wzorce do uniknięcia
- ...

## Proces 2: [Nazwa]
...

## Proces 3: [Nazwa]
...

## Plan realizacji w kursie

| Proces | Pasuje do modułu | Priorytet | Komentarz |
|---|---|---|---|
| 1 | M5 / M6 / M7 / własny | 1/2/3 | ... |
```

### Wymagania jakościowe

Każdy z 3 procesów musi mieć:
- **Diagram Mermaid** czytelny dla osoby trzeciej (poprawne nazwy, strzałki, decyzje).
- **Analizę 3 osi** z konkretnymi ocenami (nie „średnia”, lecz „2/5”).
- **Klasę ryzyka** z uzasadnieniem.
- **Konkretną propozycję** workflow (trigger + 3-5 nodów + wyjście).
- **Min. 2 anty-wzorce**, których będziesz unikał.

---

## 3. Czego uczysz się JAKO ARCHITEKT

1. **Trzykrokowy dialog z Claude:** brainstorm kandydatów → diagram per proces → audit. Ten wzorzec wykorzystasz w każdym projekcie do końca kursu i poza nim.
2. **Asertywne nieufność wobec optymistycznego AI:** Claude bywa nadmiernym optymistą („to się da automatyzować w 4h”). Uczysz się recenzji jego ocen ryzyka i częstotliwości.
3. **Rozróżnianie „mojej decyzji” od „rekomendacji Claude'a”:** finalny kształt mapy procesów jest Twoją odpowiedzialnością — Claude tylko proponuje. To proto-typ relacji architekt/wykonawca w całym kursie.
4. **Diagram-first:** każdy projekt zaczynasz od Mermaid, dopiero potem otwierasz n8n. Claude generuje diagramy, Ty je akceptujesz lub wymuszasz przeprojektowanie.

---

## 4. Tryb architekta = ścieżka domyślna — pełny dialog z Claude

To jest **lekcja, w której Twoja filozofia kursu („architekt + AI”) zaczyna pracować na pełnych obrotach**.

### Workflow pracy z Claude w 3 krokach

#### Krok 1 — Brainstorming kandydatów

Prompt:
```
Mam profil: analityk IT, EA/UML, Windows, n8n + DeepSeek.
Z mojej listy 5 codziennych czynności [wymień je].

Pomóż mi wybrać TOP 3 do automatyzacji.
Kryteria: częstotliwość, stabilność, determinizm,
realizowalność w 4-6 godz. budowy, dopasowanie do modułów kursu (M5/M6/M7).

Dla każdej z 5 czynności daj krótką ocenę.
Następnie zarekomenduj TOP 3 i uzasadnij.
```

#### Krok 2 — Diagram dla każdego procesu

Dla każdej z 3 wybranych:
```
Narysuj diagram aktywności w Mermaid dla procesu:
[opis 5-10 zdań].

Wymagania:
- Trigger jako pierwszy element.
- Min. 1 brama decyzyjna (gateway).
- Akcje konkretnie nazwane.
- Wyjście jednoznacznie wskazane.
- Komentarz: gdzie jest punkt awarii?
```

#### Krok 3 — Audit na 3 osi + anty-wzorce

```
Oto diagram [wklej]. Oto analiza moja [wklej swoje pierwsze przemyślenia].

Sprawdź:
1. Czy moja ocena 3 osi jest sensowna? Co byś poprawił?
2. Czy klasa ryzyka pasuje?
3. Które z 8 anty-wzorców (z M1.4) ten projekt może pchnąć w złą stronę?
4. Czy propozycja workflow jest wykonalna z darmowymi narzędziami?

Daj feedback szczerze, nie chwal jeśli nie ma za co.
```

### Co konkretnie sprawdzasz w propozycjach Claude'a

- **Czy diagram odzwierciedla realny proces, czy uproszczenie?**
- **Czy Claude nie dorzucił wynalazków „na zapas” (AW6)?**
- **Czy ocena ryzyka nie jest zaniżona (Claude bywa optymistą)?**
- **Czy nie ma anty-wzorca AW7 (LLM bez structured output)?**

**Twoja decyzja:** ostateczny kształt diagramu i klasyfikacji to **Twoja odpowiedzialność**. Claude tylko proponuje.

---

## 5. Tryb wykonawczy — krok po kroku (delegacja)

### Krok 1 — Skopiuj szablon

Skopiuj `szablony/szablon-mapy-procesu.md` do `01-fundamenty/moja-mapa-procesow.md`. To Twój roboczy plik.

### Krok 2 — Brainstorming z Claude (krok 1 z trybu architekta)

W aktualnej sesji (lub nowej) wykonaj prompt brainstormingu. **Nie wybieraj sam** — porównaj swoje preferencje z rekomendacją Claude'a. Tam, gdzie się zgadzacie — bierzesz. Tam, gdzie nie — myślisz dlaczego.

### Krok 3 — 3 diagramy

Dla każdego z 3 wybranych procesów wykonaj prompt diagramu (krok 2 z trybu architekta). Wklej wynikowy Mermaid do `moja-mapa-procesow.md`. **Sprawdź każdy** — czy faktycznie odzwierciedla rzeczywistość?

> **Tip:** w VS Code zainstaluj plugin „Markdown Preview Mermaid Support” → podgląd diagramu od razu w edytorze.

### Krok 4 — Analiza + propozycja workflow

Dla każdego z 3:
- Wypełnij sekcję analizy (3 osie, ryzyko, wzorzec).
- Wypełnij sekcję propozycji workflow (trigger + nody + wyjścia).
- Wpisz min. 2 anty-wzorce do uniknięcia.

### Krok 5 — Audit z Claude

Wklej cały plik (lub po jednym procesie) i wykonaj prompt auditu. Wprowadź **te poprawki, z którymi się zgadzasz**.

### Krok 6 — Plan realizacji w kursie

Tabela na końcu pliku: który proces dopasujesz do M5 (Personal Research Assistant), M6 (Generator UC), M7 (Inbox Agent), a które zrealizujesz po kursie.

### Krok 7 — Commit

```powershell
git add 01-fundamenty/moja-mapa-procesow.md 01-fundamenty/notatki.md
git commit -m "M1: mapa procesów własnych — 3 diagramy + analiza + plan"
git push
```

**To jest pierwszy poważny artefakt portfolio.** Publiczna część repo go pokazuje.

---

## 6. Checkpoint architekta M1 — kontrola końcowa modułu

**Pytanie 1.** Czym automatyzacja różni się od skryptu? Od integracji?

> _Odpowiedź:_ Automatyzacja = skrypt + trigger + przepływ danych + monitoring + wyjście. Integracja = łączenie systemów (jest składnikiem automatyzacji, często w 1 nodzie). Automatyzacja jest „uruchomionym, monitorowanym procesem”, integracja — „mostem między dwoma systemami”.

**Pytanie 2.** Wymień 4-elementową anatomię automatyzacji.

> _Odpowiedź:_ Trigger / akcja / dane / warunki. (Plus: błędy są piątym żywiołem.)

**Pytanie 3.** Wymień 3 anty-wzorce i wyjaśnij, dlaczego są ślepymi uliczkami.

> _Subiektywne, np.:_ AW3 (sekrety w polach) — wycieka klucz przy commit. AW5 (zbyt częsty trigger) — koszty + hałas + nic się nie zmienia 99% przebiegów. AW7 (LLM bez structured output) — niedeterministyczne wyjście psuje parsing.

**Pytanie 4.** Wskaż **1 proces ze swojego życia, którego BY NIE automatyzował** i uzasadnij.

> _Subiektywnie._ Przykład: „pisanie urodzinowych życzeń bliskim” — niska częstotliwość (kilka razy/rok), wymaga osądu/autentyczności, klasa ryzyka „społeczna” (zła automatyzacja = utrata zaufania), wzorzec: nie automatyzuj.

---

## ✅ Kryteria zaliczenia M1

- [ ] `01-fundamenty/moja-mapa-procesow.md` istnieje w repo i zawiera **3 procesy**, każdy z diagramem Mermaid + analizą + propozycją workflow.
- [ ] Plik jest **scommitowany** i w GitHubie.
- [ ] Potrafisz w 3 zdaniach wyjaśnić różnicę: automatyzacja / skrypt / integracja.
- [ ] Potrafisz na pamięć wymienić anatomię (trigger/akcja/dane/warunki) i 3 osie decyzyjne.
- [ ] Wskazałeś przynajmniej 1 proces, którego **NIE BĘDZIESZ** automatyzował.

**Wszystko zaznaczone?** Otwórz `POSTĘP.md`, w sekcji „Realizacja kursu” zaktualizuj status M1 i przechodzimy do **M2 — Wokabular n8n: nodes, dane, ekspresje**.

---

## 7. Cheat box

- 📐 **Artefakt M1:** `01-fundamenty/moja-mapa-procesow.md` z 3 diagramami + analizą + propozycją.
- 📐 **Workflow pracy z Claude (3 kroki):** brainstorm → diagram → audit.
- 📐 **Każdy proces:** 3 osie + klasa ryzyka + wzorzec + 2 anty-wzorce do uniknięcia.
- 📐 **Plan realizacji:** każdy proces dopasuj do modułu M5/M6/M7 lub „po kursie”.
- 📐 **Commit jako portfolio:** to publiczny dokument, dbaj o jakość.

➡️ **Następny moduł:** **M2 — Wokabular n8n: nodes, dane, ekspresje.** Tym razem każdy node poznajesz przez delegację: prompt do Claude → workflow JSON → recenzja → import → uruchomienie. Manualne klikanie tylko jako jednorazowa demonstracja anatomii.
