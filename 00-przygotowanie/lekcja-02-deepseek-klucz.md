# L0.2 · DeepSeek — klucz API, doładowanie, świadomość kosztów

**Czas:** ~45 min · **Wymagania:** L0.1 ukończona (n8n działa lokalnie). Konto na DeepSeek (jeśli nie masz — założymy).

---

## 1. Cel + diagram

**Cel:** wygenerować klucz API DeepSeek, sprawdzić stan konta, wpiąć klucz do n8n jako Credential `HTTP Header Auth`, oraz zrozumieć cennik na tyle, by świadomie projektować workflow.

```mermaid
flowchart LR
    A[platform.deepseek.com] -->|1. Konto + klucz| B[sk-...klucz API...]
    B -->|2. Wklej w n8n| C[Credentials:<br/>DeepSeek HTTP Header Auth]
    C -->|3. Test| D[Workflow zwraca odpowiedź]
    A -->|4. Doładowanie| E[Saldo USD]
    E -->|5. Monitoring| F[Świadomość kosztów]
```

---

## 2. Koncepcja

**Czym jest DeepSeek?** Chiński dostawca modeli językowych, który w 2025 r. wszedł na czołówkę światową dzięki niskim cenom i wysokiej jakości modelu `deepseek-chat`. API DeepSeek jest **zgodne z formatem OpenAI** — to znaczy, że jeśli ktoś zna OpenAI API, używa DeepSeek niemal identycznie.

**Czym jest klucz API?** Długi ciąg znaków (`sk-…`), który identyfikuje Cię wobec serwera DeepSeek. **Każde wywołanie z tym kluczem obciąża Twoje saldo.** Klucz traktuj jak hasło do banku — nie commituj go, nie wklejaj na forach, nie zapisuj w plikach git-trackowanych.

**Cennik (model `deepseek-chat`, stan 2026):**
- **Wejście (input):** ~$0.27 / 1 mln tokenów (cache miss).
- **Wyjście (output):** ~$1.10 / 1 mln tokenów.
- **Token** ≈ 4 znaki w angielskim, ~3 znaki w polskim. 1000 tokenów ≈ 3000 polskich znaków ≈ 500 słów.

**Kalkulacja kursowa:** typowe wywołanie ćwiczeniowe to ~500 tok. wejścia + 200 tok. wyjścia ≈ **$0.0004** = ~0.0016 zł. **2 USD = ~5000 wywołań.** Bardzo dużo na cały kurs.

**Co to są Credentials w n8n?** Bezpieczny magazyn na klucze i tokeny. n8n szyfruje je lokalnie i nigdy nie pokazuje w pełni w UI po zapisaniu. Workflow odwołuje się do Credential po nazwie (np. „DeepSeek”) — klucza nie wpisujesz nigdy w treści noda.

---

## 3. Czego uczysz się JAKO ARCHITEKT

1. **Recenzowanie konfiguracji bezpieczeństwa:** umiesz spojrzeć na Credential i odpowiedzieć „czy to bezpieczne?” — nazwa, schemat (Bearer), brak klucza w treści noda.
2. **Estymacja kosztów PRZED uruchomieniem workflow:** patrząc na prompt, potrafisz powiedzieć „to wywołanie kosztuje rząd $0.0005”. Bez tego nie umiesz ocenić, czy plan Claude'a jest rozsądny ekonomicznie.
3. **Słownictwo do code-review API:** `Bearer`, header vs body, status codes 401/402/429 — żebyś potem rozpoznał problem w logach workflow generowanego przez Claude.
4. **Granica delegacji:** rejestracja konta DeepSeek, generowanie klucza i wpięcie do Credentials = manualnie (Claude nie ma dostępu do panelu DeepSeek ani UI n8n). **Test klucza i kalkulacja kosztów = delegacja.**

---

## 4. Tryb architekta = ścieżka domyślna

