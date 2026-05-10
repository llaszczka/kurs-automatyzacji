# 🃏 Cheat sheet — M1 Fundamenty automatyzacji

Jednostronicowa ściąga do wracania w trakcie kursu.

---

## Definicja w 1 zdaniu

> Automatyzacja = systematyczne, powtarzalne wykonanie procesu **bez udziału człowieka**, w odpowiedzi na **trigger**, na **danych przepływających przez kontrolowane kroki**, z **deterministycznym lub półdeterministycznym wynikiem**.

## Kiedy automatyzować — 3 osie

| Oś | Sprzyja | Nie sprzyja |
|---|---|---|
| Częstotliwość | wiele razy / dzień, codziennie | sporadycznie |
| Stabilność | proces ustabilizowany | ciągle ewoluuje |
| Determinizm | algorytmiczny lub semi-algorytmiczny | wymaga osądu, kreatywności, empatii |

**Wszystkie 3 muszą być sprzyjające** (lub używamy human-in-the-loop dla osi „determinizm”).

## 4 poziomy dojrzałości

- **L0** szablon (człowiek wykonuje, ma wzór)
- **L1** workflow asystowany (klikasz → automat wykonuje)
- **L2** workflow autonomiczny (Cron → automat wykonuje)
- **L3** agent (autonomia + pamięć + decyzyjność)

## Mapowanie UML/EA → n8n

| UML/EA | n8n |
|---|---|
| Aktor | Konto / API zewnętrzne |
| Zdarzenie startowe | Trigger node |
| Aktywność | Action node |
| Brama decyzyjna | IF / Switch |
| Obiekt danych | Item (`{json: {...}}`) |
| Sub-proces | Sub-workflow / Execute Workflow |
| Komunikat | Webhook / HTTP |
| Czasownik (Timer) | Schedule Trigger |
| Wyjątek | Error Trigger |

## 3 typy triggerów

- **Manualny** (`Manual Trigger`) — testy.
- **Czasowy** (`Schedule Trigger`) — Cron, regularny rytm.
- **Zdarzeniowy:**
  - **Push:** Webhook (zewnętrzny push, natychmiastowy, wymaga publicznego URL).
  - **Poll:** Gmail/Telegram Trigger (n8n cyklicznie pyta).

## Model danych

- Każdy node przetwarza **listę itemów** `[{json:{}}, {json:{}}, …]`.
- Ekspresja **podstawowa:** `{{ $json.pole }}`.
- Ekspresja **cross-node:** `{{ $node["Nazwa"].json.x }}`.

## 3 mechanizmy obronne każdej automatyzacji

1. **Retry** (HTTP node ma wbudowany).
2. **Error trigger** lub **Continue On Fail**.
3. **Alerting** (Telegram dostaje powiadomienie o awarii).

## Idempotencja — wzorce

| Wzorzec | Kiedy stosować |
|---|---|
| Klucz idempotencji (header) | API zewnętrzne wspiera (Stripe, Twilio) |
| Lookup przed akcją | Sprawdzasz, czy efekt już istnieje |
| UPSERT zamiast INSERT | Bazy danych |
| Stempel czasu / log | Sheets z `processed_at` |
| Hash treści | Deduplikacja RSS |

## 5 klas ryzyka → wzorzec

| Ryzyko | Wzorzec |
|---|---|
| Zerowe (czytanie) | Pełna autonomia |
| Niskie (notyfikacja) | Autonomia + monitoring |
| Średnie (zmiana stanu) | Autonomia + bezpiecznik (max N akcji/h) + log |
| Wysokie (akcja zewnętrzna) | **HITL** — workflow proponuje, człowiek zatwierdza |
| Krytyczne (nieodwracalne, prawne) | **Nie automatyzuj** |

## 8 anty-wzorców (do unikania)

1. **Automatyzacja niezrozumianego procesu** → najpierw 5–10× ręcznie.
2. **Mega-workflow** → modularizuj sub-workflow.
3. **Sekrety w polach nodów** → **zawsze Credentials**.
4. **Brak error handlingu** → 3 mechanizmy obronne.
5. **Trigger co minutę** → realny rytm biznesowy.
6. **Przedwczesna optymalizacja** → najprostsza działająca wersja, mierz, optymalizuj gdy boli.
7. **LLM bez structured output** → **zawsze JSON ze schematem**.
8. **Brak dokumentacji** → nazwy + Notes w nodach + README.

## 5-checklist Claude'a (przed implementacją workflow)

- [ ] Trigger pasuje?
- [ ] Brak niejawnych pętli?
- [ ] Error handling?
- [ ] Sekrety w Credentials, nie w polach?
- [ ] Ekspresje czyste, bez literówek?

## Sokratejski prompt do Claude

```
Mam proces: [opis].
Ocen na 3 osiach (częstotliwość/stabilność/determinizm),
zaproponuj poziom dojrzałości (L0–L3),
wskaż klasę ryzyka i wzorzec (autonomia / bezpieczniki / HITL / nie),
sprawdź pod 8 anty-wzorców.
Nie podejmuj decyzji za mnie — przedstaw analizę.
```

## Test odejścia

> Automatyzacja działa, gdy odejdziesz od komputera. Inaczej to narzędzie/asystent.
