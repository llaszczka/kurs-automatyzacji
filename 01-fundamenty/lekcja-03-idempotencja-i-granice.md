# L1.3 · Idempotencja, niezawodność, granice odpowiedzialności

**Czas:** ~60 min · **Wymagania:** L1.1, L1.2 ukończone.

---

## 1. Cel + diagram

**Cel:** zrozumieć trzy pojęcia, których klasyczny diagram aktywności **NIE pokazuje**, a które determinują, czy automatyzacja przeżyje pierwszy tydzień produkcji: idempotencja, niezawodność, granice odpowiedzialności.

```mermaid
flowchart TB
    P[Twój workflow działa] --> X{Co się stanie<br/>w 4 sytuacjach?}
    X --> S1[Workflow uruchomi się 2× tym samym danymi<br/>= idempotencja]
    X --> S2[Trzeci krok padnie<br/>= niezawodność]
    X --> S3[Workflow podejmie decyzję,<br/>której nie powinien<br/>= granice odpowiedzialności]
    X --> S4[Workflow wyśle dane do złego miejsca<br/>= bezpieczeństwo]
    S1 --> R[Solidna automatyzacja]
    S2 --> R
    S3 --> R
    S4 --> R
```

---

## 2. Koncepcja

### 2.1 Idempotencja — co to znaczy

**Idempotencja** to właściwość, że **wielokrotne wykonanie operacji daje ten sam efekt co pojedyncze wykonanie**.

**Praktyczny test:** uruchom workflow 5 razy z tym samym wejściem. Czy wynik jest taki sam? Czy efekty uboczne (maile, wpisy do bazy, powiadomienia) są **takie same**, czy są **5×**?

| Operacja | Idempotentna? |
|---|---|
| `GET /uselessfact` (pobieranie) | Tak — pobranie nic nie zmienia. |
| `POST /telegram-message` (wysłanie) | **Nie** — 5× uruchomień = 5 wiadomości. |
| `INSERT INTO users` | Nie. 5 nowych wierszy. |
| `UPSERT INTO users WHERE email = X` | Tak. Albo wstawia, albo aktualizuje — zawsze jedna sytuacja końcowa. |
| `DELETE FROM users WHERE id = 5` | Tak — efekt końcowy taki sam, czy zrobisz 1× czy 5×. |

### 2.2 Dlaczego to ważne

n8n **może powtarzać operacje** w 4 sytuacjach:
1. **Retry po błędzie sieciowym** — częste, automatyczne.
2. **Manualny re-run** workflow.
3. **Webhook duplikat** (zewnętrzny system wysłał 2×).
4. **Pętla na liście, w której jeden item występuje wielokrotnie.**

Jeśli workflow **nie jest idempotentny**, każde z powyższych = błąd biznesowy. Wyobraź sobie: agent z M7 dostaje 2 maile od tego samego nadawcy → powinien odpowiedzieć raz, nie dwa razy.

### 2.3 Wzorce robienia operacji idempotentnymi

| Wzorzec | Opis | Przykład |
|---|---|---|
| **Klucz idempotencji** | Każda operacja niesie unikalny ID; system pomija duplikaty. | Stripe, Twilio mają `Idempotency-Key` header. |
| **Lookup przed akcją** | Sprawdź, czy efekt już istnieje, zanim go wytworzysz. | `IF (mail z tym ID jeszcze nie odpowiedziany) → odpowiedz`. |
| **UPSERT zamiast INSERT** | Atomowa operacja „wstaw lub zaktualizuj”. | Bazy danych, niektóre API. |
| **Stempel czasu / log** | Zapisuj co zrobiłeś; przed akcją sprawdzaj log. | Sheets z kolumną „processed_at”. |
| **Hash treści** | Generuj unikalny hash z danych; pomijaj jeśli widziany. | Deduplikacja RSS-ów (M5). |

### 2.4 Niezawodność — error handling jako rdzeń

**80% workflow w produkcji to obsługa wyjątków.**

Cztery klasy błędów w workflow:

