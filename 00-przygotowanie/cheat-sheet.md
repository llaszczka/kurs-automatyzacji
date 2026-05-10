# 🃏 Cheat sheet — M0 Przygotowanie środowiska

Jednostronicowa ściąga do wracania w trakcie kursu.

---

## Uruchomienie n8n
```powershell
n8n start
```
→ otwórz `http://localhost:5678`. **Trzymaj okno PowerShella otwarte.**

## Instalacja (jednorazowa)
```powershell
node --version          # sprawdź czy masz Node.js
npm install -g n8n      # instalacja n8n globalnie
git --version           # sprawdź czy masz git
```

## DeepSeek
- **Endpoint:** `https://api.deepseek.com/chat/completions`
- **Model:** `deepseek-chat`
- **Auth header:** `Authorization: Bearer sk-...`
- **n8n Credential:** `HTTP Header Auth` o nazwie `DeepSeek API`
- **Cennik:** ~$0.27 / mln tok. wejścia, ~$1.10 / mln tok. wyjścia
- **2 USD ≈ 5000 typowych wywołań kursowych**

## Telegram
- **Założenie bota:** `@BotFather` → `/newbot` → zapisz `bot_token`.
- **Pierwsza wiadomość do bota** (musisz Ty pierwszy!) → `https://api.telegram.org/bot<TOKEN>/getUpdates` → odczytaj `chat.id`.
- **n8n Credential:** `Telegram API` → wklej tylko `bot_token`.
- **`chat_id`** wpisuj w polu noda Telegram (mniej tajny niż token, ale i tak nie commituj).
- **Reset tokenu:** `@BotFather` → `/revoke`.

## GitHub
```powershell
git config --global user.name "Łukasz Łaszczka"
git config --global user.email "laszczka@gmail.com"

# Jednorazowo dla repo
git init
git branch -M main
git remote add origin https://github.com/llaszczka/kurs-automatyzacji.git

# Codzienny rytm
git status              # co się zmieniło
git add <pliki>         # do staging
git commit -m "msg"     # zatwierdź
git push                # wyślij na GitHub
```

## `.gitignore` — minimalny zestaw kursowy
```
*.env
.env
.env.*
secrets/
*.key
*-token.txt
notatki-prywatne/
prywatne/
*.private.md
.n8n/
.vscode/
```

## n8n — kluczowe akcje w UI

| Co | Gdzie |
|---|---|
| Nowy workflow | Workflows → `+ Add workflow` |
| Dodaj node | `+` na canvasie → wyszukaj nazwę |
| Klucz API | Credentials → `Add Credential` |
| Eksport workflow | Edytor → menu „⋮” → `Download` |
| Import workflow | Edytor → menu „⋮” → `Import from File…` |
| Test pojedynczego noda | Klik node → `Execute Step` |
| Test całego workflow | `Execute workflow` (dół) |

## Workflow „Hello World” (struktura)
```
Manual Trigger → HTTP Request (uselessfacts API) → Telegram (Send Message)
```
- **API:** `https://uselessfacts.jsph.pl/api/v2/facts/random?language=en` (bez klucza, darmowe).
- **Ekspresja w polu Text Telegrama:** `={{ $json.text }}`.

## Co ZAWSZE robisz przed commitem
1. `git status` — patrzysz, czy nie idzie nic z kluczem.
2. `git diff` — szybko skanujesz zmiany.
3. **Klucze i tokeny w Credentials, nie w polach nodów.**
4. **Eksportowany JSON** sprawdź pod kątem `chat_id`, `bot_token`, `sk-…` — jeśli są, usuń przed commitem.

## Awarie i co robić
- **`n8n` nie startuje:** zamknij i otwórz nowe okno PowerShella; sprawdź `node --version`.
- **„Permission denied” przy `npm install`:** PowerShell jako administrator.
- **`getUpdates` zwraca pusty wynik:** napisz coś do bota z Telegrama, odśwież.
- **Bot nie wysyła wiadomości:** sprawdź `chat_id` (musi być Twoje, nie cudze) i Credential (poprawny token).
- **Workflow czerwony („error”):** kliknij na czerwony node, czytaj komunikat, zwykle to brak Credentialu lub literówka w URL.
