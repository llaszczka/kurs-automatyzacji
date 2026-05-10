# Checkpoint M3 · DeepSeek w n8n

> Test zaliczeniowy modułu **M3 — DeepSeek przez HTTP**.
> **Czas:** ~75 min · **Forma:** 4 pytania kontrolne + Kategoryzator (mini-projekt).

---

## Część A — Pytania kontrolne (25 min)

W `03-deepseek/checkpoint-odp.md`.

### Pytanie 1.
DeepSeek vs OpenAI — strukturalna różnica request / response (na poziomie HTTP).

> _Odp.:_ Praktycznie identyczne — DeepSeek użył endpointu i schematu kompatybilnego z OpenAI Chat Completions. Różnice: (a) URL `api.deepseek.com/chat/completions`; (b) model: `deepseek-chat` zamiast `gpt-4*`; (c) `usage` zwraca dodatkowo `prompt_cache_hit_tokens` (cache 4× tańszy); (d) cennik niższy (~10× przy podobnej jakości). Auth header identyczny: `Authorization: Bearer <key>`.

### Pytanie 2.
Co robi `response_format: { "type": "json_object" }`? Co go nie zastępuje?

> _Odp.:_ Wymusza, by model zwrócił **poprawny JSON** w `choices[0].message.content`. Nie zastępuje walidacji **struktury** (kluczy, typów, enumów) — to musisz zrobić Code-walidatorem. Plus: wymaga, by gdzieś w prompcie pojawiło się słowo „JSON".

### Pytanie 3.
`temperature: 0.1` vs `0.7` — kiedy które?

> _Odp.:_ **0.1 (lub 0.0–0.2)** dla zadań deterministycznych: klasyfikacja, ekstrakcja, structured output, walidowane JSON-y. **0.5–0.7** dla kreatywnych: streszczenia, rewriting, brainstorm. **>0.8** rzadko, tylko gdy świadomie chcesz dywersyfikacji. Domyślny w M3–M7: **0.1–0.2**.

### Pytanie 4.
Wzór kosztu DeepSeek-chat (uproszczony — z cennika 2026-Q1):
```
prompt_miss * $0.27/M + prompt_cache_hit * $0.07/M + completion * $1.10/M
```
Mail z `prompt_tokens=2000, prompt_cache_hit_tokens=1500, completion_tokens=300`. Ile kosztuje?

> _Odp.:_ `prompt_miss = 2000 - 1500 = 500`. Koszt = `500*0.27/1M + 1500*0.07/1M + 300*1.10/1M = 0.000135 + 0.000105 + 0.000330 = $0.000570` (~0.057 grosza). Cache miał ~50% efekt — na tym opiera się ekonomia M5/M7.

---

## Część B — Mini-projekt: Kategoryzator (50 min)

Pełna specyfikacja w `03-deepseek/lekcja-05-mini-projekt-kategoryzator.md`.

**Wymagania:**

- [ ] Workflow zaimportowany z `03-deepseek/workflows/02-kategoryzator.json` **lub** zbudowany od zera.
- [ ] DeepSeek klasyfikuje do 5 kategorii: `tech | biznes | kultura | nauka | inne`.
- [ ] Walidacja JSON (Code) — odrzuca puste / złe enumy / złe typy.
- [ ] **Sheets append**: `czas, tekst, kategoria, confidence, prompt_tokens, completion_tokens, cache_hit_tokens, koszt_usd, valid`.
- [ ] **Telegram**: wynik (gdy `valid=true`) lub alert (gdy `valid=false`).
- [ ] HTTP retry 3×, timeout 30s.
- [ ] **Test 5 różnych tekstów** — każdy z innej kategorii. Wszystkie wpisy w Sheets, dwa Telegramy (wynik + ewentualny alert dla edge case).

**Plik wynikowy:** `03-deepseek/workflows/02-kategoryzator.json` (już dostarczony jako szablon — Twoja konfiguracja credentials).

**Sheets:** „DeepSeek Logs" z 9 kolumnami (z lekcji L3.5).

**Test:** 5 tekstów po jednym z każdej kategorii. Sprawdź:
1. Każdy ma `valid: true`.
2. `confidence` ≥ 0.7 dla 4/5 (1 może być na granicy).
3. Suma `koszt_usd` z 5 wywołań < $0.001.

---

## Kryterium zaliczenia

✅ 4/4 pytania kontrolne.
✅ Workflow działa, 5 testów w Sheets, Telegram dostaje 5 wyników.
✅ Wszystkie 5 testów `valid: true` (jeśli któryś `false` — popraw walidację lub prompt).
✅ Suma kosztu < $0.001 (jeśli więcej — sprawdź `cache_hit_tokens` przy drugim wywołaniu, powinien rosnąć).

Zaliczone? — `M3 ✅ <data>` w `POSTĘP.md`, idziesz do M4 (architekt z Claude).

Nie zaliczone? — pułapki: (a) brak słowa „JSON" w prompcie → DeepSeek nie respektuje `response_format`; (b) `Authorization: Bearer KEY` w nagłówku, nie w body; (c) Sheets credentials wymagają osobnej autoryzacji OAuth — nie pomijaj.
