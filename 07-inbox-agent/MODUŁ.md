# M7 · Mini-projekt #3: Inbox Agent 🤖

> **Po module:** masz **półautonomicznego agenta** monitorującego Twoją prywatną skrzynkę Gmail. DeepSeek klasyfikuje każdego maila do 1 z 4 akcji, agent **proponuje** akcję na Telegramie, Ty zatwierdzasz przyciskiem callback — dopiero wtedy akcja idzie. To Twój **pierwszy autonomiczny system z bezpiecznikiem człowieka**.

## Cel modułu

To **trzeci i najambitniejszy** mini-projekt kursu (domena F). Z M5 wziąłeś pętlę cron+API+Telegram. Z M6 — multi-step prompting + walidację. Tutaj łączymy je z **pamięcią** i **człowiekiem w pętli**.

Kluczowe nowości:
- **Pętla agenta:** obserwacja → decyzja → propozycja → potwierdzenie → akcja → log.
- **Webhook callback** z Telegrama (przyciski inline) — workflow **czeka** na decyzję.
- **Pamięć:** log decyzji w Sheets + lookup podobnych przypadków w nowych mailach.
- **Bezpieczniki:** rate limit / blocklist / cap dziennego.
- **Tryb dry-run:** agent loguje, co BY zrobił, ale nie wykonuje.

## Wymagania wstępne

- M0–M6 ukończone projektowo. M3 (DeepSeek+structured output) i M4 (prompt engineering) muszą być realnie przepracowane.
- Konto Gmail **prywatne** — nigdy służbowe.
- Bot Telegram + chat_id (z M0.3); ten sam bot, którego używasz w M5.
- Saldo DeepSeek > $1 (M7 zużyje ~$0.30–0.80/tydz przy 30–50 mailach dziennie).
- Akceptacja `RYZYKO.md` (powstaje w L7.1) — Twoja świadoma zgoda na to, że agent ma uprawnienia do Twojej skrzynki.

## Diagram modułu

```mermaid
flowchart LR
    A[L7.1 Architektura agenta<br/>pętla OODA + RYZYKO.md] --> B[L7.2 Gmail<br/>OAuth + polling]
    B --> C[L7.3 DeepSeek decyduje<br/>4 kategorie akcji]
    C --> D[L7.4 HITL<br/>Telegram callback]
    D --> E[L7.5 Pamięć<br/>Sheets + lookup]
    E --> F[L7.6 Bezpieczniki<br/>rate / blocklist / cap]
    F --> G[L7.7 Dry-run + Checkpoint]
```

## Lekcje

| # | Lekcja | Czas | Plik |
|---|---|---|---|
| L7.1 | Architektura agenta + analiza ryzyka | 75 min | [`lekcja-01-architektura-agenta.md`](./lekcja-01-architektura-agenta.md) |
| L7.2 | Gmail w n8n: OAuth, polling, label-based filtering | 90 min | [`lekcja-02-gmail-oauth.md`](./lekcja-02-gmail-oauth.md) |
| L7.3 | DeepSeek decyduje: prompt + structured output | 90 min | [`lekcja-03-deepseek-decyzja.md`](./lekcja-03-deepseek-decyzja.md) |
| L7.4 | Human-in-the-loop: Telegram callback + Wait | 90 min | [`lekcja-04-human-in-the-loop.md`](./lekcja-04-human-in-the-loop.md) |
| L7.5 | Pamięć agenta: log decyzji + lookup | 75 min | [`lekcja-05-pamiec-agenta.md`](./lekcja-05-pamiec-agenta.md) |
| L7.6 | Bezpieczniki: rate, blocklist, daily cap | 75 min | [`lekcja-06-bezpieczniki.md`](./lekcja-06-bezpieczniki.md) |
| L7.7 | Dry-run, testy, włączenie produkcyjne + Checkpoint | 90 min | [`lekcja-07-dry-run-checkpoint.md`](./lekcja-07-dry-run-checkpoint.md) |

