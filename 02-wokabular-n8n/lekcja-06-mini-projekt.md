# L2.6 · Mini-projekt rozgrzewkowy: pogoda → Telegram

**Czas:** ~90 min · **Wymagania:** L2.1–L2.5 ukończone.

---

## 1. Cel + diagram

**Cel:** zbudować od zera **kompletny mini-projekt** wykorzystujący wszystko z M2 — **w trybie architekta, czyli przez delegację do Claude'a**. Mierzysz czas „od pomysłu do działającego workflow w trybie architekta”, czyli od pierwszego prompta do akceptacji finalnej wersji. To Twój baseline — w M9 powtórzymy pomiar i zobaczysz progres jako recenzent/architekt (nie jako klikacz n8n).

```mermaid
flowchart LR
    T[Schedule Trigger<br/>codziennie 7:00] --> H1[HTTP: pogoda Warszawa]
    H1 --> H2[HTTP: pogoda lokacja 2]
    H2 --> S[Set:<br/>komunikat]
    S --> SW{Switch:<br/>strefa pogodowa}
    SW -->|mróz| TG1[Telegram:<br/>komunikat mroźny]
    SW -->|chłodno| TG2[Telegram:<br/>komunikat chłodny]
    SW -->|ciepło| TG3[Telegram:<br/>komunikat ciepły]
    SW -->|gorąco| TG4[Telegram:<br/>komunikat gorący]
```

---

## 2. Specyfikacja mini-projektu

**Nazwa:** „Pogoda Daily”.

**Wymagania funkcjonalne:**
1. Workflow uruchamia się **automatycznie raz dziennie** (Schedule Trigger).
2. Pobiera **aktualną pogodę** z 2 lokacji (Warszawa + dowolna druga, np. Twoje miasto).
3. Wybiera **strefę pogodową** dla Warszawy:
   - `< 0°C` → „Mróz”.
   - `0–14°C` → „Chłodno”.
   - `15–24°C` → „Ciepło”.
   - `≥ 25°C` → „Gorąco”.
4. Wysyła **jedną wiadomość na Telegram** zawierającą:
   - Strefę pogodową Warszawy.
   - Temperaturę i wiatr w obu lokacjach.
   - Datę.

**Wymagania niefunkcjonalne:**
- HTTP nodes mają retry on fail (3 próby).
- Workflow oznaczony tagiem „M2-mini-projekt”.
- Plik wynikowy: `02-wokabular-n8n/workflows/pogoda-mini-projekt.json`.

**API:**
- Open-Meteo: `https://api.open-meteo.com/v1/forecast?latitude={X}&longitude={Y}&current_weather=true` — bez klucza, darmowe.

---

## 3. Czego uczysz się JAKO ARCHITEKT

1. **Pisanie pełnej specyfikacji workflow zanim Claude napisze choć linijkę JSON.** To Twoja kluczowa umiejętność: spec → prompt → wynik → recenzja → iteracja.
2. **Code-review workflow JSON wg pełnej checklisty:** triggery, ekspresje, idempotencja, sekrety, nazewnictwo nodów.
3. **Iteracyjna pętla poprawek:** komunikujesz Claude'owi precyzyjnie, co poprawić, **bez** ręcznego edytowania JSON-a.
4. **Pomiar samego siebie jako architekta:** ile rund iteracji wystarczyło, ile błędów wychwyciłeś przed uruchomieniem, ile dopiero po teście.

---

## 4. Tryb architekta = ścieżka domyślna — pełna pętla

To jest **pierwszy pełny test pracy w trybie architekta** w skali realnego mini-projektu.

**Reguły:**
- **Nie klikasz w n8n żadnego noda ręcznie** poza: import JSON-a, klik „Execute”, eksport JSON-a.
- Spec → Claude generuje workflow → Ty recenzujesz wg checklisty → odsyłasz uwagi → iterujesz aż do akceptacji.
- Dopiero po akceptacji JSON-a importujesz, klikasz Execute i obserwujesz wynik.
- Jeśli runtime padnie — opisujesz objawem do Claude'a, on diagnozuje, Ty oceniasz hipotezy.

**Mierzysz dwie wartości:**
- **T1** = czas od „mam spec” do „pierwszy import w n8n”.
- **T2** = czas od „pierwszy import” do „workflow działa zgodnie ze spec” (debug).
- **N** = liczba rund iteracji z Claude'em (ile razy odsyłałeś poprawki).

---

## 5. Tryb wykonawczy — krok po kroku (delegacja)

### Krok 1 — Pomiar startu

W `02-wokabular-n8n/notatki.md` zapisz:
```
## L2.6 — Pomiar (tryb architekta)
Start: [data] [godzina]
Cel: zbudować Pogoda Daily wg specyfikacji L2.6 — przez delegację do Claude.
```

### Krok 2 — Napisz prompt projektowy (Twoja praca)

Sformułuj prompt do Claude'a zawierający:
- Pełną specyfikację z sekcji 2 (przekopiuj — Claude jej nie zna).
- Konwencje repo (nazwa pliku `pogoda-mini-projekt.json`, tag „M2-mini-projekt”).
- Wymagania niefunkcjonalne (retry on fail, brak twardo zaszytych sekretów).
- **Kryteria akceptacji**: lista 5–7 punktów, po których ocenisz wynik.
- Format wyjścia: czysty JSON workflow + krótkie podsumowanie kluczowych decyzji projektowych.

### Krok 3 — Recenzja (checklista)

Gdy Claude odpowie, **NIE importuj jeszcze**. Najpierw odpowiedz pisemnie na każdy punkt:

- [ ] Trigger jest właściwego typu (Schedule, nie Manual)?
- [ ] Cron expression odpala się raz dziennie o oczekiwanej godzinie?
- [ ] HTTP nodes mają retry on fail (3 próby)?
- [ ] Switch ma 4 branche (mróz/chłodno/ciepło/gorąco) i krawędzie wartości się nie nakładają?
- [ ] Ekspresje cross-node używają `$node["..."]`, nie `$json` z błędnego kontekstu?
- [ ] Telegram Credential referowany po nazwie, `chat_id` nie zahardkodowany w treści noda?
- [ ] Nazwy nodów są opisowe (nie „HTTP Request1”)?

Każdy „NIE” → odsyłasz Claude'owi konkretną poprawkę. Zlicz rundy iteracji jako **N**.

### Krok 4 — Import + uruchomienie

Po akceptacji JSON-a: import, podstaw `chat_id`, Execute. Sprawdź Telegram.

### Krok 5 — Pomiar końca

```
Koniec: [data] [godzina]
T1 (spec → import): ___ minut
T2 (import → działa): ___ minut
N (rundy iteracji z Claude): ___
Co Claude zrobił dobrze za 1. razem: ___
Co musiałem poprawiać iteracyjnie: ___
Jaki błąd wychwyciłem PRZED Execute (recenzja): ___
Jaki błąd wyszedł dopiero W Execute (runtime): ___
```

> **Uwaga:** ostatnie dwa pola to **najważniejsza miara Twojego progresu jako architekta**. Cel: w M9 łapać >80% błędów na recenzji, nie w runtime.

### Krok 6 — Eksport i commit

```powershell
git add 02-wokabular-n8n/
git commit -m "M2: pogoda mini-projekt + workflowy demo"
git push
```

---

## 6. Checkpoint architekta M2 — kontrola końcowa

**Pytanie 1.** Wymień top 4 nody operacyjne i powiedz, kiedy każdy z nich.

> _Odpowiedź:_ HTTP Request (uniwersalna integracja), Set (transformacja danych), IF (rozgałęzienie 2-stronne), Switch (rozgałęzienie N-stronne).

**Pytanie 2.** Czym różni się Test URL od Production URL w Webhook trigger?

> _Odpowiedź:_ Test URL działa **raz** po kliknięciu „Listen for Test Event”. Production URL działa **stale**, gdy workflow jest aktywny (toggle Active).

**Pytanie 3.** Workflow z Schedule Trigger nie odpala się o 7:00. Możliwe przyczyny?

> _Odpowiedź:_ (1) Workflow nie jest aktywny. (2) n8n nie działał o 7:00 (np. PowerShell zamknięty). (3) Strefa czasowa systemu różna od oczekiwanej. (4) Cron expression błędne. (5) Workflow ma błąd, który zatrzymuje wykonanie zaraz po triggerze.

**Pytanie 4.** Co znaczy: „każdy node przetwarza listę itemów, nawet jeśli typowo jest 1”?

> _Odpowiedź:_ n8n iteruje automatycznie po wszystkich itemach na wejściu. Gdy wejście to 1 item — node wykonuje się raz. Gdy wejście to 100 itemów — wykonuje się 100 razy. Bez jawnej pętli. **To jest „niejawna pętla”** — kontroluj liczność.

**Pytanie 5.** Mini-projekt ukończony **w trybie architekta** — ile rund iteracji z Claude'em? Ile błędów wychwyciłeś na recenzji JSON-a, ile dopiero w runtime?

> _Subiektywnie._ Baseline po M2: **2–4 rundy iteracji**, **40–60% błędów wychwyconych na recenzji**. Cel do M9: **1–2 rundy, >80% błędów na recenzji**. Najtrudniejsze do wychwycenia bez Execute: ekspresje cross-node, niedopasowanie nazwy Credential, błędy parsowania w Switch.

---

## ✅ Kryteria zaliczenia M2

- [ ] Wszystkie 5 lekcji M2 (L2.1–L2.5) przeczytane.
- [ ] Eksperymentalne workflow z lekcji są w `workflows/` (przynajmniej `if-demo.json`, `cross-node-pogoda.json`, `pogoda-mini-projekt.json`).
- [ ] Zmierzony czas „od pomysłu do działającego workflow” w `notatki.md`.
- [ ] Audit z Claude wykonany i wnioski zapisane w `notatki.md`.
- [ ] Wszystko scommitowane do GitHuba.
- [ ] Potrafisz w 3 zdaniach wyjaśnić model itemów w n8n.
- [ ] Potrafisz wymienić 4 nody operacyjne i kiedy używać każdego.

**Wszystko zaznaczone?** Otwórz `POSTĘP.md`, w sekcji „Realizacja kursu” zaktualizuj M2 i przechodzimy do **M3 — DeepSeek w n8n**.

---

## 7. Cheat box

- 📐 **Mini-projekt M2 (tryb architekta)** = pierwszy workflow zbudowany w pełni przez delegację.
- 📐 **Pomiar T1/T2/N** → baseline architekta, do porównania w M9.
- 📐 **Recenzja JSON-a PRZED Execute** = kluczowa umiejętność. Cel: łapać błędy nim runtime to zrobi.
- 📐 **Open-Meteo:** darmowe API pogodowe bez klucza.
- 📐 **Switch dla N stref** — pierwsza pasująca reguła wygrywa.

➡️ **Następny moduł:** **M3 — DeepSeek w n8n.** LLM jako node, structured output, kontrola kosztów.
