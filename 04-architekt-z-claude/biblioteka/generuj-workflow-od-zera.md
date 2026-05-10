# Generuj workflow od zera

## Cel
Wygenerować nowy workflow n8n od zera w 1–2 iteracjach. Output: importowalny JSON + dokumentacja.

## Kiedy używać
Masz jasny pomysł i specyfikację. Workflow średni-duży (4+ nodów). Styl A z L4.1.

## Prompt do skopiowania

```markdown
{{KONTEKST — wklej z szablon-prompta.md}}

## Zadanie
Zaprojektuj workflow n8n, który:
1. {{KROK 1}}
2. {{KROK 2}}
3. {{KROK 3}}
(...)

## Wymagania techniczne
- Trigger: {{Schedule cron / Webhook / Manual}}
- Krytyczne nodes: {{wymień, jeśli wiesz}}
- Error handling: Retry on Fail dla wszystkich HTTP (3 próby, 2s).
- Limity: {{max wywołań / max tokens DeepSeek}}
- Idempotencja: {{wymagana / nie wymagana — opisz dlaczego}}

## Format wyjścia
A) **Diagram Mermaid** — flowchart LR z nazwami nodów (czytelnymi, opisowymi).
B) **JSON workflow** — kompletny, importowalny do n8n 1.x. Nodes zawierają `notes` (Notes UI).
C) **Tabela nodów:**
   | Nazwa | Typ (n8n-nodes-base...) | Konfiguracja kluczowa | Komentarz |
D) **Pytania otwarte** — czego brakuje, by JSON był produkcyjny (Credentials? chat_id? URL?).

## Przykłady danych
{{Wklej przykładowy input — np. format wpisu RSS, struktura odpowiedzi API}}

## Anty-wzorce do uniknięcia
{{Skopiuj listę z szablon-prompta.md, dorzuć specyficzne dla zadania}}

## Kryteria akceptacji
1. JSON importuje się bez błędu.
2. Każdy node ma czytelną nazwę typu „Akcja - Co".
3. Każdy nietrywialny node ma `notes`.
4. Sekrety przez Credentials.
5. {{KRYTERIUM 5 — specyficzne}}
```

## Wskazówki
- Po dostaniu odpowiedzi → zaimportuj JSON do n8n → uruchom checklist z `checklist-code-review.md`.
- Jeśli Claude pominie sekcję D (pytania) — dopytaj „a o co byś chciał dopytać przed implementacją?".
- `typeVersion` — Claude czasem wpisze nieaktualny. Sprawdź w UI po imporcie.