**Łącznie:** ~10 h.

## Materiały modułu

- [`cheat-sheet.md`](./cheat-sheet.md) — ściąga.
- [`workflows/`](./workflows/) — `inbox-agent.json` (główny), `inbox-agent-callback.json` (webhook od Telegrama), `inbox-agent-error-trigger.json`.
- [`prompty/`](./prompty/) — `klasyfikator.md` + `lookup.md` (powstają w L7.3 i L7.5).
- [`RYZYKO.md`](./RYZYKO.md) — analiza ryzyka + Twoja deklaracja granic (L7.1).
- [`blocklist.md`](./blocklist.md) — lista nadawców, których agent **nigdy** nie rusza (L7.6).
- [`testy/`](./testy/) — 10 syntetycznych maili testowych do dry-run (L7.7).

## Tryb architekta w M7

W M5/M6 LLM był **transformatorem** (RSS → briefing, notatka → UC). Tutaj LLM jest **decydentem** — wybiera, co zrobić z czyjąś własnością (Twoim mailem). To zmienia rolę architekta:

- W M5/M6: „czy output jest poprawny?".
- W M7: „czy decyzja jest **bezpieczna**?".

Bezpieczeństwo > poprawność. Agent może się **mylić**, ale nigdy nie może **bez Twojej zgody usunąć / wysłać / przekazać** maila. Cała architektura jest podporządkowana tej zasadzie.

## Granica: dlaczego Gmail prywatny, nigdy służbowy

> ⚠️ **Agent NIGDY nie podpina się do skrzynki służbowej.** Powody:
> - Brak DPA między pracodawcą a DeepSeek + Google → potencjalny wyciek danych firmowych do trzeciej strony.
> - Treść maila służbowego = własność pracodawcy; przesyłanie do prywatnego LLM = naruszenie regulaminu.
> - Konsekwencje (utrata pracy, sankcje umowne) są **nieproporcjonalne** do oszczędności czasu.
>
> Agent w pracy = po pisemnej zgodzie IT-Security + DPA z DeepSeek. Tego nie ma. Koniec dyskusji.

## Kryteria zaliczenia (Checkpoint M7)

1. ✅ `RYZYKO.md` — analiza 5 najgorszych scenariuszy + Twoje świadome akcept/mitygacja.
2. ✅ Gmail OAuth skonfigurowany; agent **czyta** z labelu `INBOX/Pending-Agent` (nie z całego INBOX).
3. ✅ `inbox-agent.json` — pętla OODA z 4 kategoriami akcji, pełna walidacja JSON Schema.
4. ✅ Telegram callback działa: workflow **czeka** (Wait/Resume by Webhook), Ty klikasz, akcja idzie. **Default odpowiedzi: ZIGNORUJ.** Brak kliknięcia w 60 min → akcja NIE jest wykonana.
5. ✅ Pamięć agenta: log decyzji do Sheets (≥30 historycznych wpisów po pierwszym tygodniu), lookup do prompta (top-3 podobnych).
6. ✅ Bezpieczniki: blocklist (min. 5 nadawców), daily cap (max N akcji/dzień), rate-limit DeepSeek.
7. ✅ Tryb dry-run działa (zmiana flagi `DRY_RUN=true` w workflow → agent loguje, ale nie wykonuje).
8. ✅ 10 syntetycznych maili testowych w `testy/` przeszło dry-run; 100% propozycji ma sens (Ty jako recenzent).
9. ✅ Error Trigger workflow + monitoring kosztów (jak w M5/M6).
10. ✅ Repo: workflow + prompty + `RYZYKO.md` zacommitowane. **Bez treści realnych maili. Bez chat_id w plikach.**

Po spełnieniu — `POSTĘP.md` aktualizujemy i przechodzimy do **M8 — Self-host na T630**.
