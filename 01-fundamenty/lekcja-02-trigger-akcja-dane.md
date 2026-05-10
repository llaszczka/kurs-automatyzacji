# L1.2 · Trigger / akcja / dane — UML/BPMN → n8n

**Czas:** ~75 min · **Wymagania:** L1.1 ukończona.

---

## 1. Cel + diagram

**Cel:** przeprowadzić Cię przez **mapowanie 1:1** Twojego naturalnego języka diagramów (UML / BPMN / EA) na język n8n. Po lekcji **czytasz workflow jak diagram aktywności** i odwrotnie — potrafisz narysować diagram aktywności i zobaczyć w nim workflow.

```mermaid
flowchart LR
    subgraph EA[Świat EA / UML / BPMN]
        E1[Aktor] --> E2[Zdarzenie<br/>start]
        E2 --> E3[Aktywność]
        E3 --> E4[Decyzja]
        E4 --> E5[Aktywność końcowa]
        E5 --> E6[Zdarzenie<br/>koniec]
    end
    subgraph N8[Świat n8n]
        N1[Konto użytkownika] --> N2[Trigger node]
        N2 --> N3[Action node]
        N3 --> N4[IF / Switch node]
        N4 --> N5[Action node]
        N5 --> N6[Wyjście<br/>Telegram/Sheets]
    end
    EA -.->|odpowiada 1:1| N8
```

---

## 2. Koncepcja — wielka tabela mapowań

Tu jest sedno tej lekcji. **Przeczytaj 2 razy**, wracaj do tej tabeli przez cały kurs.

### 2.1 Mapowanie pojęć

| Pojęcie EA / UML / BPMN | Odpowiednik w n8n | Komentarz |
|---|---|---|
| **Aktor** (Actor) | **Konto użytkownika / API klienta / system zewnętrzny** | W n8n „aktorzy” to zewnętrzne usługi, które wywołują webhooki lub na które działamy. |
| **Zdarzenie startowe** (Start Event) | **Trigger node** | Pierwszy node workflow. Definiuje: KTO/CO uruchamia. |
| **Aktywność / akcja** (Activity) | **Action node** (HTTP, Set, Telegram, …) | Pojedynczy krok pracy. |
| **Brama decyzyjna** (Gateway) | **IF / Switch node** | Rozgałęzienie warunkowe. |
| **Brama równoległa** (Parallel Gateway) | **Połączenie wielu strumieni z jednego noda** | n8n ma to natywnie — node z wieloma „output portami”. |
| **Brama łącząca** (Merge Gateway) | **Merge node** | Łączenie strumieni. |
| **Pula / tor** (Pool / Lane) | **(brak bezpośredniego odpowiednika)** | n8n nie ma „torów”. Jeśli potrzebujesz logicznego podziału — stosuj komentarze i sub-workflows. |
| **Obiekt danych** (Data Object) | **Item w przepływie** (`{...}`) | Najważniejsze pojęcie. JSON płynący między nodami. |
| **Komunikat** (Message Flow) | **Webhook / HTTP request** | Komunikacja między systemami zewnętrznymi a workflow. |
| **Sygnał** (Signal Event) | **(brak; emulujemy webhookami)** | n8n nie ma natywnych sygnałów. |
| **Czasownik** (Timer Event) | **Schedule Trigger (Cron)** | Cyklicznie / o określonej godzinie. |
| **Wyjątek** (Error Event) | **Error Trigger / Error output noda** | Łapie błędy i kieruje do osobnej ścieżki. |
| **Sub-proces** (Sub-process) | **Sub-workflow / Execute Workflow node** | Wywołanie innego workflow z tego workflow. |
| **Pętla** (Loop) | **Loop / Split In Batches** | Iteracja po liście itemów. |
| **Stan** (State) | **(zewnętrzny store: Static Data / Sheets / NocoDB)** | n8n nie utrzymuje stanu domyślnie. |

### 2.2 Trzy główne typy triggerów

Trigger jest **kluczowym wyborem architektonicznym**. Determinuje, jak workflow „budzi się do życia”.

| Typ triggera | Node w n8n | Kiedy stosować | Przykład |
|---|---|---|---|
| **Manualny** | `Manual Trigger` | Testy, demo, jednorazowe operacje | Hello World z M0 |
| **Czasowy** | `Schedule Trigger` (Cron) | Regularne zadania | Codzienny briefing 8:00 |
| **Zdarzeniowy (push)** | `Webhook` | System zewnętrzny wysyła dane | Form submitted, GitHub push |
| **Zdarzeniowy (poll)** | `Gmail Trigger`, `Telegram Trigger` itp. | n8n cyklicznie pyta o nowe zdarzenia | Nowy mail w skrzynce |

