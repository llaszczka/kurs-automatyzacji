# L2.2 · Model danych — items, JSON, struktura przepływu

**Czas:** ~75 min · **Wymagania:** L2.1 ukończona.

> 🧭 **Tryb architekta:** to lekcja **konceptualna**. Koncepcję czytasz uważnie — w 99% błędów, jakie wygeneruje Claude w workflow, źródłem będzie błędne rozumienie modelu „lista itemów”. Hands-on (klikanie) **pomijaj** — jeśli chcesz zobaczyć itemy w praktyce, użyj prompta z `04-architekt-z-claude/biblioteka/`: poproś Claude o 3 mini-workflow demonstrujące typowe scenariusze (1 item, N itemów, transformacja N→1). Importujesz, oglądasz, recenzujesz.
>
> **Mikro-zadanie delegacyjne:** napisz prompt do Claude'a: „Podaj 5 przykładów, gdy programista myli `$json` z `$items()` w n8n — dla każdego pokaż błędny i poprawny zapis ekspresji”. Zapisz wynik do `notatki-l2-2.md`.

---

## 1. Cel + diagram

**Cel:** opanować model itemów w n8n — najczęściej źle rozumiane pojęcie wśród początkujących. Po lekcji **wiesz dokładnie, co dostaje node na wejściu i co produkuje na wyjściu**, w każdym scenariuszu.

```mermaid
flowchart LR
    A[Node A produkuje<br/>listę itemów<br/>1, 2, 3, ...] --> B[Node B<br/>iteruje przez listę]
    B --> C[Node B zwraca<br/>swoją listę itemów]
```

---

## 2. Koncepcja

### 2.1 Item — fundamentalna jednostka

W n8n każdy node operuje na **liście itemów**. Każdy item to obiekt:

```json
{
  "json": {
    "name": "Anna",
    "email": "anna@example.com",
    "age": 32
  },
  "binary": { /* opcjonalnie pliki */ }
}
```

Pole `json` zawiera dane biznesowe. Pole `binary` (rzadko, tylko dla plików) zawiera załączniki.

**Lista itemów** wygląda tak:

```json
[
  { "json": { "name": "Anna" } },
  { "json": { "name": "Bartek" } },
  { "json": { "name": "Cyprian" } }
]
```

**Każdy node przetwarza listę.** Nawet jeśli typowo jest 1 element.

### 2.2 Reguła iteracji — automatyczna pętla

**Najważniejsza reguła w n8n:** node, który dostanie listę N itemów, **automatycznie zostanie wywołany N razy**, raz na każdy item.

Przykład: HTTP Request dostaje 3 itemy z różnymi `email`. Node automatycznie wykonuje 3 zapytania HTTP — po jednym dla każdego itemu. Bez pętli, bez if'ów.

**Konsekwencja:** w polach noda używasz ekspresji odnoszących się do **bieżącego itemu**: `{{ $json.email }}`. n8n samo iteruje.

### 2.3 Kategoryzacja nodów wg liczności wyjścia

| Kategoria | Wejście | Wyjście | Przykłady |
|---|---|---|---|
| **1:1** | N | N | Set, HTTP, większość action |
| **1:0+** | N | 0 do N | IF (filtruje), Filter |
| **1:N+** | N | więcej | Split In Batches, Item Lists |
| **N:1** | N | 1 (agregat) | Aggregate, Merge w trybie merge |
| **trigger** | — | 1 zwykle | Manual Trigger, Schedule, Webhook |

### 2.4 Skąd biorą się listy?

Najczęstsze źródła list o liczbie > 1:

| Źródło | Przykład |
|---|---|
| **API zwraca tablicę** | RSS Feed Read → 20 najnowszych wpisów |
| **Sheets / NocoDB** | Read All Rows → 50 wierszy |
| **Gmail Trigger** | Polling: 5 nowych maili |
| **Split In Batches** | Wymuszone rozbicie 1 dużego itemu na N |

**Najczęstsze źródła list o liczbie 1:**
- Manual Trigger.
- Webhook (1 request = 1 item).
- HTTP Request typu „get one” (np. losowa ciekawostka z M0).
- Schedule Trigger.

### 2.5 Pułapka: niejawna „pętla”

Wyobraź sobie:
- RSS zwraca 20 wpisów (lista 20 itemów).
- HTTP Request woła DeepSeek dla każdego (20 wywołań API!).
- Telegram Send Message 20 razy.

**Jeśli nie kontrolujesz** ile itemów płynie, możesz nadać 20 powiadomień zamiast 1 (i zapłacić 20× za API). To jest „niejawna pętla”, która często bywa nieintencjonalna.

**Jak kontrolować liczność:**
- **Limit** w nodzie źródłowym (np. RSS: max 5 najnowszych).
- **IF / Filter** filtruje zbyt wiele itemów (np. tylko z dzisiejszej daty).
- **Aggregate** zlepia listę w 1 item z polem `items: [...]`.
- **Split In Batches** świadomie steruje rozmiarem partii.

### 2.6 Inspector — Twoje radio diagnostyczne

Po wykonaniu noda w UI po prawej stronie pojawia się **panel Output**. Pokazuje listę itemów wynikowych w 3 trybach:
- **Table** (najczytelniejszy dla danych tabelarycznych).
- **JSON** (najwierniejszy oryginałowi).
- **Schema** (struktura bez wartości).

**Zawsze sprawdzaj output po pierwszym uruchomieniu.** „Działa” w n8n znaczy „node nie wyrzucił błędu”, nie „dane są poprawne”.

---

## 3. Tryb architekta

