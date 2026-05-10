# L0.4 · Repo na GitHub + Hello workflow + Checkpoint M0

**Czas:** ~90 min · **Wymagania:** L0.1, L0.2, L0.3 ukończone. Konto GitHub. Git zainstalowany _(jeśli nie — zrobimy w tej lekcji)_.

---

## 1. Cel + diagram

**Cel:** zbudować pierwszy działający workflow end-to-end. Trigger ręczny → HTTP GET do publicznego API ciekawostek → ekstrakcja pola → Telegram. **Plus:** repo na GitHub gotowe do dalszego kursu, z `.gitignore` chroniącym przed wyciekiem kluczy.

```mermaid
flowchart LR
    A[Manual Trigger<br/>klikam Execute] --> B[HTTP Request<br/>GET useless-facts API]
    B --> C[Set / Edit Fields<br/>wyciągnij pole text]
    C --> D[Telegram<br/>Send Message<br/>na mój chat_id]
    D --> E[Wiadomość<br/>na telefonie]
```

---

## 2. Koncepcja

**Czym jest workflow w n8n?** Sekwencja **nodów** połączonych liniami. Dane „przepływają” od triggera przez kolejne nody. Każdy node otrzymuje **listę itemów** (`[{}, {}, …]`) na wejściu i zwraca listę na wyjściu. Najprostszy przypadek: 1 item.

**Czym jest publiczne API?** Adres URL, pod którym można pobrać dane bez kluczy/autoryzacji. Używamy `https://uselessfacts.jsph.pl/api/v2/facts/random?language=en` — zwraca losową ciekawostkę po angielsku w JSON. Idealny do testów (zero kosztów, bez rejestracji, niezawodne).

**Czym jest `.gitignore`?** Plik tekstowy w repo, który mówi gitowi „te pliki/foldery ignoruj, nie commituj”. Klucz: chronimy klucze, dane wrażliwe i pliki tymczasowe.

**Co oznacza w workflow „Set / Edit Fields”?** Node, który zmienia/dodaje/usuwa pola w przepływającym JSON-ie. W tej lekcji wyciągamy pole `text` z odpowiedzi API i nadajemy mu czytelną nazwę.

---

## 3. Czego uczysz się JAKO ARCHITEKT

**To jest pierwsza lekcja, w której Claude faktycznie wykonuje za Ciebie pracę** (poza rejestracjami/UI). Z niej wynosisz:

1. **Delegowanie scaffoldingu repo:** Claude generuje strukturę katalogów + `.gitignore` + pierwszy workflow JSON. Ty oceniasz wynik wg kryteriów (sekcja 4 niżej) i akceptujesz albo odsyłasz do poprawki.
2. **Recenzja `.gitignore`:** umiesz spojrzeć na propozycję i powiedzieć „brakuje X”, „Y jest zbędne”. To pierwszy element checklisty bezpieczeństwa, którą rozbudujemy w M4.
3. **Recenzja workflow JSON:** widzisz wygenerowany przez Claude'a `hello-workflow.json` i potrafisz odpowiedzieć: jakie nody zawiera, czy `chat_id` nie jest zahardkodowany, czy ekspresje mają sens. To **twój pierwszy code-review**.
4. **Świadoma akceptacja Public repo:** rozumiesz konsekwencję wystawienia portfolio i wiesz, co NIE może w nim wylądować.

---

## 4. Tryb architekta = ścieżka domyślna

**Co robi Claude:**
- Generuje **całą strukturę repo** (`.gitignore`, folder `00-przygotowanie/workflows/`, `README.md` początkowy) na podstawie jednego prompta — Ty tylko commitujesz.
- Generuje **`hello-workflow.json`** zgodny z formatem n8n (Manual Trigger → HTTP GET → Set → Telegram). Ty importujesz przez „Import from File” i klikasz Execute.
- Robi **code-review własnego wyjścia** wg checklisty, którą zacytujesz mu w prompcie. To kluczowa technika w całym dalszym kursie.

**Prompt do skopiowania (zapisz w `04-architekt-z-claude/biblioteka/04-scaffolding-repo.md`):**

