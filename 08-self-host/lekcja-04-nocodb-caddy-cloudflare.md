# L8.4 · NocoDB + Caddy + Cloudflare Tunnel

**Czas:** ~75 min · **Wymagania:** L8.3 ukończone (n8n + Postgres + backupy działają).

---

## 1. Cel + diagram

**Cel:** dodać 3 brakujące klocki: **NocoDB** (UI bazy danych dla agentów M5/M7), **Caddy** (reverse proxy HTTPS dla wszystkich serwisów), **Cloudflare Tunnel** (publiczne URL bez otwierania portów). Po lekcji: `https://n8n.<twoja-domena>` i `https://nocodb.<twoja-domena>` działają z internetu.

```mermaid
flowchart LR
    INT[Internet<br/>klient] -->|HTTPS| CF[Cloudflare<br/>edge]
    CF -->|tunel<br/>outbound only| CFD[cloudflared<br/>kontener]
    CFD -->|HTTP wewnątrz| CADDY[Caddy<br/>reverse proxy]
    CADDY -->|service: n8n:5678| N8N
    CADDY -->|service: nocodb:8080| NOCO
    NOCO -.- PG[(Postgres)]
```

---

## 2. Koncepcja

### 2.1 NocoDB — czym jest

Open-source no-code „Airtable" — zamienia bazę Postgres / MySQL w UI z formularzami, widokami siatki, kanban, kalendarzem. Dla agentów to **wspólna baza wiedzy** (pamięć inbox-agenta z M7, źródła RSS z M5, biblioteka UC z M6 — wszystko w jednym miejscu).

W M8 łączymy NocoDB do **już istniejącego Postgresa** z L8.3 (osobny schema/db, by nie mieszać z n8n).

### 2.2 Caddy — co i czemu

Reverse proxy = jeden punkt wejścia, który routuje requesty do różnych usług po hostname. Plus Caddy:
- **Auto HTTPS** z Let's Encrypt — bez ręcznego cert managementu.
- **Najprostszy konfig** w branży (`Caddyfile` 5 linijek per usługa).
- **HTTP/3** out of the box.
- W M8 z Cloudflare Tunnel: certy przejmuje Cloudflare, Caddy może lecieć po HTTP wewnątrz sieci.

### 2.3 Cloudflare Tunnel — co rozwiązuje

Problem self-hostera:
- **Brak stałego IP** (typowy dom).
- **NAT routera** — żeby webhook od Telegrama (M7) doszedł do n8n, musisz forward port + DDNS + cert. Trudne, kruche.
- **Bezpieczeństwo** — otwarte porty = atak.

Tunel:
- T630 inicjuje **outbound** połączenie do Cloudflare (nigdy nie nasłuchuje).
- Cloudflare daje publiczny URL `n8n.<twoja-domena>`.
- Ruch z internetu → Cloudflare → tunel → T630 → Caddy → usługa.
- **Możesz zamknąć port 443 i 80 na ufw** — nic nie nasłuchuje publicznie.

Cena: 0 zł (do określonych limitów).

### 2.4 Architektura sieci po L8.4

```
ufw na T630:
  22/tcp  ← SSH (LAN-only po L8.4? Można restrict do source 192.168.0.0/16)
  80/tcp  ← STARE: można zamknąć, niepotrzebne (Caddy idzie tylko via tunel)
  443/tcp ← STARE: można zamknąć (jw.)

Docker networks:
  kursnet (jedyny):
    - postgres
    - n8n
    - nocodb
    - caddy
    - cloudflared

Tylko cloudflared ma outbound do internetu (przez NAT).
Caddy publikuje port 80 wewnątrz kursnet (HTTP, bo cert załatwia Cloudflare).
```

### 2.5 Compose dla NocoDB + Caddy + cloudflared

`/srv/compose/stack/docker-compose.yml` (rozszerzenie z L8.3 + 3 nowe usługi):

```yaml
version: "3.9"

networks:
  kursnet:
    name: kursnet
    external: false

services:
  # (postgres + n8n jak w L8.3 — kopiujemy)

  nocodb:
    image: nocodb/nocodb:latest
    restart: unless-stopped
    networks: [kursnet]
    depends_on: [postgres]
    environment:
      NC_DB: "pg://postgres:5432?u=${POSTGRES_USER}&p=${POSTGRES_PASSWORD}&d=nocodb"
      NC_AUTH_JWT_SECRET: ${NOCODB_JWT_SECRET}
      NC_PUBLIC_URL: https://${NOCODB_HOST}
    volumes:
      - nocodb_data:/usr/app/data

  caddy:
    image: caddy:2-alpine
    restart: unless-stopped
    networks: [kursnet]
    volumes:
      - /srv/data/caddy/Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config

  cloudflared:
    image: cloudflare/cloudflared:latest
    restart: unless-stopped
    networks: [kursnet]
    command: tunnel --no-autoupdate run
    environment:
      TUNNEL_TOKEN: ${CLOUDFLARE_TUNNEL_TOKEN}

volumes:
  nocodb_data:
  caddy_data:
  caddy_config:
```

