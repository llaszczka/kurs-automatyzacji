# M1 · Fundamenty automatyzacji — myślenie procesowe

> **Po module:** rozumiesz, czym jest automatyzacja jako klasa rozwiązań (i czym **nie** jest), znasz mapowanie UML/EA → n8n na poziomie roboczym, potrafisz narysować dowolny proces jako szkic workflow zanim otworzysz n8n, i odróżniasz procesy „dobre do automatyzacji” od „wpadek czekających na uruchomienie”.

## Cel modułu

Most między Twoim światem (analiza, EA, UML, BPMN) a światem n8n. Zero instalacji w tym module — czysta praca koncepcyjna i diagramowa. **To jest moduł, który pozwoli Ci „czytać workflow jak diagram aktywności” do końca kursu.**

## Dlaczego ten moduł istnieje

Większość kursów no-code zaczyna od „kliknij tu, kliknij tam”. To produkuje **mechaników klikających**, ale nie architektów. Twoja filozofia kursu („architekt + AI”) wymaga **najpierw mapy pojęciowej**, dopiero potem narzędzia. Bez tej mapy każda automatyzacja będzie izolowanym hack-em zamiast elementem ekosystemu.

## Wymagania wstępne

- M0 ukończone (n8n działa lokalnie, masz Telegram/DeepSeek/repo).
- Twoja codzienna praktyka analityka — będziemy jej używać jako materiału do ćwiczeń.

## Diagram modułu

```mermaid
flowchart LR
    A[L1.1 Czym jest automatyzacja<br/>Granice klasy rozwiązań] --> B[L1.2 Trigger/akcja/dane<br/>Analogia EA → n8n]
    B --> C[L1.3 Idempotencja<br/>i granice odpowiedzialności]
    C --> D[L1.4 Anty-wzorce<br/>Kiedy NIE automatyzować]
    D --> E[L1.5 Mapa procesów własnych<br/>3 diagramy + propozycje]
    E --> F[Checkpoint M1<br/>Decyzje co do M2]
```

## Lekcje

| # | Lekcja | Czas | Plik |
|---|---|---|---|
| L1.1 | Czym jest automatyzacja — definicja, granice, kiedy ma sens | 60 min | [`lekcja-01-czym-jest-automatyzacja.md`](./lekcja-01-czym-jest-automatyzacja.md) |
| L1.2 | Trigger / akcja / dane — UML/BPMN → n8n | 75 min | [`lekcja-02-trigger-akcja-dane.md`](./lekcja-02-trigger-akcja-dane.md) |
| L1.3 | Idempotencja, niezawodność, granice odpowiedzialności | 60 min | [`lekcja-03-idempotencja-i-granice.md`](./lekcja-03-idempotencja-i-granice.md) |
| L1.4 | Anty-wzorce automatyzacji — kiedy NIE robić | 45 min | [`lekcja-04-antywzorce.md`](./lekcja-04-antywzorce.md) |
| L1.5 | Mapa procesów własnych — ćwiczenie projektowe | 60 min | [`lekcja-05-mapa-procesow.md`](./lekcja-05-mapa-procesow.md) |

**Łącznie:** ~5 h. Mieści się w 2–3 wieczornych blokach.

## Materiały modułu

- [`cheat-sheet.md`](./cheat-sheet.md) — jednostronicowa ściąga z mapowaniem pojęć.
- [`szablony/szablon-mapy-procesu.md`](./szablony/szablon-mapy-procesu.md) — pusty szablon do ćwiczenia z L1.5.

## Kryteria zaliczenia (Checkpoint M1)

1. ✅ Potrafisz **w 3 zdaniach** wyjaśnić, czym automatyzacja różni się od skryptu i od integracji.
2. ✅ Potrafisz **na pamięć** wskazać 4-elementową anatomię automatyzacji (trigger / akcja / dane / warunki).
3. ✅ Potrafisz **podać 3 anty-wzorce** i wyjaśnić, dlaczego są ślepymi uliczkami.
4. ✅ Masz w repo plik `01-fundamenty/moja-mapa-procesow.md` z **3 diagramami Mermaid** opisującymi Twoje codzienne procesy + propozycjami automatyzacji każdego z nich.
5. ✅ Potrafisz **wskazać 1 proces ze swojego życia, którego BY NIE automatyzował** — i wytłumaczyć dlaczego.

Po spełnieniu — w `POSTĘP.md` oznaczamy M1 jako ukończony i przechodzimy do **M2 — Wokabular n8n**.
