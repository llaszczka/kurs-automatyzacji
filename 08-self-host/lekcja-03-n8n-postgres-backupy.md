# L8.3 · n8n self-host + Postgres + backupy

**Czas:** ~90 min · **Wymagania:** L8.2 ukończone (Debian, SSH key-only, Docker, struktura `/srv`).

---

## 1. Cel + diagram

**Cel:** n8n produkcyjnie z Postgresem (zamiast wbudowanego SQLite) + automatyczne backupy + procedura restore. Po lekcji `http://kurs-server:5678` pokazuje n8n, w nim zalogowany owner, restart compose nie traci ustawień.

```mermaid
flowchart LR
    N[n8n container] -.network.- P[postgres container]
    P -->|volume| PV[(postgres_data)]
    N -->|volume| NV[(n8n_data)]
    CRON[cron 03:00] --> BCK[backup.sh<br/>pg_dump + workflow export]
    BCK --> LOC[/srv/backups/]
    BCK --> OFF[Google Drive<br/>off-site]
```

---

## 2. Koncepcja

### 2.1 Dlaczego Postgres, a nie SQLite

n8n domyślnie ma SQLite. Działa, ale na produkcji:

| Aspekt | SQLite | Postgres |
|---|---|---|
| Concurrency | locki przy współbieżnych zapisach | wiele writerów |
| Backup | kopia pliku | `pg_dump` strumieniowy, spójny |
| Migracje n8n | proste, ale ryzykowne | wbudowane migracje atomowe |
| Skala (>10k executions) | spowalnia | trzyma |

Dla 3 mini-projektów (~50–500 executions/dzień) SQLite by wystarczył, ale uczymy się robić **dobrze od razu**, nie migrować potem pod presją.

### 2.2 Compose: 2 usługi + 2 volumes + 1 network

```yaml
version: "3.9"

networks:
  kursnet:
    name: kursnet

services:
  postgres:
    image: postgres:16-alpine
    restart: unless-stopped
    networks: [kursnet]
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5

  n8n:
    image: n8nio/n8n:latest
    restart: unless-stopped
    networks: [kursnet]
    depends_on:
      postgres:
        condition: service_healthy
    ports:
      - "5678:5678"
    environment:
      - GENERIC_TIMEZONE=Europe/Warsaw
      - TZ=Europe/Warsaw
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_PORT=5432
      - DB_POSTGRESDB_DATABASE=${POSTGRES_DB}
      - DB_POSTGRESDB_USER=${POSTGRES_USER}
      - DB_POSTGRESDB_PASSWORD=${POSTGRES_PASSWORD}
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
      - N8N_HOST=${N8N_HOST}
      - WEBHOOK_URL=${WEBHOOK_URL}
      - N8N_PROTOCOL=https
    volumes:
      - n8n_data:/home/node/.n8n

volumes:
  postgres_data:
  n8n_data:
```

`.env`:
```
POSTGRES_USER=n8n
POSTGRES_PASSWORD=<long-random-32+chars>
POSTGRES_DB=n8n
N8N_ENCRYPTION_KEY=<long-random-32+chars>
N8N_HOST=kurs-server
WEBHOOK_URL=https://n8n.example.com/   # dopiero po L8.4 ma realny URL; teraz placeholder
```

**Krytyczne:**
- `N8N_ENCRYPTION_KEY` używany do szyfrowania credentials w bazie. **Zmiana = utrata wszystkich credentials.** Zapisz GO osobno (1Password / KeePass / hasło + 2FA mailem do siebie).
- Backup obejmuje bazę + ten klucz. Bez klucza dump bazy = zaszyfrowane śmieci.

### 2.3 Healthcheck — dlaczego ważny

`depends_on: condition: service_healthy` mówi: **n8n nie startuje, dopóki Postgres nie odpowiada na `pg_isready`**. Bez tego masz race: n8n próbuje połączyć się z bazą, baza jeszcze nie gotowa, n8n crashuje, restart, restart…

### 2.4 Backupy — co i jak

Trzy artefakty:

1. **Postgres dump:** `pg_dump` → spójny snapshot bazy (workflow, credentials, executions).
2. **n8n_data volume:** pliki tymczasowe / cache. Mniej krytyczne, ale warto.
3. **`.env` + `N8N_ENCRYPTION_KEY`:** **off-site, świadomie**. Bez tego dump bazy bezużyteczny.

