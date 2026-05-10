# L8.2 · Debian na T630 + hardening + Docker Compose

**Czas:** ~90 min · **Wymagania:** L8.1 ukończone (Docker Desktop działa). T630 dotarł, masz pendrive ≥4 GB, kabel ethernet, monitor + klawiatura na czas instalacji.

---

## 1. Cel + diagram

**Cel:** zainstalować **Debian 12** na T630, podstawowo zhardenować (SSH key-only, fail2ban, ufw), zainstalować Docker + Compose. Po lekcji: laptop łączy się przez SSH, na serwerze działa `docker --version`.

```mermaid
flowchart LR
    P[Pendrive Debian] -->|instalacja| T[T630 z Debian]
    T -->|ssh-copy-id| K[Key-only login]
    T -->|fail2ban + ufw| H[Hardening]
    T -->|apt install docker-ce| D[Docker + Compose]
```

---

## 2. Koncepcja

### 2.1 Dlaczego Debian, nie Ubuntu

| Cecha | Debian 12 | Ubuntu Server 22 |
|---|---|---|
| Stabilność | bardzo wysoka | wysoka |
| Snap | nie | tak (kontrowersyjne na serwerach) |
| Reklamy w MOTD | nie | tak (Ubuntu Pro) |
| Dokumentacja PL | dobra | dobra |
| Resource footprint | niski (~200 MB RAM po boot) | nieco wyższy |

**Decyzja M8:** Debian 12 (Bookworm), netinst. Możesz wybrać Ubuntu — to nie blokuje kursu, ale komendy będą o włos inne.

### 2.2 Hardening — minimum dla self-hostu

Zasada: **publiczny port 22 SSH** = magnesem na boty (skanują 24/7). Twoje obrony:

| Warstwa | Co | Dlaczego |
|---|---|---|
| 1 | Klucz SSH zamiast hasła | Boty zgadną hasło prędzej czy później; klucz 4096-bit nie. |
| 2 | `PermitRootLogin no` | Bot musi zgadnąć też nazwę użytkownika. |
| 3 | `PasswordAuthentication no` | Wymuś klucz. |
| 4 | `fail2ban` | Po 3 nieudanych próbach IP banowane na 1h. |
| 5 | `ufw` (firewall) | Domyślnie deny, otwarte tylko 22, 80, 443. |
| 6 | Auto-aktualizacje (`unattended-upgrades`) | Krytyczne łatki bez Twojej obecności. |
| 7 | Cloudflare Tunnel (L8.4) | Po włączeniu — port 22 możesz **zamknąć całkowicie** dla świata, dostęp tylko przez Cloudflare. |

### 2.3 Trzy konta na T630

```
root         — wyłączony (no login, no password)
łukasz       — Twoje konto operacyjne, sudoer, klucz SSH
docker       — opcjonalne; usługi systemd jako ten user (dla większego rozdzielenia)
```

**M8 minimum:** root wyłączony + `łukasz` z sudo. Konto `docker` opcjonalne.

### 2.4 Struktura katalogów na serwerze

```
/srv/
├── compose/              ← wszystkie docker-compose.yml + .env
│   ├── n8n/
│   ├── nocodb/
│   ├── caddy/
│   ├── cloudflared/
│   └── kuma/
├── data/                 ← bind-mounts dla configów (Caddyfile, configi konkretnych usług)
└── backups/              ← lokalne kopie przed kopią off-site
```

Volumes (named) zostają w domyślnej lokalizacji `/var/lib/docker/volumes/...` — Docker zarządza, Ty backupy robisz przez `docker run --rm -v ... tar`.

### 2.5 Docker — repo oficjalne, nie z apt

W Debianie domyślne `docker.io` jest często stare. Zawsze instaluj z **oficjalnego repo Dockera**:

```
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker łukasz
# wyloguj się i zaloguj — grupa się zaktualizuje
```

`docker-compose-plugin` daje `docker compose` (subkomenda, nowy styl). Stara `docker-compose` (z myślnikiem, Python) nie jest potrzebna.

### 2.6 Statyczny IP w sieci LAN

Router DHCP może co kilka dni dawać Ci inny IP — to psuje SSH config laptopa. Rozwiązania:
- **A.** Reservation w routerze: w `Static DHCP` powiązanie MAC → IP.
- **B.** Statyczny IP na T630 w `/etc/network/interfaces` (lub `nmcli`).

**Rekomendacja:** A (reservation w routerze). Łatwiejsze, mniej do pamiętania.

---

## 3. Tryb architekta

### 3.1 Instalacja Debiana — krok po kroku

1. Pobierz `debian-12-netinst.iso` z debian.org (~600 MB).
2. Rufus / balenaEtcher → wgraj na pendrive.
3. T630 → wepnij pendrive, ethernet, klawiaturę, monitor.
4. BIOS → boot order → USB pierwszy. Zapisz, restart.
5. Instalator: Graphical install.
6. Język polski / klawiatura PL programmer.
7. Hostname: `kurs-server`. Domain: zostaw puste.
8. Root password: **puste** (instalator stworzy bezpośrednio sudoera).
9. User: `łukasz` (lub bez ogonka — `lukasz`), mocne hasło.
10. Disk: cały dysk, Guided LVM, jedna partycja.
11. Software selection: **odznacz** „GNOME desktop" + GUI, **zaznacz** „SSH server" + „standard system utilities".
12. GRUB: tak. Reboot.
13. Wyjmij pendrive, zaloguj się jako `łukasz`.
14. `ip a` → zapisz IP T630 (np. 192.168.1.42).

### 3.2 Pierwsze logowanie SSH z laptopa