Dopisz do `.env`:
```
NOCODB_JWT_SECRET=<openssl rand -base64 32>
NOCODB_HOST=nocodb.example.com
N8N_HOST=n8n.example.com
WEBHOOK_URL=https://n8n.example.com/
CLOUDFLARE_TUNNEL_TOKEN=<...z dashboardu Cloudflare>
```

### 2.6 `Caddyfile`

`/srv/data/caddy/Caddyfile`:

```
# Cloudflare przejmuje TLS, Caddy lokalnie po HTTP
{
    auto_https off
}

:80 {
    @n8n host n8n.example.com
    handle @n8n {
        reverse_proxy n8n:5678
    }

    @nocodb host nocodb.example.com
    handle @nocodb {
        reverse_proxy nocodb:8080
    }

    @kuma host kuma.example.com
    handle @kuma {
        reverse_proxy uptime-kuma:3001
    }

    handle {
        respond "Not configured" 404
    }
}
```

### 2.7 Cloudflare Tunnel setup — kroki

1. Cloudflare Dashboard → Zero Trust → Networks → Tunnels → Create a tunnel → Cloudflared.
2. Tunnel name: `kurs-server` → save.
3. Skopiuj `TUNNEL_TOKEN` (długi string, ~150 znaków).
4. Public Hostnames → Add:
   - `n8n.example.com` → service: `http://caddy:80`.
   - `nocodb.example.com` → service: `http://caddy:80`.
   - `kuma.example.com` → service: `http://caddy:80`.
5. Save.
6. Wpisz token do `.env`, restart `cloudflared` (`docker compose restart cloudflared`).
7. Dashboard pokazuje status `HEALTHY`.

W DNS Cloudflare dla każdej subdomeny powstał automatyczny CNAME do `<tunnel-id>.cfargotunnel.com`.

### 2.8 Zamknięcie portów ufw

Po pomyślnym tunelu:
```
sudo ufw delete allow 80/tcp
sudo ufw delete allow 443/tcp
# 22 zostaw na razie — usuniesz, gdy będziesz używać Cloudflare Access do SSH (poza M8).
```

---

## 3. Tryb architekta

### 3.1 Domena lub subdomena trycloudflare

Wariant A — **własna domena** (~30 zł/rok): kup u rejestratora (Hetzner, OVH), zmień NS na Cloudflare, dodaj domenę w Cloudflare. Działa jak w 2.7.

Wariant B — **bez domeny**: `--url http://caddy:80` w cloudflared daje `*.trycloudflare.com` (zmienne URL przy każdym restarcie). **Tylko do testów — nie dla M7 webhook produkcyjnie.**

**Decyzja M8:** A (własna domena). Trycloudflare używasz max przez 1 dzień testów.

### 3.2 Migracja `WEBHOOK_URL`

Zanim zmienisz `WEBHOOK_URL` w n8n env:
- Stara wartość (z L8.3): placeholder lub `http://192.168.1.42:5678`.
- Po L8.4: `https://n8n.example.com/`.
- Restart n8n: `docker compose up -d` (Compose to wykryje).
- Po restarcie wszystkie webhooki w workflow będą wskazywać na nowy URL.

**Konsekwencja:** w Telegram (M7) `setWebhook` musisz **zaktualizować** na nowy URL. To krok w L8.5.

### 3.3 Caddy — ścieżki i logi

Logi: `docker compose logs -f caddy` — przy starcie widzisz „successfully bound", przy 404 → reverse_proxy widzi błąd.

Edycja Caddyfile: `nano /srv/data/caddy/Caddyfile` → `docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile` (bez restartu kontenera).

### 3.4 NocoDB — pierwsza baza

1. `https://nocodb.example.com` → kreator superadmina.
2. New Project → External Database → wskaż Postgresa (`postgres:5432`, user n8n, db `nocodb`).
3. Pierwsze tabele: NocoDB widzi schema. Stwórz `agent_memory` jeśli nie istnieje (wspólna z M7).