```
Tworzę repo `kurs-automatyzacji` na GitHub. Stack: n8n lokalnie + DeepSeek + Telegram.
Konwencje: każdy moduł = osobny folder (`00-przygotowanie/`, `01-fundamenty/`...),
workflow lądują w `<modul>/workflows/*.json`, notatki prywatne w `notatki/` (ignorowane).

Twoja rola:
1. Wygeneruj `.gitignore` chroniący przed wyciekiem: kluczy API, tokenów Telegrama,
   eksportów n8n z credentialami, plików środowiskowych, lokalnych baz n8n,
   notatek prywatnych. Wyjaśnij KAŻDĄ regułę jednym zdaniem.
2. Wygeneruj `README.md` (krótki, ~30 linii): co to za repo, struktura folderów,
   jak uruchomić lokalnie n8n.
3. Wygeneruj `00-przygotowanie/workflows/hello-workflow.json` — gotowy workflow n8n:
   Manual Trigger → HTTP GET (https://uselessfacts.jsph.pl/api/v2/facts/random?language=en)
   → Set/Edit Fields (wyciąga pole `text`) → Telegram Send Message.
   - chat_id MUSI być zahardkodowany jako placeholder `{{$env.TELEGRAM_CHAT_ID}}` LUB jasno
     oznaczony komentarzem w nazwie noda jako "PODSTAW chat_id". Nie zostawiaj prawdziwego.
   - Credential Telegrama referuj po nazwie `Telegram API` (już istnieje u mnie w n8n).
4. Po wygenerowaniu zrób CODE REVIEW własnego wyjścia wg checklisty:
   - czy `.gitignore` ignoruje `.env`, `*.token`, `notatki/`, eksporty n8n
   - czy w `hello-workflow.json` nie ma żadnego prawdziwego sekretu
   - czy nazwy nodów są opisowe (nie "HTTP Request1")
   - czy struktura folderów pasuje do konwencji
   Wypunktuj znalezione problemy lub napisz "✅ czysto".
```

**Kryteria akceptacji wyniku Claude'a (Twoja checklista recenzenta):**

- [ ] `.gitignore` zawiera minimum: `.env`, `node_modules/`, `*.token`, `*.key`, `notatki/`, `.n8n/`.
- [ ] `README.md` nie zawiera Twojego maila ani linków, których nie chcesz publicznie.
- [ ] `hello-workflow.json` ma 4 nody (Manual Trigger, HTTP, Set, Telegram) i żaden nie zawiera prawdziwego chat_id ani tokenu.
- [ ] Sam Claude w punkcie 4 znalazł co najmniej 1 sensowny komentarz lub uczciwie napisał „czysto”.

Jeśli choć jeden punkt zawodzi → odpisujesz Claude'owi „popraw punkt X, bo Y” i iterujesz. **Ta pętla iteracji to esencja Twojej docelowej umiejętności.**

**Co decydujesz Ty:**
- **Visibility repo:** rekomendacja **`Public`** (portfolio). Notatki prywatne idą do `notatki/`.
- **Branch model:** `main` jedyny, bez PR-ów na razie. W M9 rozważymy git flow.
- **Czy zachować literalnie wynik Claude'a, czy ręcznie skorygować nazwy/komentarze.** Twój kurs, Twoja konwencja.

**Mentalna mapa:** repo `kurs-automatyzacji` to **archiwum + portfolio + dowód kompetencji**. To, co tu wkładasz, to **wynik twoich decyzji architektonicznych**, nie efekt klikania.

---

## 5. Tryb manualny — krok po kroku *(fallback, jeśli wolisz pierwsze repo zrobić ręcznie)*

### Część A — Repo na GitHub

#### Krok A.1 — Sprawdź, czy masz git

W PowerShell:
```powershell
git --version
```
Jeśli wyświetla wersję — masz. Jeśli nie:
1. https://git-scm.com/download/win → instalator.
2. Klikaj „Next” z domyślnymi (zaznacz „Git from the command line and also from 3rd-party software”).
3. Po instalacji zamknij i otwórz PowerShell ponownie.

#### Krok A.2 — Konfiguracja gita (jednorazowo, jeśli nie zrobiłeś)
```powershell
git config --global user.name "Łukasz Łaszczka"
git config --global user.email "laszczka@gmail.com"
```

#### Krok A.3 — Utworzenie repo na GitHubie

1. Wejdź na **https://github.com/new**.
2. Repository name: **`kurs-automatyzacji`**.
3. Description: `Kurs Automatyzacji od Zera do Milionera — n8n + DeepSeek API.`
4. Visibility: **Public**.
5. **NIE zaznaczaj** „Add a README” ani „.gitignore” — utworzymy lokalnie.
6. **Create repository.**

GitHub wyświetli instrukcje „Quick setup”. Skopiuj adres repo (`https://github.com/llaszczka/kurs-automatyzacji.git`).

#### Krok A.4 — Inicjalizacja lokalnego repo

W PowerShell:
```powershell
cd "C:\Users\Lukasz\Documents\Kodowanie\KursAutomatyzacji"
git init
git branch -M main
git remote add origin https://github.com/llaszczka/kurs-automatyzacji.git
```

#### Krok A.5 — `.gitignore`

Utwórz w katalogu projektu plik **`.gitignore`** (możesz przez VS Code, Notepad++ albo `New-Item .gitignore`). Zawartość:

```gitignore
# Sekrety i klucze
*.env
.env
.env.*
secrets/
credentials/
*.key
*-token.txt

# Dane prywatne i osobiste notatki
notatki-prywatne/
prywatne/
*.private.md

# Dane robocze
*.tmp
*.log
.DS_Store
Thumbs.db

# Edytory
.vscode/
.idea/
*.swp

# n8n (workflow eksportujemy świadomie do projektu)
.n8n/
```

> **Dlaczego dokładnie te wzorce:** chronią klucze (wzorzec `*token*`, `secrets/`), dane prywatne (`notatki-prywatne/`), oraz lokalne pliki edytorów. Wzorzec `.n8n/` chroni domyślny folder n8n (gdyby przypadkiem trafił do repo) — workflow eksportujemy świadomie do `workflows/`, nie przez `.n8n/`.

#### Krok A.6 — Pierwsza notatka i pierwszy commit

W katalogu projektu utwórz `00-przygotowanie/notatki.md` z treścią:

```markdown
# Notatki własne — M0

## L0.1
- Node.js v...: zainstalowany.
- n8n uruchomione na localhost:5678. Konto admin założone.

## L0.2
- DeepSeek konto: ✅
- Klucz API w n8n Credentials jako "DeepSeek API": ✅
- Saldo na start: ~$2.

## L0.3
- Bot username: @___________
- bot_token w Credentials "Telegram API": ✅
- chat_id zapisany w menedżerze haseł: ✅

## L0.4
- (do wypełnienia po lekcji)
```

Commit:
```powershell
git add README.md PROFIL_UCZNIA.md POSTĘP.md SYLLABUS.md RAPORT_BADAWCZY.md .gitignore 00-przygotowanie/
git commit -m "M0: setup środowiska — pliki kursu + notatki L0.1-L0.3"
git push -u origin main
```

> **Pierwszy push poprosi o autoryzację.** Wpisz username GitHub i jako hasło **Personal Access Token** (nie hasło konta). Wygenerujesz go: GitHub → Settings → Developer Settings → Personal access tokens → Tokens (classic) → Generate, scope `repo`. Zapisz w menedżerze haseł.

> **Alternatywnie** — zainstaluj **GitHub CLI** (`winget install GitHub.cli`) i `gh auth login`. Jednorazowa wygodna autoryzacja.

#### Krok A.7 — Weryfikacja

Otwórz `https://github.com/llaszczka/kurs-automatyzacji` w przeglądarce. Powinieneś zobaczyć wszystkie pliki kursu. ✅

---

### Część B — Hello Workflow

#### Krok B.1 — Import gotowego workflow

W repo masz przygotowany plik `00-przygotowanie/workflows/hello-world.json`. Aby go zaimportować:

1. n8n → **Workflows** → **„+ Add workflow”**.
2. W edytorze: ikona menu „⋮” w górnym prawym rogu → **„Import from File…”**.
3. Wybierz `C:\Users\Lukasz\Documents\Kodowanie\KursAutomatyzacji\00-przygotowanie\workflows\hello-world.json`.
4. Workflow wczyta się z 3 nodami: **Manual Trigger** → **HTTP Request** → **Telegram**.

#### Krok B.2 — Konfiguracja Telegrama w workflow

1. Kliknij na node **„Telegram”**.
2. **Credential to connect with:** wybierz `Telegram API` (utworzony w L0.3).
3. **Chat ID:** wklej swój `chat_id`.
4. Pole `Text` zostaw bez zmian — workflow je zbuduje dynamicznie.
5. Zamknij konfigurację node.

#### Krok B.3 — Pierwsze uruchomienie

1. Kliknij **„Execute workflow”** (przycisk u dołu).
2. Workflow przebiega 3 nody, każdy zmienia kolor na zielony.
3. **Sprawdź Telegram** — przyszła ciekawostka po angielsku.

✅ **Pierwszy workflow działa end-to-end.**

#### Krok B.4 — Zapis i nazwanie

1. Góra ekranu: nazwij workflow **„Hello World”**.
2. **Save** (Ctrl+S).

#### Krok B.5 — Eksport do repo

1. Menu „⋮” → **„Download”** → zapisz jako `hello-world.json`.
2. Nadpisz plik w `00-przygotowanie/workflows/hello-world.json`.
3. W PowerShell:
   ```powershell
   git add 00-przygotowanie/workflows/hello-world.json
   git commit -m "L0.4: hello-world workflow — eksport po skonfigurowaniu Telegram"
   git push
   ```

> **Uwaga:** eksportowany JSON **nie zawiera klucza Telegrama** ani `chat_id` (jeśli wpisałeś przez Credentials). To bezpieczne do publicznego repo. Jeśli zauważysz, że JSON zawiera Twój `chat_id` jako stałą — usuń przed commitem albo użyj zmiennej z Credentials.

---

## 6. Checkpoint architekta M0 — kontrola końcowa

**Pytanie 1.** Co się stanie z plikami zawierającymi `*.env` lub `*-token.txt`, jeśli zrobisz `git add .`?

> _Odpowiedź:_ `.gitignore` je odfiltruje — nie zostaną dodane do staging area. Zapomnienie o `.gitignore` to najczęstsza przyczyna wycieku kluczy. **Zawsze sprawdzaj `git status` przed commitem.**

**Pytanie 2.** Workflow „Hello World” ma 3 nody. Co przepływa między nodem HTTP Request a nodem Telegram?

> _Odpowiedź:_ Item z odpowiedzią API (JSON z polami `id`, `text`, `source`, …). Node Telegram używa ekspresji `{{ $json.text }}` lub podobnej, żeby wyciągnąć pole `text` i wkleić w treść wiadomości.

**Pytanie 3.** Dlaczego `chat_id` może iść w polu noda, a `bot_token` musi iść do Credentials?

> _Odpowiedź:_ `bot_token` jest sekretem — wyciek = przejęcie kontroli nad botem. `chat_id` to publiczny identyfikator czatu — wyciek nie daje nikomu mocy (bot wciąż kontrolowany przez token, którego nie ma). Dla bezpieczeństwa **oba trzymaj poza repo**, ale w Credentials trzymanie jest mandatoryjne tylko dla `bot_token`.

**Mikro-zadanie końcowe (delegacyjne).** Pomijając tryb manualny, zacząłeś od prompta z biblioteki `04-scaffolding-repo.md`. Teraz oceń pisemnie (notatki-l04.md):

1. **Co Claude wykonał dobrze za pierwszym razem?** (1–3 punkty)
2. **Co musiałeś poprawić iteracyjnie?** (jakie poprawki, ile rund?)
3. **Czego brakowało w prompcie wejściowym, że trzeba było doprecyzować?** (to baza pod ulepszenie prompta w bibliotece)
4. **Uruchom workflow „Hello World” 3× z rzędu** — każda powinna dostarczyć inną ciekawostkę. To dowód, że dane przepływają dynamicznie.

Ten samo-audit jest **istotniejszy niż samo działanie workflow**. To trening Twojej docelowej umiejętności: oceniania jakości pracy AI-wykonawcy.

---

## ✅ Kryteria zaliczenia M0

Sprawdź każdy punkt, **dopiero po wszystkich** zaktualizuj `POSTĘP.md`:

- [ ] n8n uruchamia się przez `n8n start` i widzisz UI na `http://localhost:5678`.
- [ ] W **Credentials** masz `DeepSeek API` (HTTP Header Auth) **i** `Telegram API`.
- [ ] Bot Telegram wysyła Ci ręcznie wiadomość „Cześć z n8n!”.
- [ ] Repo `kurs-automatyzacji` na GitHubie zawiera: `README.md`, `.gitignore`, `00-przygotowanie/notatki.md`, `00-przygotowanie/workflows/hello-world.json`.
- [ ] Workflow „Hello World” uruchamia się i dostarcza ciekawostkę na Telegram.

**Wszystko zaznaczone?** Otwórz `POSTĘP.md`, w sekcji „Realizacja kursu” dopisz wiersz:
```
| M0 | Wszystkie | ✅ | YYYY-MM-DD | Środowisko gotowe. Hello World działa. |
```
Push do GitHuba i **przechodzimy do M1 — Fundamenty automatyzacji**.

---

## 7. Cheat box

- 📁 **`.gitignore`** chroni przed commitowaniem kluczy i danych wrażliwych. Wzorce: `*.env`, `*token*`, `secrets/`.
- 🌐 **Publiczne API testowe:** `https://uselessfacts.jsph.pl/api/v2/facts/random?language=en` — losowa ciekawostka, bez klucza.
- 🔄 **Workflow = trigger + nodes + połączenia.** Dane przepływają jako lista itemów.
- 💾 **Eksport workflow:** menu „⋮” → Download → JSON. Importuje się przez „⋮” → Import from File.
- 🚀 **Pierwszy push:** `git push -u origin main`. Później wystarczy `git push`.
