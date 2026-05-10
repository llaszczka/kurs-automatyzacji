# L5.6 · Error handling, retry, monitoring + Checkpoint M5

**Czas:** ~90 min · **Wymagania:** L5.5 ukończona, end-to-end workflow działa happy path.

---

## 1. Cel + diagram

**Cel:** workflow działa **24/7** mimo padów RSS, DeepSeek, Telegrama, Obsidiana. Każde uruchomienie zostawia ślad w monitoring sheet (token usage, koszt, status). Krytyczny błąd alertuje na Telegram (osobny chat dla alertów). **Po lekcji robisz Checkpoint M5** (10 punktów) i commit do publicznej części repo.

```mermaid
flowchart LR
    MAIN[Main workflow<br/>L5.1 - L5.5] --> ERR_WF[Error Trigger workflow<br/>alert na Telegram]
    MAIN --> MON[Monitoring:<br/>Code → Sheets append]
    MON --> COST[Sheet: monitoring-llm-koszty]
    ERR_WF --> ALERT[Telegram alert<br/>osobny chat]
```

---

## 2. Koncepcja

### 2.1 Trzy warstwy odporności

#### Warstwa 1 — Retry on Fail per node
Każdy HTTP / API:
- **Retry on Fail: ON**
- **Max Tries: 3**
- **Wait Between Tries: 2000 ms** (lub `exponentialBackoff` jeśli wersja n8n wspiera).

**Co to obejmuje:**
- HTTP DeepSeek (przejściowe 502, rate limit).
- Telegram sendMessage (przejściowe sieciowe).
- Sheets Lookup / Append (rate limit Google).

#### Warstwa 2 — continueOnFail per node
**Niektóre** nody:
- **Sheets Lookup** (dedup): jeśli Sheets niedostępne → traktuj item jako „nieznany" (continueOnFail). Inaczej cały dzienny briefing odpada.
- **Write File Obsidian**: jeśli ścieżka niedostępna → log error, ale Telegram i tak wyśle.

**Inne nody NIE:**
- HTTP DeepSeek (jeśli padnie, item nie ma streszczenia, nie ma sensu pchać dalej).
- Telegram sendMessage (jak nie wyśle, alarm — to **jest** krytyczne).