| Klasa | Przykład | Strategia |
|---|---|---|
| **Tymczasowy** (transient) | API niedostępne, timeout, 503 | **Retry z backoff** (np. 3 próby, 1s/5s/30s). |
| **Walidacyjny** | Brak pola, zła struktura JSON | Loguj, pomijaj item, idź dalej. |
| **Autoryzacyjny** | 401 Unauthorized, expired token | **Stop workflow + alert** (klucz wymaga wymiany). |
| **Logiczny** | Stan systemu sprzeczny z założeniem | **Stop + manual review** (logujemy do dead letter queue). |

**Wzorzec architektoniczny do całego kursu:** każda automatyzacja produkcyjna ma **3 mechanizmy obronne**:
1. **Retry** (HTTP node ma wbudowane).
2. **Error trigger** lub **Continue On Fail** dla całego workflow.
3. **Alerting** (Telegram dostaje powiadomienie, że coś padło).

W M5–M7 zawsze będziemy te 3 mechanizmy włączać.

### 2.5 Granice odpowiedzialności — co automat może, czego nie może

To jest **najważniejszy test inżynierski Twojej dojrzałości jako architekta automatyzacji**.

#### Test 4 pytań:

Dla każdej decyzji w workflow zadaj sobie:

1. **Co najgorszego może się stać, jeśli automat zdecyduje źle?**
2. **Czy decyzję można cofnąć?**
3. **Ile to kosztuje pieniędzy / reputacji / zdrowia?**
4. **Czy ja, człowiek, powinienem być w pętli?**

Jeśli odpowiedź na 4 to **„tak”** — buduj **human-in-the-loop**: workflow przygotowuje, człowiek zatwierdza Telegramem (M7).

#### Wzorce decyzyjne wg ryzyka:

| Ryzyko | Schemat |
|---|---|
| **Zerowe** (czytanie, pobieranie) | Pełna autonomia — niech działa. |
| **Niskie** (wysłanie powiadomienia, log) | Pełna autonomia + monitoring. |
| **Średnie** (oznaczenie maila, dodanie do bazy) | Autonomia + log + bezpiecznik (max N akcji/dzień). |
| **Wysokie** (odpowiedź na maila, transakcja, usunięcie danych) | **Human-in-the-loop**. Workflow proponuje, człowiek zatwierdza. |
| **Krytyczne** (nieodwracalne, prawne) | **Nie automatyzuj**. Pozostaw człowiekowi z asystentem. |

#### Konkretne reguły dla naszego kursu:

- **Zawsze**: log każdej decyzji do Sheets/NocoDB, żeby Ty mogłeś przejrzeć po fakcie.
- **Zawsze**: max liczba akcji/godzinę. Nawet jeśli automat „chce” wysłać 1000 wiadomości — powinien się zatrzymać przy N.
- **Zawsze**: lista „nigdy nie ruszaj” (whitelist nadawców maili, kategorii itp.).
- **Czasem**: dry-run mode. Zanim workflow będzie wykonywać akcje, niech wypisze co BY zrobił.

---

## 3. Tryb architekta

**Co tu robi Claude:** to lekcja, w której najwięcej wyniesiesz z **dialogu o ryzyku**.

Prompt do refleksji:
```
Mam workflow [opis lub diagram].
Wypisz potencjalne tryby awarii i błędne scenariusze:
- Co jeśli ten sam wejściowy webhook przyjdzie 2×?
- Co jeśli HTTP request padnie?
- Co jeśli LLM zwróci nie-JSON?
- Co jeśli zewnętrzne API zmieni schema?
- Co jeśli automat się zapętli?

Dla każdego scenariusza zaproponuj zabezpieczenie.
```

**To jest test, który odróżnia początkujących od dojrzałych architektów.** Ucz się go zadawać — przy każdym workflow.

**Co decydujesz Ty:** które ryzyka akceptujesz świadomie (np. „akceptuję, że duplikat triggera wyśle 2 wiadomości — nic strasznego”) vs które wymagają zabezpieczenia (np. „nigdy 2× tego samego maila reklamacyjnego nie generujemy”).

---

## 4. Tryb hands-on

### Ćwiczenie A — Test idempotencji na własnym Hello World