> **Push vs poll:** Push to natychmiastowe powiadomienie zewnętrzne („masz nowego maila!”). Poll to cykliczne zapytanie („czy mam nowe maile?”). Push jest tańszy i szybszy, ale wymaga publicznego URL-a (M8). Poll działa lokalnie, ale ma latencję i koszt zasobów.

### 2.3 Anatomia danych w n8n — model itemów

**To jest najczęściej źle zrozumiana koncepcja w n8n.** Jeśli załapiesz to teraz, w M2 będzie 3× łatwiej.

**Każdy node przetwarza listę itemów.** Lista wygląda tak:

```json
[
  {"json": {"name": "Anna", "email": "anna@example.com"}},
  {"json": {"name": "Bartek", "email": "bartek@example.com"}},
  {"json": {"name": "Cyprian", "email": "cyprian@example.com"}}
]
```

Każdy item to obiekt z polem `json`. Zawartość `json` to dane biznesowe.

**Kluczowa właściwość:** node dostaje listę i zwraca listę. Może:
- Zwrócić **tę samą liczbę** itemów (transformacja 1:1) — np. Set node.
- Zwrócić **mniej** (filtrowanie) — np. IF node odrzuca itemy nie spełniające warunku.
- Zwrócić **więcej** (rozkład) — np. Split In Batches.
- Zwrócić **agregat** (1 item z wielu) — np. Aggregate node.

**Analogia z UML:** w diagramie aktywności zwykle rysujesz pojedynczy przepływ. W n8n pojedynczy „przebieg” oznacza zwykle przetwarzanie listy. **To jak gdyby każda Twoja aktywność była powtarzana dla każdego elementu listy.**

### 2.4 Ekspresje — jak wyciągać dane między nodami

W każdym polu noda możesz użyć **trybu ekspresji** (`=` na początku pola, lub niebieska ikona „expression”). Najczęstsze wzorce:

| Ekspresja | Co robi |
|---|---|
| `{{ $json.field }}` | Wyciąga pole `field` z aktualnego itemu. |
| `{{ $json["pole z spacją"] }}` | Pole z kluczem zawierającym spację lub myślnik. |
| `{{ $node["NazwaNoda"].json.x }}` | Sięga do dowolnego nodu wcześniej w workflow. |
| `{{ $now }}` | Aktualny czas. |
| `{{ $items().length }}` | Liczba itemów w aktualnym strumieniu. |
| `{{ $json.x + $json.y }}` | Operacje arytmetyczne, JS-style. |
| `{{ $json.array.map(x => x.name).join(", ") }}` | JS-owe transformacje. |

**Reguła:** **90% przypadków** to `{{ $json.field }}`. Resztę poznasz w M2.

---

## 3. Tryb architekta

**Co tu robi Claude — kluczowy use-case dla Twojej filozofii:**

Gdy masz proces zarysowany w głowie i chcesz go zamienić na workflow, Claude może wygenerować **szkic**. Najlepszy prompt:

```
Mam proces:
1. [Krok 1]
2. [Krok 2]
3. [Krok 3]
...

Zaprojektuj workflow n8n. Przedstaw jako:
A) diagram Mermaid z nazwami nodów,
B) tabelę: nr | node | typ | konfiguracja kluczowa | komentarz,
C) pytania, na które potrzebujesz odpowiedzi przed implementacją.

Trzymaj się darmowych integracji. LLM = DeepSeek przez HTTP node.
```

Claude wyprodukuje wam diagram + tabelę. **Twoje zadanie: ocenić, czy ma sens.**

Co konkretnie sprawdzasz w jego propozycji:
1. **Czy trigger pasuje?** Często Claude domyślnie daje webhook tam, gdzie powinien być Cron, lub odwrotnie.
2. **Czy nie ma pętli niejawnej?** Jeśli node X zwraca listę 100 itemów, każdy następny też dostanie 100 — to OK lub problem?
3. **Czy jest error handling?** Claude często zapomina. Pytaj: „co jeśli HTTP request padnie?”
4. **Czy nie ma wycieku tajemnic?** Czy klucze są w Credentials, czy w treści noda?
5. **Czy ekspresje są sensowne?** Sprawdź `{{ }}` — nie ma literówek?

**Nawyk:** każdy szkic od Claude'a przechodzi przez tę 5-checklistę przed implementacją.

---

## 4. Tryb hands-on

### Ćwiczenie A — Czytanie workflow z M0 jako diagram

Otwórz n8n, otwórz workflow „Hello World” z M0. **Bez modyfikowania**, narysuj go jako diagram aktywności w Mermaid (ręcznie lub w VS Code z pluginem Mermaid Preview).

