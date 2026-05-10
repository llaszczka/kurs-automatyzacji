# L5.4 · Filtrowanie po istotności + formatowanie Markdown

**Czas:** ~75 min · **Wymagania:** L5.3 ukończona, masz workflow zwracający listę walidnych structured items.

---

## 1. Cel + diagram

**Cel:** z listy 20–30 wpisów ocenionych przez DeepSeek wybierasz **5–10 najlepszych** (po istotności + diversification per kategoria), formatujesz w czytelny Markdown briefingu (z emoji, linkami, tagami) gotowy do Telegrama (L5.5) i Obsidiana (L5.5).

```mermaid
flowchart LR
    VALID[Lista walidnych<br/>z L5.3] --> FILTER[Filter:<br/>istotnosc >= 3]
    FILTER --> SORT[Sort:<br/>istotnosc DESC, kategoria]
    SORT --> CAP[Cap: top 10<br/>z diversification]
    CAP --> FORMAT[Code: format Markdown]
    FORMAT --> READY[Briefing gotowy]
```

---

## 2. Koncepcja

### 2.1 Strategia filtrowania

#### Próg istotności
- **`istotnosc >= 4`** — chcesz tylko must-read. Plus: short briefing. Minus: w słabe dni 0 wpisów.
- **`istotnosc >= 3`** — must-read + ciekawe. Sweet spot dla codziennego briefingu.
- **`istotnosc >= 2`** — wszystko poza spamem. Za dużo, briefing przestaje być briefingiem.

**M5 zaczyna od `>= 3`**. Po tygodniu auto-tuning: jeśli briefing > 10 wpisów → podnieś próg do 4. Jeśli regularnie < 3 wpisów → obniż do „≥3 LUB istotnosc=2 dla swoich top 2 kategorii".

#### Diversification
Bez tego: 5 wpisów, wszystkie kategorii „llm" — bo akurat dziś było gorące. Brakuje świata.

Reguła: **max 3 wpisy per kategoria** w jednym briefingu. Reszta odpada nawet, jeśli istotność wysoka.

### 2.2 Cap top N

Nawet po filtrach możesz mieć 20 wpisów ≥ 3. Briefing 20-pozycyjny to nie briefing. Cap:
- **8–10 wpisów max** dla Telegrama (czytelność).
- **Pełna lista** trafia do Obsidiana (L5.5).

Sortowanie:
1. `istotnosc` DESC.
2. W ramach tej samej istotności — kategoria (deterministyczna kolejność: n8n → llm → automation → engineering → biznes → inne).

### 2.3 Format Markdown briefingu

Cel: czytelność na Telegramie (HTML mode) + parsowalność w Obsidianie (markdown mode).

**Wzorzec briefingu:**
```markdown
📰 *Daily Briefing — 2026-05-06*

_5 wpisów (z 18 kandydatów)_

---

🌟 **5/5 — Must-read**

🛠️ **n8n: Wersja 2.0 wprowadza native AI nodes**
n8n ogłosiło wersję 2.0 z natywnymi nodami do LLM. Eliminuje potrzebę HTTP node dla OpenAI/Anthropic/DeepSeek. Migracja istniejących workflow zalecana w Q3.
🔗 https://blog.n8n.io/2-0-release
🏷️ #n8n #release #ai-nodes

---

⭐ **4/5 — Ważne**

🤖 **Anthropic: Claude Sonnet 4.7 release notes**
Nowa wersja Sonneta z lepszym tool use. Cena bez zmian. Migracja z 4.6: zmień model ID w API, brak breaking changes w prompt format.
🔗 https://anthropic.com/news/claude-4-7
🏷️ #anthropic #claude #release

(...)

---

📂 _Pełne archiwum_: `~/Obsidian/Kurs/daily-briefing/2026-05-06.md`
💰 _Koszt dzisiaj_: $0.00X (X wywołań DeepSeek, Y% cache hit)
```

