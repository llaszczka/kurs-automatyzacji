# M8 · Self-host na T630 — n8n produkcyjnie 🏠

> **Po module:** masz **domowy serwer 24/7** na HP T630, na nim w Dockerze działają: n8n + Postgres + NocoDB + Caddy + Cloudflare Tunnel + Uptime Kuma. Trzy mini-projekty (M5/M6/M7) zostały zmigrowane z n8n Desktop na produkcję, z nowymi credentials i działającymi webhookami publicznymi (bez otwierania portów na routerze).

## Cel modułu

Punkt zwrotny kursu — przechodzisz z **„coś u mnie chodzi"** na **„to jest produkt 24/7"**. Wszystko, co zbudowałeś w M5–M7, staje się odporne na: wyłączenie laptopa, restart Windowsa, awarię HDD pojedynczego komputera, Twój urlop. Cena: jednorazowy setup (~6 h) + ~250 zł sprzętu (T630 z OLX) + ~10 zł/miesiąc prądu.

Kluczowe nowości pojęciowe:
- **Docker / kontener / image / volume / network** — fundament self-hostingu.
- **Reverse proxy + TLS** — jeden punkt wejścia HTTPS dla wszystkich serwisów.
- **Cloudflare Tunnel** — publiczne URL **bez** otwierania portów na routerze i bez stałego IP.
- **Backupy** — Postgres dump + n8n workflows export, schedule i procedura odtworzenia.
- **Monitoring** — Uptime Kuma sprawdza, czy serwisy odpowiadają, alert na Telegram.

## Wymagania wstępne

- M0–M7 ukończone projektowo. M5/M6/M7 mają działające workflow w n8n Desktop (do migracji).
- Sprzęt: **HP T630** (lub equivalent: x86_64, ≥4 GB RAM, ≥32 GB SSD). Cena rynkowa ~150–250 zł.
- Kabel ethernet do routera (preferowany przez WiFi).
- Konto Cloudflare (darmowe). Domena (~30 zł/rok) — lub subdomena darmowa pod `*.trycloudflare.com` (na test).
- Pendrive ≥4 GB do instalacji Debiana.
- Akceptacja: będziesz mieć **w domu serwer publicznie osiągalny** (przez Cloudflare). To zmienia profil zagrożeń.

## Diagram modułu

```mermaid
flowchart LR
    A[L8.1 Docker dla niedevelopera<br/>image / kontener / volume] --> B[L8.2 Debian + hardening<br/>+ Docker Compose]
    B --> C[L8.3 n8n self-host<br/>+ Postgres + backupy]
    C --> D[L8.4 NocoDB + Caddy<br/>+ Cloudflare Tunnel]
    D --> E[L8.5 Migracja M5/M6/M7<br/>+ Uptime Kuma + Checkpoint]
```

## Lekcje

| # | Lekcja | Czas | Plik |
|---|---|---|---|
| L8.1 | Docker dla nie-developera | 60 min | [`lekcja-01-docker-podstawy.md`](./lekcja-01-docker-podstawy.md) |
| L8.2 | Debian na T630 + hardening + Docker Compose | 90 min | [`lekcja-02-debian-hardening.md`](./lekcja-02-debian-hardening.md) |
| L8.3 | n8n self-host + Postgres + backupy | 90 min | [`lekcja-03-n8n-postgres-backupy.md`](./lekcja-03-n8n-postgres-backupy.md) |
| L8.4 | NocoDB + Caddy + Cloudflare Tunnel | 75 min | [`lekcja-04-nocodb-caddy-cloudflare.md`](./lekcja-04-nocodb-caddy-cloudflare.md) |
| L8.5 | Migracja workflow + Uptime Kuma + Checkpoint | 90 min | [`lekcja-05-migracja-monitoring-checkpoint.md`](./lekcja-05-migracja-monitoring-checkpoint.md) |

**Łącznie:** ~6 h (plus jednorazowy zakup + fizyczne ustawienie sprzętu).

## Materiały modułu

- [`cheat-sheet.md`](./cheat-sheet.md) — ściąga modułu.
- [`compose/`](./compose/) — wszystkie `docker-compose.yml` z lekcji.
- [`Caddyfile`](./Caddyfile) — konfiguracja reverse proxy.
- [`backup/`](./backup/) — skrypty `backup.sh`, `restore.sh`, dokumentacja procedury.
- [`runbook.md`](./runbook.md) — procedury operacyjne: restart, update, backup-restore, awaria.

## Tryb architekta w M8

W M5–M7 architektem byłeś nad **logiką biznesową**. Tu architektem jesteś nad **infrastrukturą**. Claude / Sonnet pomoże generować pliki `docker-compose.yml`, ale **Ty decydujesz**: które usługi włączasz, jakie volume montujesz, jak izolujesz sieci, jak rotujesz backupy. Każdy plik kompozycji to Twój **kontrakt z systemem**.

## Granica bezpieczeństwa — przeczytaj zanim ruszysz

> ⚠️ **Self-host = większa odpowiedzialność.** Po M8 masz w domu maszynę z:
> - kluczem DeepSeek, tokenem bota Telegram, OAuth Gmaila, pamięcią agenta z Twoimi mailami,
> - publicznym URL przez Cloudflare Tunnel.
>
> Konsekwencje:
> - **Nigdy** nie kładź na ten serwer danych służbowych. Tak samo jak w M6/M7.
> - Backupy nie mogą leżeć tylko na T630 — kopia off-site (np. Google Drive z M5).
> - Słabe hasło SSH = pwn maszyny w tygodniu od podłączenia. **Klucze SSH, fail2ban, hasło root wyłączone.**
> - Aktualizacje systemu i kontenerów raz w miesiącu (`runbook.md`).

## Kryteria zaliczenia (Checkpoint M8)

1. ✅ Debian 12 zainstalowany na T630, SSH key-only, fail2ban aktywny, ufw firewall.
2. ✅ Docker + Docker Compose działają, `docker compose ps` pokazuje wszystkie usługi `Up healthy`.
3. ✅ n8n + Postgres na compose; volumes persystentne; restart kontenerów nie traci workflow.
4. ✅ Caddy reverse-proxy z TLS (Let's Encrypt automatyczny **lub** trust przez Cloudflare).
5. ✅ Cloudflare Tunnel skonfigurowany; Telegram webhook (z M7) działa **przez tunel**, bez forwarda portów.
6. ✅ NocoDB działa, połączony z Postgres jako baza dla agentów; pierwsza tabela widoczna w UI.
7. ✅ Backupy: skrypt cron 03:00 codziennie → dump Postgres + export workflow → kopia off-site (Drive).
8. ✅ Restore tested: zniszczyłeś (sandbox) i odtworzyłeś z backupu, workflow wrócił.
9. ✅ Migracja: 3 workflow (M5/M6/M7) działają na T630; n8n Desktop **wyłączony**.
10. ✅ Uptime Kuma monitoruje 5 endpointów; alert na Telegram działa po celowym killu kontenera.

Po Checkpointu — `POSTĘP.md` aktualizujemy i przechodzimy do **M9 — Meta-projekt + handoff do Sonneta**.
