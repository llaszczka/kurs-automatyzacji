# L1.1 · Czym jest automatyzacja — definicja, granice, kiedy ma sens

**Czas:** ~60 min · **Wymagania:** M0 ukończone.

---

## 1. Cel + diagram

**Cel:** zdefiniować pojęcie „automatyzacja” na tyle ostro, by odróżniać ją od pokrewnych klas rozwiązań (skrypt, integracja, agent AI), znać 3 osie decyzyjne „warto / nie warto”, i mieć pierwszą intuicję cost-benefit.

```mermaid
flowchart TB
    P[Powtarzalna czynność<br/>w Twoim życiu lub pracy] --> D{Decyzja:<br/>automatyzować?}
    D -->|TAK| A[Automatyzacja<br/>n8n + AI]
    D -->|NIE| M[Pozostaw manualne<br/>lub szablonowe]
    D -.->|Opieram się na 3 osiach| OS[Częstotliwość<br/>Stabilność<br/>Determinizm]
```

---

## 2. Koncepcja

### 2.1 Czym jest automatyzacja?

**Automatyzacja** to **systematyczne, powtarzalne wykonanie procesu bez udziału człowieka, w odpowiedzi na zdefiniowany trigger, na danych przepływających przez kontrolowane kroki, z deterministycznym lub półdeterministycznym wynikiem.**

Każde słowo w tej definicji jest celowe. Rozłóżmy:

| Słowo | Znaczenie |
|---|---|
| **Systematyczne** | Nie ad-hoc. Działa każdorazowo tak samo (lub kontrolowanie inaczej). |
| **Powtarzalne** | Ten sam proces zachodzi wielokrotnie — to klucz dla zwrotu z inwestycji. |
| **Bez udziału człowieka** | Człowiek może dostać podgląd / zatwierdzenie, ale nie wykonuje kroków. |
| **W odpowiedzi na trigger** | Coś zaczyna proces: czas, zdarzenie, ręczne kliknięcie. |
| **Dane przez kontrolowane kroki** | Każdy krok jest świadomie zaprojektowany — nie chaos. |
| **Determinizm** | Te same dane wejściowe → te same dane wyjściowe (z dokładnością do losowości w LLM). |

### 2.2 Czym automatyzacja **NIE** jest

| Pojęcie | Jak się różni od automatyzacji |
|---|---|
| **Skrypt** | Skrypt to instrukcja w pliku. Automatyzacja to **uruchomiony skrypt + trigger + wyjście + monitoring**. Skrypt jest składnikiem, nie automatyzacją. |
| **Integracja systemów** | Integracja łączy systemy (System A ↔ System B). Automatyzacja **wykonuje proces** używając integracji jako tworzywa. Integracja często jest 1 nodem w workflow. |
| **Aplikacja** | Aplikacja czeka na użytkownika. Automatyzacja **sama uruchamia się** w odpowiedzi na trigger. |
| **Agent AI** | Agent to **automatyzacja z autonomiczną pętlą decyzyjną** — może zmieniać kroki w trakcie. Klasyczna automatyzacja ma sztywny przepływ. (Agentów dotykamy w M7.) |
| **Sztuczna inteligencja** | AI to klasa narzędzi (model językowy, klasyfikator). Automatyzacja może używać AI jako jednego z nodów, ale nie musi. |

> **Praktyczny test:** jeśli musisz manualnie uruchomić proces i pilnować jego przebiegu — to nie jest jeszcze automatyzacja. Może być narzędziem, skryptem, asystentem. Automatyzacja działa, gdy odejdziesz od komputera.

### 2.3 Trzy osie decyzyjne — kiedy automatyzować

Każdą czynność, którą rozważasz do automatyzacji, oceń na 3 osiach. **Automatyzacja ma sens, gdy wszystkie trzy są sprzyjające.**

#### Oś 1 — Częstotliwość (jak często to robisz?)

