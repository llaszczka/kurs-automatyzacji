# Szablon eskalacji — brief do Opusa

## Cel
Skuteczna sesja z Opusem (architektem kursu) na poziomie strategicznym. NIE generowanie workflow.

## Kiedy używać
Jeden z 5 sygnałów eskalacji (L4.4):
1. Po 2 iteracjach Sonnet wciąż < 9/10.
2. Sprzeczne wymagania.
3. Wykraczanie poza zakres modułu.
4. Konflikt z filozofią uczenia.
5. Decyzje na poziomie kursu, nie lekcji.

## Prompt do skopiowania

```markdown
Brief eskalacji Sonnet → Opus.

## 1. Kontekst kursu

- Aktualny moduł / lekcja: {{Mx, Lx.y}}
- Filozofia: architekt + AI (delegacja + ocena, świadomość projektowa, nie ręczne klepanie).
- Ostatnie 3 wpisy z `POSTĘP.md`:
  > {{wklej 3 ostatnie linie/wpisy}}
- Ostatnia decyzja architekta (jeśli była): {{...}}

## 2. Problem

{{1-3 zdania, konkret. Nazwij sygnał eskalacji wprost — np. „Sygnał 2: sprzeczne wymagania"}}

## 3. Co już próbowałem

### Iteracja 1 z Sonnetem
- Prompt: {{krótko / link / fragment}}
- Output: {{wynik / JSON / link}}
- Audit: {{N/10}}, problemy: {{...}}

### Iteracja 2 z Sonnetem
- {{...}}

### Próbowane podejścia (jeśli więcej niż 2)
- A: {{...}}
- B: {{...}}
- C: {{...}}

## 4. Pytanie strategiczne (NIE taktyczne)

{{Złe pytanie: „Daj mi działający workflow X". To umie Sonnet.

Dobre pytanie:
- „Która z 3 ścieżek architektonicznych lepiej spełnia wymaganie X, biorąc pod uwagę Y i Z?"
- „Czy moja filozofia (delegacja + ocena) faktycznie ma sens dla tego problemu, czy to przypadek, w którym warto klepnąć ręcznie?"
- „Czy plan M5-M9 wymaga modyfikacji (dodanie modułu / zmiana kolejności), żeby ten problem nie wracał?"
- „Czy sprzeczne wymagania A/B/C — które z nich mogę świadomie odpuścić?"}}

## 5. Format oczekiwanej odpowiedzi

A) **Analiza 3 ścieżek** — każda: koszt / korzyść / ryzyko / zgodność z filozofią.
B) **Rekomendacja** z uzasadnieniem (1 ścieżka, ewentualnie z modyfikacją).
C) **Update do `POSTĘP.md` / `SYLLABUS.md`** — jeśli decyzja zmienia plan, zaproponuj literalne fragmenty do wstawienia.
D) **Komunikat dla Sonneta** — 3-5 zdań, które wkleję na początku następnej sesji z Sonnetem, żeby zaczął zgodnie z decyzją.

## 6. Twoje granice

- Nie generuj nowego JSON workflow w tej sesji — to robota Sonneta.
- Jeśli pytanie zostało źle postawione, **przeformułuj je**, nie odpowiadaj na zły wariant.
- Jeśli decyzja może być Twoja zamiast moja — powiedz to, ale zostaw mi ostatnie słowo.
```

## Wskazówki
- **Eskalacje to 1-3× na moduł.** Nie codziennie. Opus jest droższy i wolniejszy.
- Pytania taktyczne („jaki node użyć", „popraw ten JSON") — zostaw Sonnetowi.
- Jeśli po sesji z Opusem czujesz „mogłem to zapytać Sonneta" — następnym razem podnieś próg eskalacji.
- Update do `POSTĘP.md` zawsze — nawet gdy Opus „tylko potwierdził" Twoje podejście. To dokument decyzji.
