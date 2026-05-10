# L2.5 · Składnia ekspresji `{{ }}` — wzorce i pułapki

**Czas:** ~60 min · **Wymagania:** L2.1–L2.4 ukończone.

> 🧭 **Tryb architekta — KLUCZOWA LEKCJA RECENZENTA:** ekspresje to miejsce, gdzie Claude **najczęściej się myli** (mylne `$json` vs `$node`, ucieczka cudzysłowów w JSON body, nieobsłużone `null`). Twój główny artefakt to **mentalna checklista pułapek**. Hands-on klikania pomijasz; zamiast tego: dla każdego wzorca z koncepcji wygeneruj z Claude'em mini-przykład, **świadomie poproś o 1 wadliwą wersję i 1 poprawną**, zrecenzuj różnicę. **Mikro-zadanie delegacyjne:** zbuduj `04-architekt-z-claude/biblioteka/05-pulapki-ekspresji.md` — listę 7 najczęstszych błędów ekspresji, każdy z błędną i poprawną wersją + 1-zdaniowym uzasadnieniem.

---

## 1. Cel + diagram

**Cel:** opanować ekspresje na poziomie roboczym. Po lekcji pokrywasz 95% scenariuszy bez zaglądania do dokumentacji n8n. Znasz 5 najczęstszych pułapek i potrafisz je rozpoznać przed Execute.

```mermaid
flowchart LR
    A[Pole noda<br/>tekst] -->|przełącz na expression| B["{{ wyrażenie }}"]
    B --> C[Ewaluacja w runtime]
    C --> D[Wynik:<br/>string / number / object]
```

---

## 2. Koncepcja

### 2.1 Tryb tekstowy vs ekspresja

W n8n każde pole tekstowe ma 2 tryby:
- **Text mode** — wpisany tekst jest dosłowny.
- **Expression mode** — wpisany tekst zawiera ekspresje `{{ ... }}`, ewaluowane w runtime.

**Wskaźnik trybu:** ikona obok pola (kropka pomarańczowa lub niebieska). **Wskaźnik w eksporcie JSON:** wartość zaczyna się od `=` → ekspresja.

```json
"text": "Cześć {{ $json.name }}"     // dosłowny tekst (interpretowany jako string)
"text": "=Cześć {{ $json.name }}"    // ekspresja: wynik to "Cześć Anna"
```

**Najczęstszy błąd:** zapomnienie `=` lub przełącznika trybu. Workflow zwraca dosłownie `"Cześć {{ $json.name }}"` zamiast wartości.

### 2.2 Top 10 ekspresji w 95% przypadków

| # | Ekspresja | Co robi |
|---|---|---|
| 1 | `{{ $json.field }}` | Wartość pola z bieżącego itemu. |
| 2 | `{{ $json["pole z spacją"] }}` | Pole z kluczem zawierającym znak specjalny. |
| 3 | `{{ $json.a.b.c }}` | Zagnieżdżone pole. |
| 4 | `{{ $node["NazwaNoda"].json.x }}` | Cross-node — sięgasz do nodu wcześniej. |
| 5 | `{{ $now }}` / `{{ $today }}` | Aktualna chwila / data. |
| 6 | `{{ DateTime.now().toFormat("yyyy-MM-dd") }}` | Sformatowana data (Luxon). |
| 7 | `{{ $json.tablica.length }}` | Długość tablicy. |
| 8 | `{{ $json.kwota * 1.23 }}` | Operacje arytmetyczne. |
| 9 | `{{ $json.text.toLowerCase() }}` | Operacje stringowe (JS-style). |
| 10 | `{{ $json.tablica.map(x => x.name).join(", ") }}` | Transformacja JS-style. |

### 2.3 Specjalne zmienne globalne

| Zmienna | Co znaczy |
|---|---|
| `$json` | Bieżący item (pole `json`). |
| `$node["X"]` | Wszystkie itemy noda X (pierwsza próba: `$node["X"].json` = pierwszy item). |
| `$items()` | Wszystkie itemy bieżącego wejścia (lista). |
| `$itemIndex` | Index bieżącego itemu w iteracji. |
| `$now` | DateTime aktualne. |
| `$today` | DateTime — początek dzisiejszego dnia. |
| `$workflow.id`, `$workflow.name` | Metadane workflow. |
| `$execution.id` | Unikalny ID bieżącego wykonania (przydatny do logów). |