Otwórz workflow „Hello World” z M0. **Uruchom go 5 razy z rzędu.** Co się dzieje?
- 5 wiadomości na Telegramie.
- Każda inna (bo API zwraca losowy fact).

**Wniosek:** Telegram „Send Message” jest **nieidempotentny**. Akceptujemy, bo to mała szkoda.

**Pytanie do siebie:** jak byś go zrobił idempotentnym? Wskazówka: musiałbyś sprawdzać, czy w ostatnim komunikacie nie ma już tego samego `text`. To dodaje stan + logikę. Czy warto?

### Ćwiczenie B — Klasyfikacja ryzyka 5 procesów

Weź swoją listę 5 czynności z L1.1. Dla każdej wpisz:
```
Czynność: ______________________
Klasa ryzyka (zerowe/niskie/średnie/wysokie/krytyczne): ___
Co najgorszego może się stać przy złej decyzji automatu: ___
Czy chciałbyś być w pętli (human-in-the-loop)? T / N
Wzorzec: pełna autonomia / autonomia + bezpieczniki / HITL / nie automatyzuj
```

### Ćwiczenie C — Projekt error handlingu

Dla swojego diagramu z L1.2 wskaż **3 punkty**, gdzie może coś pójść nie tak. Dla każdego napisz, jaką strategię obrony zastosujesz (retry / log / alert / HITL / stop).

---

## 5. Checkpoint

**Pytanie 1.** Co to znaczy, że operacja jest idempotentna?

> _Odpowiedź:_ Wielokrotne wykonanie tej samej operacji daje **ten sam efekt** co pojedyncze wykonanie. Pobieranie GET — tak. Wysłanie wiadomości POST — domyślnie nie. UPSERT z kluczem — tak.

**Pytanie 2.** Wymień 4 sytuacje, w których n8n może powtórzyć operację bez Twojej intencji.

> _Odpowiedź:_ Retry po błędzie sieciowym; manualny re-run; duplikat webhooka; pętla po liście z duplikatami.

**Pytanie 3.** Workflow ma odpowiadać na maile reklamacyjne. Jak klasyfikujesz ryzyko? Jaki wzorzec?

> _Odpowiedź:_ **Wysokie**. Nieprawidłowa odpowiedź = utrata zaufania klienta, ewentualnie problem prawny. Wzorzec: **HITL** — workflow generuje szkic, człowiek przegląda i zatwierdza Telegramem zanim mail wyjdzie.

**Pytanie 4.** Twój agent inbox ma uprawnienia do wysyłania odpowiedzi. Jak go zabezpieczyć przed scenariuszem „zapętlił się i wysłał 1000 maili w 5 minut”?

> _Odpowiedź:_ Bezpiecznik liczbowy: licznik akcji/godzinę w Sheets; przed każdą akcją sprawdź licznik; gdy przekroczy próg (np. 20/h), stop + alert. Plus: lista nadawców „nigdy nie odpowiadaj”. Plus: tryb dry-run podczas testów.

**Mikro-zadanie.** W `01-fundamenty/notatki.md` wpisz wynik ćwiczenia B (5 czynności + klasy ryzyka) i ćwiczenia C (3 punkty awarii w Twoim diagramie).

---

## 6. Cheat box

- ♻️ **Idempotencja:** wielokrotne wykonanie = pojedynczy efekt. Test: uruchom 5×.
- ♻️ **Wzorce:** klucz idempotencji, lookup przed akcją, UPSERT, stempel czasu, hash treści.
- 🛡️ **4 klasy błędów:** tymczasowe (retry), walidacyjne (log+pomiń), autoryzacyjne (stop+alert), logiczne (DLQ).
- 🛡️ **3 mechanizmy obronne każdej automatyzacji:** retry, error trigger, alerting.
- 🚦 **5 klas ryzyka:** zero / niskie / średnie / wysokie / krytyczne. Wysokie = HITL. Krytyczne = nie automatyzuj.
- 🚦 **Test 4 pytań:** najgorsze? cofalne? koszt? człowiek-w-pętli?

➡️ **Następna lekcja:** [`lekcja-04-antywzorce.md`](./lekcja-04-antywzorce.md) — kiedy NIE automatyzować.
