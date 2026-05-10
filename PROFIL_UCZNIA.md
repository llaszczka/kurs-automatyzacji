# Profil ucznia — Łukasz

> Plik wynikowy z wywiadu (Etap 1). Czytany przez Claude/Sonnet na początku każdej sesji,
> aby dopasować ton, tempo i przykłady. **Aktualizuj go**, jeśli Twoje cele lub sytuacja się zmienią.

---

## Tło zawodowe i techniczne

- **Rola:** analityk IT.
- **Codzienna praca:** tworzenie specyfikacji w Enterprise Architect — diagramy klas, UC, aktywności, opisy GUI.
- **Wiedza bazowa:** inżynieria oprogramowania (podstawy), UML/BPMN-style myślenie procesowe.
- **Hands-on z narzędziami no-code:** **brak** — pierwszy kontakt z n8n, Zapier, Make.
- **Kodowanie:** nie pisze kodu zawodowo. Robił prosty projekt z Claude (repo `MedReminder`), komendy `gh` delegował do AI.
- **Konsekwencja dla kursu:** wysoka kultura analityczna, niska bariera koncepcyjna („workflow = diagram aktywności”), ale wszystko hands-on od zera.

## Cele kursu

- **Cel główny:** umieć **tworzyć automatyzacje w partnerstwie z Claude jako wykonawcą**. Konkretnie: rozpoznać problem, sformułować prompt, ocenić wynik, iteracyjnie go poprawić — bez konieczności samodzielnego klikania n8n.
- **Cel poboczny:** poznać **wachlarz możliwości** automatyzacji no-code z LLM, żeby świadomie wybierać kierunek własnych projektów.
- **Filozofia uczenia się:** „**architekt + AI**” — Łukasz **rozumie, projektuje, recenzuje i poprawia**; Claude **wykonuje**. Manualne klikanie n8n pojawia się tylko tam, gdzie jest niezbędne (rejestracje kont, instalacje, UI zewnętrznych narzędzi) lub jako jednorazowa demonstracja, żeby recenzja była świadoma. **Łukasz nie aspiruje do bycia ręcznym budowniczym workflow.**
- **Konsekwencja dla treści lekcji:** każda lekcja jest oceniana po tym, czy uczy **delegacji + recenzji**, a nie wykonania. Patrz: `SYLLABUS.md` → „Format pojedynczej lekcji”.
- **Drugorzędne:** legalne wykorzystanie wytworzonych narzędzi w pracy etatowej (przy zachowaniu regulaminu).

## Czas i tempo

- **Tygodniowo:** 15–20 h.
- **Bloki:** zwykle 2 h wieczorem, czasem +1 h w dzień.
- **Deadline:** brak. Tempo organiczne, ograniczane limitami subskrypcji Claude Pro.
- **Sesyjność:** każda sesja zaczyna się od „kontynuuj kurs” → Claude/Sonnet czyta `POSTĘP.md` i odtwarza kontekst.

## Środowisko techniczne

- **System:** Windows.
- **Sprzęt domowy:** prywatny laptop (na nim wszystko).
- **Sprzęt służbowy:** **off-limits** dla kursu — tylko GitHub Copilot dozwolony, własne API i n8n zakazane regulaminem.
- **Plan rozwoju sprzętu:** HP T630 jako home-server (~250 zł, kupno w module 8).
- **Narzędzia akceptowane:** n8n lokalnie przez Node.js (start) → Docker + n8n self-host na T630 (od modułu 8). _Uwaga: n8n Desktop App został wycofany w 2024; używamy `npm install -g n8n`._

## Budżet

- **Łączny:** ~500 zł (w tym T630).
- **DeepSeek:** ~2 USD doładowane, dosypywanie wg potrzeb (kurs zaprojektowany pod minimalizację kosztów).
- **Preferencja:** wszystko darmowe lub bardzo tanie.

## Konta i integracje

**W użyciu:** Gmail, Google Sheets/Docs/Calendar/Drive, GitHub, LinkedIn (pasywnie), YouTube.
**Zainstaluje:** Telegram, Obsidian.
**Pomijamy:** WhatsApp i Messenger (brak darmowej, regulaminowej integracji w n8n).
**Excel online:** opcjonalnie, dodatek na końcu.
**NocoDB:** w module self-host.

## Styl uczenia się

- **Priorytet 1:** dialog mentor-uczeń (live-mentoring).
- **Priorytet 2:** tekst krok po kroku + diagramy (Mermaid).
- **Bonus:** cheat sheety / podsumowania po module.
- **Bez wideo** (chyba że link do polskojęzycznego YT).
- **Język:** polski. Angielski tylko podstawowy → terminologia tłumaczona kontekstowo.

## Motywacja i ocena

- **Motywacja zewnętrzna:** niepotrzebna.
- **Portfolio:** GitHub, **tryb mieszany** (publiczne showcase + prywatne notatki).
- **Bez certyfikatu, bez quizów obowiązkowych.** Postęp śledzony w `POSTĘP.md`.

## Wybrane domeny tematyczne

1. **Produktywność osobista (A)** — maile, kalendarz, notatki, przypomnienia.
2. **Praca analityka IT (B)** — generowanie szkiców UC, diagramów aktywności, opisów GUI z notatek. **Wyłącznie na danych syntetycznych. Wytworzone narzędzia używane poza pracą lub jako szablony / cheat-sheety.**
3. **Agenci AI (F)** — bot Telegram research-assistant, agent ogarniający Gmail, autonomiczne workflow z pamięcią.

## Format projektu końcowego

- **Wybór: D — Hybryda.**
- 3 mini-projekty (po jednym w domenie A/B/F).
- Meta-projekt integracyjny łączący je w jeden ekosystem (np. wspólna baza w Obsidian + jednolity feed powiadomień Telegram).

## Architektura mentora — handoff Opus → Sonnet

- **Etap projektowania kursu:** Opus (ten plan, syllabus, materiały).
- **Etap nauki na żywo:** Sonnet (codzienna praca, lekcje, debug).
- **Eskalacja Sonnet → Opus:** zdefiniowana w `MENTOR_SONNET.md` (przeprojektowanie modułu, dodanie nowego, problem wykraczający poza zakres).

## Granice i zasady

- ❌ **Dane służbowe** nie wychodzą poza laptop służbowy.
- ❌ Automatyzacje DeepSeek/n8n **nie są używane w godzinach pracy ani na sprzęcie służbowym**.
- ✅ Wszystkie ćwiczenia z domeny B operują na **danych syntetycznych** (fikcyjne projekty, notatki, klienci).
- ✅ Wytworzone narzędzia mogą służyć jako **biblioteka szablonów**, **trening osobisty** lub **portfolio** — pod warunkiem, że nie naruszają regulaminu pracodawcy.
