# M2 · Wokabular n8n — nodes, dane, ekspresje

> **Po module:** rozumiesz model danych w n8n (lista itemów), znasz top-8 nodów operacyjnych, czytasz dowolny prosty workflow JSON, piszesz ekspresje `{{ }}` bez zaglądania do dokumentacji w 90% przypadków.

## Cel modułu

To jest **moduł narzędziowy w trybie architekta**. M1 dał Ci mapę mentalną; M2 daje konkretne klocki — ale **poznajesz je przez delegację, nie przez ręczne klikanie**.

> **Jak czytać lekcje M2 zgodnie z filozofią kursu:**
>
> 1. Sekcja „**Koncepcja**” w każdej lekcji zostaje — musisz rozumieć każdy node, żeby umieć go zamówić u Claude'a i zrecenzować wynik.
> 2. Sekcja „**Tryb hands-on**” w istniejącej formie (klik-po-klik) jest **trybem manualnym = fallbackiem**. Robisz raz, w **jednej** wybranej lekcji M2 (rekomendacja: L2.3, bo poznajesz 4 nody na raz), żeby zobaczyć od środka, co później recenzujesz. **Pozostałe lekcje** wykonujesz przez delegację:
>    - Czytasz koncepcję.
>    - Generujesz prompt → Claude wytwarza workflow JSON.
>    - Importujesz JSON do n8n (1 klik), uruchamiasz, oceniasz wynik.
>    - Recenzujesz wynik wg checklisty kursu (`04-architekt-z-claude/biblioteka/code-review-workflow.md` — powstaje w M4).
> 3. Każda lekcja kończy się **mikro-zadaniem delegacyjnym**: nie „kliknij workflow X”, ale „napisz prompt + zrecenzuj wynik wg N kryteriów”.
>
> Każda lekcja nadal zostawia działający workflow w `workflows/` — tyle że **wytworzony przez Claude'a**, nie przez Ciebie ręcznie.

## Wymagania wstępne

- M0, M1 ukończone.
- n8n działa lokalnie (`n8n start` → `http://localhost:5678`).
- Credentials skonfigurowane: `Telegram API`.

## Diagram modułu

```mermaid
flowchart LR
    A[L2.1 Anatomia<br/>workflow] --> B[L2.2 Model danych<br/>itemy, JSON]
    B --> C[L2.3 Nody operacyjne<br/>HTTP/Set/IF/Switch]
    C --> D[L2.4 Nody integracyjne<br/>Webhook/Cron]
    D --> E[L2.5 Ekspresje<br/>{{ }} składnia]
    E --> F[L2.6 Mini-projekt<br/>pogoda → Telegram]
    F --> G[Checkpoint M2]
```

## Lekcje

| # | Lekcja | Czas | Plik |
|---|---|---|---|
| L2.1 | Anatomia workflow — trigger, nody, połączenia | 60 min | [`lekcja-01-anatomia-workflow.md`](./lekcja-01-anatomia-workflow.md) |
| L2.2 | Model danych — items, JSON, struktura przepływu | 75 min | [`lekcja-02-model-danych.md`](./lekcja-02-model-danych.md) |
| L2.3 | Nody operacyjne — HTTP, Set, IF, Switch | 90 min | [`lekcja-03-nodes-operacyjne.md`](./lekcja-03-nodes-operacyjne.md) |
| L2.4 | Nody integracyjne — Webhook + Schedule Trigger | 60 min | [`lekcja-04-nodes-integracyjne.md`](./lekcja-04-nodes-integracyjne.md) |
| L2.5 | Składnia ekspresji `{{ }}` — wzorce i pułapki | 60 min | [`lekcja-05-skladnia-ekspresji.md`](./lekcja-05-skladnia-ekspresji.md) |
| L2.6 | Mini-projekt: pogoda → Telegram + Checkpoint M2 | 90 min | [`lekcja-06-mini-projekt.md`](./lekcja-06-mini-projekt.md) |

**Łącznie:** ~7 h. Mieści się w 3–4 wieczornych blokach.

## Materiały modułu

- [`cheat-sheet.md`](./cheat-sheet.md) — jednostronicowa ściąga.
- [`workflows/`](./workflows/) — 3 gotowe workflow JSON do importu i nauki.

## Kryteria zaliczenia (Checkpoint M2)

1. ✅ Potrafisz w 3 zdaniach wyjaśnić, czym jest **item** w n8n.
2. ✅ Potrafisz wymienić top-8 nodów operacyjnych i powiedzieć kiedy każdego użyć.
3. ✅ Napisałeś (lub świadomie zaakceptowałeś od Claude'a) ekspresję sięgającą do innego node niż bezpośrednio poprzedni.
4. ✅ W `workflows/` masz 3 zaimportowane i działające workflow:
   - `01-przeplyw-itemów.json` (demonstracja modelu danych),
   - `02-if-switch-demo.json` (demonstracja rozgałęzień),
   - `pogoda-mini-projekt.json` (Twój własny mini-projekt z L2.6).
5. ✅ Zmierzyłeś czas: „od pomysłu do działającego workflow”. Zapisz w `02-wokabular-n8n/notatki.md` — będziesz porównywał z wynikiem w M9.

Po spełnieniu — w `POSTĘP.md` oznaczamy M2 jako ukończony i przechodzimy do **M3 — DeepSeek w n8n**.