### 2.4 Daty — biblioteka Luxon

n8n używa **Luxon** (alternatywa dla Moment.js). Najpopularniejsze operacje:

```javascript
{{ $now.toFormat("yyyy-MM-dd HH:mm") }}              // "2026-05-06 14:30"
{{ $now.toISO() }}                                    // "2026-05-06T14:30:00.000+02:00"
{{ $now.minus({ days: 7 }).toFormat("yyyy-MM-dd") }} // tydzień temu
{{ $now.plus({ hours: 3 }).toISO() }}                // za 3h
{{ DateTime.fromISO($json.created_at).toFormat("dd.MM.yyyy") }}
```

Pełna dokumentacja: https://moment.github.io/luxon/

### 2.5 Stringi — najczęstsze operacje

```javascript
{{ $json.text.toLowerCase() }}                  // "hello"
{{ $json.text.toUpperCase() }}                  // "HELLO"
{{ $json.text.trim() }}                         // bez whitespace
{{ $json.text.length }}                         // długość
{{ $json.text.substring(0, 100) }}              // pierwsze 100 znaków
{{ $json.text.replace("foo", "bar") }}          // zamiana
{{ $json.text.split(",") }}                     // tablica po przecinku
{{ $json.text.includes("kluczowe") }}           // bool: czy zawiera
```

### 2.6 Tablice — najczęstsze operacje

```javascript
{{ $json.list.length }}                                  // długość
{{ $json.list[0] }}                                      // pierwszy element
{{ $json.list.slice(0, 5) }}                             // pierwsze 5
{{ $json.list.filter(x => x.active).length }}            // ile aktywnych
{{ $json.list.map(x => x.name).join(", ") }}             // łańcuch nazw
{{ $json.list.reduce((sum, x) => sum + x.amount, 0) }}   // suma
```

### 2.7 5 najczęstszych pułapek

| # | Pułapka | Objaw | Naprawa |
|---|---|---|---|
| 1 | **Brak `=` na początku pola** | Dosłowny tekst „{{ … }}” w wyniku | Włącz tryb expression (przełącznik) |
| 2 | **Zła nazwa noda w `$node["X"]`** | „undefined” lub błąd | Skopiuj nazwę dokładnie z UI |
| 3 | **Pole z myślnikiem przez `.`** | `$json.user-name` jest interpretowane jako odejmowanie | Użyj nawiasów: `$json["user-name"]` |
| 4 | **Spacja w kropce** | `$json. field` — błąd | `$json.field` bez spacji |
| 5 | **Próba użycia `$node["X"]` przed wykonaniem X** | „undefined” | Upewnij się, że X jest **wcześniej** w przepływie |

### 2.8 Szybki debug ekspresji

W **panelu noda** (gdy edytujesz pole) jest **Inline preview** — n8n od razu pokazuje wynik ewaluacji ekspresji dla **pierwszego itemu** wejściowego (jeśli go masz).

**Tip:** kliknij pole, wpisz `{{ $json` — n8n autocompletuje dostępne pola. **Używaj autocomplete** — eliminuje literówki.

---

## 3. Tryb architekta

**Co tu robi Claude:** świetny w pisaniu skomplikowanych ekspresji JS-style.

Prompt:
```
Mam item:
{
  "name": "Anna",
  "events": [
    { "date": "2026-05-01", "type": "registered" },
    { "date": "2026-05-03", "type": "purchase", "amount": 150 }
  ]
}

Daj mi ekspresję n8n, która zwraca:
- sumę pól `amount` z eventów typu "purchase".
Format: pole `value` w Set node, expression mode.
```

**Co decydujesz Ty:**
- Czy ekspresja jest czytelna (dłuższe niż 1 linia → rozważ Code node).
- Czy nie ma „magic numbers” bez komentarza.

**Heurystyka:** jeśli ekspresja przekracza 80 znaków lub zawiera 2+ operacje — przenieś do **Code node** (czytelniej, łatwiej testować).

---

## 4. Tryb hands-on

### Ćwiczenie A — 10 ekspresji

W „Pogoda Test” (z L2.3) lub nowym workflow, w nodzie Set spróbuj wszystkich 10 ekspresji z punktu 2.2. Wynik wyświetl w panelu Output. **Cel:** ekspresja działa, zwraca sensowną wartość, nie wyrzuca błędu.

