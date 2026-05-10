# Checkpoint M2 · Wokabular n8n

> Test zaliczeniowy modułu **M2 — Wokabular n8n**.
> **Czas:** ~60 min · **Forma:** 4 pytania kontrolne + 1 mini-projekt (workflow).

---

## Część A — Pytania kontrolne (20 min)

W `02-wokabular-n8n/checkpoint-odp.md`.

### Pytanie 1.
Co to jest **item** w n8n? Co się dzieje, gdy do nodu IF wpada lista 5 itemów?

> _Odp.:_ Item = jeden obiekt w tablicy `[{...}, {...}]` przepływającej między nodami. IF z 5 itemami → uruchamia się **5 razy** (per item), kierując każdy do odpowiedniej gałęzi (true/false). Output gałęzi = filtrowana podlista.

### Pytanie 2.
Różnica między Webhook (n8n trigger) a HTTP Request (n8n action). Kiedy używasz którego?

> _Odp.:_ **Webhook trigger** = n8n NASŁUCHUJE pod URL-em, ktoś POSTuje, workflow rusza. Używasz, gdy zewnętrzny system ma powiadamiać n8n (Telegram callback, Stripe webhook). **HTTP Request action** = n8n WYWOŁUJE czyjeś API. Używasz do POST/GET na zewnątrz (DeepSeek, Drive, dowolne REST).

### Pytanie 3.
Wytłumacz expression `{{ $node["Set"].json.tekst }}` — co dokładnie robi i jak różni się od `{{ $json.tekst }}`?

> _Odp.:_ `$json.tekst` odczytuje pole `tekst` z **bieżącego itemu wchodzącego do nodu**. `$node["Set"].json.tekst` odczytuje `tekst` z output nodu „Set" — przydatne, gdy między „Set" a bieżącym nodem są inne nody i chcesz wrócić do oryginalnej wartości.

### Pytanie 4.
Kiedy użyjesz **Merge**, a kiedy **SplitInBatches**?

> _Odp.:_ **Merge** = łączysz dane z 2+ gałęzi w jedną listę (po tym, jak np. dwa różne API zwróciły dane, chcesz wspólny output). **SplitInBatches** = bierzesz długą listę, dzielisz na paczki po N i pętlisz. Używasz, gdy API ma rate limit albo gdy chcesz progresywnie raportować postęp.

---

## Część B — Mini-projekt rozgrzewkowy (40 min)

### Workflow: „API → transformacja → Telegram"

Buduj od zera (lub bazując na L2.6).

**Wymagania:**

- [ ] **Trigger:** Manual.
- [ ] **HTTP Request** do publicznego API (sugestia: `https://api.open-meteo.com/v1/forecast?latitude=52.23&longitude=21.01&current_weather=true`) lub do ulubionego.
- [ ] **Set node** ekstrahuje 2-3 pola z odpowiedzi (np. `temperature`, `windspeed`, `time`).
- [ ] **Code node lub Set node** formatuje stringa: „🌤 Warszawa: {temp}°C, wiatr {speed} km/h".
- [ ] **Telegram node** wysyła wiadomość.
- [ ] Workflow wywołany 3× zwraca aktualne dane (nie cache'owane).

**Plik wynikowy:** `02-wokabular-n8n/workflows/03-pogoda-mini-projekt.json`.

**Test:** wykonaj 3× w odstępach 10 minut. Telegram dostaje 3 wiadomości z bieżącymi temperaturami.

---

## Kryterium zaliczenia

✅ 4/4 pytania kontrolne.
✅ Workflow z 5 nodami: Manual → HTTP → Set → (Code/Set format) → Telegram.
✅ 3 testowe wywołania bez modyfikacji workflow.

Zaliczone? — `M2 ✅ <data>` w `POSTĘP.md`, idziesz do M3.

Nie zaliczone? — najczęstsze pułapki: (a) złe expression (`$json.field` vs `$json.body.field`); (b) brak `User-Agent` w HTTP (niektóre API wymagają); (c) Telegram Markdown psuje formatowanie — wyłącz `parse_mode` na test.
