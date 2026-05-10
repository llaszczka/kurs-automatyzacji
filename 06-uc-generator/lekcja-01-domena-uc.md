# L6.1 · Domena UC: format, GUI, dane treningowe

**Czas:** ~75 min · **Wymagania:** M3 i M4 ukończone, akceptacja granicy regulaminowej z `MODUŁ.md`.

---

## 1. Cel + diagram

**Cel:** ustalić **konwencje** Twojej domeny — jak wygląda dobry UC, jak wygląda opis GUI, czego NIE robi LLM domyślnie. Po lekcji masz: 1-stronicowy `konwencje-uc.md` (Twój kanon) + 5 fikcyjnych notatek ze spotkań w `notatki-syntetyczne/` jako wejście do dalszych lekcji.

```mermaid
flowchart LR
    A[Twoja wiedza<br/>UML / EA / praktyka] --> K[konwencje-uc.md<br/>kanon Twojej domeny]
    K --> N[5 notatek syntetycznych<br/>różne branże]
    N --> NEXT[L6.2 — Architektura pipeline]
```

---

## 2. Koncepcja

### 2.1 Use Case w EA — czym jest naprawdę

W szkole UML mówią „UC = aktor + cel + scenariusz". W praktyce analityka IT UC to **kontrakt między biznesem a developerem**: pełny opis, co system ma zrobić, w jakich krokach, jakie są warunki brzegowe i wyjątki. **LLM nie wie tego** dopóki mu nie powiesz.

Minimalny szkielet UC, który traktujemy jako kanon w tym module:

```
UC-XXX · [Nazwa krótka, czasownikowa]
─────────────────────────────────────
Aktor główny:           [rola]
Aktorzy wspierający:    [systemy, inni aktorzy]
Cel:                    [1 zdanie — biznesowy]
Warunki wstępne:        [co musi być prawdą przed startem]
Wyzwalacz:              [co inicjuje przepływ]
Scenariusz główny:      [kroki 1..N — strona aktor/system]
Scenariusze alternatywne: [A1, A2 — odgałęzienia od głównego]
Scenariusze wyjątków:   [E1, E2 — błędy, timeouty]
Warunki końcowe:        [stan systemu po sukcesie]
Wymagania niefunkcjonalne: [perf, audit, security — opcjonalnie]
```

### 2.2 Co odróżnia dobry UC od „LLM-owego brzmienia"

LLM domyślnie produkuje **rozwlekłe**, **abstrakcyjne**, **bez wiązania na realny ekran**. Twoja rola:

| Anty-wzorzec LLM | Konwencja, której wymagasz |
|---|---|
| „System sprawdza poprawność danych" | „System waliduje pole `NIP` regex `^\d{10}$`, błąd → E1" |
| „Użytkownik klika przycisk" | „Użytkownik klika `[Zatwierdz]` (wariant primary, dolny prawy róg)" |
| Scenariusz w 3 krokach | Scenariusz w 5–10 krokach, każdy krok 1 zdanie, perspektywa naprzemienna aktor/system |
| Brak alternatywnych | Min. 2 alternatywne (A1, A2) i 2 wyjątki (E1, E2) |
| Nazwa „UC: System logowania" | „UC-014 · Zaloguj użytkownika hasłem" — czasownik + dopełnienie |

### 2.3 Opis GUI — minimum praktyczne

Opis GUI w EA to nie mockup, tylko **strukturyzowana lista pól + akcji**. Kanon:

```
EKRAN: [Nazwa]
─────────────
Cel ekranu:    [1 zdanie]
Wejście:       [skąd użytkownik tu trafia]
Wyjście:       [dokąd po sukcesie / anulowaniu]

Pola:
  [Etykieta] [typ] [walidacja] [obowiązkowe?] [domyślne]
  ...

Akcje:
  [Etykieta przycisku] [wariant: primary/secondary/destructive] [efekt]
  ...

Komunikaty:
  [warunek] → [tekst komunikatu] [typ: info/warn/error]
  ...
```

