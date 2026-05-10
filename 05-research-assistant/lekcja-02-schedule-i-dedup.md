# L5.2 · Schedule Trigger, agregacja i deduplikacja

**Czas:** ~75 min · **Wymagania:** L5.1 ukończona, masz `zrodla-rss.md` + `01-rss-merge-draft.json`.

---

## 1. Cel + diagram

**Cel:** workflow odpala się automatycznie codziennie rano, pobiera **tylko nowe wpisy** (z ostatnich 24h, bez duplikatów z poprzednich uruchomień), zwraca jednolitą listę dla L5.3.

```mermaid
flowchart LR
    CRON[Schedule Trigger<br/>codziennie 07:00] --> RSS[RSS Read × N]
    RSS --> MERGE[Merge wszystkich źródeł]
    MERGE --> FILTER[Filter: isoDate > now-24h]
    FILTER --> DEDUP[Dedup vs storage<br/>seen-links]
    DEDUP --> NEW[Lista NOWYCH wpisów]
    NEW --> L53[L5.3 DeepSeek]
```

---

## 2. Koncepcja

### 2.1 Schedule Trigger — anatomia

W n8n: **Schedule Trigger** node (n8n-nodes-base.scheduleTrigger). Tryby:
- **Interval** — co X minut/godzin.
- **Cron** — wyrażenie cron (`0 7 * * *` = 07:00 codziennie).

**Sugestia:** **cron `0 7 * * *`** dla briefingu rano. Cron jest jaśniejszy niż interval przy „raz dziennie".

### 2.2 Strefa czasowa — pułapka

n8n Desktop domyślnie używa **system timezone** Twojego komputera. To jest OK, dopóki:
- Twój komputer **stoi włączony** o 07:00 (Schedule Trigger nie odpali się, gdy n8n śpi).
- Strefa się nie przesunie (DST, podróż).

**Konsekwencja:** dla M5 — n8n Desktop, komputer włączony rano. Dla M8 (T630 self-host 24/7) — to przestaje być problem, bo serwer chodzi cały czas.

### 2.3 Filtr „tylko świeże" — dwa poziomy

#### Poziom 1 — filtr po czasie (`isoDate` > now-24h)

Każdy item ma `isoDate`. Filter node:
```
{{ new Date($json.isoDate) > new Date(Date.now() - 24*60*60*1000) }}
```
Zostawia tylko itemy nie starsze niż 24h.

**Dlaczego nie polegać tylko na tym?** RSS może zwrócić 50 itemów (cały archiwum). 24h filter to dobry pierwszy odsiew, ale **nie jest** dedup — jeśli odpalisz workflow 2× w ciągu 24h, dostaniesz te same wpisy 2×.

#### Poziom 2 — dedup vs storage

Trzymasz **listę widzianych linków/guidów** w trwałym storage. Każdy nowy item sprawdzasz: czy już był? Jeśli tak — wytnij.

### 2.4 Storage dla dedup — 3 opcje

| Opcja | Plus | Minus | Kiedy |
|---|---|---|---|
| **Sheets** | Łatwe do podglądu, działa od razu | Wolne (~500 ms / op), rate limity | M5 (start) |
| **Plik lokalny** (`seen-links.json`) | Najszybsze, brak zależności | Tylko z self-host (M8+), ryzyko utraty | Po M8 |
| **Postgres / SQLite** | Solidne, indexed lookup | Setup | M9+ |

**W M5 używamy Sheets** — sheet `seen-links` z kolumnami: `link` (klucz), `first_seen` (timestamp), `title`. To jest pierwszy moment, w którym workflow ma **stan** poza pamięcią uruchomienia.

### 2.5 Anatomia dedup w n8n

```mermaid
flowchart LR
    NEW[Wpis nowy] --> LOOKUP[Sheets Lookup<br/>seen-links by link]
    LOOKUP --> EXISTS{Istnieje?}
    EXISTS -->|tak| SKIP[Pomiń]
    EXISTS -->|nie| APPEND[Sheets Append<br/>+ przekaż dalej]
    APPEND --> KEEP[Wpis trafia do L5.3]
```

### 2.6 Pułapka: dedup PRZED czy PO LLM?

**PRZED (zalecane):** dedupujesz przed wywołaniem DeepSeek. Płacisz tylko za naprawdę nowe wpisy.

**PO:** dedupujesz dopiero przed wysłaniem na Telegram. Łatwiejsze do testów (zawsze masz coś do streszczenia), ale **marnujesz tokeny** na wpisy, które już widziałeś.

**M5 robi PRZED.** Punkt 8 auditu (kontrola kosztów) tego wymaga.

### 2.7 Pierwsze uruchomienie — bootstrap

Gdy storage jest pusty, **wszystkie** wpisy z ostatnich 24h są „nowe". Jeśli RSS-y zwrócą 30 wpisów, na DeepSeek poleci 30 wywołań × $0.0003 ≈ $0.01. Akceptowalne.

**Anty-wzorzec:** bootstrap z całym archiwum (np. 500 wpisów). Filter `isoDate > now-24h` to zapobiega.

---

## 3. Tryb architekta

### Prompt do Claude — generuj sekcję dedup

Użyj `biblioteka/generuj-workflow-od-zera.md` z M4 — ale celuje w **fragment** workflow (dedup section), nie cały:

