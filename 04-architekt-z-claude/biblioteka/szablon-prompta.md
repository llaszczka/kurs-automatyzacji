# Szablon prompta — master template (7 elementów)

## Cel
Punkt wyjścia do każdego prompta generującego workflow n8n. Wszystkie inne meta-prompty bazują na tym szablonie.

## Kiedy używać
Zawsze, gdy chcesz nowy workflow w Stylu A (pełny brief). Dla Stylu B (konwersacyjny) wystarczy sam `## Kontekst`.

## Prompt do skopiowania

```markdown
## Kontekst
- Stack: n8n (self-host w przyszłości, lokalnie teraz, Windows + Node.js).
- LLM: DeepSeek przez HTTP, Credentials typu Header Auth.
- Powiadomienia: Telegram (chat_id w Credentials).
- Filozofia: architekt + AI — chcę rozumieć wynik, nie tylko skopiować.

## Zadanie
{{ZADANIE — 3-7 punktów co workflow ma robić}}

## Wymagania techniczne
- Nodes: {{LISTA — np. Schedule, HTTP, Set, IF, Telegram}}
- Error handling: Retry on Fail dla HTTP (3 próby, 2s odstęp).
- Sekrety: Credentials, NIE wartości w polach.
- Idempotencja: {{tak/nie/nie dotyczy}}.
- Limity kosztów: {{np. max 10 wywołań DeepSeek na 1 uruchomienie}}.

## Format wyjścia
A) Diagram Mermaid z nazwami nodów.
B) Pełny JSON workflow (importowalny do n8n 1.x).
C) Tabela: nazwa noda | typ | konfiguracja kluczowa | komentarz.
D) Pytania, na które potrzebujesz odpowiedzi przed implementacją.

## Przykłady
{{INPUT/OUTPUT — dla najmniej oczywistych części}}

## Anty-wzorce do uniknięcia
- Code node, gdy wystarczy Set.
- Sekrety w polach (`Bearer YOUR_KEY`).
- Pętle ręczne, gdy wystarczy automatyczna iteracja n8n.
- Placeholdery typu „YOUR_API_KEY_HERE" — zamiast tego daj referencję do Credentials.
- Zadanie noda zaszyte w nazwie typu „HTTP Request 3" zamiast „HTTP - DeepSeek classify".

## Kryteria akceptacji
1. JSON się importuje bez błędu.
2. Wszystkie nody mają sensowne nazwy.
3. {{KRYTERIUM 3 — specyficzne dla zadania}}
4. {{KRYTERIUM 4 — specyficzne dla zadania}}
5. Brak sekretów w polach.
```

## Wskazówki
- Sekcję `## Kontekst` trzymaj **stałą** — kopiuj między promptami.
- Sekcje `## Zadanie`, `## Przykłady`, `## Kryteria akceptacji` — **zmieniaj** każdorazowo.
- Jeśli pomijasz element (np. brak `## Przykłady`), zaznacz to świadomie — nie zostawiaj pustej sekcji.
