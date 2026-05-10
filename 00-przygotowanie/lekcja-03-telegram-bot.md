# L0.3 · Telegram — bot przez `@BotFather`, `chat_id`, Credential w n8n

**Czas:** ~45 min · **Wymagania:** L0.1 ukończona. Numer telefonu do założenia Telegrama.

---

## 1. Cel + diagram

**Cel:** zainstalować Telegrama, utworzyć własnego bota, uzyskać dwie wartości — **`bot_token`** i **`chat_id`** — i wpiąć je do n8n. Po lekcji n8n potrafi wysłać wiadomość na Twój prywatny czat z botem.

```mermaid
flowchart LR
    A[Instalacja Telegram<br/>na telefonie/PC] --> B[Rozmowa z @BotFather]
    B -->|/newbot| C[bot_token<br/>123:ABC...]
    A --> D[Pierwsza wiadomość<br/>do nowego bota]
    D --> E[chat_id<br/>liczba np. 12345678]
    C --> F[n8n Credentials:<br/>Telegram API]
    E --> G[n8n: pole Chat ID<br/>w nodzie Telegram]
```

---

## 2. Koncepcja

**Czym jest bot Telegrama?** Specjalne konto użytkownika kontrolowane programowo przez API Telegrama. Bota tworzysz przez **`@BotFather`** — oficjalnego „bota-rodzica”. Każdy bot ma:
- **Nazwę** (widoczną — np. „Mój Asystent”).
- **Username** (techniczny, kończy się na `_bot` — np. `LukaszKursBot`).
- **Bot token** — sekret typu `123456:ABC-DEF...`. **To jest hasło** — chroń jak klucz API.

**Czym jest `chat_id`?** Liczba identyfikująca **konkretny czat** (Twój prywatny czat z botem, grupa, kanał). Bot może rozmawiać tylko z tymi, którzy do niego napisali pierwsi — `chat_id` zwraca Telegram po pierwszej Twojej wiadomości do bota.

**Dlaczego musisz napisać do bota pierwszy?** Mechanizm anti-spam Telegrama. Bot nie może z własnej inicjatywy zapisać Cię do bazy odbiorców. Ty kliknij „Start” — Telegram odsyła `update` z `chat_id` — od tej chwili bot wie, dokąd pisać.

---

## 3. Czego uczysz się JAKO ARCHITEKT

1. **Rozróżnianie operacji manualnych od delegowalnych:** rejestracja bota i pierwszy „Start” w Telegramie = manualnie (trzeba kliknąć w aplikacji). Test wysyłki, parsowanie `getUpdates`, generowanie nazwy bota — delegowalne do Claude.
2. **Mentalny model webhooków:** rozumiesz, dlaczego bot wymaga, żebyś napisał pierwszy. To samo zrozumienie wykorzystasz w M2 (Webhook node) i M7 (callback od Telegrama do agenta).
3. **Słownictwo do recenzji workflow Telegram:** `bot_token`, `chat_id`, `getUpdates` vs webhooks, parsing JSON-a — żebyś w M5/M7 mógł czytać workflow Claude'a i wskazać błąd.

---

## 4. Tryb architekta = ścieżka domyślna

**Co robi Claude:**
- Generuje **propozycje nazw bota** (3 warianty z polską odmianą + sprawdzenie konwencji `_bot`/`Bot`).
- Generuje **skrypt PowerShell** wyciągający `chat_id` z `getUpdates` (bez ręcznego rzucania okiem na surowy JSON w przeglądarce).
- Generuje **prompt testujący wysyłkę** z poziomu PowerShell przed włożeniem credentiali do n8n.

**Prompt do skopiowania (dorzuć do `04-architekt-z-claude/biblioteka/03-telegram-helper.md`):**

```
Mam bot_token Telegrama: [WKLEJAM]. Napisałem do bota "cześć".

Twoja rola:
1. Wygeneruj komendę PowerShell (Invoke-RestMethod), która wywoła
   getUpdates i wyciągnie z odpowiedzi WYŁĄCZNIE pole chat.id
   pierwszego update'u (bez wklejania mi surowego JSON-a).
2. Wygeneruj drugą komendę PowerShell, która wyśle wiadomość
   "test z PowerShella" na ten chat_id przez sendMessage.
3. Powiedz, jak rozpoznać po wyniku, że wysyłka się powiodła
   (które pole odpowiedzi sprawdzam).

Nie wykonuj komend sam — ja uruchomię ręcznie. Klucze bot_tokena
nigdy nie loguj ani nie zapisuj.
```