#### Warstwa 3 — Error Trigger workflow
**Osobny workflow** (n8n-nodes-base.errorTrigger), nie pod-workflow. Odpala się na **uncaught error** w głównym. Wysyła alert na **inny chat Telegram** (np. „Mentor Alerts").

### 2.2 Error Trigger — anatomia

```json
{
  "nodes": [
    { "name": "Error Trigger", "type": "n8n-nodes-base.errorTrigger" },
    { "name": "Format Alert", "type": "n8n-nodes-base.code" },
    { "name": "Telegram Alert", "type": "n8n-nodes-base.telegram" }
  ]
}
```

`Error Trigger` zwraca payload z:
```json
{
  "execution": { "id": "...", "url": "..." },
  "workflow": { "id": "...", "name": "Daily Briefing" },
  "trigger": { "name": "Schedule Trigger", "type": "..." },
  "lastNodeExecuted": "HTTP DeepSeek streszczacz",
  "executionError": { "message": "...", "stack": "..." }
}
```

`Format Alert` Code node:
```javascript
const e = $input.first().json;
const msg = `🚨 <b>Daily Briefing — błąd</b>\n\n`
  + `<b>Workflow:</b> ${e.workflow.name}\n`
  + `<b>Node:</b> ${e.lastNodeExecuted}\n`
  + `<b>Error:</b> <code>${e.executionError.message}</code>\n`
  + `<b>Czas:</b> ${new Date().toISOString()}\n`
  + `<b>Execution:</b> ${e.execution.url}`;
return [{ json: { alert_msg: msg } }];
```

**Telegram Alert:** chat_id ALERTÓW (osobny od głównego briefingu), parse_mode HTML, text = `{{ $json.alert_msg }}`.

### 2.3 W głównym workflow podpiąć Error Trigger

Workflow Settings → **Error Workflow** → wybierz „Daily Briefing — Error Trigger".

**Test:** w głównym workflow tymczasowo zmień URL DeepSeek na zły (`https://api.deepseek.com/v1/zly-endpoint`). Manual Execute. Po 3 retry błąd → Error Trigger → alert na Telegram. **Sprawdź na telefonie.**

### 2.4 Monitoring kosztów — anatomia

Z M3.5 / M4 `biblioteka/dodaj-monitoring.md` masz wzór. Tu konkret dla M5:

**Sheet `monitoring-llm-koszty`:**
| timestamp | workflow | node | model | prompt_tokens | completion_tokens | total | cache_hit | cache_miss | cost_usd | status | item_link |

**Code node „Compute usage":** po HTTP DeepSeek streszczacz, **przed** walidatorem:
```javascript
const items = $input.all();
return items.map(item => {
  const r = item.json;
  const usage = r.usage || {};
  const promptT = usage.prompt_tokens || 0;
  const compT = usage.completion_tokens || 0;
  const cacheHit = usage.prompt_cache_hit_tokens || 0;
  const cacheMiss = usage.prompt_cache_miss_tokens || promptT;

  // DeepSeek-chat pricing (sprawdź aktualne):
  // - prompt cache miss: $0.00014 / 1k tokens
  // - prompt cache hit:  $0.000014 / 1k tokens
  // - completion:        $0.00028 / 1k tokens
  const cost = (cacheMiss * 0.00014 + cacheHit * 0.000014 + compT * 0.00028) / 1000;

  return {
    json: {
      ...r,
      _usage: { promptT, compT, cacheHit, cacheMiss, cost },
      _monitoring_row: {
        timestamp: new Date().toISOString(),
        workflow: 'Daily Briefing',
        node: 'HTTP DeepSeek streszczacz',
        model: r.model || 'deepseek-chat',
        prompt_tokens: promptT,
        completion_tokens: compT,
        total: promptT + compT,
        cache_hit: cacheHit,
        cache_miss: cacheMiss,
        cost_usd: cost,
        status: 'ok',
        item_link: r._item_link || ''
      }
    }
  };
});
```

**Sheets Append** node: Range = `monitoring-llm-koszty!A:L`, columns mapping z `_monitoring_row.*`.

**continueOnFail: true** — jeśli Sheets padnie, briefing i tak idzie.

### 2.5 Daily cost summary — opcjonalnie

Dodatkowy Code node **przed** Telegram, sumuje koszt całego uruchomienia:
```javascript
const items = $input.all().map(i => i.json);
const totalCost = items.reduce((s, i) => s + (i._usage?.cost || 0), 0);
const totalCalls = items.length;
const totalCacheHit = items.reduce((s, i) => s + (i._usage?.cacheHit || 0), 0);
const totalPrompt = items.reduce((s, i) => s + (i._usage?.promptT || 0), 0);
const cacheRatio = totalPrompt > 0 ? totalCacheHit / totalPrompt : 0;

return [{ json: { ..., _cost_usd: totalCost, _cost_summary: `${totalCalls} wywołań · ${(cacheRatio*100).toFixed(0)}% cache hit · $${totalCost.toFixed(4)}` } }];
```

Stopka briefingu (z L5.4) używa `_cost_summary`.

### 2.6 Production-readiness checklist (10 punktów)

**Sprawdź każdy punkt** przed Checkpoint M5:

1. ✅ Schedule Trigger ustawiony (`0 7 * * *`).
2. ✅ Wszystkie HTTP mają Retry on Fail (3 × 2s).
3. ✅ continueOnFail tam gdzie sensowne (Sheets Lookup, Write File).
4. ✅ Error Trigger workflow podpięty + przetestowany (alert dotarł na Telegram).
5. ✅ Monitoring sheet ma min. 10 wierszy z testowych uruchomień.
6. ✅ Walidator DeepSeek odrzuca malformed (test: ręcznie zwróć z HTTP zły JSON).
7. ✅ Dedup działa (test: 2× run w 5 min, drugi raz briefing pusty / krótszy).
8. ✅ Telegram disable_web_page_preview: true (briefing nie zalewa się obrazkami).
9. ✅ Obsidian plik powstaje z frontmatter + pełnym archiwum.
10. ✅ Wszystkie sekrety w Credentials, brak `sk-...` / `chat_id` w polach.

---

## 3. Tryb architekta

### Prompt do Claude — Error Trigger workflow

Z `biblioteka/dodaj-error-handling.md`:

```markdown
{{KONTEKST}}

## Zadanie
Stwórz osobny workflow „Daily Briefing — Error Trigger". Działa jako Error Workflow dla głównego workflow „Daily Briefing".

Specyfikacja: sekcja 2.2 z lekcji-06.

## Format wyjścia
A) Diagram (3 nodes).
B) Pełny JSON workflow do importu.
C) Instrukcja podpięcia jako Error Workflow.
```

Wynik → import → przypnij do głównego workflow.

### Prompt do Claude — refactor monitoringu

Z `biblioteka/dodaj-monitoring.md`. Wklej aktualny JSON głównego workflow + sekcja 2.4. Cel: monitoring-row trafia do Sheets, nie blokując głównego pipeline'u.

---

## 4. Hands-on

### Ćwiczenie A — Retry on Fail
Otwórz każdy HTTP / Telegram / Sheets node. Settings → Retry on Fail = ON, Max Tries = 3, Wait = 2000.

### Ćwiczenie B — continueOnFail
Sheets Lookup (dedup) i Write File (Obsidian) — Settings → Continue on Fail = ON.

### Ćwiczenie C — Error Trigger workflow
Wygeneruj z prompta z sekcji 3. Importuj jako osobny workflow. Settings głównego workflow → Error Workflow → wybierz Error Trigger workflow. Test (sekcja 2.3).

### Ćwiczenie D — Monitoring
1. Stwórz sheet `monitoring-llm-koszty` z 12 kolumnami (sekcja 2.4).
2. Dodaj Code node „Compute usage" + Sheets Append (continueOnFail).
3. Dodaj Code node „Cost summary" przed Telegram, użyj `_cost_summary` w stopce briefingu (L5.4 Code Format).
4. Manual Execute. Sprawdź sheet — wiersze są.

### Ćwiczenie E — End-to-end test
1. Manual Execute pełny workflow.
2. Sprawdź: Telegram OK, Obsidian plik OK, monitoring sheet OK, Error Trigger nie odpalił się (bo nie było błędu).
3. Symuluj błąd (zły URL DeepSeek), Manual Execute. Po 3 retry → Error Trigger → alert na Telegram.

### Ćwiczenie F — Aktywuj Schedule
Workflow → toggle „Active" w prawym górnym rogu. Schedule Trigger zacznie odpalać o 07:00.

**Pierwsza noc:** ustaw budzik na 07:05 i sprawdź telefon. Jeśli briefing przyszedł — działa. Jeśli nie — sprawdź:
- n8n było włączone (proces n8n nie umarł)?
- Schedule wykonał się (Executions log)?
- Czy nie był błąd (Error Trigger powinien alertować)?

---

## 5. Checkpoint M5

> Wypełnij każdy z 10 punktów z `MODUŁ.md`. Każdy ✅ albo ⚠️ z opisem co jeszcze.

### Pytania kontrolne

**Pytanie 1.** Retry on Fail vs continueOnFail — różnica?

> _Odpowiedź:_ Retry — n8n próbuje 3× zanim uzna node za failed. continueOnFail — przy failed, item idzie dalej (nie blokuje całego workflow). Często łączysz: HTTP ma Retry (3 próby), Sheets ma continueOnFail (jak padnie, briefing idzie dalej).

**Pytanie 2.** Error Trigger workflow vs try/catch w Code — kiedy?

> _Odpowiedź:_ Error Trigger to **globalna** sieć bezpieczeństwa dla całego workflow (uncaught errors). try/catch w Code — gdy chcesz lokalnie obsłużyć konkretny błąd parsowania / walidacji bez zatrzymywania workflow. M5 używa **obu**.

**Pytanie 3.** Schedule odpaliło się o 07:00, ale briefing nie przyszedł. Co sprawdzasz?

> _Odpowiedź:_ (1) Executions log w n8n — czy workflow się odpalił? (2) Jeśli tak — czy zakończył się błędem (Error Trigger powinien alertować). (3) Telegram Alert — co mówi? (4) Jeśli workflow ani się nie odpalił — czy n8n proces żyje? Czy komputer był włączony?

**Pytanie 4.** Monitoring zwraca koszt $0.05 na pojedyncze uruchomienie. Czy to dużo?

> _Odpowiedź:_ Dla 1 uruchomienia × 5 wpisów = drogo (powinno być ~$0.001). Sprawdź: cache_hit_ratio (powinien rosnąć po 3-4 dniach do ~0.7), liczba wywołań (czy dedup działa). $0.05 × 30 dni = $1.50/mc — akceptowalne, ale nie idealne.

### Mikro-zadanie checkpointu

1. Sprawdź wszystkie 10 punktów z `MODUŁ.md`. W `notatki-checkpoint-m5.md` zaznacz każdy ✅ / ⚠️ z komentarzem.
2. Eksportuj finalny workflow jako `workflows/daily-briefing.json` + `workflows/daily-briefing-error-trigger.json`.
3. Commit do publicznej części repo (BEZ Credentials, BEZ chat_id w plikach):
   - `05-research-assistant/MODUŁ.md`
   - `05-research-assistant/lekcja-*.md`
   - `05-research-assistant/cheat-sheet.md`
   - `05-research-assistant/zrodla-rss.md`
   - `05-research-assistant/prompty/briefing-streszczacz.md`
   - `05-research-assistant/workflows/daily-briefing.json` (z placeholderami zamiast Credentials)
   - `05-research-assistant/workflows/daily-briefing-error-trigger.json`
4. Aktualizuj `POSTĘP.md`: M5 ukończone, następny M6.

---

## 6. Cheat box

- 🛡️ **3 warstwy:** Retry on Fail / continueOnFail / Error Trigger workflow.
- 🛡️ **Error Trigger = osobny workflow**, podpięty przez Workflow Settings → Error Workflow.
- 🛡️ **Telegram Alert na osobny chat** — alerty nie mieszają się z briefingiem.
- 🛡️ **Monitoring: każde wywołanie LLM → 1 wiersz w Sheets**. continueOnFail.
- 🛡️ **Cache hit ratio rośnie** — po 3-4 dniach ~0.7. Stały system prompt.
- 🛡️ **Pierwsza noc: budzik 07:05** — sprawdź, czy działa.

➡️ **Następny moduł:** **M6 — Generator szkiców UC** (domena B). Po M5 zaktualizuj `POSTĘP.md` i commit do repo.
