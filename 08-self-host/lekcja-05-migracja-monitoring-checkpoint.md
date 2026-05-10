# L8.5 · Migracja workflow + Uptime Kuma + Checkpoint M8

**Czas:** ~90 min · **Wymagania:** L8.4 ukończone (tunel działa, n8n+NocoDB pod HTTPS).

---

## 1. Cel + diagram

**Cel:** zmigrować 3 mini-projekty (M5/M6/M7) z n8n Desktop na produkcję T630 + monitoring Uptime Kuma + Checkpoint M8. Po lekcji n8n Desktop można odinstalować — wszystkie agenty żyją na T630.

```mermaid
flowchart LR
    DESK[n8n Desktop<br/>3 workflow] -->|export JSON| FILES[*.json + credentials notes]
    FILES -->|import| PROD[n8n na T630]
    PROD -->|re-create| CRED[Credentials z zera<br/>w bazie pod nowym kluczem]
    KUMA[Uptime Kuma] -->|monitor| PROD
    KUMA -->|alert| TG[Telegram]
```

---

## 2. Koncepcja

### 2.1 Co migrujemy

| Element | Sposób |
|---|---|
| **Workflow JSON** | Export z Desktop → Import w T630 |
| **Credentials** | NIE EKSPORTUJESZ — odtwarzasz ręcznie (klucz encryption inny) |
| **Sheets/Drive integracje** | OAuth na T630 = nowy consent screen / autoryzacja |
| **Webhook URL** | Telegram `setWebhook` na nowy `https://n8n.example.com/...` |
| **Pamięć agenta (Sheets)** | Zostaje w Sheets; n8n na T630 łączy się tam tym samym kontem |
| **Blocklist (lokalny plik z M7)** | Manualnie scp na T630 do `/srv/data/inbox-agent/blocklist.md` |

### 2.2 Kolejność migracji

Krytyczna — robisz **po jednym workflow naraz**, nie wszystko hurtem:

1. **M5 (research-assistant)** — najprostszy, czysto-cron, niska krytyczność. Test: rano 1 dzień działa równolegle (Desktop + T630 — ten ostatni z innym chat_id, żeby się nie dublować).
2. **M6 (uc-generator)** — jednorazowy, bez cronu. Migracja prosta, ale wymaga Google Docs OAuth.
3. **M7 (inbox-agent)** — najbardziej krytyczny (HITL). Najpierw DRY_RUN na T630, potem produkcja.

### 2.3 Re-OAuth Google

OAuth credentials są związane z konkretną **redirect URI** (z M5/M6). Na T630 redirect to:
`https://n8n.example.com/rest/oauth2-credential/callback`

W Google Cloud Console:
- Otwórz projekt → Credentials → twój OAuth Client ID.
- W „Authorized redirect URIs" **dodaj** nowy URL (zostaw stary `http://localhost:5678/...` — przyda się, gdyby Desktop wracał).
- Save.
- W n8n na T630: Credentials → Google API → wpisz Client ID/Secret → Connect → autoryzacja.

### 2.4 Telegram webhook reset

Komendą:
```
curl -F "url=https://n8n.example.com/webhook/inbox-agent-callback" \
     https://api.telegram.org/bot<TOKEN>/setWebhook
```

Lub w n8n: workflow B (`inbox-agent-callback.json`) → Webhook Trigger node, otwórz, skopiuj „Production URL" → użyj go w `setWebhook`.

**Verify:** `curl https://api.telegram.org/bot<TOKEN>/getWebhookInfo` → `url` powinien wskazywać T630.

### 2.5 Test parallel — bezpieczne przejście

Dla M5/M7 (które mają pętlę / cron) zrób krok pośredni:
- Na T630 włącz workflow z **innym chat_id** (np. nowy bot Telegram dla testu) lub w trybie DRY_RUN.
- 24 godziny obserwacji.
- Jeśli wszystko OK → przełącz produkcję: Desktop OFF, T630 z prawdziwym chat_id.

### 2.6 Uptime Kuma — co monitorujemy

5 endpointów:

| # | Co | Typ | Częstotliwość |
|---|---|---|---|
| 1 | `https://n8n.example.com/healthz` | HTTP 200 | 60s |
| 2 | `https://nocodb.example.com` | HTTP 200 | 60s |
| 3 | `postgres:5432` (TCP) | port open | 60s |
| 4 | `cloudflared tunnel ID` (HTTP via Cloudflare API) | trace | 5 min |
| 5 | DeepSeek — webhook na n8n co 5 min logujący tylko `OK` | sentinel | 5 min |

Kuma alert na Telegram — ten sam bot, co M5/M7 (osobny chat dla alertów infra, nie miesza się z mailami).

### 2.7 Stack final compose

