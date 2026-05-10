# Cheat sheet — M9 Meta-projekt

> Jednostronicowa ściąga. Drukuj, trzymaj przy biurku.

---

## Filozofia modułu

> **Integracja, nie nowe klocki.** 3 mini-projekty stają się ekosystemem. Plus: handoff Opus → Sonnet i Decision Point #2.

## Knowledge Hub — 4 tabele append-only

| Tabela | Pisze | Czyta |
|---|---|---|
| `daily_briefings` | M5 | dashboard, retro |
| `uc_patterns` | M6 | dashboard, biblioteka |
| `agent_decisions` | M7 (bridge z Sheets) | dashboard, M7 lookup |
| `notification_log` | wszyscy | dashboard, errors |
| `reply_templates` | seed + UI NocoDB | M7 (per cykl) |
| `blocklist` | seed + UI + M7 callback | M7 (per cykl) |
| `security_alerts` | M5 (cross-agent) | M7 (przed klasyfikacją) |

## Kontrakty stabilne

- **Nie usuwasz** kolumn.
- **Nie zmieniasz** typów.
- **Nie zmieniasz** semantyki enum.
- Migracje: `migrations/NNN_*.sql`.

## Notification Bus

- **1 kanał Telegram** dla M5/M6/M7 z prefiksami `[M5][M6][M7]`.
- **Osobny kanał** dla `[infra]` (Uptime Kuma z M8).

## Dashboard 360°

| Widget | Źródło | Typ |
|---|---|---|
| KPI: briefingi/tydz | daily_briefings | number |
| KPI: UC w bibliotece | uc_patterns | number |
| KPI: maile/dzień (avg 7d) | agent_decisions | number |
| KPI: koszt 7d | UNION cost_usd | number |
| W1 | daily_briefings | line (briefingi/tydz) |
| W2 | uc_patterns | bar (per kategoria) |
| W3 | agent_decisions | pie (per final_action) |
| W4 | UNION costs | line multi-series |
| W5 | notification_log error | tabela top-20 |

**Test 30 sekund:** niezwiązana osoba czyta status = OK.

## Daily snapshot 08:00

```
📊 Daily 2026-05-07
M5: 1 briefing OK
M6: 0 nowych UC
M7: 23 maile, 18/2/3/0
Koszt 7d: $0.42
```

## Anti-leak audit (przed pushem)

```
grep -rEi "(api[-_]?key|token|secret|password)" .
grep -rE "[a-z0-9._-]+@(gmail|...)\.[a-z]{2,4}" .
grep -rE "chat_id.*[0-9]{6,12}" .
grep -rE "/srv/[a-z]+/" .
```

## README — opowieść w 5 minutach

1. Po co (motywacja).
2. Co robi (3 mini-projekty + ekosystem).
3. Jak (filozofia architekt+AI, DeepSeek, self-host).
4. Dla kogo.
5. Zacznij tu (linki).

Każdy mini-projekt: problem / co robi / stack / mini-efekt + screenshot.

## Tryb hybrydowy public/private

| Public | Private |
|---|---|
| README, ARCHITEKTURA, SYLLABUS | RYZYKO.md, REGULAMIN.md |
| Workflow JSON oczyszczone | runbook.md |
| Cheat sheety, lekcje | RETROSPEKTYWA.md |
| MENTOR_SONNET.md | notatki, decyzje |

## `MENTOR_SONNET.md` — 7 sekcji

1. Skrót profilu ucznia.
2. Cel kursu i status.
3. Twoja rola jako mentora.
4. Reguły prowadzenia lekcji.
5. Kiedy pytać, kiedy decydować.
6. Lista eskalacji do Opusa.
7. **Gotowy prompt do wklejenia.**

## Eskalacje Sonnet → Opus

1. Architektura (zmiana ekosystemu, nowy moduł).
2. Bezpieczeństwo (incydent / nowe ryzyko).
3. Konflikt celów (rozjazd Łukasz vs PROFIL).
4. Wykraczające poza kurs.
5. Decyzje regulaminowe.
6. Modyfikacja MENTOR_SONNET / MODUŁ.md.
7. Trzecia nieudana próba debugowania.

## Decision Point #2

| Wybór | Konsekwencja |
|---|---|
| **TAK** | Sonnet prowadzi dalej, Opus na eskalacje. |
| **CZĘŚCIOWO** | Modyfikujesz MENTOR_SONNET / plan, potem Sonnet. |
| **NIE** | RETROSPEKTYWA_KONIEC.md, kurs do archiwum. |

**Wszystkie OK. Cel = świadoma decyzja, nie konkretny wynik.**

## RETROSPEKTYWA.md — szkielet

- 5 wniosków
- Co poszło lepiej
- Co poszło gorzej
- 3 rzeczy do zmiany
- Decision Point #2 + uzasadnienie
- Co dalej (3-mc horyzont)

**Solo, bez LLM. To Twoje wnioski.**

## Checkpoint końcowy = M9 (10 pkt) + Etap 4 (9 modułów)

✅ M0–M8 ukończone + M9 z dashboardem + portfolio + MENTOR_SONNET v1.0+ przetestowany + RETROSPEKTYWA + Decision Point #2.

➡️ Po Checkpoincie: **kurs projektowany przez Opusa kończy się.** Etap 5 (produkcja materiałów) opcjonalny.
