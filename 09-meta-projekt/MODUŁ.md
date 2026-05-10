# M9 · Meta-projekt: Ekosystem + handoff do Sonneta 🎓

> **Po module:** masz **kompletny ekosystem** — 3 mini-projekty (M5/M6/M7) zintegrowane w jeden organizm ze wspólną bazą wiedzy + dashboardem 360° + portfolio na GitHubie + plikiem `MENTOR_SONNET.md`, który pozwala kontynuować naukę z tańszym modelem. **To koniec kursu projektowanego z Opusem.**

## Cel modułu

Zamiast budować kolejny mini-projekt, **integrujemy** to, co masz. Trzy agenty stają się **ekosystemem**:
- Research Assistant (M5) → zasila wspólną bazę wiedzy „Knowledge Hub".
- UC Generator (M6) → publikuje wzorce do biblioteki szablonów w Hub.
- Inbox Agent (M7) → czyta z Hub reguły blocklist + szablony odpowiedzi.

Drugi cel: **handoff Opus → Sonnet**. `MENTOR_SONNET.md` to prompt + protokół, który Sonnet czyta na początku każdej sesji nauki, by prowadzić Cię tak, jak Opus prowadził projektowanie.

## Wymagania wstępne

- M0–M8 ukończone projektowo. **M8 obowiązkowy** — meta-projekt zakłada, że ekosystem żyje na T630, nie na laptopie.
- 3 mini-projekty zmigrowane do T630 (z L8.5).
- NocoDB działa (z L8.4) — to baza ekosystemu.
- Konto GitHub z publicznym repo `kurs-automatyzacji` (lub fork prywatny + showcase publiczny — z `PROFIL_UCZNIA.md`).

## Diagram modułu

```mermaid
flowchart LR
    A[L9.1 Architektura ekosystemu<br/>Knowledge Hub + Notification Bus] --> B[L9.2 Integracja<br/>3 agenty piszą/czytają z Hub]
    B --> C[L9.3 Dashboard<br/>NocoDB widok 360°]
    C --> D[L9.4 Portfolio GitHub<br/>README + screenshoty + LinkedIn]
    D --> E[L9.5 MENTOR_SONNET.md<br/>+ Checkpoint końcowy + retro]
```

## Lekcje

| # | Lekcja | Czas | Plik |
|---|---|---|---|
| L9.1 | Architektura ekosystemu (Hub + Bus + Dashboard) | 75 min | [`lekcja-01-architektura-ekosystemu.md`](./lekcja-01-architektura-ekosystemu.md) |
| L9.2 | Integracja: 3 agenty rozmawiają przez Hub | 90 min | [`lekcja-02-integracja-agentow.md`](./lekcja-02-integracja-agentow.md) |
| L9.3 | Dashboard 360° w NocoDB | 60 min | [`lekcja-03-dashboard.md`](./lekcja-03-dashboard.md) |
| L9.4 | Portfolio na GitHub + LinkedIn | 75 min | [`lekcja-04-portfolio.md`](./lekcja-04-portfolio.md) |
| L9.5 | `MENTOR_SONNET.md` + Checkpoint końcowy + retrospekcja | 90 min | [`lekcja-05-mentor-sonnet-koniec.md`](./lekcja-05-mentor-sonnet-koniec.md) |

**Łącznie:** ~6 h.

## Materiały modułu

- [`cheat-sheet.md`](./cheat-sheet.md) — ściąga modułu.
- [`MENTOR_SONNET.md`](./MENTOR_SONNET.md) — finalny artefakt L9.5; prompt + protokół dla Sonneta.
- [`RETROSPEKTYWA.md`](./RETROSPEKTYWA.md) — Twoja własna retro po kursie (L9.5).
- [`schemat-hub.md`](./schemat-hub.md) — schema NocoDB Knowledge Hub (L9.1).

## Tryb architekta w M9

W M5–M8 architektem byłeś **na poziomie modułu**. Tu architektem jesteś **na poziomie systemu**: jakimi kontraktami agenty się komunikują, gdzie żyje stan, jak zapobiegasz race conditions. Nie ma już „nowych klocków" do nauki — używasz tych z M0–M8 świadomie, na poziomie integratora.

## Ostatni Decision Point

Przed L9.5 robisz **Decision Point #2**: czy filozofia „architekt + AI" rzeczywiście pasuje do Twoich celów? Trzy możliwe odpowiedzi:
- **TAK** — `MENTOR_SONNET.md` to Twój dalszy plan. Sonnet prowadzi naukę, Opus na eskalacje.
- **CZĘŚCIOWO** — coś działa, coś nie. Modyfikujesz `MENTOR_SONNET.md`, dopisujesz, czego unikać.
- **NIE** — kurs dał wartość, ale dalej pójdziesz inaczej (np. zatrudnić juniora analityka, zostać przy ręcznym EA). Wtedy `MENTOR_SONNET.md` zastępujesz `RETROSPEKTYWA_KONIEC.md`.

Wszystkie odpowiedzi są **OK**. Cel kursu to **świadoma decyzja**, nie konkretny wynik.

## Kryteria zaliczenia (Checkpoint M9 — końcowy)

1. ✅ NocoDB Knowledge Hub z 4 tabelami: `daily_briefings`, `uc_patterns`, `agent_decisions`, `notification_log`.
2. ✅ Każdy z 3 agentów (M5/M6/M7) czyta lub pisze do Hub minimum 1 razy dziennie.
3. ✅ Dashboard NocoDB z widokiem 360°: 5 wykresów (briefingi/tydz, UC wygenerowane, akcje agenta po kategoriach, koszty $/dzień, errors).
4. ✅ Wspólny kanał Telegram „Inbox Agent feed" — wszystkie agenty wysyłają tu z prefiksem (`[M5]`, `[M6]`, `[M7]`); osobny kanał alertów infra (z M8).
5. ✅ Repo na GitHubie zaktualizowane: README z architekturą + screenshoty dashboardu + 3 sekcje per mini-projekt.
6. ✅ Post na LinkedIn (lub draft) opisujący kurs i ekosystem — pierwsze publiczne wyjście.
7. ✅ `MENTOR_SONNET.md` napisany, przetestowany (1 sesja nauki z Sonnetem nim prowadzona).
8. ✅ `RETROSPEKTYWA.md` — 5 wniosków z kursu, 3 rzeczy do zmiany, decyzja Decision Point #2.
9. ✅ Wszystko w `runbook.md` z M8 zaktualizowane o nowe procesy (np. „jak dodać tabelę do Hub").
10. ✅ `POSTĘP.md` zamknięty wpisem „M9 ukończony", `SYLLABUS.md` zostaje jako artefakt historyczny.

Po Checkpointu — kurs **projektowany przez Opusa** kończy się. Etap 5 (produkcja materiałów) jest opcjonalny — ten artefakt sam w sobie jest gotowy do pracy z Sonnetem.