**Co robi Claude:**
- Generuje **skrypt PowerShell** testujący klucz (Krok 4 poniżej) — kopiujesz, podstawiasz klucz, uruchamiasz raz.
- **Estymuje koszt** dowolnego promptu, który mu wkleisz: „daj mi koszt w USD dla [prompt + spodziewana długość outputu]”.
- Generuje **kalkulator kosztów na cały kurs** (zostawiamy na M3, ale prompt jest gotowy już teraz).

**Prompt do skopiowania (zapisz w `04-architekt-z-claude/biblioteka/02-koszt-deepseek.md`):**

```
Cennik DeepSeek-chat (2026):
- input: $0.27 / 1M tok (cache miss)
- output: $1.10 / 1M tok
- 1 tok ≈ 3 znaki polskiego tekstu

Wkleję Ci prompt + opis spodziewanego outputu. Twoja rola:
1. Oszacuj liczbę tokenów wejścia i wyjścia (pokaż wyliczenie).
2. Podaj koszt w USD i w groszach (1 USD = 4 PLN).
3. Powiedz, czy ten koszt jest "tani" (< $0.001), "typowy" ($0.001-0.01)
   czy "drogi" (> $0.01) w skali tego kursu.
4. Jeśli "drogi" — zaproponuj 2 sposoby na cięcie kosztów (krótszy
   prompt, mniejsza liczba przykładów, structured output zamiast prozy).
```

**Co decydujesz Ty:**
- Doładowanie: zostań przy 2 USD, dosypiesz w M3 jeśli zacznie schodzić.
- Nazewnictwo Credential: `DeepSeek API` (krótka, jednoznaczna).

**Mentalna mapa:** Credentials w n8n to **„książka adresowa kluczy”**. Workflow nie zna klucza, zna nazwę. Klucz się zmieni → aktualizujesz raz.

---

## 5. Tryb manualny — krok po kroku

### Krok 1 — Konto DeepSeek (pomiń, jeśli już masz)

1. Wejdź na **https://platform.deepseek.com/**.
2. „Sign up” → email + hasło lub Google login.
3. Po założeniu wejdź w **„Top up”** (lewe menu) i sprawdź saldo. Jeśli masz $2 — OK, idziemy dalej.

> **Doładowanie (jeśli potrzebne):** „Top up” → minimum $2. Płatność kartą. Polskie karty działają.

### Krok 2 — Generowanie klucza API

1. W lewym menu DeepSeek wejdź w **„API Keys”**.
2. Kliknij **„Create new API key”**.
3. Nazwa: np. `n8n-kurs`. Kliknij „Create”.
4. **Skopiuj klucz natychmiast** — zaczyna się od `sk-…`. Po zamknięciu okna nie zobaczysz go już nigdy.
5. **Zapisz tymczasowo** w menedżerze haseł lub w bezpiecznym pliku (NIE w katalogu kursu, NIE commituj do git!).

### Krok 3 — Wpięcie klucza do n8n jako Credential

1. Otwórz n8n (`http://localhost:5678`).
2. W lewym menu kliknij **„Credentials”**.
3. Kliknij **„Add Credential”** (góra prawa).
4. W wyszukiwarce wpisz **„HTTP Header Auth”** i wybierz.
5. Wypełnij pola:
   - **Credential Name:** `DeepSeek API`
   - **Name:** `Authorization`
   - **Value:** `Bearer sk-...twój_klucz...` _(uwaga: dosłownie słowo `Bearer`, spacja, potem klucz)_
6. Kliknij **„Save”**. Zobaczysz zielony komunikat „Credential created”.

> **Co to robi:** każde wywołanie HTTP z tym Credentialem dorzuci nagłówek `Authorization: Bearer sk-...`. To standard autoryzacji w API typu OpenAI/DeepSeek.

### Krok 4 — Test ręczny (opcjonalny, ale polecam)

W tej lekcji nie budujemy jeszcze workflow z DeepSeekiem (zostawiamy na M3). Ale jeśli chcesz **mieć pewność, że klucz działa**, wykonaj szybki test z PowerShell:

