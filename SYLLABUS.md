# Syllabus — Kurs Automatyzacji od Zera do Milionera

**Profil ucznia:** [`PROFIL_UCZNIA.md`](./PROFIL_UCZNIA.md) · **Postęp:** [`POSTĘP.md`](./POSTĘP.md)

---

## Parametry kursu

| Parametr | Wartość |
|---|---|
| Liczba modułów | 9 (M0–M9, gdzie M0 to przygotowanie środowiska) |
| Liczba lekcji (orient.) | ~50 |
| Czas lekcji | 45–90 min |
| Czas całości | ~50–65 godzin |
| Tempo (15–20 h/tydz) | ~5–8 tygodni, organiczne |
| Stack | n8n lokalnie (Node.js, npm) → n8n self-host (Docker, T630) |
| LLM | DeepSeek (`deepseek-chat`) jako główny |
| Sprzęt | Windows + HP T630 (od M8) |
| Język materiałów | polski |

## Wątki przekrojowe (w każdym module)

- 🧭 **Tryb architekta z Claude/Sonnet** — sekcja „co robi AI / co decydujesz Ty”.
- 📐 **Diagram-first** — każda lekcja zaczyna się od Mermaid/ASCII.
- 💰 **Świadomość kosztów** — token tracking, mini-budżet zużycia.
- 🔒 **Higiena danych** — separacja danych prywatnych / służbowych / syntetycznych.
- 🃏 **Cheat sheet** — jednostronicowa ściąga po każdym module.

## Format pojedynczej lekcji