### 2.4 Dlaczego 5 fikcyjnych notatek

Dane treningowe pełnią dwie role:
1. **Test pokrycia** — czy workflow radzi sobie z różnymi stopniami szczegółowości (od 3 zdań do 2 stron).
2. **Walidacja domeny** — czy Twoje konwencje (sekcja 2.2) trzymają się przy różnych branżach (e-commerce, HR, fintech, logistyka, edukacja).

Pięć notatek = 5 wariantów. **Wszystkie fikcyjne**, generowane teraz, raz, by mieć stabilny zestaw testowy.

---

## 3. Tryb architekta

### 3.1 Plik `konwencje-uc.md` — Twój kanon

Tworzysz Ty, ręcznie. To **fundament** wszystkich promptów w L6.3. Nie deleguj tego do LLM — to **Twoja decyzja**, jak ma wyglądać szablon. Wzorzec:

```markdown
# Konwencje UC — kanon

## Format nagłówka
UC-XXX · [Czasownik + dopełnienie] (np. „Zatwierdź wniosek urlopowy")

## Wymagane sekcje
1. Aktor główny + wspierający
2. Cel (1 zd.)
3. Warunki wstępne
...

## Reguły scenariusza
- Min. 5 kroków, max. 12.
- Naprzemiennie: aktor / system.
- Każdy krok 1 zdanie, czas teraźniejszy, strona czynna.
- Min. 2 alternatywne (A1, A2), min. 2 wyjątki (E1, E2).

## Reguły GUI
- Każde pole: typ + walidacja + obowiązkowe + domyślne.
- Każda akcja: wariant + efekt.
- Min. 1 komunikat błędu per pole walidowane.

## Anty-wzorce (NIE generuj tak)
- „System sprawdza poprawność" → konkretna walidacja.
- Brak alternatywnych → min. 2.
- ...
```

### 3.2 Generowanie 5 notatek — prompt do Claude/DeepSeek

Tę robotę możesz oddelegować, ale **Ty zatwierdzasz**:

```markdown
Wygeneruj 5 fikcyjnych notatek ze spotkań biznesowych.
Każda notatka to 200–400 słów, swobodny styl, jak prawdziwa
notatka analityka po spotkaniu z biznesem.

Branże (po jednej):
1. E-commerce: zwroty produktów.
2. HR: wniosek urlopowy z zastępstwem.
3. Fintech: wypłata z konta oszczędnościowego.
4. Logistyka: awizacja dostawy do magazynu.
5. Edukacja: zapis ucznia na zajęcia dodatkowe.

Każda notatka:
- Niech zawiera 1 cel biznesowy + 2-3 role + 1-2 warunki brzegowe.
- Niech celowo będzie NIEKOMPLETNA (brak wyjątków, niejasna walidacja) — to dane syntetyczne, ale realistyczne.
- Niech zawiera 1-2 cytaty z biznesu („Magdalena z księgowości powiedziała, że...").
- Zero realnych firm, klientów, NIP-ów. Wszystko fikcyjne.

Format: każda notatka osobno, nagłówek `# Notatka: [tytuł]`, data 2026-XX-XX.
```

---

## 4. Hands-on

### Ćwiczenie A — Zbuduj `konwencje-uc.md`
1. Otwórz `06-uc-generator/konwencje-uc.md` (utwórz, jeśli nie istnieje).
2. Skopiuj szkielet z 3.1 i **wypełnij własną wiedzą**. Min. 15 zasad łącznie (UC + GUI + anty-wzorce).
3. Pamiętaj: to jedyny dokument w M6, który **całkowicie pochodzi od Ciebie**, nie od LLM.

### Ćwiczenie B — Wygeneruj 5 notatek
1. Wklej prompt z 3.2 do Claude (nie DeepSeek — chcemy szerszego kontekstu, jednorazowo).
2. Każdą notatkę zapisz jako osobny plik:
   - `notatki-syntetyczne/01-ecommerce-zwroty.md`
   - `notatki-syntetyczne/02-hr-urlop.md`
   - `notatki-syntetyczne/03-fintech-wyplata.md`
   - `notatki-syntetyczne/04-logistyka-awizacja.md`
   - `notatki-syntetyczne/05-edukacja-zapis.md`

### Ćwiczenie C — Test ręczny: zrób UC #1 ręcznie
Z notatki `01-ecommerce-zwroty.md` napisz **ręcznie** jeden szkic UC (15–30 min). Zapisz jako `notatki-syntetyczne/01-rezultat-rece.md`. To Twój **wzorzec porównawczy** — w L6.6 sprawdzisz, jak blisko niego trafia generator.

### Ćwiczenie D — Krótka notatka
W `notatki.md` zapisz:
- Co było najtrudniejsze w pisaniu konwencji?
- Które konwencje są „uniwersalne UML", a które „specyficzne dla Twojej praktyki"?

---

## 5. Checkpoint

**Pytanie 1.** Wymień 3 anty-wzorce „LLM-owego" UC i podaj konwencję, która je naprawia.

> _Odpowiedź:_ (1) abstrakcyjne walidacje → konkretne regex/zakres; (2) krótki scenariusz 3-krokowy → min. 5 kroków naprzemiennie aktor/system; (3) brak alternatywnych → min. 2 A + 2 E.

**Pytanie 2.** Dlaczego `konwencje-uc.md` musisz napisać sam, a 5 notatek możesz oddelegować?

> _Odpowiedź:_ Konwencje to **definicja jakości**, którą będziesz egzekwować w prompcie. Notatki to **dane wejściowe** — mają być realistyczne, ale ich precyzja nie jest krytyczna (wręcz mają być niekompletne).

**Pytanie 3.** Po co generujesz 5 notatek z **różnych branż**, zamiast 5 z tej samej?

> _Odpowiedź:_ Test pokrycia. Pipeline ma działać domena-agnostycznie. Jeśli wszystkie notatki są z e-commerce, prompt może się nadmiernie dopasować do tej branży i polec na pierwszym realnym przypadku.

**Pytanie 4.** Twoja koleżanka analityk pyta: „Czy mogę użyć Twojego workflow, żeby wygenerować UC z prawdziwej notatki z mojego projektu?". Co odpowiadasz i dlaczego?

> _Odpowiedź:_ „Nie — workflow działa na danych syntetycznych, prawdziwa notatka projektowa to dane służbowe Twojego pracodawcy, których nie wolno przesyłać do publicznego LLM bez umowy DPA. Możesz natomiast użyć **biblioteki 30 wzorców** (z L6.5) jako prywatnej ściągi". (Sekcja 2 w `MODUŁ.md`.)

**Mikro-zadanie.** Stwórz `konwencje-uc.md` (Ćw. A), 5 notatek w `notatki-syntetyczne/` (Ćw. B), 1 ręczny szkic UC porównawczy (Ćw. C). Notatki w `notatki.md` (Ćw. D).

---

## 6. Cheat box

- 📋 **UC = kontrakt** — nagłówek + cel + 5–12 kroków + A1/A2 + E1/E2 + warunki końcowe.
- 📋 **GUI = strukturyzowana lista** — pola (typ + walidacja + obowiązkowe) + akcje (wariant + efekt) + komunikaty.
- 📋 **`konwencje-uc.md` jest święte** — to ono pojedzie do prompta w L6.3 jako kanon jakości.
- 📋 **5 notatek = 5 branż** — test pokrycia.
- 📋 **Ręczny UC #1** — wzorzec do porównania w L6.6.

➡️ **Następna lekcja:** [`lekcja-02-architektura.md`](./lekcja-02-architektura.md) — pipeline 3-etapowy w n8n.
