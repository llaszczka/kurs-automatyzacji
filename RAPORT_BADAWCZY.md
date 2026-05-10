# Raport badawczy — projektowanie kursu automatyzacji no-code z LLM

> Wewnętrzne rozeznanie wykonane na potrzeby zaprojektowania **„Kursu Automatyzacji od Zera do Milionera”**. Bazuje na ogólnej wiedzy o pedagogice projektowej, dydaktyce no-code, oraz specyfice n8n + DeepSeek. **Nie jest to przegląd literatury** — to dokument projektowy, na którym oparta jest struktura kursu.

---

## 1. Wzorce pedagogiczne — jak projektuje się dobre kursy projektowe

### 1.1 Project-Based Learning (PBL) — fundament

**Zasada:** każdy moduł = mały projekt, każdy projekt = klocek do projektu końcowego.

**Dlaczego działa:**
- Uczeń od pierwszego dnia widzi sens („buduję coś, co działa”), a nie tylko teorię.
- Trudność rośnie naturalnie, bo każdy projekt ma realne ograniczenia.
- Portfolio powstaje przy okazji nauki, nie po.

**Anty-wzorzec:** „przerobimy najpierw 20 lekcji teorii, a potem zbudujemy projekt”. To zabija motywację u 80% uczniów. Teoria sucha bez zastosowania znika z głowy w 48h.

**Konsekwencja dla naszego kursu:** **już w M0** budujemy „Hello workflow”, w M2 mini-workflow, w M3 mini-projekt, a M5–M7 to trzy pełne projekty wykorzystywane potem na żywo.

### 1.2 Spiral curriculum — powtórki w nowym kontekście

**Zasada:** kluczowe pojęcia wracają **3–4 razy** w trakcie kursu, za każdym razem na głębszym poziomie.

W naszym kursie kluczowe pojęcia, które będą się spiralnie powtarzać:
- **Trigger / akcja / dane** — M1 (definicja) → M2 (implementacja) → M5 (zastosowanie) → M7 (zaawansowane: agent z pamięcią).
- **Prompt engineering** — M3 (podstawy) → M4 (meta-prompty do Claude) → M5–M7 (specjalistyczne).
- **Error handling** — M2 (IF), M5 (retry), M7 (bezpieczniki agenta), M8 (alerting).
- **Koszty** — M3 (świadomość), M5 (monitoring), M9 (optymalizacja).

**Anty-wzorzec:** „omówiliśmy temat X w lekcji 5, więc nie wracajmy do niego”. Po 3 tygodniach nikt nie pamięta szczegółów.

### 1.3 Złoty stosunek lekcji 30/50/20

**Pomiar:** w skutecznych lekcjach projektowych typowy budżet czasu to:
- **~30%** koncepcja (wyjaśnienie nowych pojęć).
- **~50%** praktyka (krok po kroku, własne ręce).
- **~20%** refleksja / checkpoint / „co to znaczy”.

**Najczęstszy błąd kursów internetowych:** 80% wykładu, 20% praktyki, 0% refleksji. Wiedza jest ulotna, bo nie ma momentu utrwalenia.

**Konsekwencja dla naszego kursu:** każda lekcja ma 6 sekcji (cel, koncepcja, tryb architekta, hands-on, checkpoint, cheat box) — refleksja jest **strukturalnym elementem każdej lekcji**, nie dodatkiem.

### 1.4 Decision Point w połowie

**Zasada:** w połowie kursu (po ~50% materiału) uczeń wybiera **kierunek personalizacji** dalszej nauki.

**Dlaczego działa:**
- Personalizacja podwaja motywację — z „uczę się ogólnie” na „buduję coś dla siebie”.
- Po połowie uczeń ma już wystarczającą wiedzę, żeby świadomie wybrać.
- Eliminuje frustrację typu „kurs idzie nie tam, gdzie chcę”.

**Konsekwencja dla naszego kursu:** Decision Point po M4. Ocena, czy filozofia „delegacja + ocena” pasuje, oraz wybór akcentów w M5–M7.

### 1.5 Cheat sheet po module — najlepiej zapamiętywany element

**Obserwacja praktyczna:** uczniowie po roku od kursu rzadko pamiętają lekcje, ale **wracają do cheat sheetów**. Cheat sheet to artefakt o najdłuższym życiu pożyteczności.

**Format optymalny:**
- Jedna strona A4 (czytelność na ekranie i wydruk).
- 5–10 kluczowych pojęć z definicją w 1 zdaniu.
- 3–5 fragmentów kodu / promptów do skopiowania.
- 1–2 diagramy przepływu.

**Konsekwencja dla naszego kursu:** każdy moduł kończy cheat sheet w `biblioteka/cheat-sheety/`.

