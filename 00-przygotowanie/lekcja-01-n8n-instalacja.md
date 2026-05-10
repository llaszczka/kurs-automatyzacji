# L0.1 · Instalacja Node.js + n8n + pierwsza orientacja w UI

**Czas:** ~60 min · **Wymagania:** Windows, prawa do instalacji oprogramowania.

---

## 1. Cel + diagram

**Cel:** zainstalować lokalnie n8n i otworzyć jego interfejs na `http://localhost:5678`. Zapoznać się z trzema podstawowymi obszarami: lista workflow, edytor workflow, panel ustawień (Credentials).

```mermaid
flowchart LR
    A[Windows] -->|1. Pobierz| B[Node.js LTS]
    B -->|2. npm install -g n8n| C[n8n zainstalowany globalnie]
    C -->|3. n8n start| D[Localhost:5678]
    D -->|4. Login + Workspace| E[UI gotowe do pracy]
```

---

## 2. Koncepcja

**Czym jest n8n?** Aplikacja webowa do projektowania **workflow** — czyli ciągów kroków, w których dane przepływają od triggera (co uruchamia) przez kolejne nody (co się dzieje) do akcji finalnych (gdzie ląduje wynik). Działa lokalnie w Twojej przeglądarce — interfejs jest stroną pod adresem `http://localhost:5678`.

**Czym jest Node.js?** Środowisko uruchomieniowe JavaScript, w którym n8n jest napisane. Instalujesz je raz, potem używasz `npm` (menedżer pakietów) do instalacji n8n i innych narzędzi. Z perspektywy analityka: to platforma uruchomieniowa, jak JVM dla Javy.

**Czym jest `npm`?** Komenda dostarczana wraz z Node.js. Pozwala instalować paczki — `npm install -g n8n` instaluje n8n globalnie (dostępne z dowolnego folderu).

**Localhost:5678 — co to znaczy?** Twój komputer udaje serwer dla samego siebie. „Localhost” = ten sam komputer, „5678” = port (numer drzwi, na których nasłuchuje n8n). Nikt z internetu tego nie widzi.

---

## 3. Czego uczysz się JAKO ARCHITEKT

W tej lekcji środowisko stawiasz sam (instalator nie ma API), ale **już teraz** zaczynasz pracę z Claude jako wykonawcą. Z tej lekcji wynosisz:

1. **Umiejętność delegowania diagnostyki:** zamiast samemu googlować błędy `npm`/PATH/EACCES, opisujesz Claude'owi objaw → on proponuje fix → Ty oceniasz, czy ma sens, zanim odpalisz.
2. **Słownictwo recenzenta:** rozumiesz różnicę `node` vs `npm`, czym jest port `5678`, co znaczy „localhost” — żebyś w późniejszych lekcjach umiał ocenić, czy Claude wygenerował sensowną konfigurację.
3. **Pierwszy zapis do biblioteki promptów:** dorzucasz 1 prompt do `04-architekt-z-claude/biblioteka/` — „diagnostyka problemów instalacyjnych n8n na Windows”.
4. **Świadomość granicy delegacji:** rejestracje konta, instalatory `.msi`, UI zewnętrzne (BotFather, OAuth) **zostają manualne** — Claude nie ma do nich dostępu. Reszta idzie do delegacji.

---

## 4. Tryb architekta = ścieżka domyślna

**Co robi Claude:**
- Przeprowadza Cię przez instalację jak pair-programmer: pytasz „co dalej”, on mówi co wpisać i czego się spodziewać.
- Diagnozuje błędy: kopiujesz output PowerShell, dostajesz hipotezę przyczyny + komendę naprawczą.
- Po instalacji generuje krótki **raport stanu środowiska** (`node -v`, `npm -v`, lokalizacja `~/.n8n`, port n8n) — Ty go akceptujesz lub prosisz o weryfikację dodatkowych pól.

**Prompt do skopiowania (zapisz w `04-architekt-z-claude/biblioteka/01-diagnostyka-n8n.md`):**

```
Jestem analitykiem IT, na Windows 10. Instaluję n8n lokalnie przez Node.js
zgodnie z lekcją L0.1. Występuje [opis problemu / wklejam output PowerShell].

Twoja rola:
1. Zdiagnozuj prawdopodobną przyczynę (max 3 hipotezy, posortuj wg
   prawdopodobieństwa).
2. Dla najbardziej prawdopodobnej zaproponuj DOKŁADNĄ komendę PowerShell,
   którą mam uruchomić — i co się powinno wydarzyć po jej wykonaniu.
3. Powiedz, jaki output będzie świadczył o sukcesie, a jaki o porażce.
4. NIE wykonuj komend sam ani nie modyfikuj plików — ja uruchamiam ręcznie.
```

**Co decydujesz Ty (jako architekt środowiska):**
- Akceptujesz instalację Node.js LTS (jednorazowa decyzja, zostaje na lata).
- Lokalizacja `~/.n8n` — domyślnie w `C:\Users\Lukasz\.n8n`. Zostawiamy domyślnie.
- Tryb uruchamiania n8n: ręcznie z PowerShell (start), usługa systemowa zostawiona na M8.

**Mentalna mapa:** w M0 budujesz **lokalne laboratorium**. To warsztat w piwnicy — eksperymentujesz, łamiesz, naprawiasz. W M8 zbudujemy „fabrykę” na T630 — produkcję 24/7.

---

## 5. Tryb manualny — krok po kroku

### Krok 1 — Sprawdź, czy masz już Node.js

Otwórz PowerShell (klawisz Windows → wpisz „powershell” → Enter).

```powershell
node --version
npm --version
```

