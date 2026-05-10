# Postęp — Kurs Automatyzacji od Zera do Milionera

> Plik aktualizowany przez mentora po każdej zakończonej lekcji. Otwórz nową sesję frazą **„kontynuuj kurs”** — mentor odczyta ten plik i wskaże następny krok.

---

## Status ogólny

- **Aktualny etap:** **Etap 4 + Etap 5 ZAKOŃCZONE** — wszystkie 9 modułów rozpisane + materiały produkcyjne dostarczone. **2026-05-10: rebalans filozofii kursu** — M0/M1.5/M2 przerobione pod cel „architekt + AI jako wykonawca” (uczeń deleguje, nie klika).
- **Ostatnia aktywność:** 2026-05-10 — rebalans po L0.3: zaktualizowano `SYLLABUS.md` (nowy „Format pojedynczej lekcji”), `PROFIL_UCZNIA.md` (cel główny doprecyzowany), wszystkie lekcje M0 (L0.1–L0.4) — sekcje „Tryb architekta” zamienione z „Claude nic nie robi” na ścieżkę domyślną z gotowymi promptami; dodano sekcję „Czego uczysz się jako architekt”. M1.5 i M2 (MODUŁ.md + L2.1–L2.6) — banery trybu architekta + przerobiony L2.6 (mini-projekt teraz przez delegację, mierzymy T1/T2/N zamiast „czasu klikania”). Biblioteka promptów rośnie od L0.1 (nie dopiero od M4).
- **Następny krok:** **Faza realizacji** — uruchomienie M0 jako uczeń. Test sesji: wklej zawartość sekcji 7 `MENTOR_SONNET.md` na początku rozmowy z Sonnetem 4.6, niech przeczyta `POSTĘP.md` i zaproponuje L0.1. **Decision Point M4** uruchamia się po realizacji L4.4. **Decision Point #2** po realizacji L9.5.

## Etapy projektowania kursu (Opus)

- [x] **Etap 1** — Wywiad (12 pytań) → `PROFIL_UCZNIA.md`
- [x] **Etap 2** — Raport badawczy → `RAPORT_BADAWCZY.md`
- [x] **Etap 3** — Szkic syllabusa zaakceptowany → `SYLLABUS.md`
- [x] **Etap 4** — Rozwinięcie modułów (M0–M9) ✅
- [x] **Etap 5** — Produkcja materiałów (lekcja demo M3.5 ✅, `02-kategoryzator.json` ✅, 10 promptów w `biblioteka/` ✅, 5 checkpointów ✅, cheat sheety M2/M3/M4 ✅, `MENTOR_SONNET.md` ✅)

## Realizacja kursu (Sonnet — po ukończeniu projektowania)

> Wypełniam po Etapie 5. Każda zakończona lekcja: data + krótka notatka + ewentualne pytania na potem.

| Moduł | Lekcja | Status | Data | Notatka |
|-------|--------|--------|------|---------|
| M0    | L0.1 | ✅ | 2026-05-08 | n8n zainstalowany, UI działa, Manual Trigger przetestowany. |
| M0    | L0.2 | ✅ | 2026-05-08 | Klucz DeepSeek wygenerowany, Credential "DeepSeek API" w n8n zapisany. |
| M0    | L0.3 | ✅ | 2026-05-09 | Bot Telegram utworzony, chat_id uzyskany, Credential "Telegram API" w n8n zapisany, test wysyłki przeszedł. |
| M0    | L0.4 | ✅ | 2026-05-10 | Repo na GitHub, .gitignore, hello-world.json zaimportowany i uruchomiony. Ciekawostka dotarła na Telegram. Stack M0 potwierdzony end-to-end. |
| M1    | L1.1–L1.5 | ⏳ rozpisany, czeka na realizację przez ucznia | — | Moduł konceptualny. Artefakt końcowy: `01-fundamenty/moja-mapa-procesow.md`. |
| M2    | L2.1–L2.6 | ⏳ rozpisany, czeka na realizację przez ucznia | — | Hands-on. Mini-projekt: `pogoda-mini-projekt.json` + pomiar czasu „od pomysłu do działającego workflow”. |
| M3    | L3.1–L3.5 | ⏳ rozpisany, czeka na realizację przez ucznia | — | DeepSeek przez HTTP, structured output, walidacja, monitoring kosztów w Sheets. Mini-projekt: `02-kategoryzator.json`. |
| M4    | L4.1–L4.4 | ⏳ rozpisany, czeka na realizację przez ucznia | — | Praca z Claude jako współ-architekt. Biblioteka 10 meta-promptów + checklist 10-punktowa. **Decision Point** po L4.4. |
| M5    | L5.1–L5.6 | ⏳ rozpisany, czeka na realizację przez ucznia | — | Personal Research Assistant — codzienny briefing RSS+DeepSeek+Telegram+Obsidian. Mini-projekt domeny A. |
| M6    | L6.1–L6.6 | ⏳ rozpisany, czeka na realizację przez ucznia | — | Generator szkiców UC — pipeline 3-etapowy DeepSeek (aktorzy → scenariusz → GUI), Docs+Mermaid+MD, biblioteka 30 wzorców, `REGULAMIN.md`. Wyłącznie dane syntetyczne, sprzęt prywatny. |
| M7    | L7.1–L7.7 | ⏳ rozpisany, czeka na realizację przez ucznia | — | Inbox Agent — pętla OODA na prywatnym Gmail, 4 kategorie akcji, HITL przez Telegram callback (Wait/Resume), pamięć w Sheets z lookup top-3, 3 bezpieczniki, DRY_RUN, regression set 10 maili. `RYZYKO.md` z 3-zasadową konstytucją. |
| M8    | L8.1–L8.5 | ⏳ rozpisany, czeka na realizację przez ucznia | — | Self-host na T630 — Debian + hardening + Docker stack (postgres/n8n/nocodb/caddy/cloudflared/uptime-kuma), backupy z restore, Cloudflare Tunnel zamiast forwardu portów, migracja Desktop→T630, monitoring 5 endpointów. |
| M9    | L9.1–L9.5 | ⏳ rozpisany, czeka na realizację przez ucznia | — | Meta-projekt — integracja 3 agentów przez Knowledge Hub (4 tabele append-only), Notification Bus, dashboard 360° w NocoDB, portfolio GitHub z trybem hybrydowym, `MENTOR_SONNET.md` (handoff Opus→Sonnet), `RETROSPEKTYWA.md`, Decision Point #2. |

## Pytania do wyjaśnienia / decyzji w przyszłości

_(rzeczy, które wyniknęły w trakcie i czekają na decyzję)_

- _(pusto)_

## Eskalacje Sonnet → Opus

_(sytuacje, w których Sonnet zalecił sesję z Opusem)_

- _(pusto)_
