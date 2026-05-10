# L8.1 · Docker dla nie-developera

**Czas:** ~60 min · **Wymagania:** M0–M7 ukończone projektowo. T630 NIE jest jeszcze potrzebny — tę lekcję robisz na laptopie z Docker Desktop.

---

## 1. Cel + diagram

**Cel:** zrozumieć **5 pojęć Dockera** w analogiach UML/EA. Po lekcji potrafisz: (a) odpalić kontener, (b) zatrzymać go, (c) zamontować volume, (d) napisać prosty `docker-compose.yml`, (e) wytłumaczyć koledze różnicę między image a kontenerem.

```mermaid
flowchart LR
    I[Image<br/>klasa] -->|new| C1[Kontener 1<br/>instancja]
    I -->|new| C2[Kontener 2<br/>instancja]
    V[Volume<br/>baza danych] -.mount.- C1
    N[Network<br/>kabel sieciowy] -.- C1
    N -.- C2
```

---

## 2. Koncepcja

### 2.1 5 pojęć Dockera w analogii do UML

| Pojęcie | Analogia | Jednym zdaniem |
|---|---|---|
| **Image** | Klasa w UML | Niemodyfikowalny szablon — „przepis" na kontener. |
| **Kontener** | Instancja klasy | Działająca kopia obrazu, ma własny stan. |
| **Volume** | Externa baza | Trwała pamięć — przeżywa restart kontenera. |
| **Network** | Kabel sieciowy | Pozwala kontenerom rozmawiać po nazwie. |
| **Compose** | Diagram wdrożenia | Plik YAML opisujący zestaw kontenerów + wolumeny + sieci jako jeden system. |

### 2.2 Cykl życia kontenera

```
docker pull n8nio/n8n          ← ściągnij image
docker run --name n8n ...      ← stwórz i uruchom kontener
docker stop n8n                ← zatrzymaj (zachowaj stan)
docker start n8n               ← wznów (z zachowanym stanem)
docker restart n8n             ← stop + start
docker rm n8n                  ← usuń kontener (image zostaje)
docker rmi n8nio/n8n           ← usuń image
```

**Krytyczny detal:** dane w kontenerze **bez volume = giną** przy `rm`. Dlatego volumes są obowiązkowe dla wszystkiego, co ma stan (n8n credentials, baza Postgres).

### 2.3 Volumes — 3 rodzaje

| Rodzaj | Składnia | Kiedy |
|---|---|---|
| **Named volume** | `n8n_data:/home/node/.n8n` | Domyślnie — Docker zarządza fizyczną lokalizacją. Backup przez `docker run --rm -v n8n_data:/data alpine tar ...`. |
| **Bind mount** | `/srv/n8n:/home/node/.n8n` | Folder hosta zamontowany w kontenerze. Dobre, gdy chcesz edytować pliki z hosta (config, scripts). |
| **Tmpfs** | `tmpfs: /tmp` | RAM, zerowa persystencja. Do sekretów ad-hoc. |

**Reguła M8:** named volumes do baz/danych, bind mounts do plików konfiguracyjnych.

### 2.4 Networks — dlaczego nie host network

Dwa kontenery na tym samym `network`:
- Widzą się po nazwie usługi (n8n może uderzać do `postgres:5432`).
- Nie potrzebują expose portów na hosta.
- Izolacja od reszty hosta i innych compose-stack-ów.

W M8 mamy **jeden network**: `kursnet`. Wszystkie usługi na nim. Caddy jako jedyny exposuje port 443 na zewnątrz.

### 2.5 Anatomia `docker-compose.yml`

Najmniejszy sensowny przykład (n8n + persistent storage):

```yaml
version: "3.9"

services:
  n8n:
    image: n8nio/n8n:latest
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      - GENERIC_TIMEZONE=Europe/Warsaw
      - N8N_HOST=localhost
      - N8N_PORT=5678
    volumes:
      - n8n_data:/home/node/.n8n

volumes:
  n8n_data:
```

Kluczowe elementy:
- `services:` — lista kontenerów.
- `image:` — z czego budujemy.
- `restart: unless-stopped` — auto-restart po crashu / reboocie hosta (poza ręcznym `docker compose down`).
- `ports:` — `host:container` (`5678:5678` = host port → container port).
- `environment:` — zmienne środowiskowe.
- `volumes:` — definicja named volume + montowanie w usłudze.

### 2.6 Pliki konfiguracyjne — 3 dobre praktyki

1. **`.env` zamiast hardcode**: wartości wrażliwe (klucze, hasła) w `.env`, w compose `${ZMIENNA}`.
2. **`.env` w `.gitignore`**: nigdy do repo. Do repo idzie `.env.example` z dummy values.
3. **`docker-compose.override.yml`** — dla różnic dev/prod. Compose czyta oba i merguje.

---

## 3. Tryb architekta

### 3.1 Hello World na laptopie

Cel: **dziś, na Windowsie z Docker Desktop**, zanim T630 dotrze. Plik `hello/docker-compose.yml`:

```yaml
version: "3.9"
services:
  whoami:
    image: traefik/whoami
    ports:
      - "8080:80"
```

Komendy:
```
cd hello
docker compose up -d         # uruchom w tle
curl http://localhost:8080   # sprawdź odpowiedź
docker compose ps            # status
docker compose logs -f       # logi (Ctrl+C wyjście)
docker compose down          # stop + rm
```

### 3.2 Test volume

```yaml
services:
  alpine:
    image: alpine
    command: sh -c "echo hello > /data/file.txt && tail -f /dev/null"
    volumes:
      - test_vol:/data

volumes:
  test_vol:
```

```
docker compose up -d
docker compose exec alpine cat /data/file.txt   # → "hello"
docker compose down                              # nie tracisz volume
docker compose up -d
docker compose exec alpine cat /data/file.txt   # → ciągle "hello"
docker volume rm dirname_test_vol                # teraz dane zniknęły
```

### 3.3 Generowanie compose przez Claude

Standardowy prompt M8:

```markdown
Wygeneruj `docker-compose.yml` zawierający usługi:
- n8n (image: n8nio/n8n:latest), exposed na 5678 host=container, volume n8n_data, sieć kursnet, restart unless-stopped, env GENERIC_TIMEZONE=Europe/Warsaw, N8N_HOST=localhost.
- (więcej usług...)

Podaj też `.env.example` z odpowiednimi zmiennymi.
Caddyfile / inne configi zostaw jako placeholdery z komentarzem #TODO.
```

Twoja recenzja: czy są volumes do każdej usługi z stanem, czy `restart` jest ustawiony, czy ports nie są niepotrzebnie wystawione (większość internalnie tylko).

---

## 4. Hands-on

### Ćwiczenie A — Docker Desktop
1. Pobierz i zainstaluj Docker Desktop (Windows). Włącz WSL2 backend.
2. `docker --version` + `docker compose version` → obie komendy działają.

### Ćwiczenie B — whoami
1. Stwórz `08-self-host/hello/docker-compose.yml` wg 3.1.
2. `docker compose up -d` → przeglądarka `http://localhost:8080` → widzisz Hostname/IP.
3. `docker compose down`.

### Ćwiczenie C — Volume test
1. Wykonaj 3.2.
2. W `notatki.md` zapisz: kiedy dane zostają, a kiedy giną.

### Ćwiczenie D — Pierwszy n8n w compose
1. Skopiuj compose z 2.5 do `08-self-host/compose/n8n-only/docker-compose.yml`.
2. `docker compose up -d` → `http://localhost:5678` → widzisz UI n8n.
3. Zaloguj się, stwórz dummy workflow, zapisz.
4. `docker compose down` → potem znów `up -d` → workflow ciągle istnieje (volume).

### Ćwiczenie E — Sprzątanie
1. `docker compose down -v` (uwaga: `-v` usuwa volumes!).
2. `docker volume ls` → puste.
3. `docker image prune -a` → usuwa nieużywane images.

---

## 5. Checkpoint

**Pytanie 1.** Image vs kontener — analogia z UML.

> _Odpowiedź:_ Image = klasa (niemodyfikowalny szablon). Kontener = instancja (działająca kopia ze stanem). Z jednego image możesz utworzyć N niezależnych kontenerów.

**Pytanie 2.** Co stanie się z workflow w n8n po `docker compose down -v`, jeśli volume nazywa się `n8n_data`?

> _Odpowiedź:_ `down -v` usuwa wolumeny. Dane n8n znikną. Bez `-v` (`down`) volume zostaje, dane bezpieczne.

**Pytanie 3.** Dlaczego rekomendujemy nie wystawiać większości usług na porty hosta, tylko korzystać z named network?

> _Odpowiedź:_ Bezpieczeństwo (mniej powierzchni ataku) + prostota (Caddy jako jedyny entry point). Wewnętrznie n8n→postgres po nazwie `postgres:5432`, bez obciążania hosta.

**Pytanie 4.** Co byś zrobił, gdyby compose-up się wykrzaczył z błędem „bind: address already in use"?

> _Odpowiedź:_ Coś już słucha na tym porcie. `netstat -ano | findstr :5678` (Windows) lub `lsof -i :5678` (Linux), ubij proces lub zmień port w compose (`5679:5678`).

**Mikro-zadanie.** Działający Docker Desktop + 3 katalogi w `compose/` (hello, volume-test, n8n-only) + notatki w `notatki.md`.

---

## 6. Cheat box

- 🐳 **Image = klasa, kontener = instancja, volume = baza, network = kabel.**
- 🐳 **`restart: unless-stopped`** w każdym serwisie produkcyjnym.
- 🐳 **Bez volume = bez danych** po `rm`.
- 🐳 **`docker compose down -v`** kasuje wolumeny — używaj świadomie.
- 🐳 **`.env` w `.gitignore`** zawsze. Do repo `.env.example`.

➡️ **Następna lekcja:** [`lekcja-02-debian-hardening.md`](./lekcja-02-debian-hardening.md) — instalacja systemu na T630.