### 3.5 Sanity — webhook test

Z laptopa: `curl https://n8n.example.com/healthz` → odpowiedź 200 lub 404, ważne że HTTPS działa, certyfikat ważny.

---

## 4. Hands-on

### Ćwiczenie A — Domena
1. Kup domenę (lub użyj istniejącej). Dodaj do Cloudflare. Czas propagacji NS: do 24h.
2. W Cloudflare DNS — nic ręcznie nie dodajemy. Tunel zrobi to automatycznie.

### Ćwiczenie B — Tunel setup
Wykonaj 2.7. Test: po `docker compose up -d cloudflared` → status HEALTHY w dashboardzie.

### Ćwiczenie C — Caddy
1. `mkdir -p /srv/data/caddy && nano /srv/data/caddy/Caddyfile` (z 2.6).
2. `docker compose up -d caddy`.
3. Z internetu: `curl https://n8n.example.com` → strona n8n login.

### Ćwiczenie D — NocoDB
1. Compose-up nocodb.
2. Wykonaj 3.4.
3. Stwórz tabelę testową `test_log` (kolumny: id auto, ts datetime, message text).

### Ćwiczenie E — Zamknij porty 80/443
Wykonaj 2.8. Test: `nmap -p 80,443 <public-IP>` z innej sieci → filtered/closed. Webhook nadal działa (przez tunel).

### Ćwiczenie F — Aktualizacja `runbook.md`
Dopisz:
- Jak edytować Caddyfile (reload, nie restart).
- Jak zmienić mapping w Cloudflare Tunnel (dashboard → Public Hostnames).
- Jak debugować, gdy https://n8n.example.com daje 502 (kolejność: Caddy logs → cloudflared logs → tunnel status).

---

## 5. Checkpoint

**Pytanie 1.** Wymień 3 problemy self-hostera, które rozwiązuje Cloudflare Tunnel.

> _Odpowiedź:_ (1) Brak stałego IP — tunel daje stabilny URL bez DDNS; (2) NAT routera — outbound-only, nie trzeba forwardu portów; (3) ekspozycja portów — można zamknąć 80/443, mniejsza powierzchnia ataku.

**Pytanie 2.** Caddyfile mówi `auto_https off`. Czemu, skoro Caddy słynie z auto-HTTPS?

> _Odpowiedź:_ Bo TLS robi już Cloudflare na edge'u (klient ↔ Cloudflare jest HTTPS). Tunel z Cloudflare do Caddy jest wewnętrzny, HTTP wystarczy. Włączenie auto-HTTPS w Caddy = Caddy próbowałby pobrać cert dla domen, których nie kontroluje (one są w Cloudflare DNS) — error.

**Pytanie 3.** Po L8.4 chcesz zamknąć port 22 publicznie. Jak nadal logować się przez SSH?

> _Odpowiedź:_ (a) `ufw allow from 192.168.0.0/16 to any port 22` — SSH tylko z LAN; (b) Cloudflare Access + cloudflared dla SSH (osobna konfiguracja, poza M8); (c) WireGuard VPN do domu.

**Pytanie 4.** NocoDB i n8n współdzielą Postgres. Co byś zmienił, gdyby były w produkcji z dużym wolumenem?

> _Odpowiedź:_ Osobne instancje Postgres (n8n nie wpływa na NocoDB i odwrotnie), backupy per instancja, łatwiejsza skalowalność. Dla M8 to overkill — dwa osobne `database` w tej samej instancji wystarczają.

**Mikro-zadanie.** Domena działająca, tunel HEALTHY, Caddy serwuje n8n + NocoDB + (przygotowanie pod Kuma w L8.5), porty 80/443 zamknięte, `runbook.md` zaktualizowany.

---

## 6. Cheat box

- 🌐 **Tunel = outbound only**, nie nasłuchuje. Można zamknąć 80/443.
- 🌐 **Caddy w trybie `auto_https off`** — Cloudflare robi TLS.
- 🌐 **Caddy reload bez restart**: `caddy reload --config /etc/caddy/Caddyfile`.
- 🌐 **Wspólny Postgres** dla n8n + NocoDB w M8 — w produkcji rozdziel.
- 🌐 **`*.trycloudflare.com`** = test, nie produkcja (zmienia URL przy restarcie).

➡️ **Następna lekcja:** [`lekcja-05-migracja-monitoring-checkpoint.md`](./lekcja-05-migracja-monitoring-checkpoint.md) — finalizacja modułu.