**Co tu robi Claude:** świetny w odpowiadaniu na pytania typu „dlaczego workflow zwrócił X itemów zamiast Y”. Prompt do debugowania:

```
Mój workflow [opis]:
- Node 1 (RSS) zwrócił [liczba] itemów.
- Node 2 (HTTP) zwrócił [liczba] itemów.
- Node 3 (Telegram) wykonał się [liczba] razy.

Spodziewałem się [liczba] wykonań Telegrama, dostałem [liczba].
Wyjaśnij dlaczego i zaproponuj poprawkę.
```

**Co decydujesz Ty:** **świadomie projektuj liczność**. Każdy node powinien być zaprojektowany z myślą „przyjmuję 1 czy listę?”. Brak tej świadomości = AW1 z M1 (automatyzacja niezrozumianego procesu).

---

## 4. Tryb hands-on

### Ćwiczenie A — Demo modelu danych

Zaimportuj `02-wokabular-n8n/workflows/01-przeplyw-itemów.json` (utworzymy go za chwilę).

```
Manual Trigger → Code (generuje listę 5 itemów) → Set (transformuje każdy) → IF (filtruje) → Telegram-test (wyświetla wynik jako 1 wiadomość)
```

Wykonaj. Zobacz w panelu Output każdego noda, jak listy zmieniają się z każdym krokiem.

### Ćwiczenie B — Tworzenie tego workflow ręcznie

Nowy workflow „Przepływ Itemów”:

1. **Manual Trigger.**
2. **Code** node (search: „Code”). W polu „JavaScript Code” wklej:
   ```javascript
   return [
     { json: { id: 1, name: "Anna",   age: 25 } },
     { json: { id: 2, name: "Bartek", age: 30 } },
     { json: { id: 3, name: "Cyprian", age: 17 } },
     { json: { id: 4, name: "Dorota", age: 45 } },
     { json: { id: 5, name: "Edward", age: 12 } }
   ];
   ```
3. **Set / Edit Fields** node:
   - Mode: „Manual Mapping”.
   - Add Field: `nameUpper`, value (Expression): `={{ $json.name.toUpperCase() }}`.
   - Add Field: `isAdult`, value (Expression): `={{ $json.age >= 18 }}`.
   - **Keep all other fields**: ON.
4. **IF** node:
   - Condition: `{{ $json.isAdult }}` `equals` `true`.
5. Z portu **„true”** IF: **Aggregate** node (search: „Aggregate”).
   - Aggregate: „All Item Data (Into a Single List)”.
   - Put Output in Field: `dorosli`.
6. Klikaj **Execute Step** na każdym nodzie po kolei i obserwuj `Output`.

> **Co zauważ:**
> - Po Code: 5 itemów.
> - Po Set: 5 itemów (z dodatkowymi polami).
> - Po IF (true): tylko itemy z `isAdult=true` (Anna, Bartek, Dorota = 3).
> - Po Aggregate: **1 item** z polem `dorosli` zawierającym tablicę 3.

7. Zapisz jako „Demo Modelu Danych”. Eksportuj jako `02-wokabular-n8n/workflows/01-przeplyw-itemów.json`.

### Ćwiczenie C — Sprawdzenie w Output Panel

Powtórz Execute na całym workflow (przycisk dolny). Otwórz panel Output dla każdego noda. **Naucz się przełączać Table / JSON / Schema.**

Pytanie: ile itemów ma node Aggregate na wyjściu i co jest w polu `dorosli`?

---

## 5. Checkpoint

**Pytanie 1.** W n8n słowo „item” oznacza:

A) Pojedyncze pole JSON-a.
B) Obiekt w liście, którą przetwarza node, z polem `json` zawierającym dane.
C) Cały JSON workflow.

> _Odpowiedź:_ **B.**

**Pytanie 2.** Node HTTP Request dostaje 10 itemów na wejściu. Co domyślnie zrobi?

> _Odpowiedź:_ Wykona 10 zapytań HTTP — po jednym na każdy item. Każdy item generuje osobne wywołanie. To jest „niejawna pętla”.

**Pytanie 3.** Mam workflow: RSS (20 wpisów) → DeepSeek HTTP → Telegram. **Co zmienisz, by zaoszczędzić koszty API?**

> _Odpowiedź:_ Wstaw **Limit / Filter / IF** przed DeepSeek, by przepuszczać tylko np. 3 najnowsze (lub tylko te z dziś). Alternatywa: Aggregate przed DeepSeek, by w 1 prompcie streszczać listę 20 (1 wywołanie zamiast 20 — taniej, ale jeden duży prompt).

**Mikro-zadanie.** W workflow „Demo Modelu Danych” zmień warunek IF na `age >= 30`. Uruchom. **Sprawdź w Output**, ile itemów wpada do gałęzi „true” i co znajduje się w polu `dorosli` po Aggregate.

---

## 6. Cheat box

- 📦 **Item:** `{ json: { ...dane... } }`. Każdy node operuje na **liście itemów**.
- 📦 **Niejawna pętla:** N itemów na wejściu = N wywołań noda. **Świadomie projektuj liczność.**
- 📦 **Kategorie:** 1:1, 1:0+ (filter), 1:N+ (split), N:1 (aggregate).
- 📦 **Output Panel:** sprawdzaj **zawsze** po pierwszym Execute. Tryby: Table / JSON / Schema.
- 📦 **Code node:** alternatywa, gdy Set / IF nie wystarczą. JS-style.

➡️ **Następna lekcja:** [`lekcja-03-nodes-operacyjne.md`](./lekcja-03-nodes-operacyjne.md) — top 4 nody operacyjne.
