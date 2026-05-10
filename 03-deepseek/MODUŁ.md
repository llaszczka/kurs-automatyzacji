# M3 · DeepSeek w n8n — LLM jako node

> **Po module:** rozumiesz, jak DeepSeek API działa od strony technicznej, potrafisz wpiąć je do dowolnego workflow przez HTTP node, piszesz prompty zwracające structured output (JSON), monitorujesz koszty i nie nadziewasz się na koszty wyższe niż planowałeś.

## Cel modułu

LLM przestaje być „magicznym czatem” i staje się **kontrolowanym nodem w workflow**. Z deterministycznym wyjściem, znaną ceną, znanymi limitami. To jest moduł, który separuje „bawię się ChatGPT” od „buduję produkcyjne automatyzacje z AI”.

## Wymagania wstępne

- M0–M2 ukończone.
- Credential `DeepSeek API` skonfigurowane w n8n.
- Saldo na DeepSeek > $0.50 (powinno wystarczyć na cały moduł).

## Diagram modułu

```mermaid
flowchart LR
    A[L3.1 API DeepSeek<br/>endpoint, request/response] --> B[L3.2 HTTP node<br/>integracja w n8n]
    B --> C[L3.3 Prompty<br/>system/user, parametry]
    C --> D[L3.4 Structured output<br/>JSON, walidacja]
    D --> E[L3.5 Mini-projekt:<br/>Kategoryzator + dashboard kosztów]
    E --> F[Checkpoint M3]
```

## Lekcje

| # | Lekcja | Czas | Plik |
|---|---|---|---|
| L3.1 | DeepSeek API — anatomia żądania i odpowiedzi | 60 min | [`lekcja-01-deepseek-api.md`](./lekcja-01-deepseek-api.md) |
| L3.2 | HTTP node + DeepSeek — pierwsze wywołanie z n8n | 75 min | [`lekcja-02-http-node-deepseek.md`](./lekcja-02-http-node-deepseek.md) |
| L3.3 | Prompty: system vs user, temperatura, max_tokens | 75 min | [`lekcja-03-prompty-i-parametry.md`](./lekcja-03-prompty-i-parametry.md) |
| L3.4 | Structured output — JSON, walidacja, parsing | 75 min | [`lekcja-04-structured-output.md`](./lekcja-04-structured-output.md) |
| L3.5 | Mini-projekt: Kategoryzator + dashboard kosztów + Checkpoint M3 | 90 min | [`lekcja-05-mini-projekt-kategoryzator.md`](./lekcja-05-mini-projekt-kategoryzator.md) |

**Łącznie:** ~6 h.

## Materiały modułu

- [`cheat-sheet.md`](./cheat-sheet.md) — ściąga.
- [`workflows/`](./workflows/) — gotowe workflow do importu.
- [`prompty/`](./prompty/) — biblioteka pierwszych reużywalnych promptów.

## Kryteria zaliczenia (Checkpoint M3)

1. ✅ Zbudowałeś działające wywołanie DeepSeek z n8n (HTTP node + Credential `DeepSeek API`).
2. ✅ Pisałeś prompt z `system` + `user`, kontrolowałeś `temperature` i `max_tokens`.
3. ✅ Pisałeś prompt zwracający **JSON ze schematem**, parsowałeś go w n8n bez błędu.
4. ✅ Zaimplementowałeś **monitoring kosztów** w Sheets (lub lokalnie w pliku) — workflow zapisuje token_usage każdego wywołania.
5. ✅ Mini-projekt **Kategoryzator** działa: tekst → DeepSeek → kategoria + uzasadnienie + confidence → log do Sheets.

Po spełnieniu — `POSTĘP.md` aktualizujemy i przechodzimy do **M4 — Praca z Claude jako współ-architekt**.
