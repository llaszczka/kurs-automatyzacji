# Dodaj monitoring — token usage + koszt

## Cel
Każde wywołanie LLM loguje `prompt_tokens`, `completion_tokens`, `cost_usd` do Sheets / pliku. Bez przebudowy głównej logiki.

## Kiedy używać
Workflow wywołuje DeepSeek (lub inny LLM) i nie wiesz, ile Cię kosztuje. Punkt 8 auditu (kontrola kosztów) ma ⚠️ lub ❌.

## Prompt do skopiowania

```markdown
Dodaj monitoring kosztów do mojego workflow z LLM.

## Workflow
{{JSON}}

## Co ma się logować
Każde wywołanie HTTP DeepSeek (`/v1/chat/completions`) ma trafić do Sheets jako jeden wiersz:
- `timestamp` — ISO datetime.
- `workflow_name` — z `$workflow.name`.
- `model` — z odpowiedzi DeepSeek (`response.model`).
- `prompt_tokens` — z `response.usage.prompt_tokens`.
- `completion_tokens` — z `response.usage.completion_tokens`.
- `total_tokens` — suma.
- `cache_hit_tokens` — z `response.usage.prompt_cache_hit_tokens` (jeśli pole istnieje).
- `cache_miss_tokens` — z `response.usage.prompt_cache_miss_tokens`.
- `cost_usd` — wyliczony: `(prompt_tokens * 0.00014 + completion_tokens * 0.00028) / 1000`. Stawki za 1k tokenów dla DeepSeek-chat (sprawdź aktualne).
- `status` — „ok" / „error".

## Architektura
- **Code node „Compute usage + cost"** po każdym HTTP DeepSeek. Wylicza `cost_usd` lokalnie.
- **Sheets Append** logujący wiersz do `monitoring-llm-koszty` (nazwa Sheet).
- Logowanie nie blokuje głównego pipeline'u — jeśli Sheets padnie, główny workflow działa dalej (continueOnFail = true).

## Format odpowiedzi
A) Co zmieniłeś — lista (które nodes dodane, gdzie wpięte).
B) **Pełny JSON workflow** z dorzuconym monitoringiem.
C) **Code node "Compute usage + cost"** — pełny kod JS.
D) **Schemat Sheets** — nazwa kolumn, kolejność (dla 1 razu setupu).
E) Pytanie: czy chcesz drugi workflow „Daily cost report"? (suma kosztów dziennych z wczoraj na Telegram o 8:00).

## Anty-wzorce do uniknięcia
- Liczenie kosztu w Sheets formułą — kruche (zmienia się przy edycji).
- Logowanie blokujące główny pipeline — jeden pad Sheets = workflow nie działa.
- Stawki cen wpisane w 5 miejscach — wyciągnij do 1 stałej w Code node.
```

## Wskazówki
- Dziennie sprawdzaj `monitoring-llm-koszty`. Jeśli koszt dzienny > $0.10 → audyt, gdzie idą pieniądze.
- Cache hit ratio = `cache_hit_tokens / prompt_tokens`. Cel: > 0.6 dla powtarzalnych workflow.
- Stawki DeepSeek mogą się zmienić — trzymaj je w `00-przygotowanie/cheat-sheet.md` lub Sheets „config".
