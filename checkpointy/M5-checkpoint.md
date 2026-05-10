# Checkpoint M5 · Personal Research Assistant

> Test zaliczeniowy modułu **M5 — daily-briefing**.
> **Czas:** ~120 min (głównie obserwacja produkcyjna 3-dniowa) · **Forma:** 4 pytania + 10-pkt checkpoint operacyjny.

---

## Część A — Pytania kontrolne (20 min)

W `05-research-assistant/checkpoint-odp.md`.

### Pytanie 1.
Dlaczego dedup po `link/guid`, a nie po `title`?

> _Odp.:_ Title może być identyczny przy różnych wpisach (np. „Weekly digest" co tydzień ten sam tytuł). `link/guid` jest **kanonicznie unikalny** per wpis. Plus: niektóre RSS-y zmieniają tytuł po publikacji (poprawki edytorskie), ale link zostaje.

### Pytanie 2.
DeepSeek zwraca `confidence: 0.5` dla istotności. Co znaczy „istotność" w kontekście briefingu i jak ją interpretujesz?

> _Odp.:_ Istotność (1–5) to **subiektywna ocena LLM**, jak bardzo wpis pasuje do Twojego profilu (analityk IT, automatyzacja, LLM). 1 = szum / clickbait; 5 = must-read. W L5.4 filtrujesz `>= 3`. Nie traktuj tego jako prawdy obiektywnej — to heurystyka, którą iterujesz.

### Pytanie 3.
Co byś zrobił, gdyby briefing pewnego dnia miał 0 wpisów?

> _Odp.:_ Zamiast pustego maila — Telegram wysyła krótkie „📰 Dziś brak wpisów spełniających próg istotności (X/Y po filtrze)". Workflow nie pada, log w Sheets z `total_items=0`. Po 3 takich dniach z rzędu — sygnał, że RSS-y zamarły lub próg za wysoki.

### Pytanie 4.
Workflow działa 3 dni z rzędu, koszt $0.04/dzień. Po roku to $14.60. Czy to jest dużo czy mało?

> _Odp.:_ Mało. 1 godzina pracy analityka ~$36 → workflow daje 30 min/dzień przez rok = ~180 godzin = ~$6500 wartości za $15. **Ważniejsze:** tworzy nawyk dziennego brefingu, czego sam by się nie utrzymał. Wartość niematerialna > finansowa.

---

## Część B — 10-pkt checkpoint operacyjny

Z `05-research-assistant/MODUŁ.md` sekcja Kryteria zaliczenia. Sprawdź każdy:

- [ ] **1.** `zrodla-rss.md` z 5–8 źródłami + uzasadnienie każdego.
- [ ] **2.** `daily-briefing.json` przeszedł M4 code-review checklist 9–10/10.
- [ ] **3.** Schedule (07:00) **przetestowany 3 dni z rzędu** lub Manual z innymi datami kursora.
- [ ] **4.** DeepSeek zwraca walidowany JSON: 3 zdania + kategoria + istotność.
- [ ] **5.** Dedup: drugi run w 5 min → briefing pusty / krótszy.
- [ ] **6.** Telegram dostaje briefing w czytelnym Markdown z emoji + linki.
- [ ] **7.** Obsidian Vault dostaje `daily-briefing/YYYY-MM-DD.md` z pełnym archiwum.
- [ ] **8.** Error Trigger workflow alertuje na osobny chat TG przy padzie.
- [ ] **9.** Sheets monitoring: token usage + `cost_usd` per uruchomienie.
- [ ] **10.** Repo: workflow + prompt + lista źródeł zacommitowane (publiczna część). Bez credentials, bez chat_id w plikach.

---

## Test produkcyjny — 3 dni

To najważniejszy test M5. Workflow musi działać **3 dni z rzędu** bez Twojej interwencji:

| Dzień | Co sprawdzasz |
|---|---|
| 1 | Briefing dotarł 07:00, ma sensowne wpisy, Obsidian ma plik. |
| 2 | Briefing dotarł, dedup zadziałał (wpisy z dnia 1 nie wracają). |
| 3 | Briefing dotarł, koszt 3-dniowy w Sheets < $0.20, błędów = 0. |

Jeśli w którymś dniu pad — diagnoza, fix, restart liczenia od dnia 1.

---

## Kryterium zaliczenia

✅ 4/4 pytania kontrolne.
✅ 10/10 punktów checkpointu operacyjnego.
✅ 3 dni produkcyjne bez interwencji.

Zaliczone? — `M5 ✅ <data>` w `POSTĘP.md`. **Pierwszy realny produkt — pogratuluj sobie.** Idziesz do M6.

Nie zaliczone? — pułapki: (a) Schedule node ma timezone — ustaw `Europe/Warsaw`; (b) RSS Read niektóre feedy wymagają `User-Agent`; (c) Obsidian Vault path z polskimi znakami → użyj `\` lub URL-encode.