```mermaid
flowchart LR
    A((Start)) --> B[Manual Trigger]
    B --> C[HTTP Request:<br/>GET uselessfacts]
    C --> D[Telegram:<br/>Send Message]
    D --> E((End))
```

**Pytania do siebie:**
- Co jest „aktorem” w tym diagramie?
- Co jest „obiektem danych”? Jak wygląda jego struktura?
- Gdzie jest „brama decyzyjna”? (Spoiler: nie ma.)

### Ćwiczenie B — Projekt workflow w głowie + diagram

Weź **jedną** czynność z ćwiczenia A z L1.1 (wybór: ta z najwyższymi ocenami na 3 osiach). Narysuj **diagram aktywności** w Mermaid w pliku `01-fundamenty/notatki.md`.

Wskazówka — szablon:
```mermaid
flowchart TB
    Start((Start)) --> T[Trigger: ___]
    T --> A1[Akcja 1: ___]
    A1 --> D{Decyzja: ___}
    D -->|tak| A2[Akcja 2a: ___]
    D -->|nie| A3[Akcja 2b: ___]
    A2 --> End((End))
    A3 --> End
```

Wypełnij konkretnymi nazwami. **Nie martw się o realizację techniczną** — chodzi o myślenie procesowe.

### Ćwiczenie C — Sokratejski dialog z Claude

Wklej swój diagram (jako tekst Mermaid) do Claude i zadaj prompt z sekcji „Tryb architekta”. Przeczytaj propozycję. **Wyłap minimum 2 rzeczy, których byś nie zauważył sam** — i wyłap **minimum 1 błąd Claude'a** (z reguły są).

---

## 5. Checkpoint

**Pytanie 1.** Co w n8n odpowiada „bramie decyzyjnej” (gateway) z BPMN?

> _Odpowiedź:_ Node `IF` (binary: tak/nie) lub `Switch` (multi-way: kilka ścieżek na podstawie wartości). Każdy ma osobne wyjścia w UI, do których podpinasz różne nody.

**Pytanie 2.** Co znaczy: „każdy node przetwarza listę itemów”?

> _Odpowiedź:_ Node otrzymuje listę obiektów `[{...}, {...}]`, a nie pojedynczy obiekt. Nawet jeśli w typowym przebiegu jest tylko 1 item, node operuje na liście. To pozwala iterować bez jawnej pętli.

**Pytanie 3.** Kiedy używasz `Schedule Trigger`, a kiedy `Webhook`?

> _Odpowiedź:_ `Schedule Trigger` (Cron) — gdy proces ma być uruchamiany **cyklicznie według czasu** (codziennie o 8:00). `Webhook` — gdy **system zewnętrzny ma sygnalizować zdarzenie** (formularz wysłany, push do GitHuba). Webhook wymaga publicznego URL-a (M8).

**Pytanie 4.** Wybierz właściwą ekspresję, by w polu Telegrama wpisać imię z poprzedniego noda nazwanego „Get User Data”:

A) `{{ $json.imie }}` — z poprzedniego node bezpośrednio.
B) `{{ $node["Get User Data"].json.imie }}` — z dowolnego nazwanego nodu.
C) Obie.

> _Odpowiedź:_ **C — obie**. (A) działa, gdy Telegram jest **bezpośrednio** za „Get User Data”. (B) działa zawsze, ale jest dłuższe. Dobry styl: używaj (A) gdy się da, (B) gdy musisz sięgnąć dalej.

**Mikro-zadanie.** Dodaj do `01-fundamenty/notatki.md` swój diagram z ćwiczenia B + wyniki ćwiczenia C (co Claude wymyślił i co nie tak).

---

## 6. Cheat box

- 🗺️ **Aktor** = konto / API klienta. **Trigger** = zdarzenie startowe. **Akcja** = krok pracy. **IF/Switch** = brama decyzyjna.
- 🗺️ **Item** = `{json: {...}}`. Każdy node przetwarza **listę** itemów.
- 🗺️ **Trzy typy triggerów:** manualny, czasowy (Cron), zdarzeniowy (webhook lub trigger nodu).
- 🗺️ **Ekspresja podstawowa:** `{{ $json.pole }}`. Cross-node: `{{ $node["Nazwa"].json.x }}`.
- 🗺️ **5-checklist Claude'a:** trigger pasuje? niejawne pętle? error handling? sekrety w Credentials? ekspresje czyste?

➡️ **Następna lekcja:** [`lekcja-03-idempotencja-i-granice.md`](./lekcja-03-idempotencja-i-granice.md) — czego klasyczny diagram aktywności Ci NIE pokazuje.