```markdown
{{KONTEKST z szablon-prompta.md}}

## Zadanie
Mam workflow który zbiera wpisy RSS z 5 źródeł i ma listę itemów po Filter na `isoDate > now-24h`. Zaprojektuj fragment workflow „dedup":

1. Lookup w Google Sheets (sheet "seen-links", kolumny: link, first_seen, title) — czy `link` z itemu już istnieje?
2. Jeśli istnieje — odrzuć item.
3. Jeśli nie istnieje — zapisz do Sheets (Append) i przekaż dalej.

## Wymagania techniczne
- Nodes: Google Sheets (Lookup row + Append row).
- Sheets Credentials zakładam, że istnieją (typ: Google Sheets OAuth2).
- Continue on fail dla Lookup (gdy sheet pusty na bootstrap).

## Format wyjścia
A) Diagram fragmentu.
B) JSON nodów (tylko ten fragment, nie cały workflow — tak by można wkleić do istniejącego workflow).
C) Tabela nodów.
D) Pytania.
```

**Twoja decyzja architekta:** czy 1 sheet `seen-links`, czy podzielony per źródło? **Jeden** — szukasz po `link` (unikalnym), kategoria mniej istotna.

---

## 4. Hands-on

### Ćwiczenie A — Schedule Trigger
W draft-workflow z L5.1: zamień Manual Trigger na **Schedule Trigger**, cron `0 7 * * *`. Dezaktywuj workflow (nie chcemy żeby się odpalał automatycznie podczas testów). Test przez Manual Execute.

### Ćwiczenie B — Filter po czasie
Dodaj **Filter node** po Merge:
```
{{ new Date($json.isoDate) > new Date(Date.now() - 24*60*60*1000) }}
```
Test: ile itemów zostało? Jeśli 0 — wszystkie wpisy starsze niż 24h, podnieś threshold do 7 dni dla testów (`7*24*60*60*1000`).

### Ćwiczenie C — Sheets `seen-links`
1. Stwórz Google Sheet „Personal Research Assistant" z arkuszem `seen-links`.
2. Kolumny: `link` (A), `first_seen` (B), `title` (C).
3. Wiersz nagłówków + 0 wierszy danych.

### Ćwiczenie D — Dedup z Claude
Użyj prompta z sekcji 3. Wklej output do n8n, połącz z Filter z B. Test:
- Pierwsze uruchomienie: wszystkie itemy „nowe", sheet się zapełnia.
- Drugie uruchomienie 5 minut później: 0 nowych (lub bardzo mało, jeśli RSS dorzucił coś świeżego).

### Ćwiczenie E — Audit i iteracja
Przejdź workflow przez `checklist-code-review.md`. Spodziewane problemy:
- ⚠️ Punkt 7 (idempotencja): co, gdy Sheets Lookup padnie? Item idzie dalej czy odpada?
- ⚠️ Punkt 3 (error handling): retry on Sheets?

Iteracja z `biblioteka/szablon-iteracji.md`. Cel: 8/10+ przed L5.3.

---

## 5. Checkpoint

**Pytanie 1.** Cron `0 7 * * *` — co znaczy?

> _Odpowiedź:_ Codziennie o 07:00 (minute=0, hour=7, day-of-month=*, month=*, day-of-week=*).

**Pytanie 2.** Dlaczego dedup PRZED LLM, nie PO?

> _Odpowiedź:_ Płacisz tokeny za każde wywołanie DeepSeek. Dedup po = marnowanie kosztów na wpisy, które już widziałeś. Punkt 8 auditu (kontrola kosztów).

**Pytanie 3.** Pierwsze uruchomienie — Sheets `seen-links` pusty. Co się stanie z Lookup?

> _Odpowiedź:_ Lookup zwróci 0 wyników → item traktowany jako „nowy" → Append → przekaż dalej. Działa, jeśli **continueOnFail = true** dla Lookup (zerowy wynik to nie błąd, ale niektóre wersje Sheets node krzyczą).

**Pytanie 4.** Workflow odpala się o 07:00, ale komputer śpi. Co?

> _Odpowiedź:_ n8n Desktop = workflow nie odpala się, bo serwer nie działa. Workaround do M8: trzymać komputer włączony (rano dzielnik). Trwałe rozwiązanie: M8 — self-host na T630 24/7.

**Mikro-zadanie.** Workflow z dedup zaimportuj jako `workflows/02-rss-dedup-draft.json`. Sheet `seen-links` ma min. 10 wpisów po pierwszym Manual Execute. Notatka „audit po dedup" w `notatki.md` — wynik 10-punktowej checklisty.

---

## 6. Cheat box

- ⏰ **Schedule Trigger cron** `0 7 * * *` = 07:00 codziennie.
- ⏰ **Filter po `isoDate`** = pierwszy odsiew (24h).
- ⏰ **Dedup vs storage** = drugi, kluczowy odsiew (per `link`).
- ⏰ **PRZED LLM, nie PO** — kontrola kosztów.
- ⏰ **Sheets `seen-links`** dla M5; plik lokalny dla M8+.

➡️ **Następna lekcja:** [`lekcja-03-deepseek-streszczenia.md`](./lekcja-03-deepseek-streszczenia.md) — DeepSeek streszcza, kategoryzuje, ocenia istotność.