---

## 2. Kluczowe umiejętności w automatyzacji no-code z LLM

Lista zhierarchizowana — od fundamentu do zaawansowanego. Pokrywa się ze strukturą modułów.

### 2.1 Myślenie procesowe (M1)

**Czym jest:** umiejętność rozłożenia dowolnego zadania na: trigger (co uruchamia), akcje (co się dzieje), dane (co przepływa), warunki (kiedy decyzje), wyjścia (gdzie ląduje wynik).

**Dla Twojego profilu:** to umiesz z UML/EA. **Diagram aktywności = workflow w skali 1:1.** Brakuje tylko mapowania pojęć: aktor → trigger, akcja → node, decyzja → IF, baza danych → Sheets/NocoDB.

**Najczęstszy błąd początkujących:** myśląc o automatyzacji, opisują „co chcę zrobić”, nie „jak to płynie krok po kroku”. To pierwsza rzecz do oduczenia.

### 2.2 Wokabular n8n — nodes, dane, ekspresje (M2)

**Minimum operacyjne (top 8 nodów):**
1. **HTTP Request** — uniwersalny, dostęp do dowolnego API.
2. **Webhook** — odbieranie danych z zewnątrz.
3. **Schedule Trigger (Cron)** — uruchamianie cykliczne.
4. **IF / Switch** — logika warunkowa.
5. **Set** — modyfikacja danych w przepływie.
6. **Function (Code)** — operacje, których nie da inny node.
7. **Merge** — łączenie strumieni danych.
8. **Loop / Split In Batches** — iteracja.

**Model danych — kluczowe pojęcie:** każdy node przetwarza **listę itemów** (`[{}, {}, {}]`). Często jest to lista 1-elementowa, ale fundamentalnie n8n iteruje. Niezrozumienie tego = 80% bugów początkujących.

**Składnia ekspresji:** `{{ $json.field }}` to wystarczy w 90% przypadków. Pełna składnia (`$node["Name"].json.x`, `$item(0)`) — w razie potrzeby.

### 2.3 Integracje przez HTTP — uniwersalny klucz (M2/M3)

**Dlaczego ważne:** n8n ma 400+ dedykowanych nodów dla popularnych usług, ale **prędzej czy później trafisz na API bez dedykowanego noda**. Wtedy `HTTP Request` ratuje.

**Klucz:** umieć przeczytać dokumentację API i zmapować na pola `HTTP Request`:
- Metoda (GET / POST / PUT / DELETE).
- URL + path params.
- Query params.
- Headers (zwłaszcza `Authorization: Bearer …`, `Content-Type: application/json`).
- Body (JSON / form / multipart).

**To dokładnie ta sama umiejętność, którą Ty znasz z opisów REST API w specyfikacjach.** Mocna strona Twojego profilu.

### 2.4 Prompt engineering pod automatyzację (M3, M4, M5–M7)

**Różnica vs prompt do chatu:** w chatcie liczy się jakość konwersacji. **W automatyzacji liczy się determinizm i format wyjścia.**

**Kanony promptu pod automatyzację:**
1. **System prompt + user prompt rozdzielone.** System ustawia rolę, format, ograniczenia. User dostarcza konkretną instancję.
2. **Wymagaj structured output (JSON).** Zawsze. Inaczej parsowanie w n8n jest piekłem.
3. **Określ schema wyjścia.** Np. `{"category": "...", "confidence": 0.0-1.0, "reasoning": "..."}`.
4. **Daj 1-2 przykłady (few-shot).** Zwiększa stabilność wyjścia o 30-50%.
5. **Niska temperatura** (0.0–0.3) dla deterministycznych zadań.
6. **Zdefiniuj fallback.** Co jeśli model zwróci nieprawidłowy JSON? Kto łapie błąd?

### 2.5 Cost & rate limit awareness (cały kurs, mocny akcent w M3, M9)

**Dlaczego ważne:** automatyzacja, która kosztuje 50 USD/mc, jest gorsza niż brak automatyzacji.

**Klucz:** od pierwszego dnia logujemy zużycie tokenów. DeepSeek udostępnia w odpowiedzi `usage.total_tokens`. Wpisujemy do Sheets, sumujemy, mnożymy przez cennik. Dashboard kosztów = element kursu od M3.

**Cennik DeepSeek (`deepseek-chat`, stan 2026):**
- Wejście: ~$0.27 / mln tokenów (cache miss).
- Wyjście: ~$1.10 / mln tokenów.
- 1 typowe wywołanie kursowe (~500 tokenów wejścia + 200 wyjścia) ≈ **$0.0004** = ~0.0016 zł.
- 2 USD = ~5000 wywołań ćwiczeniowych. Bardzo dużo.