`/srv/compose/stack/docker-compose.yml` (rozszerzenie z L8.3 + L8.4 + Kuma):

```yaml
  uptime-kuma:
    image: louislam/uptime-kuma:1
    restart: unless-stopped
    networks: [kursnet]
    volumes:
      - kuma_data:/app/data

# w volumes: kuma_data:
```

W Caddyfile dodaj `kuma.example.com` → `reverse_proxy uptime-kuma:3001` (zrobione już w L8.4).

W Cloudflare tunelu Public Hostnames dodaj `kuma.example.com`.

### 2.8 `runbook.md` — finalizacja

Sekcje, które muszą być po L8.5:
1. **Restart serwera / kontenerów** (z L8.2).
2. **Backup-restore** (z L8.3).
3. **Edycja Caddyfile + Cloudflare mappings** (z L8.4).
4. **Migracja workflow** (krótka procedura import JSON + re-credentials).
5. **Aktualizacja images:** `docker compose pull && docker compose up -d`.
6. **Awarie:** kolejność diagnozy gdy `https://n8n.example.com` nie odpowiada (Kuma alert → cloudflared status → caddy logs → kontener n8n logs → Postgres healthcheck → ufw → upstream Cloudflare status page).
7. **Recovery `N8N_ENCRYPTION_KEY` zaginiony.**
8. **Awaryjne wyłączenie agenta** (M7): `docker compose stop n8n` zatrzymuje całą pętlę.

---

## 3. Tryb architekta

### 3.1 Migracja M5 (research-assistant)

1. Desktop → workflow „daily-briefing" → Settings → Download → JSON.
2. T630 → n8n → Workflows → Import from File → wybierz JSON.
3. Workflow widoczny, ale wszystkie nody z credentials są **czerwone**.
4. Dla każdego node z credentialem (DeepSeek HTTP, Telegram, Google Sheets):
   - Otwórz, kliknij Credentials → Create New.
   - Wpisz dane (DeepSeek key, Telegram token, OAuth Sheets — przejdź autoryzację).
5. Cron (Schedule Trigger) — **timezone**: ustaw `Europe/Warsaw` (już w env compose, ale verify).
6. Save → Active ON.
7. Test: Manual execute → briefing leci na Telegram.

### 3.2 Migracja M6 (uc-generator)

1. Eksport jak wyżej.
2. Import.
3. Re-credentials: DeepSeek + Google Docs OAuth (re-auth z `https://n8n.example.com` redirect).
4. Test: 1 notatka syntetyczna → workflow zwraca 3 artefakty.

### 3.3 Migracja M7 (inbox-agent) — najtrudniejsza

1. Eksport `inbox-agent.json` + `inbox-agent-callback.json` + `inbox-agent-error-trigger.json`.
2. Import wszystkich 3 na T630.
3. Re-credentials: DeepSeek + Gmail OAuth (re-auth) + Google Sheets + Telegram.
4. **Webhook URL** w workflow B: skopiuj nowy „Production URL" z Webhook Trigger node.
5. `curl -F "url=..." .../setWebhook` (z 2.4).
6. **DRY_RUN: true** w workflow A.
7. Workflow A Active ON, B Active ON.
8. Test: dodaj label `INBOX/Pending-Agent` do mail testowego.
9. Powinieneś dostać Telegram propozycję, klik → log w Sheets, brak akcji (DRY_RUN).
10. Po 24h dry-runu na T630 — **wyłącz agent na Desktop** (`Active OFF`). Włącz produkcję na T630 (`DRY_RUN: false`).

### 3.4 Uptime Kuma setup

1. `https://kuma.example.com` → kreator admina.
2. Dodaj 5 monitorów (z 2.6).
3. Notification: Telegram → bot → chat_id (osobny od mailowego).
4. Test: `docker compose stop n8n` → po 60–120s alert na Telegram. `docker compose start n8n` → recovery alert.

### 3.5 Sprzątanie n8n Desktop

Po 1 tygodniu stabilnej pracy T630:
1. n8n Desktop → workflows OFF (już Active off, ale dla pewności).
2. Eksport finalny stanu (JSON-y + screenshot ustawień) — backup historyczny.
3. Odinstaluj `n8n` (`npm uninstall -g n8n`).

---

## 4. Hands-on

### Ćwiczenie A — Migracja M5
Wykonaj 3.1. Po sukcesie 24h obserwacji.

### Ćwiczenie B — Migracja M6
Wykonaj 3.2.

### Ćwiczenie C — Migracja M7 (DRY_RUN)
Wykonaj 3.3 do kroku 9. **NIE przełączaj na produkcję** dopóki Ćw. D nie zaliczone.

### Ćwiczenie D — Uptime Kuma
Wykonaj 3.4. Test alertu: `docker compose stop nocodb` → alert? Tak → `start`.