```powershell
$headers = @{
  "Authorization" = "Bearer sk-...twój_klucz..."
  "Content-Type"  = "application/json"
}
$body = @{
  model    = "deepseek-chat"
  messages = @(@{role="user"; content="Powiedz po polsku: cześć!"})
} | ConvertTo-Json -Depth 5

Invoke-RestMethod -Uri "https://api.deepseek.com/chat/completions" -Method POST -Headers $headers -Body $body
```

**Oczekiwany wynik:** w odpowiedzi znajdziesz pole `choices[0].message.content` z tekstem typu „Cześć!”. Klucz działa. Jeśli błąd 401 → klucz źle skopiowany. Jeśli 402 → brak salda.

> **To zużyje ~50 tokenów = ~$0.00002 = ułamek grosza.**

### Krok 5 — Świadomość kosztów (mini-kalkulator)

Zapamiętaj 3 prawidła kciuka:
1. **Krótkie wywołanie testowe** ≈ $0.0001 (1/100 grosza).
2. **Typowe wywołanie kursowe** (np. streszczenie artykułu) ≈ $0.0005 (1/20 grosza).
3. **Drogie wywołanie** (długi kontekst, generacja UC z notatki) ≈ $0.005 (~2 grosze).

W ciągu jednej lekcji nie wydasz więcej niż $0.10 (~40 groszy). **Spokojnie.**

---

## 6. Checkpoint architekta

**Pytanie 1.** Dlaczego klucz API wpinamy do Credentials, a nie wklejamy bezpośrednio w nod HTTP Request?

> _Odpowiedź:_ (1) Bezpieczeństwo — klucz nie ląduje w eksporcie workflow ani na ekranie. (2) Wygoda — gdy klucz się zmieni, aktualizujesz raz, wszystkie workflow działają. (3) Higiena — klucz w Set node'ach i ekspresjach to wzorzec, który prowadzi do wycieku przy commitcie.

**Pytanie 2.** Co znaczy `Bearer` w wartości nagłówka `Authorization`?

> _Odpowiedź:_ To schemat autoryzacji wskazujący, że za nagłówkiem stoi token typu „bearer” (okaziciel) — czyli każdy, kto ma token, jest autoryzowany. Standard OAuth 2.0, używany przez większość nowoczesnych API.

**Pytanie 3.** Ile w przybliżeniu wywołań DeepSeek możesz wykonać za 2 USD przy typowym ćwiczeniu (~700 tokenów łącznie)?

> _Odpowiedź:_ Około 5000. Bardzo dużo, na cały kurs spokojnie wystarczy.

**Mikro-zadanie (delegacyjne).** Wymyśl prompt dla DeepSeek, który **streszcza** ten oto fikcyjny artykuł (~2000 znaków). Wklej swój prompt + tekst do Claude i poproś go o:
1. Oszacowanie kosztu tego wywołania (wg promptu z biblioteki `02-koszt-deepseek.md`).
2. Code-review samego prompta: czy ma jasne kryteria długości, formatu wyjścia, ograniczeń.
3. Propozycję 1 ulepszenia, które obniży koszt o min. 30%.

Zapisz wynik do `00-przygotowanie/notatki-l02.md`. To Twoja pierwsza recenzja prompta.

---

## 7. Cheat box

- 🔑 **Klucz API DeepSeek** zaczyna się od `sk-…`. Generujesz w panelu DeepSeek (sekcja „API Keys”).
- 🔑 **W n8n: Credentials → Add → HTTP Header Auth.** Pole `Name` = `Authorization`, `Value` = `Bearer sk-...`.
- 💰 **Cennik:** ~$0.27 / mln tok. wejścia + ~$1.10 / mln tok. wyjścia. **2 USD ≈ 5000 wywołań kursowych.**
- 🚫 **Klucza nigdy** nie commituj do git, nie wklejaj w wiadomościach, nie wpisuj w polach noda — zawsze przez Credentials.

➡️ **Następna lekcja:** [`lekcja-03-telegram-bot.md`](./lekcja-03-telegram-bot.md) — bot Telegram + `chat_id`.
