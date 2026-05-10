# M6 · Mini-projekt #2: Generator szkiców UC 🅱️

> **Po module:** masz **generator szkiców Use Case**, który zamienia fikcyjną notatkę ze spotkania w pełny szkic UC + diagram aktywności (Mermaid) + opis ekranu GUI. Workflow działa w n8n, używa DeepSeeka w trzech krokach (multi-step prompting), wynik leci do Google Docs i pliku Markdown. **Wszystko na danych syntetycznych.** Dodatkowo: biblioteka 30 wzorców UC jako PDF/Markdown — gotowa do druku jako prywatna ściąga.

## Cel modułu

To **drugi mini-projekt** kursu — domena B (Twoja praca analityka IT), ale w wersji bezpiecznej regulaminowo. Workflow generuje szablony, które mogą Ci służyć **poza godzinami pracy** jako:
- prywatny **trening** (rozumiesz, jak LLM strukturyzuje wymagania → lepiej recenzujesz człowieka),
- **biblioteka wzorców** do druku (cheat-sheet 30 typowych UC),
- **portfolio** projektowe (publiczne repo, dane fikcyjne).

**Czego NIE robimy:** nie wpychamy tego workflow w pracę, nie używamy danych służbowych, nie hostujemy na sprzęcie służbowym. To narzędzie dydaktyczne i osobiste.

## Wymagania wstępne

- M0–M5 ukończone (M5 mógł być rozpisany, niekoniecznie zrealizowany — ale M3 i M4 są obowiązkowe).
- Konto Google z Drive (Google Docs API włączone — robimy w L6.4).
- Saldo DeepSeek > $1 (cały moduł zużyje ~$0.30–0.60 — multi-step ⇒ 3× więcej tokenów na wejście niż w M5).
- Zapoznanie z `PROFIL_UCZNIA.md` sekcja **Granice i zasady**.

## Diagram modułu

```mermaid
flowchart LR
    A[L6.1 Domena UC<br/>+ 5 fikcyjnych notatek] --> B[L6.2 Architektura<br/>3-stopniowy pipeline]
    B --> C[L6.3 Multi-step prompting<br/>aktorzy → scenariusz → GUI]
    C --> D[L6.4 Wyjście<br/>Google Docs + Mermaid + MD]
    D --> E[L6.5 Sekcja regulaminowa<br/>+ biblioteka 30 wzorców]
    E --> F[L6.6 Walidacja + error handling]
    F --> CP[Checkpoint M6]
```

## Lekcje

| # | Lekcja | Czas | Plik |
|---|---|---|---|
| L6.1 | Domena UC: format, GUI, dane treningowe | 75 min | [`lekcja-01-domena-uc.md`](./lekcja-01-domena-uc.md) |
| L6.2 | Architektura workflow: pipeline 3-etapowy | 75 min | [`lekcja-02-architektura.md`](./lekcja-02-architektura.md) |
| L6.3 | Multi-step prompting: aktorzy → scenariusz → GUI | 90 min | [`lekcja-03-multi-step-prompting.md`](./lekcja-03-multi-step-prompting.md) |
| L6.4 | Wyjście: Google Docs + Mermaid + Markdown | 90 min | [`lekcja-04-wyjscie-docs-mermaid.md`](./lekcja-04-wyjscie-docs-mermaid.md) |
| L6.5 | Regulamin + biblioteka 30 wzorców UC | 60 min | [`lekcja-05-regulamin-i-biblioteka.md`](./lekcja-05-regulamin-i-biblioteka.md) |
| L6.6 | Walidacja struktury + error handling + Checkpoint | 90 min | [`lekcja-06-walidacja-checkpoint.md`](./lekcja-06-walidacja-checkpoint.md) |

**Łącznie:** ~8 h.

## Materiały modułu

- [`cheat-sheet.md`](./cheat-sheet.md) — ściąga modułu.
- [`workflows/`](./workflows/) — `uc-generator.json` (powstaje w L6.2–L6.4) + `uc-generator-error-trigger.json` (L6.6).
- [`prompty/`](./prompty/) — `01-aktorzy.md`, `02-scenariusz.md`, `03-gui.md` (L6.3).
- [`notatki-syntetyczne/`](./notatki-syntetyczne/) — 5 fikcyjnych notatek ze spotkań (L6.1).
- [`biblioteka-uc/`](./biblioteka-uc/) — 30 wzorców UC w Markdown (L6.5).

## Tryb architekta w M6

W M5 generowaliśmy w 90% gotowe workflow. W M6 idziemy o krok dalej — **Twoim wkładem jest domena**. Claude/Sonnet zna UML i UC w teorii, ale to **Ty** wiesz, jak wygląda dobry UC w praktyce analityka. M6 to test: czy potrafisz **przekazać konwencje domeny do prompta** tak, żeby wynik był publikowalny.

## Granica regulaminowa — kluczowa zasada modułu

> ⚠️ **Wszystko, co robimy w M6, opiera się o dane syntetyczne i odbywa się poza godzinami pracy, na sprzęcie prywatnym.** Nie kopiuj prawdziwych notatek ze spotkań ani fragmentów dokumentów EA. Jeśli inspirujesz się realnym projektem — najpierw **anonimizuj i abstrahuj** (zmień branżę, nazwy, role) tak, żeby nikt nie poznał oryginału. L6.5 omawia to formalnie.

## Kryteria zaliczenia (Checkpoint M6)

1. ✅ 5 fikcyjnych notatek w `notatki-syntetyczne/` — różne branże, różny stopień szczegółowości.
2. ✅ Workflow `uc-generator.json` zaimportowany do n8n, przeszedł 10-punktową checklistę z **9–10/10**.
3. ✅ Pipeline 3-stopniowy: aktorzy → scenariusz → GUI — każdy etap ma osobny, walidowany prompt.
4. ✅ Dla wszystkich 5 notatek wynik został wygenerowany **end-to-end**: szkic UC w Google Docs + diagram Mermaid + opis GUI w Markdown.
5. ✅ Walidacja JSON Schema na każdym etapie (jeśli niepoprawna struktura — workflow nie idzie dalej, alertuje).
6. ✅ Error Trigger workflow alertuje na Telegram, gdy główny pad­nie (np. DeepSeek 5xx, niepoprawny JSON, Drive 403).
7. ✅ Biblioteka 30 wzorców UC w `biblioteka-uc/` — wygenerowana, przejrzana, oznaczona statusem (`zatwierdzony` / `wymaga-poprawy`).
8. ✅ `REGULAMIN.md` w katalogu modułu — Twoja **osobista deklaracja** granic użycia (data, podpis, zakres).
9. ✅ Monitoring kosztów (jak w M3.5) — log token usage per generację, bo multi-step jest droższy.
10. ✅ Repo: workflow + prompty + 5 notatek + biblioteka zacommitowane (publiczna część) — **bez wzmianek o pracodawcy, klientach, realnych projektach**.

Po spełnieniu — `POSTĘP.md` aktualizujemy i przechodzimy do **M7 — Inbox Agent** (domena F, human-in-the-loop).
