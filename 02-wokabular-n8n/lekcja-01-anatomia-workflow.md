# L2.1 · Anatomia workflow — trigger, nody, połączenia

**Czas:** ~60 min · **Wymagania:** M1 ukończone, n8n działa.

> 🧭 **Tryb architekta dla całego M2** (zob. `MODUŁ.md`): koncepcję czytasz, hands-on traktujesz jako fallback. Workflow zamawiasz u Claude'a i recenzujesz jego JSON. Ta lekcja jest **wyjątkiem** — w niej **otwierasz JSON ręcznie**, żeby raz zobaczyć anatomię od środka. Bez tego nie umiałbyś czytać tego, co Claude generuje.

---

## 0. Czego uczysz się JAKO ARCHITEKT

1. **Czytanie workflow JSON** — od dziś każdy wynik Claude'a oceniasz patrząc w plik, nie tylko w UI.
2. **Mentalna mapa graf-skierowany ↔ Mermaid ↔ n8n JSON** — to ten sam obiekt w 3 reprezentacjach. Recenzujesz jeden, decydujesz w drugim.
3. **Słownictwo komentarzy do Claude'a:** „dodaj node typu Action po triggerze”, „przekieruj główny output IF na branch true do…”. Bez tego nie umiałbyś instruować precyzyjnie.

---

## 1. Cel + diagram

**Cel:** zrozumieć **fizyczną strukturę** workflow w n8n — jak wygląda pod spodem (JSON), jak edytor wizualnie reprezentuje to, co fizycznie jest grafem skierowanym, i jakie są reguły kolejności wykonania.

```mermaid
flowchart LR
    subgraph Edytor[Co widzisz w UI]
        UI1[Canvas z prostokątami]
        UI2[Linie między nimi]
    end
    subgraph JSON[Co jest pod spodem]
        J1["nodes: [...]"]
        J2["connections: {...}"]
    end
    Edytor -.->|Save / Download| JSON
    JSON -.->|Import / Open| Edytor
```

---

## 2. Koncepcja

### 2.1 Workflow to graf skierowany

Wizualnie: prostokąty (nody) i strzałki (połączenia).
Pod spodem: JSON z dwiema kluczowymi sekcjami: `nodes` (lista) i `connections` (mapowanie).

Otwórz w VS Code `00-przygotowanie/workflows/hello-world.json`. Zauważ:

```json
{
  "nodes": [...],         // lista nodów (każdy ma id, name, type, parameters, position)
  "connections": {        // KTO → KOGO
    "Manual Trigger": {
      "main": [[{ "node": "HTTP Request - Random Fact", "type": "main", "index": 0 }]]
    },
    ...
  }
}
```

**Reguła:** w `connections` nazwy nodów (`name`) są kluczami. Jeśli zmienisz nazwę noda w UI, n8n aktualizuje `connections` automatycznie.

### 2.2 Trzy klasy nodów

| Klasa | Charakterystyka | Przykłady |
|---|---|---|
| **Trigger** | Pierwszy node workflow. Definiuje, co go uruchamia. | Manual Trigger, Schedule Trigger, Webhook, Gmail Trigger |
| **Action** | Wykonuje akcję, transformuje dane, woła API. | HTTP Request, Set, Telegram, Google Sheets |
| **Logic** | Steruje przepływem (rozgałęzienie, łączenie, pętla). | IF, Switch, Merge, Loop |

Każdy workflow **musi** mieć dokładnie **jeden** trigger (wyjątkowo: Webhook + Schedule jako 2 niezależne wejścia do tego samego workflow — rzadkie).

### 2.3 Sekwencja vs równoległość

n8n wykonuje nody **sekwencyjnie** w kolejności po połączeniach. Ale node może mieć **wiele wyjść** (np. IF: true / false) lub **wiele wejść** (Merge).

```mermaid
flowchart LR
    T[Trigger] --> A[Action 1]
    A --> I{IF}
    I -->|true| B[Action 2a]
    I -->|false| C[Action 2b]
    B --> M[Merge]
    C --> M
    M --> D[Action końcowa]
```

**Co warto wiedzieć:** gdy node ma wiele wyjść (IF/Switch), tylko jedno z nich „aktywuje się” w danym przebiegu (zależnie od warunku). Ale jeśli na wejściu jest **wiele itemów**, każdy item może iść inną gałęzią — częsta pułapka.

### 2.4 Output ports — wizualna konwencja

W edytorze z prawej strony noda widzisz **kropki** = porty wyjściowe.
- Większość nodów: 1 port → 1 strzałka dalej.
- IF: 2 porty (true / false).
- Switch: N portów (jeden per case + default).
- Niektóre dedykowane nody (np. error trigger): osobny port „error”.

### 2.5 Sterowanie wykonaniem — Execution Order

n8n 1.x ma 2 tryby (Settings → Workflow → Execution Order):
- **v1** (domyślny, polecany) — bardziej przewidywalny, deterministyczny.
- **v0** (legacy) — używany w starych workflow.

**Zostaw v1** — wszystkie nasze workflow używają.

### 2.6 Notes — wbudowana dokumentacja w nodzie

Każdy node ma pole „Notes” (kliknij ikonę 💬 lub w panelu noda). **Używaj** dla nietrywialnych nodów. Notatki są częścią eksportu JSON i są widoczne w UI.

---

## 3. Tryb architekta