**Decyzje formatowe:**
- Emoji per kategoria (🛠️ n8n, 🤖 llm, ⚙️ automation, 🧱 engineering, 💼 biznes, 📦 inne).
- Group by `istotnosc` (5 → 4 → 3) z nagłówkiem grupy.
- Każdy wpis: tytuł (bold), streszczenie, link, tagi.
- Stopka: link do pełnego archiwum + koszt (z L5.6).

### 2.4 Telegram limit

Telegram message ma limit **4096 znaków**. Briefing 8 wpisów × ~250 znaków = 2000 znaków = OK. Briefing 20 wpisów = ~5000 = obcięty.

**Strategia:** cap 10 wpisów dla Telegrama → mieści się. Pełna lista do Obsidiana bez limitu.

### 2.5 Code node `Format briefing` — anatomia

```javascript
const items = $input.all().map(i => i.json);

// Sort + cap
const sorted = items.sort((a, b) => b.istotnosc - a.istotnosc);
const capped = sorted.slice(0, 10);

// Diversification — max 3 per kategoria
const perKat = {};
const final = [];
for (const item of capped) {
  perKat[item.kategoria] = (perKat[item.kategoria] || 0) + 1;
  if (perKat[item.kategoria] <= 3) final.push(item);
}

// Group by istotność
const groups = { 5: [], 4: [], 3: [] };
for (const item of final) groups[item.istotnosc]?.push(item);

// Build markdown
const today = new Date().toISOString().split('T')[0];
const emojiKat = { n8n: '🛠️', llm: '🤖', automation: '⚙️', engineering: '🧱', biznes: '💼', inne: '📦' };
const groupLabel = { 5: '🌟 *5/5 — Must-read*', 4: '⭐ *4/5 — Ważne*', 3: '📌 *3/5 — Ciekawe*' };

let md = `📰 *Daily Briefing — ${today}*\n\n_${final.length} wpisów (z ${items.length} kandydatów)_\n\n---\n\n`;

for (const istot of [5, 4, 3]) {
  if (groups[istot].length === 0) continue;
  md += `${groupLabel[istot]}\n\n`;
  for (const it of groups[istot]) {
    md += `${emojiKat[it.kategoria] || '📦'} *${it.title}*\n`;
    md += `${it.streszczenie}\n`;
    md += `🔗 ${it.link}\n`;
    md += `🏷️ ${it.slowa_kluczowe.map(w => '#' + w.replace(/\s/g, '-')).join(' ')}\n\n`;
  }
  md += `---\n\n`;
}

return [{ json: { briefing_md: md, count_final: final.length, count_total: items.length, items_full: items } }];
```

### 2.6 Anty-wzorce formatowania

❌ **Markdown dla Telegrama z `_` i `*` przez Telegram MarkdownV2** — wymaga escapowania znaków specjalnych. Łatwiej: HTML mode w Telegram node.

❌ **Linki bez schematu** (`example.com/foo`) — Telegram nie zrobi z tego clickable.

❌ **Brak fallback gdy 0 wpisów po filtrze** — briefing pusty psuje workflow w L5.5. Daj `briefing_md = "_Dziś brak wpisów spełniających próg ≥ 3._"`.

❌ **Slowa_kluczowe ze spacjami w tagach** — `#sztuczna inteligencja` Telegram interpretuje jako `#sztuczna` + tekst „inteligencja". Replace spacji na `-`.

---

## 3. Tryb architekta

### Prompt do Claude — diversification + format

Iteracyjnie z `biblioteka/refaktoruj-workflow.md` lub `biblioteka/generuj-workflow-od-zera.md`. Daj cel: dodaj **Code node** który filtruje, sortuje, dywersyfikuje per kategoria, i renderuje Markdown w stylu z sekcji 2.3.

Twoja decyzja: jakie emoji, jakie nagłówki grup, jakie tagi. Claude generuje kod, Ty oceniasz wynik na próbce 10 wpisów.