### Ćwiczenie E — M7 produkcja
Po 24h DRY_RUN i Kuma alercie testowym: zmień `DRY_RUN: false`. Cap 10 na 3 dni (jak w L7.7).

### Ćwiczenie F — Aktualizacja `runbook.md`
Dopisz wszystkie 8 sekcji z 2.8.

### Ćwiczenie G — Commit
1. Eksportuj wszystkie compose, Caddyfile, scripts do repo (`08-self-host/compose/...`, `Caddyfile`, `backup/`).
2. **Bez** `.env` (real), kluczy, tokenów. Tylko `.env.example`.
3. Commit `feat(m8): self-host na T630 — Docker stack + tunel + monitoring + migracja`.

---

## 5. Checkpoint M8 — pełna lista 10 punktów

- [ ] **1.** Debian 12 na T630, SSH key-only, fail2ban, ufw, auto-updates.
- [ ] **2.** `docker compose ps` pokazuje wszystkie usługi `Up healthy` (postgres, n8n, nocodb, caddy, cloudflared, uptime-kuma).
- [ ] **3.** n8n+Postgres z volumes persystentnymi; `down && up` nie traci workflow.
- [ ] **4.** Caddy reverse-proxy działa, certyfikaty Cloudflare-edge OK, HTTPS w przeglądarce.
- [ ] **5.** Cloudflare Tunnel HEALTHY; Telegram webhook (M7) odbierany bez forwardu portów.
- [ ] **6.** NocoDB połączony z Postgresem, pierwsza tabela widoczna.
- [ ] **7.** Backup cron 03:00 → `pg_dump + tar` → off-site Drive; logi w `/var/log/kurs-backup.log`.
- [ ] **8.** Restore zaliczony w piaskownicy z backupu.
- [ ] **9.** 3 workflow (M5/M6/M7) zmigrowane, działają na T630; n8n Desktop OFF lub odinstalowany.
- [ ] **10.** Uptime Kuma monitoruje 5 endpointów; alert na Telegram po `docker compose stop` zaliczony.

---

## 6. Pytania kontrolne

**Pytanie 1.** Dlaczego nie eksportujesz credentials z Desktop, tylko odtwarzasz ręcznie?

> _Odpowiedź:_ Credentials są zaszyfrowane `N8N_ENCRYPTION_KEY` Desktop. Klucz na T630 jest inny (świadomie — nie kopiowałbyś klucza z laptopa do produkcyjnej maszyny). Ręczne odtworzenie = świadomy reset, plus opportunity, by sprawdzić, czy każde credentials jest jeszcze potrzebne.

**Pytanie 2.** Workflow M7 na T630 dostaje webhook Telegrama, ale nie reaguje. Pierwsze 3 rzeczy do sprawdzenia?

> _Odpowiedź:_ (1) `getWebhookInfo` — czy URL wskazuje T630? (2) Cloudflare tunel HEALTHY? (3) Caddy logi — czy dochodzi request, czy reverse_proxy daje błąd? Dopiero potem n8n logs.

**Pytanie 3.** Po przełączeniu M7 na T630, wyłączasz n8n Desktop. Co byś zrobił, gdyby T630 padł na 24h?

> _Odpowiedź:_ Mail się piętrzy w `INBOX/Pending-Agent`, ale **nic się nie dzieje** (bezpieczne). Po przywróceniu T630 — workflow przetwarza zaległości. Jeśli T630 padnie permanentnie — restore z backupu na laptop / inny serwer (procedura w `runbook.md`).

**Pytanie 4.** Uptime Kuma alertuje. Co robisz jako pierwsze?

> _Odpowiedź:_ Sprawdzasz `runbook.md` sekcję „Awarie" (z 2.8). Diagnoza w kolejności: Cloudflare tunnel → Caddy → kontener (logs + restart) → Postgres → infrastruktura LAN. Bez paniki, w kolejności od bramy do najgłębszej warstwy.

---

## 7. Cheat box

- 🚀 **Migracja: workflow JSON + ręczne credentials.** Klucz encryption to nie sekret do podziału, tylko do wymiany.
- 🚀 **Re-OAuth na każdy serwis Google** — nowy redirect URI.
- 🚀 **Test 24h DRY_RUN na T630** zanim wyłączysz Desktop.
- 🚀 **Uptime Kuma — 5 endpointów** + Telegram alert na osobny chat.
- 🚀 **`runbook.md` ma 8 sekcji** — to Twoja instrukcja obsługi serwera.

➡️ **Po Checkpointu M8:** zaktualizuj `POSTĘP.md` i ruszamy z **M9 — Meta-projekt + handoff do Sonneta** (ostatni moduł projektowania kursu).