**Co tu robi Claude:** w tej lekcji — generator gotowych workflow-szkiców, który Ty czytasz i poprawiasz.

Prompt do generowania szkicu:

```
Wygeneruj workflow n8n w formacie JSON dla scenariusza:
[opis 3-5 zdań].

Wymagania:
- Składnia n8n 1.x (najnowsza).
- Każdy node ma `name`, `type`, `parameters`, `position`.
- Sekcja `connections` poprawnie mapuje przepływ.
- Klucze trzymaj w Credentials (placeholder „PUT_CREDENTIAL_ID_HERE”).
- Użyj jak najprostszego zestawu nodów.

Wytłumacz potem każdy node 1 zdaniem.
```

**Co decydujesz Ty:** czy struktura jest poprawna, czy nie ma duplikatów, czy nazwy są czytelne. Eksportowany JSON od Claude'a często wymaga drobnych poprawek (np. zła wersja `typeVersion`).

**Praktyczna wskazówka:** zawsze najpierw **zaimportuj wygenerowany JSON do n8n** — jeśli się otworzy bez błędów, jest składniowo OK. Dopiero potem analizuj logikę.

---

## 4. Tryb hands-on

### Ćwiczenie A — Anatomia w UI

1. Uruchom n8n (`n8n start`).
2. Otwórz workflow „Hello World” z M0 (lub zaimportuj `00-przygotowanie/workflows/hello-world.json`).
3. **Najedź na każdy node** — zauważ:
   - Nazwa (góra prostokąta).
   - Typ ikony (różne dla różnych typów).
   - Liczba portów wyjściowych (kropki z prawej).
4. **Kliknij dwukrotnie** na node „HTTP Request - Random Fact”. Otworzy się panel konfiguracji. Po prawej: zakładka „Settings” → znajdź pole „Notes”.

### Ćwiczenie B — Anatomia w JSON

1. W edytorze tekstowym (np. VS Code) otwórz `00-przygotowanie/workflows/hello-world.json`.
2. Znajdź sekcję `nodes`. Policz, ile jest nodów. (3.)
3. Znajdź sekcję `connections`. Narysuj na kartce strzałki, które tam widzisz.
4. Wróć do n8n — czy strzałki w UI zgadzają się z tym, co odczytałeś z JSON?

### Ćwiczenie C — Tworzenie workflow z gałęzią IF

Nowy workflow:
1. Workflows → **+ Add workflow**.
2. **Manual Trigger** → klik **+** → wyszukaj **Set** (Edit Fields) → dodaj pole `liczba` z wartością `=42` (tryb expression).
3. Klik **+** za Set → wyszukaj **IF** → dodaj warunek: `{{ $json.liczba }}` `>` `10`.
4. Z portu „true” IF dodaj **Set** z polem `wynik` = `"duża"`.
5. Z portu „false” IF dodaj **Set** z polem `wynik` = `"mała"`.
6. Zapisz jako „IF Demo”.
7. **Execute workflow.** Zauważ, która gałąź się aktywowała.
8. Zmień wartość `liczba` na `5`. Uruchom ponownie. Inna gałąź aktywna.

> **To jest Twój pierwszy workflow z rozgałęzieniem.** Zostaw go — przyda się w L2.3.

---

## 5. Checkpoint

**Pytanie 1.** Co znajduje się w sekcji `connections` JSON-a workflow?

> _Odpowiedź:_ Mapowanie KTO → KOGO. Klucz to nazwa noda źródłowego, wartość to lista nodów docelowych z numerem portu wyjściowego.

**Pytanie 2.** Workflow ma 1 trigger i 5 action nodów ułożonych w prostą linię. Ile portów wyjściowych ma każdy z nich?

> _Odpowiedź:_ Każdy ma 1 port (chyba że któryś to IF/Switch — wtedy 2+). Liniowy workflow = 1 port wyjściowy na node.

**Pytanie 3.** Co się stanie, jeśli dwukrotnie zmienisz nazwę noda („HTTP Request” → „API Call” → „Get Data”)?

> _Odpowiedź:_ n8n automatycznie aktualizuje wszystkie odniesienia w `connections` i ekspresjach (`$node["..."]`). To bezpieczne. Ale jeśli edytujesz JSON ręcznie i zmieniasz nazwę tylko w `nodes[].name`, a zostawiasz starą w `connections` — workflow przestanie się ładować.

**Mikro-zadanie.** Eksportuj workflow „IF Demo” (menu „⋮” → Download) i zapisz jako `02-wokabular-n8n/workflows/if-demo.json`. Otwórz plik w VS Code, znajdź sekcję `connections`. Zobacz jak n8n zapisuje rozgałęzienie IF (lista list, gdzie outer index to numer portu wyjściowego).

---

## 6. Cheat box

- 🧬 **Workflow = JSON** z `nodes: [...]` + `connections: {...}`.
- 🧬 **3 klasy nodów:** Trigger (start), Action (robi coś), Logic (steruje).
- 🧬 **Workflow ma dokładnie 1 trigger** (zwykle).
- 🧬 **Porty wyjściowe:** 1 (zwykle), 2 (IF), N (Switch).
- 🧬 **Notes** w nodzie = wbudowana dokumentacja, eksportowana w JSON.
- 🧬 **Execution Order:** v1 (domyślne), zostaw.

➡️ **Następna lekcja:** [`lekcja-02-model-danych.md`](./lekcja-02-model-danych.md) — items, JSON, fluktuacje.
