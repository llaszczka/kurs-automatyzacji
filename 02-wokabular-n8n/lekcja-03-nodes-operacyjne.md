# L2.3 · Nody operacyjne — HTTP, Set, IF, Switch

**Czas:** ~90 min · **Wymagania:** L2.1, L2.2 ukończone.

> 🧭 **Tryb architekta — REKOMENDOWANY HANDS-ON DLA M2:** to **jedyna lekcja M2**, w której polecam zrobić tryb manualny do końca. Dlaczego: te 4 nody (HTTP/Set/IF/Switch) stanowią ~80% wszystkich workflow, więc raz w życiu warto je kliknąć ręcznie i zobaczyć każdy parametr w UI. Po tej lekcji w pozostałych M2 wracasz do delegacji.
>
> **Wariant delegacyjny (jeśli wolisz):** użyj prompta — *„Wygeneruj 4 mini-workflow demonstrujące każdy z nodów HTTP/Set/IF/Switch w typowym użyciu kursowym. Każdy workflow opisz w 3 zdaniach: kiedy go używamy, jaki pokazuje konkretny pattern, na co uważać.”* Importujesz, klikasz Execute, recenzujesz. **Strata:** mniej intuicyjne wyczucie pól w UI, ale szybciej.

---

## 1. Cel + diagram

**Cel:** opanować 4 nody, które stanowią **80% wszystkich workflow**: HTTP Request, Set (Edit Fields), IF, Switch. Po lekcji w 95% przypadków nie potrzebujesz dedykowanego node'a — wystarczą te cztery.

```mermaid
flowchart LR
    HTTP[HTTP Request<br/>uniwersalna integracja] --> SET[Set / Edit Fields<br/>transformacja danych]
    SET --> IF{IF<br/>warunek 2-stronny}
    IF --> SWITCH{Switch<br/>warunek N-stronny}
```

---

## 2. Koncepcja + hands-on (dla każdego nodu)

### 2.1 HTTP Request — uniwersalny integrator

**Po co:** woła dowolne API. Gdy n8n nie ma dedykowanego nodu (lub jest niestabilny), HTTP Request ratuje.

**Pola, które naprawdę musisz znać:**

| Pole | Co wpisać |
|---|---|
| **Method** | GET / POST / PUT / DELETE / PATCH |
| **URL** | pełny URL endpointu |
| **Authentication** | None / Generic Credential Type / Predefined Credential Type |
| **Send Headers** | przełącznik; pojawia się tabela nazwa-wartość |
| **Send Query Parameters** | przełącznik; tabela nazwa-wartość |
| **Send Body** | przełącznik; wybór formatu (JSON / Form-Encoded / Raw / Multipart) |

**Body type „JSON” — najczęstsze:**
- Mode: „Using JSON” (wpisujesz JSON jako tekst, używasz ekspresji `{{ }}`).
- Mode: „Using Fields Below” (n8n buduje JSON z tabeli).

**Praktyczna konfiguracja DeepSeek (preview, robimy w M3):**

```
Method: POST
URL: https://api.deepseek.com/chat/completions
Authentication: Generic → Header Auth → Credential: "DeepSeek API"
Send Headers: ON
  Content-Type: application/json
Send Body: ON
  Body Content Type: JSON
  JSON: { "model": "deepseek-chat", "messages": [...] }
```

**Hands-on A — pogoda:**

Nowy workflow „Pogoda Test”:
1. **Manual Trigger.**
2. **HTTP Request:**
   - Method: GET.
   - URL: `https://api.open-meteo.com/v1/forecast?latitude=52.23&longitude=21.01&current_weather=true`
   - (Warszawa, bez klucza, darmowe.)
3. Execute. W Output zobaczysz JSON z `current_weather.temperature`, `windspeed` itp.

### 2.2 Set / Edit Fields — transformacja danych

**Po co:** dodaj / zmień / usuń pole w przepływie. Najczęściej używany node po HTTP.

**Tryby:**
- **Manual Mapping** — wpisujesz pola ręcznie (najlepsze dla deterministycznych operacji).
- **JSON** — pełen JSON jako tekst (gdy potrzebujesz złożonej struktury).

**Kluczowa opcja:** „Include Other Input Fields” / „Keep all other fields”.
- ON: wynik = oryginalny item + nowe/zmienione pola.
- OFF: wynik = **tylko** zdefiniowane pola.

**Anty-wzorzec:** zostawienie OFF, gdy chciałeś rozszerzyć — nagle straciłeś wszystkie dane!

**Hands-on B — w workflow „Pogoda Test” dodaj:**

3. **Set / Edit Fields:**
   - Mode: Manual Mapping.
   - Keep all other fields: ON.
   - Add Field: `temperaturaCelsiusz`, Expression: `={{ $json.current_weather.temperature }}`.
   - Add Field: `wiatrKmh`, Expression: `={{ $json.current_weather.windspeed }}`.
   - Add Field: `opisPogody`, Expression: `={{ "Temp: " + $json.current_weather.temperature + "°C, wiatr: " + $json.current_weather.windspeed + " km/h" }}`.
4. Execute. Zobacz w Output 3 nowe pola obok oryginalnych.

### 2.3 IF — warunek dwustronny

**Po co:** rozdziel przepływ na 2 ścieżki na podstawie warunku.

**Składnia warunku:**
- Lewa wartość (Expression).
- Operator (`equals`, `larger`, `smaller`, `contains`, `is empty`, …).
- Prawa wartość (Expression lub stała).

**Combinator (AND / OR)** — gdy masz wiele warunków.

**Wyjścia:**
- Górny port: „true” (warunek spełniony).
- Dolny port: „false”.

