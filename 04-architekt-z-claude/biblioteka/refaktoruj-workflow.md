# Refaktoruj workflow — czytelność

## Cel
Workflow działa, ale za 3 miesiące go nie zrozumiesz. Refactor: nazwy, Notes, struktura, redundancje.

## Kiedy używać
- Audit zwraca ⚠️ na punktach 6 (nazwy) i 9 (dokumentacja), ale logika OK.
- Przed publikacją workflow do `workflows/` jako gotowy materiał.
- Przed M9 (meta-projekt) — workflow z M2-M8 chcesz uporządkować.

## Prompt do skopiowania

```markdown
Mam działający workflow, ale ma problemy z czytelnością. Zrefaktoruj **bez zmiany logiki**.

## Workflow
{{JSON}}

## Co poprawić

### 1. Nazwy nodów
- Format: `Akcja - Co` lub `Typ - Cel`.
- Przykłady dobre: „HTTP - DeepSeek classify", „Set - Parametry promptu", „IF - tylko z dziś".
- Przykłady złe (do zastąpienia): „HTTP Request", „HTTP Request 1", „Code", „Set".

### 2. Notes (`notes` w JSON)
- Każdy nietrywialny node dostaje 1-2 zdania:
  - Po co ten node tu jest?
  - Co konkretnie robi (jeśli niejasne z konfiguracji)?
  - Jakie są wymagania wejścia?
- Trywialne nody (Manual Trigger, Set z 1 polem) mogą być bez Notes.

### 3. Struktura przepływu
- Czy któryś sub-pipeline da się **wyabstrahować** do osobnego workflow + Execute Workflow?
- Czy są **redundancje** (2 nody robiące to samo, które dałoby się zlać)?
- Czy ekspresje cross-node są czytelne (czy nie powtarza się 5× to samo wyrażenie, które warto wyciągnąć do Set)?

### 4. Komentarze sticky w UI (opcjonalne)
Jeśli workflow ma > 6 nodów, dodaj 1-2 sticky note w n8n grupujące sekcje (np. „Sekcja 1: pobranie danych", „Sekcja 2: LLM", „Sekcja 3: side effects").

## Format odpowiedzi
A) Tabela: stara nazwa → nowa nazwa + uzasadnienie (10-15 wierszy max).
B) **Pełny JSON workflow** po refactorze.
C) Lista refaktorów strukturalnych (jeśli były) — np. „wyciągnięto sub-pipeline X do osobnego workflow".
D) Co celowo zostawiłeś jak było — i dlaczego.

## Anty-wzorce do uniknięcia
- Zmiana logiki (kolejność nodów, parametry HTTP, wartości w Set) — to NIE jest refactor.
- Zmiana id nodów — łamie ekspresje cross-node. Zachowaj id.
- Notes w stylu „ten node robi GET" — to widać. Pisz **dlaczego** node tu jest, nie **co** robi.
```

## Wskazówki
- Zrób backup JSON-a przed refactor. Z poziomu n8n: Download. Z poziomu git: commit.
- Po refactor: **diff** starego i nowego JSON-a (np. w VS Code) — sprawdź, że tylko `name` i `notes` się zmieniły.
- Re-audit. Punkty 6 i 9 → ✅.