---

## 4. Hands-on

### Ćwiczenie A — Filter + Sort
1. Po Code-walidatorze z L5.3 dodaj **Filter** node: `{{ $json._valid && $json.istotnosc >= 3 }}`.
2. Manual Execute. Sprawdź ile itemów zostało.

### Ćwiczenie B — Code node `Format briefing`
1. Dodaj Code node, wklej kod z 2.5.
2. Execute. Output: 1 item z polem `briefing_md`.
3. Skopiuj `briefing_md` do testowego pliku `notatki-format.md`. Otwórz w VS Code z preview Markdown — wygląda OK?

### Ćwiczenie C — Edge case: 0 wpisów

Tymczasowo zmień Filter na `istotnosc >= 6` (nikt tego nie dostanie). Execute. Co się stanie w Code node?

Popraw Code node, by zwrócił `briefing_md = "_Dziś brak nowych wpisów spełniających próg ≥ 3 (przejrzano N kandydatów)._"` gdy `final.length === 0`.

### Ćwiczenie D — Edge case: ten sam wpis 2× (sanity)

Storage `seen-links` z L5.2 powinien temu zapobiec. Ale sprawdź: dorzuć ręcznie 2× ten sam item do Set z testowymi danymi. Workflow powinien zwrócić go 1× (bo dedup wycina). Jeśli nie — masz problem w L5.2.

### Ćwiczenie E — Audit i kalibracja
Wynik na 7 dni testowych: czy `istotnosc >= 3` daje czytelne briefingi (5-10 pozycji), czy musisz tunować próg / diversification?

Zapisz w `notatki.md` decyzję — jaki próg się sprawdził.

---

## 5. Checkpoint

**Pytanie 1.** Filter `istotnosc >= 4` vs `>= 3` — kompromis?

> _Odpowiedź:_ ≥4 daje must-read only, w słabe dni briefing pusty. ≥3 sweet spot dla codziennego briefingu (5-10 wpisów). Decyzja: zacznij od ≥3, tunuj po tygodniu.

**Pytanie 2.** Diversification — po co?

> _Odpowiedź:_ Bez niej: 8 wpisów wszystkich kategorii „llm" w gorący dzień. Pomijasz n8n / engineering. Max 3 per kategoria = balans.

**Pytanie 3.** Briefing dla Telegrama vs Obsidiana — różnica?

> _Odpowiedź:_ Telegram: cap 10, format z emoji, mieści się w 4096 znaków. Obsidian: pełna lista, bez capa, z metadanymi (cost, kandidatów, frontmatter z YAML). L5.5 obsługuje obie wersje.

**Pytanie 4.** Code node zwraca pusty `briefing_md`. Co dalej?

> _Odpowiedź:_ L5.5 i tak wyśle pustą wiadomość do Telegrama, co jest błędem. Code zawsze powinien zwracać niepusty `briefing_md` — z fallback komunikatem („Dziś brak wpisów…").

**Mikro-zadanie.** Workflow z Filter + Code Format zaimportuj jako `workflows/04-rss-format-draft.json`. Notatka „test edge case 0 wpisów" + decyzja progu w `notatki.md`.

---

## 6. Cheat box

- ✂️ **Filter `istotnosc >= 3`** — sweet spot. Tunuj po tygodniu.
- ✂️ **Diversification: max 3/kategoria** — balansuje briefing.
- ✂️ **Cap top 10** dla Telegrama (limit 4096 znaków).
- ✂️ **Group by istotnosc**: 5 → 4 → 3 z nagłówkami.
- ✂️ **Slowa_kluczowe → tagi:** spacje na `-`.
- ✂️ **Fallback dla 0 wpisów** — niepuste `briefing_md`, zawsze.

➡️ **Następna lekcja:** [`lekcja-05-telegram-i-obsidian.md`](./lekcja-05-telegram-i-obsidian.md) — dostarczenie briefingu i archiwum.