| Częstotliwość | Decyzja |
|---|---|
| Wiele razy dziennie | Automatyzuj zdecydowanie. |
| Codziennie | Automatyzuj. |
| Co tydzień | Automatyzuj, jeśli czasochłonne. |
| Co miesiąc | Automatyzuj tylko, jeśli > 30 min ręcznie. |
| Sporadycznie | Z reguły **nie**. Czas projektowania > zaoszczędzony. |

> **Reguła kciuka:** automatyzacja jest opłacalna, gdy w ciągu 3 miesięcy oszczędzony czas > czas projektowania + utrzymania.

#### Oś 2 — Stabilność (czy proces się zmienia?)

| Stabilność | Decyzja |
|---|---|
| Nie zmienia się od miesięcy | Automatyzuj. |
| Zmienia się sezonowo / co kwartał | Automatyzuj, ale projektuj parametryzowalnie. |
| Ciągle ewoluuje | Automatyzacja będzie kosztem utrzymania > korzyści. **Nie automatyzuj jeszcze**. |

> **Anti-pattern:** automatyzacja procesu, który dopiero się formuje. Najpierw ustabilizuj manualnie, potem automatyzuj. Inaczej automatyzacja staje się kotwicą, która blokuje ewolucję procesu.

#### Oś 3 — Determinizm (czy decyzje są jasne?)

| Determinizm | Decyzja |
|---|---|
| 100% — każdy krok algorytmiczny | Automatyzuj klasycznie (n8n bez AI). |
| ~80% — część decyzji wymaga „rozumienia kontekstu” | Automatyzuj z AI w decyzyjnych nodach. |
| Wymaga osądu, empatii, kreatywności | **Nie automatyzuj** — pozostaw człowiekowi, ewentualnie wspomóż AI. |

> **Praktyczny przykład:** „odpisz na maila reklamacji” — wymaga osądu. NIE automatyzujemy w pełni. Możemy: AI proponuje szkic, człowiek zatwierdza/edytuje. To human-in-the-loop, robimy w M7.

### 2.4 Trzy poziomy dojrzałości automatyzacji

| Poziom | Charakterystyka | Przykład |
|---|---|---|
| **L0 — szablon** | Człowiek wykonuje, ale ma gotowy schemat | Szablon UC w EA, którego ręcznie wypełniasz |
| **L1 — workflow asystowany** | Człowiek uruchamia, automat wykonuje większość | Klikasz „Generuj UC” → AI tworzy szkic → recenzujesz |
| **L2 — workflow autonomiczny** | Trigger uruchamia, brak udziału człowieka w typowym przebiegu | Codzienny briefing branżowy o 7:00 rano |
| **L3 — agent** | Workflow z pamięcią i autonomiczną decyzyjnością | Inbox-agent z M7 |

**W kursie wchodzimy do L2 w M5 i L3 w M7.** L0 i L1 to przedsionek.

---

## 3. Tryb architekta

**Co tu robi Claude:** w lekcji konceptualnej Claude jest **rozmówcą sokratejskim**. Jego najlepsze zastosowanie tu: pytasz „czy ten konkretny proces ze mojego życia warto automatyzować?” i Claude pomaga Ci go ocenić na 3 osiach **bez podejmowania decyzji za Ciebie**.

**Przykład promptu, którego możesz używać do końca kursu:**

```
Mam proces: [opis 3-5 zdań].
Ocen go na 3 osiach: częstotliwość, stabilność, determinizm.
Powiedz, czy warto automatyzować, na jakim poziomie dojrzałości
(L0/L1/L2/L3), i jakie ryzyka widzisz. Nie podejmuj decyzji za mnie
— przedstaw analizę.
```

**Co decydujesz Ty:** ostateczne „tak/nie” oraz priorytet — Claude analizuje, Ty wybierasz.

**Dlaczego to ważne:** ucząc się tu sokratejskiego dialogu z Claude, zbudujesz **odruch** używany w każdym projekcie kursu. „Najpierw analizuj, potem buduj.”