1. **Cel + diagram** (1 min)
2. **Koncepcja** — nowe pojęcia (3–7 min czytania)
3. **Czego uczysz się JAKO ARCHITEKT** — 3–5 punktów: jaką umiejętność delegacji/recenzji wynosisz z tej lekcji (nie „kliknąć X”, tylko „rozpoznać że to wymaga X i ocenić wynik”).
4. **Tryb architekta = ścieżka domyślna** — gotowy prompt do Claude (lub artefakt do wygenerowania), który wykonuje konfigurację za Ciebie. Twoja rola: **przeczytać, ocenić wg kryteriów, zatwierdzić lub poprosić o poprawkę**. Każda lekcja dorzuca 1–2 prompty do `04-architekt-z-claude/biblioteka/`.
5. **Tryb manualny** *(opcjonalny fallback)* — klasyczny krok-po-kroku. Robisz raz, żeby zobaczyć jak to wygląda od środka i nie być ślepym recenzentem. Pomijasz, jeśli już rozumiesz mechanikę.
6. **Checkpoint architekta** — 3 pytania koncepcyjne + 1 mikro-zadanie **delegacyjne** („napisz prompt, który skłoni Claude'a do X spełniającego kryteria A/B/C, zrecenzuj wynik wg checklisty”).
7. **Cheat box** — 3–5 kluczowych pojęć.

> **Filozofia kursu (powtórka z `PROFIL_UCZNIA.md`):** celem jest tworzenie automatyzacji **w partnerstwie z Claude jako wykonawcą**, a nie ręczne klikanie n8n. Manualne wykonanie pojawia się tylko tam, gdzie jest niezbędne (instalacja, rejestracja konta, klik w UI zewnętrznych narzędzi typu BotFather) lub jako jednorazowa demonstracja, żebyś wiedział co recenzujesz.

---

## Mapa modułów

### M0 · Przygotowanie środowiska *(4 lekcje, ~4 h)*
**Cel:** działający stack od zera. Po tym module masz: zainstalowany n8n Desktop, klucz DeepSeek w n8n, repo na GitHub z prawidłową strukturą, działający bot Telegram, i pierwszy workflow „Hello World”.

- **L0.1** — Instalacja Node.js + n8n + pierwsza orientacja w UI (`http://localhost:5678`).
- **L0.2** — DeepSeek: założenie konta, generowanie klucza API, doładowanie, świadomość kosztów.
- **L0.3** — Telegram: instalacja, założenie bota przez `@BotFather`, pierwszy chat-id.
- **L0.4** — Repo `kurs-automatyzacji` na GitHub: struktura katalogów, `.gitignore`, pierwszy commit. „Hello workflow”: HTTP GET → Telegram. **Checkpoint M0.**

**Mini-efekt:** workflow, który klikasz „Execute” i dostajesz wiadomość na Telegrama.

---

### M1 · Fundamenty automatyzacji — myślenie procesowe *(5 lekcji, ~5 h)*
**Cel:** most między Twoim światem (UML/EA) a światem n8n. Po module rozumiesz, czym jest trigger/akcja/dane/flow, i potrafisz narysować dowolny proces jako szkic workflow ZANIM otworzysz n8n.

- **L1.1** — Czym jest automatyzacja: definicja, granice, kiedy ma sens, kiedy nie.
- **L1.2** — Trigger / akcja / przepływ danych — analogia do diagramu aktywności.
- **L1.3** — Idempotencja, niezawodność, granice odpowiedzialności (co robi automatyzacja, co człowiek).
- **L1.4** — Anty-wzorce: kiedy NIE automatyzować, koszty utrzymania, „automation debt”.
- **L1.5** — **Ćwiczenie:** mapa procesów własnych — narysuj 3 codzienne czynności jako diagramy aktywności + zaproponuj automatyzacje. **Checkpoint M1.**

**Mini-efekt:** plik `01-fundamenty/moja-mapa-procesow.md` z 3 diagramami Mermaid + komentarzami.

---

### M2 · Wokabular n8n — nodes, dane, ekspresje *(6 lekcji, ~7 h)*
**Cel:** opanowanie kluczowych nodów n8n na poziomie roboczym. Po module rozumiesz, jak płyną dane między nodami, czym jest „item”, i potrafisz przeczytać dowolny prosty workflow.

- **L2.1** — Anatomia workflow: trigger, nodes, połączenia, sekwencja vs równoległość.
- **L2.2** — Model danych w n8n: items, JSON, struktura `[{...}, {...}]`.
- **L2.3** — Nodes operacyjne: HTTP Request, Set, IF, Switch.
- **L2.4** — Nodes integracyjne: Webhook (incoming), Cron (Schedule Trigger).
- **L2.5** — Składnia ekspresji: `{{ $json.field }}`, `{{ $node["X"].json.y }}`, podstawowe transformacje.
- **L2.6** — **Mini-projekt rozgrzewkowy:** workflow ściągający dane z publicznego API (np. pogoda) → transformacja → Telegram. **Checkpoint M2.**

**Mini-efekt:** 3 workflow ćwiczeniowe (transformacje danych z publicznych API).

---

### M3 · DeepSeek w n8n — LLM jako node *(5 lekcji, ~6 h)*
**Cel:** integracja DeepSeek przez generic HTTP node. Po module wiesz, jak skonfigurować dowolne LLM API w n8n, jak pisać prompty zwracające JSON, jak monitorować koszty.

- **L3.1** — Dokumentacja DeepSeek API: endpoint, format żądania, format odpowiedzi (analogia do OpenAI).
- **L3.2** — HTTP node + DeepSeek: nagłówki, body, credentials, parsing odpowiedzi.
- **L3.3** — System prompt vs user prompt; temperatura, max_tokens; deterministyczne vs kreatywne generowanie.
- **L3.4** — Structured output: prompty zwracające JSON, walidacja, parsing w n8n.
- **L3.5** — **Mini-projekt:** kategoryzator tekstu (input → DeepSeek → JSON z kategorią + uzasadnieniem → Sheets) + dashboard kosztów. **Checkpoint M3.**

**Mini-efekt:** działający kategoryzator + arkusz kosztów z licznikiem zużytych tokenów.

---

### M4 · Praca z Claude jako współ-architekt *(4 lekcje, ~4 h)* 🧭
**Cel kluczowy dla Twojej filozofii.** Po module umiesz: napisać prompt do Claude/Sonneta generujący wartościowy workflow JSON, przeczytać i ocenić wynik, iteracyjnie poprawiać, zdecydować kiedy eskalować problem do Opusa.

- **L4.1** — Anatomia dobrego prompta do generowania workflow n8n: kontekst, ograniczenia, format wyjścia, kryteria akceptacji.
- **L4.2** — Code review JSON-a workflow: checklist (triggery, error handling, idempotencja, koszty, dane wrażliwe).
- **L4.3** — Iteracyjne poprawki: jak komunikować błędy Claude'owi, kiedy poprawiać manualnie, kiedy poprosić o pełny rewrite.
- **L4.4** — Protokół eskalacji Sonnet → Opus: kiedy mała sesja nie wystarczy. **Checkpoint M4 + Decision Point.**

**Mini-efekt:** **biblioteka 10 reużywalnych meta-promptów** + checklist code-review w `biblioteka/prompty/code-review-workflow.md`.

**Decision Point:** ocena, czy filozofia „delegacja + ocena” faktycznie pasuje. Jeśli nie — modyfikujemy plan dalszych modułów.

---

### M5 · Mini-projekt #1: Personal Research Assistant *(domena A) — 6 lekcji, ~8 h* 🅰️
**Cel:** pełny, działający produkt. Codzienny briefing branżowy z RSS-ów + DeepSeek + dostarczenie na Telegrama + archiwum w Obsidianie.

- **L5.1** — Wybór źródeł RSS (analiza branży automatyzacji + analityki IT). RSS w n8n.
- **L5.2** — Schedule Trigger (cron). Strategia agregacji: co, kiedy, jak filtrować duplikaty.
- **L5.3** — DeepSeek streszcza: prompt zwracający 3-zdaniowe streszczenia + kategorię + ocenę istotności (1–5).
- **L5.4** — Filtrowanie po istotności + formatowanie do MarkDown.
- **L5.5** — Dostarczenie: Telegram (briefing) + zapis do Obsidian Vault (folder `daily-briefing/YYYY-MM-DD.md`).
- **L5.6** — Error handling, retry, monitoring zużycia tokenów. **Checkpoint M5 + commit do publicznej części repo.**

**Mini-efekt:** **agent dziennego briefingu** działający 24/7 (na razie z poziomu n8n Desktop, później migracja do T630).

---

### M6 · Mini-projekt #2: Generator szkiców UC *(domena B, dane syntetyczne) — 6 lekcji, ~8 h* 🅱️
**Cel:** workflow zamieniający fikcyjną notatkę ze spotkania w pełny szkic Use Case + diagram aktywności (Mermaid) + opis GUI. **Sekcja: legalne wykorzystanie narzędzia w pracy etatowej.**

- **L6.1** — Specyfika domeny: format UC w EA, struktura opisu GUI, konwencje. Generujemy 5 fikcyjnych notatek-przypadków jako dane treningowe.
- **L6.2** — Architektura workflow: notatka → ekstrakcja aktorów/celów → szablon UC → diagram aktywności → opis GUI.
- **L6.3** — Multi-step prompting: jeden prompt dla aktorów, drugi dla scenariusza, trzeci dla GUI. Łańcuchowanie w n8n.
- **L6.4** — Wyjście: Google Docs (UC) + Mermaid (diagram) + szablon GUI w Markdown.
- **L6.5** — **Sekcja regulaminowa:** jak legalnie wykorzystać narzędzie w pracy. Generowanie biblioteki 30 wzorców UC do druku/cheat-sheetu.
- **L6.6** — Error handling + walidacja struktury wyjścia. **Checkpoint M6.**

**Mini-efekt:** **generator szablonów UC** + biblioteka 30 wzorców jako PDF/Markdown — gotowa do druku i wniesienia do pracy jako prywatna referencja.

---

### M7 · Mini-projekt #3: Inbox Agent *(domena F) — 7 lekcji, ~10 h* 🤖
**Cel:** półautonomiczny agent monitorujący osobistą skrzynkę Gmail. Z mechanizmem human-in-the-loop — Ty zatwierdzasz akcje przez Telegram zanim agent je wykona.

- **L7.1** — Architektura agenta: pętla obserwacja → decyzja → akcja → log. Różnica „workflow” vs „agent”.
- **L7.2** — Gmail w n8n: OAuth, polling vs push (label-based filtering).
- **L7.3** — DeepSeek decyduje: prompt z 4 kategoriami akcji (zignoruj / odpowiedz szablonem / oflaguj do przeglądu / przekaż dalej) + structured output JSON.
- **L7.4** — Human-in-the-loop: Telegram potwierdza → workflow czeka na webhook (callback button) → wykonuje akcję.
- **L7.5** — Pamięć agenta: log decyzji do Sheets, lookup historycznych decyzji w nowych przypadkach (prosty „kontekst pamięciowy”).
- **L7.6** — Bezpieczniki: rate limit, lista nadawców „nigdy nie ruszaj”, maksymalna liczba akcji/dzień.
- **L7.7** — Testowanie + tryb dry-run. **Checkpoint M7.**

**Mini-efekt:** **agent maila z bezpiecznikiem człowieka.** Twój pierwszy autonomiczny system.

---

### M8 · Self-host na T630 — n8n produkcyjnie *(5 lekcji, ~6 h)*
**Cel:** migracja z n8n Desktop do home-server'a. Po module 3 mini-projekty działają 24/7 na T630 bez Twojego komputera.

- **L8.1** — Wprowadzenie do Dockera dla nie-developera. Obraz, kontener, volume — analogie z UML.
- **L8.2** — Instalacja Linuxa (Debian) na T630, podstawowy hardening. Docker Compose.
- **L8.3** — n8n self-host: Docker Compose, Postgres jako baza, persistent volume, backupy.
- **L8.4** — NocoDB (baza danych z UI) + Caddy (reverse proxy) + Cloudflare Tunnel (publiczne webhooki bez otwierania portów).
- **L8.5** — Migracja workflow z Desktop → produkcja. Re-credentials. Monitoring (Uptime Kuma). **Checkpoint M8.**

**Mini-efekt:** **domowy serwer 24/7** hostujący 3 mini-projekty + dashboard monitoringu.

---

### M9 · Meta-projekt: Ekosystem + handoff do Sonneta *(5 lekcji, ~6 h)*
**Cel:** sklejenie 3 mini-projektów w spójny ekosystem + finalizacja portfolio + przygotowanie się do dalszej nauki z Sonnetem.

- **L9.1** — Architektura ekosystemu: wspólna baza wiedzy (NocoDB lub Obsidian Vault), jednolity feed powiadomień, dashboard.
- **L9.2** — Integracja: research-assistant zasila bazę, inbox-agent czyta z bazy reguły, generator UC publikuje do bazy szablonów.
- **L9.3** — Dashboard (NocoDB lub prosty UI w n8n) — widok 360° na ekosystem.
- **L9.4** — Finalizacja portfolio na GitHub: README, opisy projektów, screenshoty, link na LinkedIn.
- **L9.5** — **Plik `MENTOR_SONNET.md`** — protokół dla Sonneta na dalszą naukę: co umiesz, co możesz robić solo, kiedy eskalować do Opusa. **Checkpoint końcowy + retrospekcja.**

**Mini-efekt:** **kompletny ekosystem + portfolio + protokół dla Sonneta.** Punkt startowy do samodzielnej pracy.

---

## Co dostarczamy w Etapie 5 (produkcja materiałów)

- ✅ Pełna lekcja demonstracyjna (M0.4 lub M3.5).
- ✅ Gotowy plik JSON workflow (do importu do n8n).
- ✅ 10 reużywalnych promptów DeepSeek w `biblioteka/prompty/`.
- ✅ 5 checkpointów (po jednym z M1, M2, M3, M5, M7).
- ✅ Cheat sheety dla M2, M3, M4.
- ✅ `MENTOR_SONNET.md` — prompt + protokół eskalacji.

## Plik z protokołem mentora-Sonneta

Powstanie pod koniec kursu (`MENTOR_SONNET.md`) i zawiera:
- Skrót profilu ucznia.
- Listę umiejętności na koniec kursu.
- Reguły prowadzenia lekcji w trybie nauczyciela (oceniaj, nie wykładaj).
- **Lista sytuacji wymagających eskalacji do Opusa.**
- Gotowy prompt do wklejenia na początku każdej sesji z Sonnetem.
