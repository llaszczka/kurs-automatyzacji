# L5.5 · Dostarczenie: Telegram + Obsidian Vault

**Czas:** ~75 min · **Wymagania:** L5.4 ukończona, masz workflow zwracający `briefing_md` + `items_full`.

---

## 1. Cel + diagram

**Cel:** briefing trafia w 2 miejsca:
1. **Telegram** — 1 wiadomość, czytelna na telefonie, z linkami do kliknięcia.
2. **Obsidian Vault** — plik `daily-briefing/YYYY-MM-DD.md` z YAML frontmatter (data, koszt, kandydaci, kategorie) + pełną listą wpisów (NIE tylko tych, które trafiły na Telegrama).

```mermaid
flowchart LR
    FORMAT[briefing_md +<br/>items_full z L5.4] --> SPLIT[Split: Telegram / Obsidian]
    SPLIT --> TG[Telegram<br/>sendMessage]
    SPLIT --> OBS_FORMAT[Code:<br/>Obsidian markdown<br/>z frontmatter]
    OBS_FORMAT --> WRITE[Write Binary File<br/>do Vault]
    TG --> END[koniec]
    WRITE --> END
```

---

## 2. Koncepcja

### 2.1 Telegram — node konfiguracja

**Telegram node** (n8n-nodes-base.telegram), operation **Send Message**:
- **Chat ID** — Twój chat_id (z M0.3) przez Credentials lub literal.
- **Text** — `{{ $json.briefing_md }}`.
- **Parse Mode** — `Markdown` (legacy) lub `MarkdownV2` (zalecane, ale wymaga escape).
- **Disable Web Page Preview** — `true` (inaczej każdy link generuje preview, briefing zalewa się obrazkami).

#### MarkdownV2 escape — pułapka

W MarkdownV2 znaki `_*[]()~``>#+-=|{}.!` są specjalne. Jeśli Twój `briefing_md` zawiera np. tytuł „n8n 2.0: AI nodes!" — kropka i wykrzyknik wymagają escape.

**Workaround:** w Code node z L5.4 escape przed zwróceniem `briefing_md`. Lub przejdź na **HTML mode**: zamień `*X*` na `<b>X</b>`, `_X_` na `<i>X</i>`. HTML escape prostszy (tylko `<`, `>`, `&`).

**Decyzja M5:** **HTML mode**. Mniej pułapek.

### 2.2 Obsidian Vault — gdzie pisać

Obsidian to **folder z plikami `.md`**. Vault to ten folder + indeks. Aplikacja Obsidian **nie musi być uruchomiona** — n8n pisze plik, Obsidian go zauważy przy starcie / zauważy automatycznie jeśli włączony.

**Lokalizacja Vault:**
- Wygodne: `C:\Users\Lukasz\Obsidian\Kurs\` (Windows path).
- W n8n używamy POSIX-style: `C:/Users/Lukasz/Obsidian/Kurs/` (slash, nie backslash — Node.js i tak go normalizuje).

**Folder briefingu:** `C:/Users/Lukasz/Obsidian/Kurs/daily-briefing/`. Stwórz ręcznie raz, n8n nie tworzy katalogów.

### 2.3 Format pliku Obsidiana

```markdown
---
date: 2026-05-06
type: daily-briefing
count_total: 18
count_final: 5
cost_usd: 0.0023
cache_hit_ratio: 0.71
categories: [n8n, llm, automation]
tags: [briefing, automatyzacja, daily]
---

# Daily Briefing — 2026-05-06

> 5 z 18 wpisów spełniło próg istotności ≥ 3.

(... ten sam markdown co dla Telegrama ...)

---

## Pełne archiwum (wszystkie 18 kandydatów)

### 5/5 — Must-read
- **n8n: Wersja 2.0 z native AI nodes** — istot 5, kategoria n8n
  - Streszczenie: ...
  - 🔗 https://...
  - 🏷️ #n8n #release

(... 17 więcej wpisów per kategoria, niezależnie od progu ...)

---

## Statystyki

| Kategoria | Liczba | W briefingu |
|---|---|---|
| n8n | 4 | 2 |
| llm | 6 | 2 |
| ... | ... | ... |
```

**Po co frontmatter:**
- Obsidian Dataview (jeśli używasz) może agregować po `cost_usd`, `count_total`.
- Tagi `#briefing #daily` → globalna lista wszystkich briefingów.