**Co decydujesz Ty:**
- **Nazwa i username bota.** Rekomendacja: `Łukasz Kurs Bot` / `LukaszKurs_bot` (jeśli zajęty, dorzuć cyfrę). Username musi być globalnie unikalny.
- **Tryb prywatny vs grupowy.** Na M0–M7 trzymaj bota prywatnie. W M8 rozważ grupę dla integracji ekosystemu.

**Mentalna mapa:** bot Telegrama to **„uniwersalny wyświetlacz powiadomień Twojego ekosystemu”**. W M5 wyśle dzienny briefing, w M7 zapyta o decyzję dot. maila, w M8 zaalarmuje gdy T630 padnie. Wszędzie ten sam mechanizm: token + chat_id.

---

## 5. Tryb manualny — krok po kroku

### Krok 1 — Instalacja Telegrama

**Na telefonie:**
1. Sklep aplikacji (Google Play / App Store) → „Telegram”.
2. Zaloguj się numerem telefonu, podaj kod SMS.

**Na komputerze (zalecam dodatkowo, łatwiej kopiować):**
1. https://desktop.telegram.org/ → pobierz instalator Windows.
2. Po instalacji zaloguj się tym samym kontem (potwierdzenie z aplikacji mobilnej).

> **Konto Telegram = numer telefonu.** Wszystkie urządzenia widzą te same czaty.

### Krok 2 — Rozmowa z `@BotFather`

1. W Telegramie w wyszukiwarce wpisz **`@BotFather`** → wybierz oficjalne konto (z niebieską odznaką).
2. Kliknij **„Start”**.
3. Napisz polecenie: **`/newbot`**.
4. BotFather pyta: **„Choose a name for your bot.”** → wpisz np. `Łukasz Kurs Bot`.
5. BotFather pyta: **„Choose a username.”** → wpisz np. `LukaszKurs_bot`. **Musi kończyć się na `_bot` lub `Bot`.** Jeśli zajęty, dorzuć cyfrę (`LukaszKurs1_bot`).
6. BotFather odpowiada wiadomością z **bot tokenem**, np.:
   ```
   Done! Congratulations on your new bot. ...
   Use this token to access the HTTP API:
   123456789:AAEhBP9d7gK_xxxxxxxxxxxxxxxxxxxxxxx
   ```
7. **Zapisz token** w menedżerze haseł. To Twój `bot_token`.

> **Co BotFather może jeszcze:** `/setdescription`, `/setuserpic`, `/setcommands` — możesz ozdobić bota później. Na teraz nie potrzeba.

### Krok 3 — Pierwsza wiadomość do bota i `chat_id`

1. W Telegramie w wyszukiwarce wpisz username bota (np. `@LukaszKurs_bot`) → otwórz czat.
2. Kliknij **„Start”** lub napisz cokolwiek (np. „cześć”).
3. **Pobierz `chat_id`:** w przeglądarce wejdź na adres (zamień `<TOKEN>` na swój token):
   ```
   https://api.telegram.org/bot<TOKEN>/getUpdates
   ```
   Przykład:
   ```
   https://api.telegram.org/bot123456789:AAEhBP9d7gK_.../getUpdates
   ```
4. Zobaczysz JSON typu:
   ```json
   {
     "ok": true,
     "result": [
       {
         "update_id": 1,
         "message": {
           "chat": {
             "id": 987654321,
             "first_name": "Łukasz",
             "type": "private"
           },
           ...
         }
       }
     ]
   }
   ```
5. **Zapisz wartość `chat.id`** (np. `987654321`). To Twój `chat_id`.

> **Pusta odpowiedź `"result": []`?** Bot nie dostał jeszcze żadnej wiadomości. Wróć do Telegramu, napisz coś do bota, odśwież `getUpdates`.

### Krok 4 — Credential w n8n: Telegram API

1. W n8n → **Credentials** → **Add Credential**.
2. Wyszukaj **„Telegram API”**.
3. Pole **„Access Token”** → wklej `bot_token` (cały, włącznie z dwukropkiem i częścią po nim).
4. **Save.**