Skrypt `backup.sh` (uproszczona wersja):

```bash
#!/usr/bin/env bash
set -euo pipefail
TS=$(date -u +%Y%m%dT%H%M%SZ)
DEST=/srv/backups/$TS
mkdir -p "$DEST"

# 1. Postgres dump
docker exec -t kurs-postgres pg_dump -U n8n n8n | gzip > "$DEST/postgres.sql.gz"

# 2. n8n_data tar
docker run --rm -v n8n_data:/data -v "$DEST":/backup alpine tar czf /backup/n8n_data.tgz -C /data .

# 3. .env (BEZ klucza encryption — ten trzymasz osobno)
cp /srv/compose/n8n/.env "$DEST/env.txt"

# 4. Retencja: zostaw 7 ostatnich dni
find /srv/backups -maxdepth 1 -type d -mtime +7 -exec rm -rf {} +

# 5. Off-site: rclone do Google Drive (skonfigurowane wcześniej — 'rclone config')
rclone copy "$DEST" gdrive:KursBackups/$TS --quiet

echo "Backup OK: $DEST"
```

Cron: `0 3 * * * /srv/scripts/backup.sh >> /var/log/kurs-backup.log 2>&1`.

### 2.5 Restore — procedura testowana

W `runbook.md`:

```bash
# 1. Stop stack
cd /srv/compose/n8n && docker compose down

# 2. Wybierz backup
TS=20260601T030000Z
DEST=/srv/backups/$TS

# 3. Restore Postgres (czyszczę volume i odtwarzam dump)
docker volume rm n8n_postgres_data
docker compose up -d postgres
sleep 10  # albo healthcheck wait
gunzip -c $DEST/postgres.sql.gz | docker exec -i kurs-postgres psql -U n8n n8n

# 4. Restore n8n_data
docker compose down
docker volume rm n8n_n8n_data
docker volume create n8n_n8n_data
docker run --rm -v n8n_n8n_data:/data -v $DEST:/backup alpine tar xzf /backup/n8n_data.tgz -C /data

# 5. Up
docker compose up -d
```

**Reguła M8:** restore **musi być przetestowany** raz w miesiącu, bo niesprawdzony backup = brak backupu.

### 2.6 Off-site — rclone do Google Drive

Konfigurowanie raz:
```
rclone config
# n) new remote → name: gdrive → drive → leave default → autoconfig: no (jesteś headless)
# Skopiuj URL, otwórz na laptopie, autoryzuj, wklej token.
rclone ls gdrive:
```

Folder `KursBackups/` na Drive = Twoje off-site. Encryption: rclone wspiera `crypt` remote — opcjonalne, ale rekomendowane (`gdrive-enc` wraps `gdrive`).

---

## 3. Tryb architekta

### 3.1 Stwórz compose

```
mkdir -p /srv/compose/n8n
cd /srv/compose/n8n
nano docker-compose.yml   # wklej z 2.2
nano .env                  # wypełnij sekrety
chmod 600 .env
```

Generator sekretów: `openssl rand -base64 32` x 2 (POSTGRES_PASSWORD i N8N_ENCRYPTION_KEY).

### 3.2 Up i pierwsza weryfikacja

```
docker compose up -d
docker compose ps              # postgres healthy, n8n up
docker compose logs -f n8n     # dopóki nie zobaczysz "Editor is now accessible"
```

Z laptopa: `http://192.168.1.42:5678` → kreator założenia ownera → utwórz konto.

### 3.3 Sanity test

1. Stwórz dummy workflow (Manual Trigger → Set node → Save).
2. `docker compose down && docker compose up -d`.
3. Workflow ciągle istnieje? OK, persystencja działa.

### 3.4 Skrypt backup + cron

```
mkdir -p /srv/scripts
nano /srv/scripts/backup.sh    # wklej z 2.4
chmod +x /srv/scripts/backup.sh
sudo crontab -e
# dopisz: 0 3 * * * /srv/scripts/backup.sh >> /var/log/kurs-backup.log 2>&1
```

Test ręczny: `bash /srv/scripts/backup.sh` → `/srv/backups/<ts>/` ma 3 pliki, na Drive widzisz folder.

### 3.5 Test restore (w piaskownicy)

W ramach Ćw. C — testujesz restore na drugim compose stack (`/srv/compose/n8n-test`), nie psując produkcji.

---