Na **Windows laptopie** (PowerShell):
```powershell
ssh-keygen -t ed25519 -C "lukasz@kurs"
# klawisz Enter na default lokację, hasło lub puste
type $env:USERPROFILE\.ssh\id_ed25519.pub | clip
```

Na T630 (zalogowany lokalnie albo SSH na hasło ostatni raz):
```
mkdir -p ~/.ssh
echo "<PASTE>" >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Test z laptopa: `ssh łukasz@192.168.1.42` → bez hasła.

### 3.3 Hardening SSH

`/etc/ssh/sshd_config` → ustaw:
```
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
```

`sudo systemctl restart ssh` → **zostaw drugi terminal otwarty** podczas testu! Jeśli się odepniesz i nie wpuszcza — masz fallback.

### 3.4 fail2ban + ufw

```
sudo apt install -y fail2ban ufw

# ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status

# fail2ban — domyślny config robi swoje. Jeśli chcesz mocniej:
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
# w jail.local: maxretry = 3, bantime = 1h, findtime = 10m
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

### 3.5 Auto-update krytyczne

```
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades  # → Yes
```

To instaluje tylko **security updates** automatycznie. Resztę kontrolujesz Ty co miesiąc (`runbook.md`).

### 3.6 Docker setup

Wykonaj 2.5. Test:
```
docker run --rm hello-world
docker compose version
```

### 3.7 Statyczny IP — reservation w routerze

W panelu routera → DHCP → Static leases → dopisz wpis: MAC adres T630 (z `ip a` → ether) → IP 192.168.1.42 → Save.

### 3.8 Założenie struktury katalogów

```
sudo mkdir -p /srv/{compose,data,backups}
sudo chown -R łukasz:łukasz /srv
```

---

## 4. Hands-on

### Ćwiczenie A — Instalacja Debiana
Wykonaj 3.1. **Czas: ~30 min** (głównie czekanie na netinst).

### Ćwiczenie B — SSH key-only
Wykonaj 3.2 i 3.3. Test: spróbuj `ssh -o PubkeyAuthentication=no łukasz@<ip>` → odrzucone.

### Ćwiczenie C — fail2ban + ufw
Wykonaj 3.4. Test: z innego komputera (telefon na 4G) `ssh root@<public_IP>` × 5 razy → `fail2ban-client status sshd` pokazuje zbanowany IP.
(Uwaga: routerem domowym musi przepuszczać port 22 publicznie do testu — albo testuj zwykłym ufw `ufw status verbose`.)

### Ćwiczenie D — Auto-updates
Wykonaj 3.5. Sprawdź log po dobie: `journalctl -u unattended-upgrades`.

### Ćwiczenie E — Docker
Wykonaj 3.6. Test: `docker run --rm -d --name test nginx`, `curl http://localhost:80` → strona nginxa, `docker rm -f test`.

### Ćwiczenie F — `runbook.md` v0
W `08-self-host/runbook.md` zapisz:
```
## Restart serwera
ssh łukasz@... → sudo reboot

## Restart kontenerów
cd /srv/compose/<nazwa> && docker compose restart

## Przegląd logów
docker compose logs -f --tail 200
```
Bez tego po miesiącu zapomnisz, jak się obsługuje serwer.

---

## 5. Checkpoint

**Pytanie 1.** Dlaczego `PasswordAuthentication no`, a nie samo „mocne hasło"?

> _Odpowiedź:_ Boty próbują tysięcy haseł na sekundę. Mocne hasło opóźnia, klucz 4096-bit (lub ed25519) jest **kryptograficznie nieodgadnienialny** w sensownym czasie. Plus: nie da się wymusić leakedhash przez brute-force.

**Pytanie 2.** Co byś zrobił, gdybyś przypadkowo `ufw enable` z zamkniętym 22?

> _Odpowiedź:_ Lokalnie (monitor + klawiatura na T630) `sudo ufw allow 22 && sudo ufw reload`. Lekcja: zawsze `ufw allow 22` PRZED `ufw enable`. To w 3.4 jest specjalnie tak ułożone.

**Pytanie 3.** `unattended-upgrades` instaluje tylko security. Po co Ci ręczne update?

> _Odpowiedź:_ Update kontenerów Docker (image n8n, postgres) nie idzie przez apt. Plus: feature updates Debiana mogą wymagać reboota / interwencji. Cron auto-update nie podejmie krytycznych decyzji.

**Pytanie 4.** Statyczny IP via reservation w routerze vs `interfaces`. Kiedy `interfaces`?

> _Odpowiedź:_ Gdy router nie wspiera reservation, gdy chcesz IP niezależnie od routera (np. w bridged sieci), gdy LAN ma kilka subnetów. Dla typowego domowego routera — reservation wystarczy.

**Mikro-zadanie.** Działający T630 z Debianem, SSH key-only, fail2ban, ufw, Docker działający, struktura `/srv/{compose,data,backups}`, `runbook.md` v0.

---

## 6. Cheat box

- 🛡️ **Hardening SSH 4-warstwowy:** klucz / no root / no password / fail2ban.
- 🛡️ **`ufw allow 22` PRZED `ufw enable`** — inaczej zablokujesz się.
- 🛡️ **Docker z oficjalnego repo,** nie `docker.io` z Debian apt.
- 🛡️ **`/srv/{compose,data,backups}`** — Twoja standardowa struktura.
- 🛡️ **Reservation IP w routerze** — najprostszy sposób na statyczny IP w LAN.

➡️ **Następna lekcja:** [`lekcja-03-n8n-postgres-backupy.md`](./lekcja-03-n8n-postgres-backupy.md) — n8n + Postgres + backupy.