### Ćwiczenie B — Daty

Workflow:
1. Manual Trigger.
2. Set node z polami:
   - `today` = `={{ $today.toFormat("yyyy-MM-dd") }}`
   - `tydzien_temu` = `={{ $now.minus({ days: 7 }).toFormat("yyyy-MM-dd") }}`
   - `koniec_miesiaca` = `={{ $now.endOf("month").toFormat("yyyy-MM-dd") }}`
   - `dzien_tygodnia_pl` = `={{ ["niedziela","poniedziałek","wtorek","środa","czwartek","piątek","sobota"][$now.weekday % 7] }}`
3. Execute. Sprawdź wartości.

### Ćwiczenie C — Cross-node

Workflow:
1. Manual Trigger.
2. **HTTP Request** (pogoda Warszawa).
3. **HTTP Request** (pogoda Hurghada `27.26, 33.81`). **Zmień nazwę** noda na „Pogoda Hurghada”.
4. **Set:**
   - `warszawa_temp` = `={{ $node["HTTP Request"].json.current_weather.temperature }}`
   - `hurghada_temp` = `={{ $node["Pogoda Hurghada"].json.current_weather.temperature }}`
   - `roznica` = `={{ $node["Pogoda Hurghada"].json.current_weather.temperature - $node["HTTP Request"].json.current_weather.temperature }}`
5. Execute. Sprawdź różnicę temperatur.

> **Konwencja:** jeśli nodów jest dużo, **nadawaj im czytelne nazwy** zamiast „HTTP Request 1, HTTP Request 2”.

---

## 5. Checkpoint

**Pytanie 1.** Pole Set ma wartość: `Cześć {{ $json.name }}`. Co w wyniku?

> _Odpowiedź:_ **Dosłownie** `Cześć {{ $json.name }}` — bo brak `=` (lub przełącznika trybu expression). Aby zadziałało, należy zacząć od `=` lub kliknąć przełącznik trybu.

**Pytanie 2.** Mam item `{ "user-id": 42 }`. Jak wyciągnąć wartość?

> _Odpowiedź:_ `{{ $json["user-id"] }}`. Składnia z kropką (`$json.user-id`) jest interpretowana jako odejmowanie zmiennych `user` i `id`.

**Pytanie 3.** Ekspresja `{{ $node["Get User"].json.email }}` zwraca `undefined`. Możliwe przyczyny?

> _Odpowiedź:_ (1) Node „Get User” nie istnieje (literówka w nazwie). (2) Node „Get User” istnieje, ale jeszcze się nie wykonał (w workflow umieszczony PO bieżącym nodzie). (3) Node się wykonał, ale jego output to lista 0 itemów (`$json` = pusty).

**Pytanie 4.** Mam tablicę itemów na wejściu (5 użytkowników). W Set node piszę `{{ $json.name.toUpperCase() }}`. Co zostanie zrobione?

> _Odpowiedź:_ Set node iteruje po liście (n8n niejawnie pętla). Dla każdego z 5 itemów ekspresja oblicza się osobno, na polu `name` tego konkretnego itemu. Wynik: 5 itemów z polem nameUpper.

**Mikro-zadanie.** Zapisz workflow z ćwiczenia C jako `02-wokabular-n8n/workflows/cross-node-pogoda.json`. W eksporcie sprawdź, jak n8n zapisuje wartości pól z ekspresjami (zwróć uwagę na `=` na początku).

---

## 6. Cheat box

- 🧮 **Tryb expression:** `=…` na początku pola lub przełącznik. **Zawsze sprawdzaj.**
- 🧮 **Top 5:** `$json.x`, `$node["X"].json.y`, `$now`, `DateTime.fromISO(...)`, `array.map().join()`.
- 🧮 **Pola z myślnikiem:** `$json["name-with-dash"]`, NIE `$json.name-with-dash`.
- 🧮 **Inline preview:** edytor pokazuje wynik ekspresji od razu w UI.
- 🧮 **Heurystyka:** ekspresja > 80 znaków → przenieś do Code node.

➡️ **Następna lekcja:** [`lekcja-06-mini-projekt.md`](./lekcja-06-mini-projekt.md) — własny mini-projekt + Checkpoint M2.