---

## 4. Tryb hands-on (krótki — to lekcja konceptualna)

### Ćwiczenie A — Klasyfikacja własnych czynności

Wypisz **5 czynności** ze swojego życia (osobistego lub zawodowego — z domeny B w syntetycznej formie):
- 2 robisz codziennie.
- 2 robisz raz w tygodniu.
- 1 robisz raz w miesiącu.

Dla każdej oceń na 3 osiach (1–5):

```
Czynność: ______________________
Częstotliwość: __ /5  (1=sporadycznie, 5=wielokrotnie dziennie)
Stabilność:    __ /5  (1=ciągle się zmienia, 5=lata bez zmian)
Determinizm:   __ /5  (1=wymaga osądu, 5=czysto algorytmiczne)
Decyzja:       [ ] Automatyzuj  [ ] Manualne  [ ] Nie wiem
Poziom (jeśli auto): L0 / L1 / L2 / L3
```

**Cel:** wyłonić 2-3 najlepsze kandydaci do automatyzacji. Te wyniki użyjesz w L1.5.

### Ćwiczenie B — Sokratejski dialog z Claude

Wybierz **jedną** czynność z ćwiczenia A, gdzie nie masz pewności co do oceny. Zadaj Claude prompt z sekcji „Tryb architekta”. Przeczytaj odpowiedź. **Czy zgadzasz się?** Jeśli nie — kontruj. Cel: nauczyć się **nie zgadzać** z Claude'em wtedy, kiedy masz rację.

---

## 5. Checkpoint

**Pytanie 1.** Wymień 3 osie decyzyjne „czy warto automatyzować” i podaj rzeczywisty przykład czynności, która **nie przechodzi** przez przynajmniej jedną.

> _Przykład odpowiedzi:_ Częstotliwość, stabilność, determinizm. Czynność „pisanie urodzinowego życzenia dla bliskiej osoby” — niska częstotliwość (kilka razy w roku), wymaga osądu i kreatywności (niski determinizm). Pomijamy.

**Pytanie 2.** Czym różni się automatyzacja od skryptu?

> _Odpowiedź:_ Skrypt to plik z instrukcjami. Automatyzacja to skrypt **uruchomiony w odpowiedzi na trigger, z danymi przepływającymi przez kroki, z monitoringiem i wyjściem**. Skrypt jest składnikiem automatyzacji.

**Pytanie 3.** Na którym poziomie dojrzałości (L0–L3) jest workflow „klikam Execute → dostaję ciekawostkę na Telegram”?

> _Odpowiedź:_ **L1** — workflow asystowany. Człowiek uruchamia ręcznie. Aby wskoczyć na L2, musielibyśmy dodać Schedule Trigger (np. codziennie o 8:00).

**Mikro-zadanie.** Otwórz `01-fundamenty/notatki.md` (utwórz, jeśli go nie ma) i wpisz wynik ćwiczenia A — 5 czynności z oceną. To samo zachowaj na L1.5.

---

## 6. Cheat box

- 🧭 **Definicja:** systematyczne, powtarzalne wykonanie procesu bez udziału człowieka, w odpowiedzi na trigger.
- 🧭 **Trzy osie:** częstotliwość, stabilność, determinizm. Wszystkie trzy muszą być sprzyjające.
- 🧭 **Cztery poziomy:** L0 szablon → L1 asystowany → L2 autonomiczny → L3 agent.
- 🧭 **Reguła kciuka:** automatyzacja opłaca się, gdy oszczędzony czas (3 mies.) > czas projektowania + utrzymania.
- 🧭 **Test odejścia:** automatyzacja działa, gdy odejdziesz od komputera. Inaczej to narzędzie/asystent.

➡️ **Następna lekcja:** [`lekcja-02-trigger-akcja-dane.md`](./lekcja-02-trigger-akcja-dane.md) — anatomia workflow w mapowaniu UML/EA.
