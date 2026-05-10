# M0 · Przygotowanie środowiska

> **Po module:** masz w pełni działające środowisko nauki — n8n uruchamia się jednym poleceniem, klucz DeepSeek wpięty, bot Telegram odpowiada, repo na GitHub gotowe, i przeszedłeś przez pierwszy mini-workflow „Hello World” (HTTP → Telegram).

## Cele modułu

- Zainstalować Node.js i n8n lokalnie.
- Założyć/dosypać klucz DeepSeek i mieć go pod ręką w n8n Credentials.
- Zainstalować Telegrama, utworzyć bota przez `@BotFather`, uzyskać `chat_id` do testów.
- Zainicjalizować repo `kurs-automatyzacji` na GitHub z prawidłowym `.gitignore`.
- **Zbudować i uruchomić pierwszy workflow** — pobranie ciekawostki z publicznego API i wysłanie na Telegrama.

## Wymagania wstępne

- Windows 10/11.
- Konto Google (do późniejszych integracji w M2+).
- Konto GitHub (masz: `llaszczka`).
- ~2 USD na DeepSeek (masz).
- Numer telefonu do założenia Telegrama.

## Diagram modułu

```mermaid
flowchart LR
    A[L0.1: n8n lokalnie<br/>Node.js + n8n] --> D[L0.4: Repo + Hello workflow]
    B[L0.2: DeepSeek<br/>klucz API] --> D
    C[L0.3: Telegram<br/>bot + chat_id] --> D
    D --> E[Checkpoint M0]
```

## Lekcje

| # | Lekcja | Czas | Plik |
|---|--------|------|------|
| L0.1 | Instalacja Node.js + n8n + orientacja w UI | 60 min | [`lekcja-01-n8n-instalacja.md`](./lekcja-01-n8n-instalacja.md) |
| L0.2 | DeepSeek: klucz API, doładowanie, świadomość kosztów | 45 min | [`lekcja-02-deepseek-klucz.md`](./lekcja-02-deepseek-klucz.md) |
| L0.3 | Telegram: bot przez `@BotFather`, `chat_id` | 45 min | [`lekcja-03-telegram-bot.md`](./lekcja-03-telegram-bot.md) |
| L0.4 | Repo na GitHub + Hello workflow + Checkpoint M0 | 90 min | [`lekcja-04-github-i-hello-workflow.md`](./lekcja-04-github-i-hello-workflow.md) |

**Łącznie:** ~4 h. Mieści się w 2 wieczornych blokach.

## Materiały modułu

- **Workflow:** [`workflows/hello-world.json`](./workflows/hello-world.json) — gotowy do importu.
- **Cheat sheet:** [`cheat-sheet.md`](./cheat-sheet.md) — jednostronicowa ściąga.

## Kryteria zaliczenia (Checkpoint M0)

Aby uznać moduł za zaliczony, musisz:

1. ✅ Uruchomić n8n lokalnie i zalogować się na `http://localhost:5678`.
2. ✅ Mieć w n8n Credentials skonfigurowany **DeepSeek HTTP Header Auth** z swoim kluczem.
3. ✅ Otrzymać na Telegrama testową wiadomość od własnego bota (jednorazowo, ręcznie).
4. ✅ Mieć repo `kurs-automatyzacji` na GitHubie z 3 plikami: `README.md`, `.gitignore`, `00-przygotowanie/notatki.md`.
5. ✅ Uruchomić workflow `hello-world.json` i otrzymać na Telegramie ciekawostkę pobraną z API.

Po spełnieniu — w `POSTĘP.md` oznaczamy moduł jako ukończony i przechodzimy do M1.