### 2.4 Write Binary File node

**Write Binary File** (n8n-nodes-base.writeBinaryFile):
- **File Path** — `C:/Users/Lukasz/Obsidian/Kurs/daily-briefing/{{ $json.filename }}`.
- **Content from** — pole z payloadu, np. `binary_data`.

**Konwersja string → binary:** Code node przed Write Binary File:
```javascript
const md = $input.first().json.obsidian_md;
return [{
  json: { filename: $input.first().json.filename },
  binary: {
    data: {
      data: Buffer.from(md, 'utf-8').toString('base64'),
      mimeType: 'text/markdown',
      fileName: $input.first().json.filename
    }
  }
}];
```

**Alternatywa prostsza:** **Read/Write File from Disk** node (n8n nowsze wersje) — bezpośrednio przyjmuje string. Sprawdź swoją wersję n8n.

### 2.5 Co jeśli plik istnieje?

Jeśli odpalisz workflow 2× w ten sam dzień, plik `2026-05-06.md` się **nadpisze**. Dla M5 to OK (codzienny briefing = 1 plik dziennie). Dla edge case (workflow padł, restart) — plik zostanie zaktualizowany do najnowszej wersji.

**Anty-wzorzec:** dorzucanie do istniejącego pliku (`append`). Trudniejsze, łatwo o duplikaty. Jeśli kiedyś będziesz tego potrzebować — Code node read → modify → write.

### 2.6 Telegram disable preview

Bez `disable_web_page_preview: true` Telegram dla każdego linku ściąga preview (obrazek + opis). Przy 10 linkach → kompletny zalew.

W Telegram node n8n: opcja **Additional Fields** → **Disable Web Page Preview** → `true`.

---

## 3. Tryb architekta

### Prompt do Claude — generuj sekcję dostarczania

Z `biblioteka/generuj-workflow-od-zera.md`:

```markdown
{{KONTEKST}}

## Zadanie
Mam workflow z polem `briefing_md` (gotowy markdown) i `items_full` (tablica obiektów). Dodaj sekcję dostarczania:

1. Telegram sendMessage — `briefing_md` w HTML mode, disable web page preview, chat_id przez Credentials.
2. Code node — buduje pełny markdown Obsidiana z YAML frontmatter (date, count_total, count_final, cost_usd, categories) i pełnym archiwum.
3. Write Binary File (lub Read/Write File from Disk) → `C:/Users/Lukasz/Obsidian/Kurs/daily-briefing/YYYY-MM-DD.md`.

## Wymagania
- Telegram i Write Binary mają ze sobą **nie blokować** się — równoległe wyjścia po Split.
- continueOnFail dla Write Binary (jeśli Vault niedostępny, briefing i tak pojdzie na Telegram).

## Format wyjścia
A) Diagram fragmentu.
B) JSON nodów.
C) Tabela.
D) Pytania.
```

Twoja decyzja: HTML vs MarkdownV2 dla Telegrama, struktura frontmattera dla Obsidiana.

---

## 4. Hands-on

### Ćwiczenie A — Telegram
1. Po Code Format z L5.4 dodaj Telegram node.
2. Konfiguruj: chat_id z Credentials, text = `{{ $json.briefing_md }}`, parse mode = HTML, disable_web_page_preview = true.
3. **Manual Execute.** Sprawdź na telefonie.

**Pułapka:** jeśli Twój briefing jest w `*bold*` (Markdown), HTML mode go nie wyrenderuje. Albo zmień Code Format z L5.4 na HTML (`<b>X</b>`), albo Telegram mode na MarkdownV2.

### Ćwiczenie B — Obsidian — przygotuj Vault
1. Stwórz folder `C:/Users/Lukasz/Obsidian/Kurs` (jeśli nie istnieje).
2. W folderze podfolder `daily-briefing/`.
3. Otwórz Vault w Obsidianie raz, by się zaindeksował.

### Ćwiczenie C — Code: format Obsidian markdown
Dodaj Code node po Format z L5.4:
```javascript
const data = $input.first().json;
const today = new Date().toISOString().split('T')[0];
const cats = [...new Set(data.items_full.map(i => i.kategoria))];
const cost = data._cost_usd || 0;

const fm = `---
date: ${today}
type: daily-briefing
count_total: ${data.count_total}
count_final: ${data.count_final}
cost_usd: ${cost.toFixed(4)}
categories: [${cats.join(', ')}]
tags: [briefing, daily]
---

