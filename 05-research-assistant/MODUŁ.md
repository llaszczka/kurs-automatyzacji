# M5 · Mini-projekt #1: Personal Research Assistant 🅰️

> **Po module:** masz **agenta dziennego briefingu**, który codziennie rano pobiera RSS-y z 5–8 branżowych blogów, DeepSeek streszcza i ocenia istotność każdego wpisu, najlepsze trafiają na Telegram + archiwum w Obsidianie. Działa 24/7 na n8n Desktop (do M8 migrujemy do self-host).

## Cel modułu

To **pierwszy realny produkt** kursu. Z M0–M4 wzięliśmy klocki: HTTP, DeepSeek, structured output, prompt engineering, code review. Teraz łączymy je w workflow, który **codziennie używa się sam**. Domena A (automatyzacja + analityka IT) — wybrana, bo jest najszybszą drogą do utrzymania nawyku konsumpcji branżowej wiedzy bez czasochłonnego scrollowania.

## Wymagania wstępne

- M0–M4 ukończone.
- Konto Telegram z botem (z M0.3) + chat_id.
- Obsidian zainstalowany; Vault otwarty w lokalizacji znanej n8n (np. `C:\Users\Lukasz\Obsidian\Kurs`).
- Saldo na DeepSeek > $1 (cały moduł zużyje ~$0.20–0.50 przy 5 RSS × 30 dni testów).

## Diagram modułu

```mermaid
flowchart LR
    A[L5.1 Wybór RSS<br/>+ RSS Read node] --> B[L5.2 Schedule + dedup<br/>strategia agregacji]
    B --> C[L5.3 DeepSeek streszcza<br/>3 zd. + kategoria + 1-5]
    C --> D[L5.4 Filtruj + Markdown<br/>formatowanie briefingu]
    D --> E[L5.5 Dostarczenie<br/>Telegram + Obsidian]
    E --> F[L5.6 Error handling<br/>retry, monitoring]
    F --> CP[Checkpoint M5<br/>+ commit do repo]
```

## Lekcje

| # | Lekcja | Czas | Plik |
|---|---|---|---|
| L5.1 | Wybór źródeł RSS + RSS Read node | 75 min | [`lekcja-01-zrodla-rss.md`](./lekcja-01-zrodla-rss.md) |
| L5.2 | Schedule Trigger, agregacja i deduplikacja | 75 min | [`lekcja-02-schedule-i-dedup.md`](./lekcja-02-schedule-i-dedup.md) |
| L5.3 | DeepSeek: streszczenie + kategoria + istotność | 90 min | [`lekcja-03-deepseek-streszczenia.md`](./lekcja-03-deepseek-streszczenia.md) |
| L5.4 | Filtrowanie po istotności + formatowanie Markdown | 75 min | [`lekcja-04-filtr-i-format.md`](./lekcja-04-filtr-i-format.md) |
| L5.5 | Dostarczenie: Telegram + Obsidian Vault | 75 min | [`lekcja-05-telegram-i-obsidian.md`](./lekcja-05-telegram-i-obsidian.md) |
| L5.6 | Error handling, retry, monitoring + Checkpoint M5 | 90 min | [`lekcja-06-error-monitoring-checkpoint.md`](./lekcja-06-error-monitoring-checkpoint.md) |

**Łącznie:** ~8 h.

## Materiały modułu

- [`cheat-sheet.md`](./cheat-sheet.md) — ściąga.
- [`workflows/`](./workflows/) — docelowo `daily-briefing.json` + `daily-briefing-error-trigger.json` (powstają w trakcie modułu).
- [`prompty/`](./prompty/) — `briefing-streszczacz.md` (powstaje w L5.3).
- [`zrodla-rss.md`](./zrodla-rss.md) — Twoja stała lista źródeł (powstaje w L5.1).

## Tryb architekta w M5

Każda lekcja ma sekcję **„Tryb architekta"** — co generujesz / projektujesz z Claude/Sonnetem (poprzez prompty z M4 `biblioteka/`), co decydujesz Ty. M5 to **pierwszy prawdziwy test filozofii** — całe workflow powstaje w dialogu, Ty oceniasz i poprawiasz.

## Kryteria zaliczenia (Checkpoint M5)

1. ✅ Lista 5–8 źródeł RSS w `zrodla-rss.md` z uzasadnieniem każdego.
2. ✅ Workflow `daily-briefing.json` zaimportowany do n8n, przeszedł 10-punktową checklistę z **9–10/10**.
3. ✅ Codzienny Schedule (np. 07:00) **przetestowany min. 3 razy** (3 dni z rzędu lub Manual Execute z innym kursorem dat).
4. ✅ DeepSeek zwraca **walidowane structured output** (3 zdania + kategoria + istotność 1–5).
5. ✅ Dedup działa: ten sam wpis nie trafia do briefingu drugi raz (test: uruchom workflow 2× w 5 min, drugi raz briefing pusty / krótszy).
6. ✅ Telegram dostaje briefing w czytelnym formacie (Markdown z emoji + linki).
7. ✅ Obsidian Vault dostaje plik `daily-briefing/YYYY-MM-DD.md` z pełnym archiwum.
8. ✅ Error Trigger workflow alertuje na Telegram (osobny chat) gdy główny workflow padnie.
9. ✅ Monitoring kosztów (z M3.5) loguje token usage i `cost_usd` per uruchomienie.
10. ✅ Repo: workflow + prompt + lista źródeł zacommitowane do publicznej części repo (bez Credentials, bez chat_id w plikach).

Po spełnieniu — `POSTĘP.md` aktualizujemy i przechodzimy do **M6 — Generator szkiców UC** (domena B).