### 2.6 Error handling — produkcyjny rdzeń (M2, M5–M9)

**Reguła:** w produkcji **80% workflow to obsługa wyjątków.** W kursie trenujemy to od M2.

**Wzorce:**
- **IF jako early-return** — sprawdzamy warunek, wychodzimy wcześniej.
- **Error trigger** (n8n natywne) — łapie wyjątek z całego workflow.
- **Retry z backoff** — w HTTP node ustawiamy retry.
- **Dead letter queue** — workflow co nie udał się logujemy do Sheets dla manualnego przeglądu.
- **Alerting** — Telegram dostaje powiadomienie o błędzie.

### 2.7 State & memory (M5, M7)

**Hierarchia złożoności:**
1. **Bezstanowy workflow** — każde uruchomienie zaczyna od zera. Najprostszy, najbezpieczniejszy.
2. **Static Data** — n8n ma wbudowany prosty store na poziomie workflow. Dobry na proste liczniki, deduplikację.
3. **Zewnętrzna baza** (Sheets / NocoDB) — pełna pamięć między uruchomieniami.
4. **Vector store** (np. Qdrant) — pamięć semantyczna dla agentów AI. **Poza zakresem tego kursu**, sygnalizujemy.

### 2.8 Współpraca z AI przy budowie workflow (M4 + przekrojowo)

**Twoja kluczowa umiejętność.** Po module 4 powinieneś umieć:
1. Napisać prompt do Claude/Sonneta, który zwraca **pełny, importowalny JSON workflow n8n**.
2. Przeczytać ten JSON i zidentyfikować problemy (zła pętla, brak error handlingu, leaky credentials).
3. Iteracyjnie poprawiać przez dialog (a nie ręcznie edytować JSON, jeśli można uniknąć).
4. Wiedzieć, kiedy poprosić o full-rewrite zamiast łatać.

### 2.9 Bezpieczeństwo i higiena danych (cały kurs, mocny akcent w M6, M8)

**Reguły kursu:**
- **Klucze w Credentials Manager n8n**, nigdy w Set node ani w expressions.
- **Nigdy nie commituj plików z kluczami** do GitHub. `.gitignore` od pierwszej lekcji.
- **Separacja środowisk:** Desktop (eksperymenty) vs T630 (produkcja).
- **Higiena danych:** w domenie B (praca analityka) **wyłącznie dane syntetyczne**, nigdy prawdziwe materiały służbowe.

---

## 3. Rekomendowane formaty lekcji

### 3.1 Wybrany format (6-sekcyjny, 45–90 min)

Wynika ze strukturalnej refleksji + Twoich preferencji (live-mentoring, tekst, diagramy, polski, bez wideo).

| Sekcja | Czas (typowa lekcja 60 min) | Cel |
|---|---|---|
| Cel + diagram | 3–5 min | Zakotwiczenie wizualne, kontrakt na lekcję |
| Koncepcja | 10–15 min | Nowe pojęcia, analogie, definicje |
| Tryb architekta | 10–15 min | Co robi Claude, jakie decyzje Ty podejmujesz |
| Tryb hands-on (opcjonalny) | 15–25 min | Krok po kroku, gdy chcesz sam wyklikać |
| Checkpoint | 5–10 min | 3 pytania kontrolne + 1 mikro-zadanie |
| Cheat box | 2–3 min | 3–5 pojęć do zapamiętania |

### 3.2 Co wykluczone i dlaczego

- **Wideo z lektorem** — Claude w terminalu nie produkuje, a Ty preferujesz tekst + dialog.
- **Quiz wieloboiczny z odznakami** — niepotrzebny, masz wewnętrzną motywację.
- **Forum społecznościowe** — brak grupy, kurs 1:1.

### 3.3 Co opcjonalne

- **Linki do polskich filmów YT** — tam, gdzie istnieją wartościowe i polskojęzyczne. Sygnalizuję w lekcji jako bonus.

---

## 4. Minimalny zestaw narzędzi

### 4.1 Od początku (M0–M7)

| Narzędzie | Cel | Koszt |
|---|---|---|
| **n8n Desktop** | Środowisko workflow | 0 zł |
| **DeepSeek API** | LLM | ~5–20 zł na cały kurs |
| **Telegram (osobiste + bot)** | Powiadomienia, interakcje | 0 zł |
| **Gmail (osobisty)** | Triggery i akcje na mailach | 0 zł |
| **Google Sheets** | Logi, dashboardy, prosta baza | 0 zł |
| **Google Drive / Docs** | Pliki, generatory dokumentów | 0 zł |
| **Google Calendar** | Triggery wydarzeń | 0 zł |
| **GitHub** | Repo kursu, portfolio | 0 zł |
| **Obsidian** | Lokalna baza wiedzy | 0 zł |
| **Cron / Schedule Trigger** | Mechanizm w n8n | 0 zł |
| **RSS** | Źródła danych branżowych | 0 zł |

