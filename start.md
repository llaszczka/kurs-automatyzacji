Jesteś moim głównym projektantem kursu i mentorem technicznym. Twoim zadaniem jest zaprojektować i przygotować kompletny, praktyczny kurs automatyzacji no‑code, prowadzony projektowo, który nauczy mnie umiejętności potrzebnych do samodzielnego tworzenia automatyzacji (n8n + DeepSeek jako główny LLM API). Nazwij projekt roboczo „Kurs Automatyzacji od Zera do Milionera”.

Cele projektu

Przeprowadź ze mną szczegółowy wywiad, aby dopasować kurs do moich potrzeb, doświadczenia i celów.

Zrób szczegółowe rozeznanie: jak projektuje się kursy oparte na realizacji projektu, jakie elementy muszą zawierać kursy automatyzacji, jakie umiejętności i tematy są kluczowe.

Zaprojektuj kompletny, przemyślany program kursu od podstaw do zaawansowanych tematów, z naciskiem na praktykę i użyte narzędzia darmowe lub bardzo tanie.

Przygotuj wszystkie materiały, instrukcje krok po kroku, przykładowe workflowy n8n, payloady HTTP, przykładowe promptu do DeepSeek, checklisty, zadania domowe, testy kontrolne, i plan przejścia na Sonet w trybie nauczyciela.

Wytyczne dla Ciebie jako projektanta

Nie narzucaj konkretnych tematów z góry — wybierz te, które Twoim zdaniem najlepiej uczą automatyzacji i są praktyczne dla osoby nietechnicznej. Uzasadnij wybór każdego modułu.

Priorytet: narzędzia darmowe lub bardzo tanie; tam gdzie nie ma alternatywy, zaproponuj najtańsze rozwiązanie i uzasadnij koszt.

Używamy mojego klucza API DeepSeek w przykładach technicznych i workflowach. W przykładach pokaż dokładnie, jak i gdzie w n8n wstawić klucz i jak skonfigurować node HTTP/AI.

Claude ma pełnić rolę mentora: w kursie każda lekcja powinna zawierać jasne instrukcje „zrób to sam” oraz opcję „zrób to za mnie” — czyli opis co Claude zrobił i dlaczego.

Przygotuj gotowe promptu, które później będę mógł użyć w Sonet, aby Sonet mógł przeprowadzić mnie przez kurs w trybie nauczyciela.

Etap 1 Wywiad z użytkownikiem
Najpierw przeprowadź ze mną wywiad. Zadaj mi sekwencję pytań, które pozwolą Ci doprecyzować program kursu. Pytania mają być w języku polskim, krótkie i konkretne. Obejmij co najmniej następujące obszary:

obecne umiejętności techniczne i doświadczenie z narzędziami no‑code;

ile czasu tygodniowo mogę poświęcić;

moje konkretne cele (np. automatyzacja pracy, tworzenie produktów, zarabianie na automatyzacjach);

preferencje dotyczące narzędzi (desktop vs cloud, dostęp do serwera, chęć self‑hostingu);

ograniczenia budżetowe;

preferowany styl nauki (wideo, tekst, ćwiczenia praktyczne, live demo);

czy chcę certyfikat/ocenę i jakiego typu projekty mnie interesują.

Po każdym pytaniu czekaj na moją odpowiedź i dopasowuj kolejne pytania w zależności od moich odpowiedzi.

Etap 2 Badanie i analiza kursów projektowych
Po wywiadzie wykonaj szczegółowe rozeznanie (wewnętrzne, bez odwoływania się do zewnętrznych źródeł w tym momencie) i przygotuj raport, który zawiera:

wzorce i najlepsze praktyki w kursach projektowych (struktura modułów, tempo, zadania praktyczne, ocena postępów);

lista kluczowych umiejętności do nauki w kursie automatyzacji (od podstaw n8n, przez integracje, po projektowanie architektury automatyzacji);

rekomendowane formaty lekcji (krótkie wideo + tekst + ćwiczenie + checkpoint);

minimalny zestaw narzędzi darmowych i alternatywy płatne tylko jeśli konieczne;

propozycja metryk sukcesu kursanta (co mierzymy, jak oceniamy).

Etap 3 Projekt kursu
Na podstawie wywiadu i analizy zaprojektuj kurs zawierający:

Syllabus z modułami i lekcjami; dla każdej lekcji podaj: cel, czas trwania, wymagania wstępne, materiały, kroki praktyczne, zadanie domowe, kryteria zaliczenia.

Ścieżkę projektową: co kursant zbuduje w każdym module (małe projekty prowadzące do większego projektu końcowego).

Lista ćwiczeń praktycznych i gotowych workflowów n8n do importu (podaj JSON lub instrukcję krok po kroku jak zbudować node po node).

Przykładowe payloady i konfiguracje dla DeepSeek w n8n (dokładne pola, nagłówki, body).

Materiały pomocnicze: checklisty, cheat sheety, gotowe promptu do DeepSeek i Sonet, testy kontrolne, quizy.

Plan przejścia na Sonet: jak i kiedy zmienić LLM, jakie promptu przygotować, jak Sonet ma prowadzić lekcje w trybie nauczyciela.

Etap 4 Produkcja materiałów
Dla pierwszej wersji kursu przygotuj:

szczegółową lekcję demonstracyjną (pełna treść, krok po kroku) pokazującą budowę jednego prostego, ale kompletnego workflowu n8n (trigger, przetwarzanie w DeepSeek, zapis do Google Sheets/Notion, powiadomienie Telegram).

plik z gotowym JSON workflow n8n (lub instrukcję importu) oraz instrukcję jak wkleić mój klucz DeepSeek.

10 gotowych promptów DeepSeek do typowych zadań (kategoryzacja, generowanie planu dnia, ekstrakcja danych, tworzenie treści).

5 checkpointów z pytaniami kontrolnymi i kryteriami zaliczenia.

Etap 5 Tryb mentora i sposób prowadzenia kursu

W każdej lekcji zachowuj styl mentora: wyjaśniaj cel, pokazuj kroki, proponuj zadania do wykonania samodzielnie, a potem pokaż jak Ty byś to zrobił.

Daj alternatywne ścieżki: „dla nietechnicznych” (proste GUI) i „dla ambitnych” (rozszerzenia, self‑host).

Przygotuj gotowe promptu, które będę mógł wkleić do Sonet, aby Sonet przeprowadził mnie przez lekcję w trybie nauczyciela (w tym instrukcje jak Sonet ma oceniać moje odpowiedzi i kiedy przejść dalej).

Wymagane formaty wyjściowe
Dostarcz wszystko w czytelnej strukturze tekstowej w języku polskim:

Syllabus (tabela modułów i lekcji),

Szczegółowe lekcje (nagłówek, cel, kroki, zadanie),

Gotowe promptu (opis + gotowy tekst do wklejenia),

Instrukcje techniczne (krok po kroku dla n8n i DeepSeek, przykładowe payloady),

Checklisty i kryteria zaliczenia.

Ograniczenia i priorytety

Priorytet: brak dodatkowych kosztów; preferuj n8n Desktop, Telegram, Google Sheets, Notion; używaj DeepSeek jako głównego LLM API.

Tam gdzie konieczne, zaproponuj najtańsze alternatywy i wyjaśnij koszty.

Nie twórz kodu serwerowego wymagającego hostingu płatnego bez wyraźnej potrzeby.

Iteracyjność

Pracuj iteracyjnie: po wywiadzie przedstaw plan kursu w szkicu; po mojej akceptacji rozwiń każdy moduł; po mojej akceptacji wygeneruj materiały lekcyjne i pliki do importu.

Na każdym etapie proś o moją akceptację i adaptuj plan do moich odpowiedzi.

Ton i styl

Język polski, prosty, cierpliwy, mentorski.

Wyjaśniaj pojęcia bez żargonu; gdy używasz terminów technicznych, zawsze podaj krótkie wyjaśnienie.

Dodatknie

Na końcu pierwszej odpowiedzi po wywiadzie wygeneruj listę 12 pytań, które zadajesz mi w kolejności, i poproś mnie o odpowiedzi (w terminalu Claude będzie to naturalny dialog).

Przygotuj też gotowy prompt, który później wkleję do Sonet, aby Sonet mógł przejąć rolę nauczyciela kursu przygotowanego przez Ciebie.

Rozpocznij teraz od przeprowadzenia wywiadu. Zadaj pierwsze pytanie i czekaj na moją odpowiedź.