**Możliwe wyniki:**
- Wyświetla wersje (np. `v20.11.0`, `10.2.4`) → masz Node.js, **przejdź do kroku 3**.
- Komunikat „nie jest rozpoznawany” → nie masz Node.js, **idź do kroku 2**.

### Krok 2 — Instalacja Node.js LTS

1. Wejdź na **https://nodejs.org/pl/**.
2. Kliknij duży zielony przycisk **„LTS”** (Long-Term Support — wersja stabilna, polecana). W 2026 r. to wersja 22.x.
3. Pobierz instalator `.msi` dla Windows 64-bit.
4. Uruchom, klikaj „Next” z domyślnymi ustawieniami. **Zaznacz** opcję „Automatically install necessary tools” jeśli się pojawi (instaluje Chocolatey + buildtools, n8n czasami ich potrzebuje).
5. Po instalacji **zamknij i otwórz PowerShell ponownie** (żeby załadowała się nowa zmienna PATH).
6. Zweryfikuj:
   ```powershell
   node --version
   npm --version
   ```

### Krok 3 — Instalacja n8n globalnie

W PowerShell wpisz:

```powershell
npm install -g n8n
```

> **Co się dzieje:** `npm` pobiera n8n i wszystkie jego zależności (~500 MB). Instalacja zajmuje 3–10 min zależnie od łącza. Możesz zobaczyć ostrzeżenia (`npm warn deprecated …`) — to OK, ignoruj.

> **Możliwy błąd:** „EACCES: permission denied”. Otwórz PowerShell jako administrator (prawym → „Uruchom jako administrator”) i powtórz.

### Krok 4 — Uruchomienie n8n

```powershell
n8n start
```

n8n uruchamia się i wyświetla:
```
Editor is now accessible via:
http://localhost:5678/
```

**Nie zamykaj okna PowerShella** — dopóki jest otwarte, n8n działa. Zamknięcie = wyłączenie n8n.

### Krok 5 — Pierwsza wizyta w UI

1. Otwórz przeglądarkę → `http://localhost:5678`.
2. n8n poprosi o utworzenie konta administratora **lokalnie** (dane zostają u Ciebie, nigdzie nie wyciekają).
   - Email: dowolny (możesz prywatny).
   - Hasło: zapisz w menedżerze haseł.
3. Po utworzeniu konta zobaczysz pulpit n8n — listę workflow (na razie pustą).

### Krok 6 — Trzy obszary do zapamiętania

W lewej kolumnie zobaczysz menu. Trzy najważniejsze pozycje:

| Pozycja | Co tam jest |
|---|---|
| **Workflows** | Lista wszystkich Twoich workflow. Tu klikasz „+ Add workflow” żeby zacząć nowy. |
| **Credentials** | Tu lądują Twoje klucze API (DeepSeek, Gmail OAuth, Telegram bot token). Wszystkie szyfrowane lokalnie. |
| **Settings** | Ustawienia n8n (jeszcze do nich nie wracamy). |

Kliknij każdą z tych pozycji, zobacz co tam jest. **Niczego nie zmieniaj** — tylko orientacja.

---

## 6. Checkpoint architekta

**Pytanie 1.** Czym różni się `node` od `npm`?

> _Odpowiedź:_ `node` to środowisko uruchomieniowe JavaScript (uruchamia kod). `npm` to menedżer pakietów (instaluje i aktualizuje narzędzia napisane w JavaScript, np. n8n). Idą zawsze razem.

**Pytanie 2.** Co się stanie, jeśli zamkniesz okno PowerShella, w którym wpisałeś `n8n start`?

> _Odpowiedź:_ n8n się zatrzyma. Workflow nie będą działać, strona `localhost:5678` przestanie odpowiadać. To normalne — w M8 nauczymy się uruchamiać n8n jako usługę 24/7 na T630.

**Pytanie 3.** Czy ktoś z internetu może wejść na Twój `localhost:5678`?

> _Odpowiedź:_ Nie. „Localhost” oznacza „ten sam komputer, na którym n8n działa”. Nawet inny komputer w tej samej sieci domowej nie wejdzie (chyba że specjalnie skonfigurujemy — robimy to dopiero w M8).

**Mikro-zadanie (delegacyjne).** W panelu n8n kliknij „**+ Add workflow**” → „**Add first step**” → przeszukaj „**Manual Trigger**” → kliknij. Zamknij bez zapisywania. **Następnie** otwórz Claude i wklej prompt:

> *„Wytłumacz mi, czym jest Manual Trigger w n8n, kiedy go używamy, a kiedy zamiast niego sięgamy po inne triggery (Schedule, Webhook). Daj 3 przykłady workflow, w których Manual Trigger jest właściwy, i 3, w których byłby błędem.”*

Oceń odpowiedź wg trzech kryteriów: (a) czy odpowiedź jest konkretna, nie ogólnikowa; (b) czy przykłady są realistyczne; (c) czy Claude rozróżnił testowanie od produkcji. **Zapisz odpowiedź** do `00-przygotowanie/notatki-l01.md` — przyda się jako baseline w późniejszej recenzji workflow.

---

## 7. Cheat box

- 🟦 **Node.js LTS** — środowisko uruchomieniowe; zainstaluj raz z https://nodejs.org/pl/.
- 🟦 **`npm install -g n8n`** — globalna instalacja n8n.
- 🟦 **`n8n start`** — uruchomienie. Działa dopóki PowerShell jest otwarty.
- 🟦 **`http://localhost:5678`** — adres edytora w przeglądarce.
- 🟦 **Trzy zakładki:** Workflows (lista), Credentials (klucze), Settings (ustawienia).

➡️ **Następna lekcja:** [`lekcja-02-deepseek-klucz.md`](./lekcja-02-deepseek-klucz.md) — klucz DeepSeek w n8n.