`;

let archive = `\n## Pełne archiwum (wszystkie ${data.count_total} kandydatów)\n\n`;
for (const it of data.items_full) {
  archive += `- **${it.title}** — istot ${it.istotnosc}, kategoria ${it.kategoria}\n`;
  archive += `  - ${it.streszczenie}\n  - 🔗 ${it.link}\n  - 🏷️ ${it.slowa_kluczowe.join(', ')}\n`;
}

const obs_md = fm + data.briefing_md + archive;
const filename = `${today}.md`;

return [{ json: { ...data, obsidian_md: obs_md, filename } }];
```

### Ćwiczenie D — Write file
**Read/Write File from Disk** (sprawdź wersję n8n):
- File Selector: `Operation` → `Write file to disk`.
- File Path Selector: `C:/Users/Lukasz/Obsidian/Kurs/daily-briefing/{{ $json.filename }}`.
- File Content From: `Property` → `obsidian_md`.

**Manual Execute.** Sprawdź w Obsidianie — pojawił się plik?

### Ćwiczenie E — End-to-end test
Workflow odpal kompletnie (Manual Execute) — od RSS Read po Telegram + Obsidian. Sprawdź:
1. Telegram: 1 wiadomość, linki klikalne, brak preview, format czytelny.
2. Obsidian: plik `daily-briefing/YYYY-MM-DD.md` z frontmatter + briefing + archiwum.

**Iteracja:** jeśli format brzydki — wróć do L5.4 Code, popraw, re-test. Twoja estetyka, Twoja decyzja.

### Ćwiczenie F — Audit
Workflow przez `checklist-code-review.md`. Spodziewane:
- Punkt 7 (idempotencja): re-run tego samego dnia nadpisuje plik. **Akceptujemy** (1 plik / dzień).
- Punkt 9 (Notes): dodaj Notes na Telegram i Write File — co robią, jakie wymagania.

---

## 5. Checkpoint

**Pytanie 1.** Telegram: HTML vs MarkdownV2. Co wybrać dla M5 i dlaczego?

> _Odpowiedź:_ HTML. Mniej znaków do escape (tylko `<`, `>`, `&`), prostszy debug, mniej pułapek z kropkami / wykrzyknikami w tytułach.

**Pytanie 2.** Bez `disable_web_page_preview: true` co się stanie?

> _Odpowiedź:_ Telegram dla każdego linku w briefingu wygeneruje preview (obrazek + opis). Briefing 8 wpisów = 8 obrazków = chaos.

**Pytanie 3.** Vault to folder Obsidiana. Czy Obsidian musi być uruchomiony, by n8n zapisał plik?

> _Odpowiedź:_ Nie. Obsidian to po prostu indeks na folderze .md. n8n pisze plik, Obsidian go zauważy przy starcie lub jeśli ma „Files & Links" auto-update.

**Pytanie 4.** Workflow odpalisz 2× tego samego dnia. Co z plikiem Obsidiana?

> _Odpowiedź:_ Zostanie nadpisany. Akceptujemy — 1 plik / dzień. Jeśli kiedyś chcesz historię uruchomień, dorzuć timestamp do filename: `2026-05-06_07-00.md` vs `2026-05-06_15-30.md`. Dla M5 — bez tego.

**Mikro-zadanie.** Workflow `workflows/05-rss-deliver-draft.json` z Telegram + Obsidian. W `notatki.md` zrzut ekranu (lub tekst) jak wygląda briefing na Telegramie + ścieżka do pliku Obsidiana.

---

## 6. Cheat box

- 📨 **Telegram HTML mode** — prostszy escape niż MarkdownV2.
- 📨 **disable_web_page_preview: true** — bez tego briefing zalewa się obrazkami.
- 📨 **Vault = folder .md** — Obsidian nie musi działać.
- 📨 **Frontmatter YAML** — Dataview / globalne tagi.
- 📨 **Re-run tego samego dnia → plik nadpisany** — akceptujemy.
- 📨 **continueOnFail dla Write File** — jeśli Vault padnie, Telegram i tak idzie.

➡️ **Następna lekcja:** [`lekcja-06-error-monitoring-checkpoint.md`](./lekcja-06-error-monitoring-checkpoint.md) — error handling, retry, monitoring + Checkpoint M5.
