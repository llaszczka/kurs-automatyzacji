# L5.1 · Wybór źródeł RSS + RSS Read node

**Czas:** ~75 min · **Wymagania:** M4 ukończone, Decision Point zatwierdzony.

---

## 1. Cel + diagram

**Cel:** wybierasz **5–8 źródeł RSS** z domeny A (automatyzacja + analityka IT), które będą feedować Twój briefing. Po lekcji masz `zrodla-rss.md` (Twoja stała konfiguracja) + workflow z RSS Read node, który wszystkie pobiera i agreguje do jednej listy.

```mermaid
flowchart LR
    SRC[5-8 RSS źródeł<br/>zrodla-rss.md] --> RSS[RSS Read × N<br/>w n8n]
    RSS --> MERGE[Merge / SplitInBatches<br/>jedna lista wpisów]
    MERGE --> NEXT[L5.2 — Schedule + dedup]
```

---

## 2. Koncepcja

### 2.1 RSS jako kanał branżowy

RSS to standard XML, w którym blog / serwis publikuje **nowe wpisy w strukturze maszynowo-czytelnej** (`title`, `link`, `pubDate`, `contentSnippet`, czasem `categories`). Dla naszego briefingu RSS bije scrolla newslettery, bo:
- Jest **deterministyczny** — zawsze ten sam format.
- Jest **darmowy** — bez API key, bez rate limits w sensownych granicach.
- Jest **subskrypcyjny** — pobierasz tylko nowe wpisy, nie scrolujesz całe blogi.

### 2.2 Kryteria wyboru źródła

Każde źródło, które dodajesz do listy, musi przejść 4 testy:

#### Test 1 — Częstotliwość publikacji
- ❌ **< 1 wpis / miesiąc** → szum, blokuje listę.
- ✅ **3–10 wpisów / tydzień** → idealne dla codziennego briefingu.
- ⚠️ **> 5 wpisów / dzień** → zaleje briefing; albo filtrujesz mocniej w L5.4, albo wyrzucasz.

#### Test 2 — Sygnał vs szum
Otwórz 5 ostatnich wpisów. Czy Cię obchodzą? Jeśli 3/5 to clickbait / sponsored / „best 10 X for Y" → wywal.

#### Test 3 — Czy ma działający feed?
URL feeda nie jest oczywisty. Najczęściej:
- `https://blog.example.com/rss` lub `/feed` lub `/atom.xml`
- Sprawdź w przeglądarce — czy widzisz XML? Czy ostatnia data publikacji jest świeża?

#### Test 4 — Czy nie duplikuje innego źródła?
Wiele blogów cross-postuje. Zostaw 1, najlepszą wersję (najczęściej oryginalny blog autora, nie agregat).

### 2.3 Sugerowane źródła dla Domeny A

> Punkt wyjścia, NIE dogmat. Twoja lista po L5.1 może wyglądać zupełnie inaczej.