**Hands-on C — w workflow „Pogoda Test” dodaj:**

5. **IF** za Set:
   - Condition 1: `{{ $json.temperaturaCelsiusz }}` `larger` `15`.
6. Z portu „true” → **Set**: `komunikat` = `"Ciepło, idź na spacer 🌞"`.
7. Z portu „false” → **Set**: `komunikat` = `"Chłodno, weź kurtkę 🧥"`.

Execute. Zobacz, która gałąź się aktywowała.

### 2.4 Switch — warunek wielostronny

**Po co:** rozdziel przepływ na 3+ ścieżek (Switch zastępuje serię IF).

**Tryby:**
- **Rules** — definiujesz warunki dla każdego case'a.
- **Expression** — wynik ekspresji wybiera output (np. `$json.kategoria` → jeden z portów per kategoria).

**Konfiguracja Rules:**
- Add Rule → Output index 0, condition.
- Add Rule → Output index 1, condition.
- ... itd.
- **Fallback Output** (opcjonalnie): co gdy żaden warunek nie pasuje.

**Hands-on D — workflow rozgałęziający na 4 strefy temperatur:**

Nowy workflow „Switch Pogoda”:
1. Manual Trigger → HTTP (jak w „Pogoda Test”) → Set (`temp` = `{{ $json.current_weather.temperature }}`).
2. **Switch:**
   - Mode: Rules.
   - Rule 1: `{{ $json.temp }}` `smaller` `0` → output 0.
   - Rule 2: `{{ $json.temp }}` `smaller` `15` → output 1.
   - Rule 3: `{{ $json.temp }}` `smaller` `25` → output 2.
   - Fallback: output 3.
3. Z każdego portu → **Set** z odpowiednim komunikatem (np. „Mróz 🥶”, „Chłodno 🧣”, „Ciepło 🙂”, „Gorąco 🥵”).

Execute. Zauważ, że tylko **jeden** port się aktywuje — ten, w którym warunek jest spełniony.

---

## 3. Tryb architekta

**Co tu robi Claude:** mistrz w generowaniu konfiguracji nodów. Prompt:

```
Potrzebuję node'a [HTTP/Set/IF/Switch] do zadania:
[opis 2-3 zdania].

Daj mi:
- pełną konfigurację pól (każde pole: nazwa, wartość/ekspresja),
- 1-2 zdania uzasadnienia każdej decyzji.
```

**Co decydujesz Ty:** czy ekspresje są poprawne, czy nazwa pól są spójne, czy nie ma anty-wzorca AW3 (klucz w polu URL).

**Pułapka, w którą Claude często wpada:** pisze ekspresje bez `=` na początku pola. W n8n **pole musi mieć `=` na początku, by uznać tekst za ekspresję**. Bez `=` to jest stała tekstowa.

---

## 4. Zaimportuj gotowy demo

Zaimportuj `02-wokabular-n8n/workflows/02-if-switch-demo.json`. Przeczytaj cały, zwracając uwagę na ekspresje i konfigurację każdego noda.

---

## 5. Checkpoint

**Pytanie 1.** W jakim polu HTTP Request wpisujesz nagłówek `Authorization: Bearer sk-...`?

> _Odpowiedź:_ Włącz „Send Headers”, dodaj wiersz `Authorization` = `Bearer sk-...`. **Lepsze rozwiązanie:** Authentication → Generic Credential Type → Header Auth → wskaż Credential `DeepSeek API` (klucz wcale nie ląduje w polu, tylko w Credentials).

**Pytanie 2.** W Set node z opcją „Keep all other fields: OFF” dodajesz pole `nazwa`. Co zostanie w wyjściu?

> _Odpowiedź:_ Tylko pole `nazwa`. Wszystkie pozostałe pola z wejścia **zniknęły**. To częsta pomyłka — sprawdzaj zawsze tę opcję.

**Pytanie 3.** Switch z 3 regułami i wartością `Fallback Output: -1`. Co znaczy `-1`?

> _Odpowiedź:_ `-1` = nie ma fallback'u; itemy nie pasujące do żadnej reguły są **odrzucane** (do kosza). Jeśli chcesz je gdzieś kierować — ustaw Fallback Output na konkretny index portu.

**Pytanie 4.** Rozważ Hands-on D. Co się stanie, jeśli `temp = 14.999`? Który port się aktywuje?

> _Odpowiedź:_ Port output 1 (`smaller` 15 jest spełnione). Reguły są w Switch ewaluowane **w kolejności**, pierwsza pasująca wygrywa. Reguła 1 (`< 0`) nie pasuje, reguła 2 (`< 15`) tak — kończymy.

**Mikro-zadanie.** Zapisz „Switch Pogoda” jako `02-wokabular-n8n/workflows/switch-pogoda.json`. Uruchom 3 razy w różnych godzinach (lub zmieniaj koordynaty na inne miasto, np. Hurghada `27.26, 33.81`). Sprawdź różne porty.

---

## 6. Cheat box

- 🌐 **HTTP Request:** Method + URL + Authentication (Credential!) + Headers + Body.
- ✏️ **Set:** Manual Mapping; **uwaga na „Keep all other fields”**.
- 🔀 **IF:** 2 porty (true / false). Combinator AND/OR dla złożonych warunków.
- 🎚️ **Switch:** N portów (Rules) + Fallback Output. Pierwsza pasująca reguła wygrywa.
- ⚠️ **Ekspresja musi zaczynać się `=`** w polu (`={{ $json.x }}`), inaczej to stały tekst.

➡️ **Następna lekcja:** [`lekcja-04-nodes-integracyjne.md`](./lekcja-04-nodes-integracyjne.md) — Webhook + Schedule.