## 4. Hands-on

### Ćwiczenie A — Compose + up
1. Wykonaj 3.1, 3.2.
2. Stwórz konto ownera w n8n.
3. Sanity test 3.3.

### Ćwiczenie B — Backup
1. Wykonaj 3.4.
2. Sprawdź `ls -la /srv/backups/`.
3. Sprawdź `rclone ls gdrive:KursBackups/`.

### Ćwiczenie C — Restore w piaskownicy
1. Skopiuj compose do `/srv/compose/n8n-test/` z innym `name:` w network + innym portem (5679).
2. Restore tam wg 2.5 z backupu z Ćw. B.
3. `http://192.168.1.42:5679` → widzisz to samo dummy workflow z A?
4. `docker compose down -v` — sprzątasz piaskownicę.

### Ćwiczenie D — Procedura w `runbook.md`
Dopisz pełną procedurę restore z 2.5. Plus: sekcję „Co robić, gdy zgubię N8N_ENCRYPTION_KEY" → `1. Akceptujesz utratę wszystkich credentials. 2. Restore bazy. 3. Wpisz nowy klucz. 4. Każdy credential trzeba dodać od nowa.`

### Ćwiczenie E — `.env` poza repo
1. `/srv/compose/n8n/.env` jest **na serwerze**, ale repo Twojego kursu trzyma `.env.example` z dummy values.
2. W `08-self-host/compose/n8n/` w repo masz `docker-compose.yml` + `.env.example`. Brak realnych sekretów.
3. Sprawdź `git status` z laptopa po sync — czy realny `.env` przypadkiem nie wleciał.

---

## 5. Checkpoint

**Pytanie 1.** Co stracisz, jeśli zgubisz `N8N_ENCRYPTION_KEY`?

> _Odpowiedź:_ Wszystkie zaszyfrowane credentials w bazie (klucze API, tokeny OAuth, hasła Gmail). Workflow zostają, ale każdy node z credentialem trzeba ręcznie zrekonfigurować. Stąd: trzymaj klucz w 2 miejscach off-site (KeePass + zaszyfrowany mail do siebie).

**Pytanie 2.** Dlaczego healthcheck na Postgresie + `depends_on: service_healthy`?

> _Odpowiedź:_ n8n próbuje połączyć się z bazą przy starcie. Bez healthcheck — race condition: n8n startuje, baza jeszcze nie gotowa, n8n crashuje, infinite restart loop. Healthcheck = explicit gate.

**Pytanie 3.** Backup co 3:00. A co z mailem, który wpadnie do agenta o 4:00 i zostanie przetworzony — czy będzie w backupu z 3:00?

> _Odpowiedź:_ NIE. Backup z 3:00 NIE zawiera tego maila. Po crashu i restore z 3:00 — workflow zacznie od nowa od stanu 3:00, mail z 4:00 trzeba ręcznie przetworzyć. Akceptowalne dla M8 (RPO ~24h). Mocniejsze RPO = więcej backupów, replikacja, etc.

**Pytanie 4.** Niesprawdzony backup = brak backupu. Co to znaczy?

> _Odpowiedź:_ Dopóki nie zrobisz testu restore, nie wiesz, czy backup jest poprawny. Częsty bug: dump bazy jest, ale klucz encryption się rozjechał, baza odtwarza się, ale n8n nie umie odczytać credentials. Test miesięczny w piaskownicy = jedyna pewność.

**Mikro-zadanie.** Compose działa, `pg_dump + tar` w cronie 3:00, backup jest na Drive, restore w piaskownicy zaliczony, `runbook.md` ma sekcję restore + utracony klucz.

---

## 6. Cheat box

- 🗄️ **Postgres > SQLite** na produkcji — concurrency + dump.
- 🗄️ **`N8N_ENCRYPTION_KEY` w 2 miejscach off-site.** Bez niego dump = śmieci.
- 🗄️ **`depends_on: service_healthy`** zamiast `service_started`.
- 🗄️ **Niesprawdzony backup = brak backupu.** Test miesięczny obowiązkowy.
- 🗄️ **Off-site: rclone → Google Drive** (lub `rclone crypt` opcjonalnie).

➡️ **Następna lekcja:** [`lekcja-04-nocodb-caddy-cloudflare.md`](./lekcja-04-nocodb-caddy-cloudflare.md) — NocoDB + reverse proxy + tunel.
