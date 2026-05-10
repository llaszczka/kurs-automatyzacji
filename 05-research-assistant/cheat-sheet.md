# M5 Cheat Sheet — Personal Research Assistant

## Architektura workflow „Daily Briefing"

```
Schedule (cron 0 7 * * *)
  → RSS Read × N (Wariant A do 8 źródeł)
  → Merge
  → Filter (isoDate > now-24h)
  → Sheets Lookup (dedup vs seen-links)
  → Filter (nieznane)
  → Sheets Append (seen-links)
  → Set (param promptu)
  → IF (snippet niepusty)
  → HTTP DeepSeek (streszczacz)
  → Code (Compute usage + cost)
  → Sheets Append (monitoring-llm-koszty)
  → Code (walidator JSON)
  → Filter (_valid && istotnosc >= 3)
  → Code (Format briefing + cost summary)
  → Telegram (HTML, no preview)  ─┐
  → Code (Obsidian markdown)      ├─ równolegle
  → Write File (Vault)            ─┘

+ Error Trigger workflow (osobny, alert na inny chat)
```

## 5 kryteriów źródła RSS (L5.1)

1. Sygnał > szum (3/5 wartościowych z 5 ostatnich wpisów).
2. Stabilna częstotliwość (3-10/tydz idealnie).
3. Język (mix EN/PL świadomy).
4. Format (`description` lub `content` niepuste).
5. Wartość docelowa („chcę wiedzieć: ___" — test 30 sekund).

**Lista:** 5–8 źródeł. Nie więcej.

## Schedule + dedup (L5.2)

- Cron `0 7 * * *` — codziennie 07:00.
- **Filter `isoDate > now-24h`** = pierwszy odsiew.
- **Sheets `seen-links` Lookup → Append** = dedup, klucz `link`.
- **Dedup PRZED LLM**, nie PO (kontrola kosztów).

## DeepSeek — schemat (L5.3)

```json
{
  "streszczenie": "string (3 zdania, max 400 znaków)",
  "kategoria": "n8n" | "llm" | "automation" | "engineering" | "biznes" | "inne",
  "istotnosc": 1-5,
  "slowa_kluczowe": ["string", "string", "string"]
}
```

- `temperature: 0.2`, `max_tokens: 300`, `response_format: json_object`.
- System prompt **stały** (cache hit ~0.7 po kilku dniach).
- Walidator zawsze — 4 pola × 4 sprawdzenia.
- Pusty snippet → IF wytnij PRZED HTTP.

## Skala istotności

| Istot | Co | Przykład |
|---|---|---|
| 5 | Must-read dziś | Breaking change w n8n / DeepSeek |
| 4 | Ważne dla branży | Tutorial z reużywalną techniką |
| 3 | Ciekawe | Spostrzeżenie autorskie |
| 2 | Marginalne | Powtórka znanego |
| 1 | Spam | Clickbait, listicle, sponsored |

## Filtrowanie + format (L5.4)

- **Filter `istotnosc >= 3`** — sweet spot.
- **Diversification: max 3/kategoria.**
- **Cap 10 dla Telegrama** (4096-znaków limit).
- **Group by istotność:** 5 → 4 → 3 z nagłówkami grup.
- **Slowa_kluczowe → tagi:** spacje na `-`.
- **Fallback dla 0 wpisów** — niepuste `briefing_md`.

## Dostarczenie (L5.5)

- **Telegram HTML mode** (mniej escape niż MarkdownV2).
- **disable_web_page_preview: true** (bez tego briefing zalewa się obrazkami).
- **Obsidian Vault** = folder `.md`. n8n pisze plik, Obsidian zauważy.
- **Plik:** `daily-briefing/YYYY-MM-DD.md` z YAML frontmatter (`date`, `cost_usd`, `categories`).
- **Re-run tego samego dnia** = plik nadpisany. OK.
- **continueOnFail dla Write File** — jeśli Vault padnie, Telegram leci.

## Error handling + monitoring (L5.6)

**3 warstwy:**
1. **Retry on Fail** (3× 2s) — HTTP, Telegram, Sheets.
2. **continueOnFail** — Sheets Lookup, Write File.
3. **Error Trigger workflow** — osobny, alert na inny chat.

**Monitoring sheet `monitoring-llm-koszty`:** 12 kolumn.

**Stawki DeepSeek-chat (sprawdź aktualne):**
- prompt cache miss: $0.00014 / 1k tokens
- prompt cache hit:  $0.000014 / 1k tokens (10× tańszy)
- completion:        $0.00028 / 1k tokens

**Budżet M5:** ~$0.30 / mc dla 5 źródeł × 4 wpisów/dzień × 30 dni z cache hit ~0.7.

## Sygnały, że coś się psuje

- 📛 Briefing pusty 2 dni z rzędu → sprawdź `seen-links` (czy dedup nie wycina za dużo).
- 📛 Ten sam wpis wraca 2× → dedup nie działa (Lookup zwraca błąd, idzie continueOnFail).
- 📛 Cache hit ratio < 0.3 po tygodniu → system prompt się zmienia (sprawdź, czy nie modyfikujesz go między uruchomieniami).
- 📛 Koszt > $1.50 / mc → albo lista źródeł za duża, albo dedup nie działa, albo prompt rośnie.
- 📛 Telegram zalewa obrazkami → `disable_web_page_preview` nie ustawione.
- 📛 Plik Obsidiana nie powstaje → ścieżka, brakujący folder, lub typeVersion node Write File.

## Pliki w `05-research-assistant/`

- `MODUŁ.md` — opis modułu, kryteria zaliczenia.
- `lekcja-01-zrodla-rss.md` — wybór źródeł RSS.
- `lekcja-02-schedule-i-dedup.md` — Schedule + dedup.
- `lekcja-03-deepseek-streszczenia.md` — LLM: structured output.
- `lekcja-04-filtr-i-format.md` — filtrowanie + Markdown.
- `lekcja-05-telegram-i-obsidian.md` — dostarczenie.
- `lekcja-06-error-monitoring-checkpoint.md` — odporność + Checkpoint M5.
- `cheat-sheet.md` — ten plik.
- `zrodla-rss.md` — Twoja lista 5-8 źródeł.
- `prompty/briefing-streszczacz.md` — system prompt DeepSeek.
- `workflows/daily-briefing.json` — główny workflow.
- `workflows/daily-briefing-error-trigger.json` — Error Trigger.

## Po M5

- Pierwszy tydzień: codziennie sprawdzaj briefing rano. Co źle? Co za szum? Co brakuje?
- Po tygodniu: kuracja `zrodla-rss.md` + ewentualny tuning progu istotności.
- Po miesiącu: review `monitoring-llm-koszty` — czy budżet się zgadza?
- Następny moduł: **M6 — Generator szkiców UC** (domena B, dane syntetyczne, sekcja regulaminowa pracy etatowej).
