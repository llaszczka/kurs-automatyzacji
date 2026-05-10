# Moja mapa procesów — kandydaci na automatyzację

> Skopiuj ten plik do `01-fundamenty/moja-mapa-procesow.md` i wypełnij dla 3 wybranych procesów.

---

## Proces 1: [WPISZ NAZWĘ]

### Krótki opis (2–3 zdania)

_Co to za proces, kiedy występuje, jaki ma cel biznesowy / osobisty._

### Diagram aktywności

```mermaid
flowchart TB
    Start((Start)) --> T[Trigger: ___]
    T --> A1[Akcja 1: ___]
    A1 --> D{Decyzja: ___}
    D -->|tak| A2[Akcja 2a: ___]
    D -->|nie| A3[Akcja 2b: ___]
    A2 --> A4[Akcja końcowa: ___]
    A3 --> A4
    A4 --> End((Koniec))
```

### Analiza

| Wymiar | Ocena (1–5) | Komentarz |
|---|---|---|
| **Częstotliwość** | _/5 | _np. codziennie rano = 5_ |
| **Stabilność** | _/5 | _czy się zmienia często?_ |
| **Determinizm** | _/5 | _czy decyzje są jasne?_ |
| **Klasa ryzyka** | zerowe / niskie / średnie / wysokie / krytyczne | _co najgorszego może się stać?_ |
| **Wzorzec** | pełna autonomia / autonomia + bezpieczniki / HITL / nie automatyzuj | |
| **Szacunkowy zysk czasu** | _ min/dzień lub _ min/tydz | |

### Propozycja workflow w n8n

| Element | Konkret |
|---|---|
| **Trigger** | _Schedule (Cron 8:00) / Webhook / Gmail Trigger / …_ |
| **Główne nody** | _np. RSS → DeepSeek (HTTP) → Set → Telegram_ |
| **Wyjścia** | _Telegram + Obsidian Vault_ |
| **Stan / pamięć** | _Sheets z logiem przetworzonych itemów (deduplikacja)_ |
| **Error handling** | _retry HTTP 3×, error trigger → alert na Telegram_ |

### Anty-wzorce do uniknięcia (min. 2)

- **AW_:** _opis ryzyka_ → _jak unikam_
- **AW_:** _opis ryzyka_ → _jak unikam_

### Pytania otwarte

_Co Cię jeszcze nurtuje, co wymaga decyzji w trakcie budowy._

---

## Proces 2: [WPISZ NAZWĘ]

_(skopiuj strukturę z procesu 1)_

---

## Proces 3: [WPISZ NAZWĘ]

_(skopiuj strukturę z procesu 1)_

---

## Plan realizacji w kursie

| Proces | Pasuje do modułu | Priorytet | Komentarz |
|---|---|---|---|
| Proces 1 | M5 / M6 / M7 / własny / po kursie | 1 / 2 / 3 | _krótki komentarz_ |
| Proces 2 | M5 / M6 / M7 / własny / po kursie | 1 / 2 / 3 | _krótki komentarz_ |
| Proces 3 | M5 / M6 / M7 / własny / po kursie | 1 / 2 / 3 | _krótki komentarz_ |

## Procesy świadomie WYŁĄCZONE z automatyzacji

| Proces | Powód |
|---|---|
| _np. urodzinowe życzenia_ | _kreatywność / autentyczność / niska częstotliwość_ |