**Automatyzacja / no-code:**
- `n8n.io/blog/feed` — oficjalny blog n8n (sygnał wysoki dla user case'ów).
- `zapier.com/blog/feeds/latest` — Zapier blog (więcej szumu, ale dobre case studies).
- `make.com/en/blog/rss` — Make blog (mniej regularny).

**LLM / AI:**
- `simonwillison.net/atom/everything/` — wysoka wartość/wpis, format „okiełznane LLM".
- `openai.com/blog/rss.xml` — oficjalny blog OpenAI.
- `anthropic.com/news/rss` — oficjalny blog Anthropic.

**Analityka IT / engineering:**
- `martinfowler.com/feed.atom` — klasyk inżynierski.
- `news.ycombinator.com/rss` — szum wysoki, ale jeden wpis dziennie do briefingu jest wartością.
- `lobste.rs/rss` — niszowe, wysoki sygnał.

**Praktyczne:**
- `news.smashingmagazine.com/feed/` (UI/UX, czasem n8n / no-code).
- `changelog.com/feed` (engineering kultura).

**Wybierz 5–8.** Nie 15. Lepiej mniej, ale gęsto.

### 2.4 Anatomia wpisu RSS po wczytaniu w n8n

RSS Read node zwróci tablicę itemów. Każdy item ma minimum:
```json
{
  "title": "Why we wrote our own n8n alternative",
  "link": "https://example.com/post-123",
  "pubDate": "2026-05-05T08:30:00Z",
  "contentSnippet": "After 6 months of...",
  "guid": "https://example.com/post-123",
  "isoDate": "2026-05-05T08:30:00.000Z"
}
```

**Klucze, na których będziemy operować:**
- `link` lub `guid` → klucz dedup (L5.2).
- `isoDate` → filtr „tylko z dziś" / „z ostatnich 24h".
- `title` + `contentSnippet` → wejście dla DeepSeek (L5.3).

---

## 3. Tryb architekta

W tej lekcji robimy **research + decyzję**, nie generujemy workflow. Ale:

### Prompt do Claude (gdy lista jeszcze pusta)

Użyj `biblioteka/szablon-prompta.md` z M4, sekcja `## Zadanie`:

```markdown
Pomóż mi wybrać 5-8 źródeł RSS dla codziennego briefingu w domenie:
"automatyzacja + LLM + analityka IT".

Profil odbiorcy: analityk biznesowy/systemowy, Polska, doświadczenie 10+ lat,
filozofia „architekt + AI", nie programista.

Dla każdego kandydata podaj:
A) Nazwa + URL feeda.
B) Częstotliwość publikacji (orient.).
C) Sygnał/szum (subiektywna ocena 1-5).
D) Krótkie uzasadnienie (1 zdanie).
E) Ryzyko (np. „cross-postuje z X", „dużo sponsored content").

Daj 12 kandydatów, posortowanych od najwyższego do najniższego sygnału.
Ja wybiorę finalne 5-8.
```

**Twoja decyzja architekta:** który kandydat trafia na listę, na jakich kryteriach. Claude proponuje, Ty wybierasz.

### Plik konfiguracyjny `zrodla-rss.md`

```markdown
# Źródła RSS — Personal Research Assistant

> Stała konfiguracja. Aktualizuj raz na 1-3 miesiące — niektóre feedy umrą, inne się pojawią.

| # | Nazwa | URL feeda | Kategoria | Sygnał | Notatki |
|---|---|---|---|---|---|
| 1 | n8n blog | https://n8n.io/blog/feed | n8n / no-code | 5/5 | Oficjalny |
| 2 | Simon Willison | https://simonwillison.net/atom/everything/ | LLM / dev | 5/5 | Wysokiej jakości komentarze |
| 3 | (...) | (...) | (...) | (...) | (...) |
```

---

## 4. Hands-on

### Ćwiczenie A — Wypełnij listę
1. Skopiuj prompt z sekcji 3 do Claude.
2. Z 12 kandydatów wybierz 5–8.
3. Każdy URL feeda **otwórz w przeglądarce** — sprawdź, czy zwraca XML i czy ostatnia data jest świeża (max 14 dni).
4. Zapisz w `05-research-assistant/zrodla-rss.md`.

### Ćwiczenie B — Pierwszy RSS Read w n8n
1. Nowy workflow „Daily Briefing — draft".
2. Manual Trigger.
3. **RSS Read node** (n8n-nodes-base.rssFeedRead). URL = pierwsze źródło z listy.
4. Execute. Sprawdź output — czy widzisz tablicę itemów? Czy `isoDate` jest nowy?

### Ćwiczenie C — Wszystkie źródła naraz

Dwa podejścia, wybierz jedno:

**Wariant A (prosty, dla 5-8 źródeł):**
- 5–8 nodów RSS Read równolegle (po jednym per URL).
- Merge node typu „Append" — łączy wszystkie itemy w jedną listę.

**Wariant B (skalowalny):**
- Code node generujący tablicę URL-i (tylko 1× na starcie).
- SplitInBatches → RSS Read (1 batch = 1 URL).
- Tab merging po pętli.

**Sugestia:** zacznij od A (krócej, prościej do zrozumienia). Gdy lista urośnie do 12+, rozważ B.

### Ćwiczenie D — Eksport pierwszego workflow
Eksportuj jako `05-research-assistant/workflows/01-rss-merge-draft.json`. To jeszcze nie jest produkcyjny workflow, ale szkielet.

### Ćwiczenie E — Notatka jakości
W `notatki.md` zapisz:
- Ile itemów łącznie ze wszystkich źródeł?
- Ile z dziś (data isoDate >= 24h)?
- Jakie pola masz w każdym itemie (czy wszystkie mają `contentSnippet`)?

---

## 5. Checkpoint

**Pytanie 1.** Wymień 4 testy, które musi przejść źródło RSS, żeby trafić na listę.

> _Odpowiedź:_ (1) częstotliwość 3-10/tydz, (2) sygnał vs szum (3/5 wartościowych z ostatnich 5 wpisów), (3) działający feed (XML, świeża data), (4) brak duplikatu z innym źródłem.

**Pytanie 2.** RSS Read zwraca itemy. Które 3 pola są krytyczne dla naszego pipeline'u?

> _Odpowiedź:_ `link`/`guid` (dedup), `isoDate` (filtr po czasie), `title` + `contentSnippet` (wejście dla DeepSeek).

**Pytanie 3.** Wariant A (5 nodów RSS Read równolegle) vs Wariant B (Code + SplitInBatches). Kiedy każdy?

> _Odpowiedź:_ A — proste, do 8 źródeł, łatwiejsze do wizualnego debugowania. B — > 12 źródeł, dynamiczna lista z config noda, łatwiejsze utrzymanie.

**Pytanie 4.** Twoja lista ma 15 źródeł, briefing po L5.4 ma 80 wpisów dziennie. Co źle?

> _Odpowiedź:_ Listy „im więcej, tym lepiej" — anty-wzorzec. 5-8 dobrych > 15 średnich. Wytnij te z najgorszym sygnałem (test 2). Dodatkowo w L5.4 podnieś próg istotności (4-5 zamiast 3+).

**Mikro-zadanie.** Stwórz `zrodla-rss.md` (z ćwiczenia A) i `workflows/01-rss-merge-draft.json` (z ćwiczenia D). W `notatki.md` zapisz wynik ćwiczenia E.

---

## 6. Cheat box

- 📰 **5-8 źródeł** — nie więcej. Lepiej gęsto niż szeroko.
- 📰 **4 testy źródła** — częstotliwość / sygnał / działający feed / brak duplikatu.
- 📰 **3 krytyczne pola** — `link`/`guid`, `isoDate`, `title`+`contentSnippet`.
- 📰 **Wariant A vs B** — A do 8 źródeł, B od 12+.
- 📰 **`zrodla-rss.md` to konfig** — aktualizuj co 1-3 mc.

➡️ **Następna lekcja:** [`lekcja-02-schedule-i-dedup.md`](./lekcja-02-schedule-i-dedup.md) — Schedule Trigger + filtr „tylko nowe".
