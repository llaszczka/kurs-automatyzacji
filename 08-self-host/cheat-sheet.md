# Cheat sheet — M8 Self-host na T630

> Jednostronicowa ściąga. Drukuj, trzymaj przy biurku.

---

## Filozofia modułu

> **Z „chodzi u mnie" na „działa 24/7".** Punkt zwrotny: Twoje agenty są niezależne od laptopa, restartów Windows i urlopów.

## Stack na T630

```
Debian 12 → Docker → kursnet (jedna sieć) →
  postgres + n8n + nocodb + caddy + cloudflared + uptime-kuma
```

## 5 pojęć Dockera

| Pojęcie | Analogia |
|---|---|
| Image | klasa UML |
| Kontener | instancja |
| Volume | externa baza |
| Network | kabel sieciowy |
| Compose | diagram wdrożenia |

## Hardening 7-warstwowy

1. SSH klucz ed25519
2. `PermitRootLogin no`
3. `PasswordAuthentication no`
4. fail2ban (3 prób, 1h ban)
5. ufw (deny default, allow 22/80/443)
6. unattended-upgrades (security only)
7. Cloudflare Tunnel (zamknij 80/443 publicznie)

## Postgres + n8n compose — must-have

- `restart: unless-stopped`
- `depends_on: condition: service_healthy`
- `N8N_ENCRYPTION_KEY` w `.env` + **off-site backup** (KeePass + zaszyfrowany mail).
- Volumes named: `postgres_data`, `n8n_data`.

## Backup cron 03:00 codziennie

```bash
pg_dump | gzip > /srv/backups/$TS/postgres.sql.gz
docker run --rm -v n8n_data:/data ... tar czf n8n_data.tgz
rclone copy /srv/backups/$TS gdrive:KursBackups/$TS
find /srv/backups -mtime +7 -exec rm -rf {} +
```

**Test restore raz w miesiącu** (w piaskownicy /srv/compose/n8n-test/).
**Niesprawdzony backup = brak backupu.**

## Cloudflare Tunnel — co rozwiązuje

| Problem | Bez tunelu | Z tunelem |
|---|---|---|
| Brak stałego IP | DDNS, kruche | Stabilny URL |
| NAT routera | Forward portów | Outbound only |
| Ekspozycja portów | 80/443 publicznie | 0 publicznych portów |

Cena: 0 zł.

## Caddyfile (wzorzec)

```
{ auto_https off }   # bo TLS robi Cloudflare

:80 {
    @n8n host n8n.example.com
    handle @n8n { reverse_proxy n8n:5678 }

    @nocodb host nocodb.example.com
    handle @nocodb { reverse_proxy nocodb:8080 }
}
```

Reload bez restart: `docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile`.

## Migracja Desktop → T630

| Element | Sposób |
|---|---|
| Workflow | Export JSON → Import |
| Credentials | **Ręcznie odtwórz** (inny encryption key) |
| Google OAuth | Re-auth z nowym redirect URI |
| Telegram webhook | `setWebhook` na nowy URL |
| `blocklist.md` (M7) | scp na T630 |

Kolejność: M5 → M6 → M7 (z DRY_RUN 24h przed produkcją).

## Uptime Kuma — 5 monitorów

1. n8n /healthz (60s)
2. nocodb (60s)
3. postgres TCP (60s)
4. cloudflared status (5 min)
5. sentinel webhook (5 min)

Telegram alert na osobny chat (nie miesza się z agentowymi).

## `runbook.md` ma 8 sekcji

1. Restart serwera/kontenerów
2. Backup-restore
3. Edycja Caddyfile + Cloudflare mappings
4. Migracja workflow (JSON + re-credentials)
5. Update images (`docker compose pull && up -d`)
6. Diagnoza awarii (CF → Caddy → kontener → PG → ufw)
7. Recovery zgubionego N8N_ENCRYPTION_KEY
8. Awaryjne wyłączenie agenta (M7)

## Reguły higieny

- `.env` w `.gitignore` zawsze. `.env.example` w repo.
- Statyczny IP — reservation w routerze.
- `N8N_ENCRYPTION_KEY` w 2 miejscach off-site.
- Aktualizacje co miesiąc (`apt upgrade` + `docker compose pull`).
- Test restore raz w miesiącu.

## Checkpoint M8 — must have

✅ Debian + hardening + Docker + n8n/Postgres + Caddy + Cloudflare Tunnel + NocoDB + backupy off-site + restore zaliczony + 3 workflow zmigrowane + Uptime Kuma z 5 monitorami i alertem TG.

➡️ Po Checkpointu: **M9 — Meta-projekt + handoff do Sonneta** (finałowy moduł).