### 4.2 Od M8 (self-host)

| Narzędzie | Cel | Koszt |
|---|---|---|
| **HP T630 (używany)** | Home server | ~250 zł jednorazowo |
| **Debian Linux** | OS na T630 | 0 zł |
| **Docker Desktop / Docker** | Konteneryzacja | 0 zł |
| **n8n self-host** | Produkcyjna instancja | 0 zł |
| **NocoDB** | Baza danych z UI | 0 zł |
| **Caddy** | Reverse proxy + auto-HTTPS | 0 zł |
| **Cloudflare Tunnel** | Publiczne webhooki bez portów | 0 zł |
| **Uptime Kuma** | Monitoring | 0 zł |

### 4.3 Świadomie wykluczone

| Narzędzie | Powód wykluczenia |
|---|---|
| **WhatsApp** | Brak darmowej, regulaminowej integracji w n8n. Telegram = lepsza alternatywa. |
| **Messenger** | Tylko dla Facebook Pages, bezużyteczny do automatyzacji osobistej. |
| **Zapier / Make** | Płatne po przekroczeniu limitów, mniej kontroli niż n8n. Wzmianka informacyjna w M1. |
| **OpenAI API** | DeepSeek jest 10–20× tańszy przy porównywalnej jakości w naszych zastosowaniach. |
| **Vector store / Pinecone / Qdrant** | Poza zakresem (zaawansowani agenci to osobny kurs). Sygnalizujemy w M9 jako kierunek dalszej nauki. |

---

## 5. Metryki sukcesu kursanta

### 5.1 Mierzymy zachowaniami, nie testami

Klasyczne quizy nie odzwierciedlają biegłości w automatyzacji. Mierzymy **co uczeń potrafi zrobić**, nie co pamięta.

### 5.2 Pięć metryk

1. **Liczba ukończonych workflow** (cel: 8–12 w trakcie kursu).
2. **Czas: pomysł → działający workflow.** Mierzymy w L2.6 (rozgrzewka) i ponownie w L9.5 (retro). Oczekiwany spadek 5×.
3. **Stopień samodzielności w pracy z Claude.** Subiektywna ocena: czy potrafisz dostać wartościowy workflow w 1–2 promptach, czy potrzebujesz 10 iteracji. Self-rated 1–5 w M4 i M9.
4. **Jakość portfolio na GitHub.** Czytelność README, opisy projektów, struktura repo, screenshoty. Przegląd w M9.
5. **Self-assessment z Decision Point (M4).** Czy kurs idzie tam, gdzie powinien? Modyfikacja dalszych modułów na podstawie odpowiedzi.

### 5.3 Czego NIE mierzymy

- Liczby godzin spędzonych. Tempo organiczne, nie liczy się ile siedzisz, tylko co potrafisz.
- Wyniku quizu „końcowego”. Nie ma takiego.
- Szybkości przerabiania lekcji. Niektóre wymagają 30 min, inne 2 h. To OK.

---

## 6. Decyzje projektowe wynikające z raportu

| Decyzja | Konsekwencja |
|---|---|
| 6-sekcyjny format lekcji z obowiązkowym checkpointem | Każda lekcja ma utrwalenie, nie tylko wprowadzenie |
| Spiral curriculum dla 4 kluczowych pojęć | Trigger/akcja/dane, prompty, error handling, koszty wracają w każdym module |
| Decision Point po M4 | Personalizacja dalszych projektów |
| Cheat sheet po każdym module | Trwałe artefakty referencyjne |
| Tryb architekta jako wątek przekrojowy | Twoja filozofia uczenia się (architekt + AI) jest fundamentem, nie dodatkiem |
| HTTP Request jako klucz uniwersalny | Pierwszeństwo nad dedykowanymi nodami w nauce — bo daje zrozumienie |
| Dane syntetyczne w domenie B | Bezpieczeństwo regulaminowe, etyczne, prawne |
| DeepSeek przez generic HTTP, nie dedykowany node | Uczy mechaniki API; node dedykowany może w n8n nie być stabilny |
| Self-host na T630 dopiero od M8 | Najpierw wartość biznesowa (mini-projekty), potem infrastruktura |
| Pełen ekosystem w M9 | Sklejenie 3 mini-projektów w jeden, naucza integracji systemów |