> **Tylko token jest w Credential.** `chat_id` wpisujemy bezpośrednio w nodach Telegram (jest mniej tajny — to identyfikator, nie sekret).

### Krok 5 — Test: ręczny workflow „Wyślij cześć”

Mini-test, że całość gra:

1. n8n → **Workflows** → **+ Add workflow**.
2. **Add first step** → wybierz **„Manual Trigger”** (uruchamiany ręcznie z UI).
3. Kliknij **„+”** za triggerem → wyszukaj **„Telegram”** → wybierz akcję **„Send Text Message”**.
4. W konfiguracji noda Telegram:
   - **Credential to connect with:** wybierz `Telegram API` (utworzony w kroku 4).
   - **Resource:** Message.
   - **Operation:** Send Message.
   - **Chat ID:** wklej swój `chat_id` (liczba bez cudzysłowów).
   - **Text:** `Cześć z n8n!`
5. Kliknij **„Execute Step”** (lub „Test Step”).
6. **Sprawdź Telegrama** — bot powinien wysłać Ci wiadomość „Cześć z n8n!”.
7. **Nie zapisuj** workflow — to tylko test. Można usunąć.

### Krok 6 — Bezpieczeństwo

Dodaj `chat_id` do swojego menedżera haseł lub do prywatnego pliku poza repo. **Nie commituj `chat_id` ani `bot_token` do GitHub.** W n8n są bezpieczne (Credentials są szyfrowane lokalnie).

---

## 6. Checkpoint architekta

**Pytanie 1.** Dlaczego musisz napisać do bota PIERWSZY, zanim n8n zacznie do Ciebie pisać?

> _Odpowiedź:_ Bot nie zna Twojego `chat_id` dopóki Telegram nie odeśle go w `update` po Twojej pierwszej wiadomości. To zabezpieczenie anty-spamowe — boty nie mogą same dodawać sobie odbiorców.

**Pytanie 2.** Czym różni się `bot_token` od `chat_id`?

> _Odpowiedź:_ `bot_token` to **sekret** — kto go ma, ten kontroluje bota; chronisz jak hasło. `chat_id` to **identyfikator czatu** — liczba publicznie znana w obrębie API; mniej tajna, ale i tak nie commituj.

**Pytanie 3.** Co się stanie, jeśli skompromitujesz `bot_token` (np. wyciekł na GitHub)?

> _Odpowiedź:_ Każdy z tym tokenem może wysyłać wiadomości jako Twój bot. Idziesz do `@BotFather` → `/revoke` → wybierasz bota → dostajesz **nowy token** (stary przestaje działać). Aktualizujesz Credential w n8n i wszędzie indziej.

**Mikro-zadanie (delegacyjne).** Uruchom prompt z `04-architekt-z-claude/biblioteka/03-telegram-helper.md` (z sekcji „Tryb architekta”) i:
1. Wykonaj komendę PowerShell wygenerowaną przez Claude'a, która zwróci tylko `chat_id`.
2. Oceń, czy odpowiedź była konkretna (tylko ten parametr, nie cały JSON) — jeśli nie, popraw prompt i powtórz.
3. Zapisz prompt finalny + wygenerowane komendy do `00-przygotowanie/notatki-l03.md`. To będzie Twoja pierwsza działająca para „prompt + artefakt”.

---

## 7. Cheat box

- 🤖 **`@BotFather` → `/newbot`** = nowy bot. Dostaniesz `bot_token`.
- 💬 **`chat_id`** uzyskujesz przez `https://api.telegram.org/bot<TOKEN>/getUpdates` po wysłaniu pierwszej wiadomości do bota.
- 🔒 **Credential w n8n: „Telegram API”** — wklej tylko token. `chat_id` wpisujesz w nodach.
- 🔄 **Reset tokenu:** `@BotFather` → `/revoke` → wybierz bota → nowy token.
- 📨 **Test:** Manual Trigger → Telegram „Send Message” → na telefon przychodzi wiadomość.

➡️ **Następna lekcja:** [`lekcja-04-github-i-hello-workflow.md`](./lekcja-04-github-i-hello-workflow.md) — repo na GitHub + Hello workflow + Checkpoint M0.
