# L4.1 · Anatomia dobrego prompta do workflow n8n

**Czas:** ~60 min · **Wymagania:** M3 ukończone.

---

## 1. Cel + diagram

**Cel:** napisać taki prompt, by Claude/Sonnet zwrócił **importowalny, sensowny workflow** w 1 iteracji w 80% przypadków. Bez błędów składni JSON, bez sekretów w polach, z error handlingiem.

```mermaid
flowchart LR
    A[7 elementów prompta] --> CLAUDE[Claude/Sonnet]
    CLAUDE --> JSON[JSON workflow]
    JSON --> IMPORT[Import do n8n]
    IMPORT --> RUN{Działa?}
    RUN -->|tak| OK[Code review]
    RUN -->|nie| FIX[Drugi prompt z błędem]
```

---

## 2. Koncepcja

### 2.1 Anatomia 7 elementów

Dobry prompt do generowania workflow n8n ma **dokładnie 7 elementów**. Brak któregokolwiek = większa iteracja.

#### Element 1 — Kontekst projektu
Co budujemy, w jakim ekosystemie, dla jakiego celu.

> *„Buduję kurs automatyzacji n8n + DeepSeek. Stack: n8n lokalnie (Node.js), Windows. LLM: DeepSeek przez HTTP. Powiadomienia: Telegram.”*

#### Element 2 — Konkretne zadanie
Co ma robić workflow. **W 3-7 punktach.**

> *„Workflow ma: 1. Co dzień o 8:00 pobierać RSS-y z 3 blogów. 2. Filtrować wpisy z dziś. 3. DeepSeek streszcza każdy do 3 zdań po polsku. 4. Wynik łączy w jedną wiadomość. 5. Wysyła na Telegram.”*

#### Element 3 — Wymagania techniczne
Konkretne nodes, opcje, ograniczenia.

> *„Użyj: Schedule Trigger (cron), RSS Feed Read, IF, HTTP Request (do DeepSeek), Set, Aggregate, Telegram. Klucze przez Credentials. Retry on fail dla HTTP.”*

#### Element 4 — Format wyjścia
Czego oczekujesz od Claude'a: JSON workflow, opis, diagram.

> *„Daj mi:*
> *A) Diagram Mermaid z nazwami nodów.*
> *B) Pełny JSON workflow do importu.*
> *C) Tabelę: nazwa noda | typ | konfiguracja kluczowa | komentarz.*
> *D) Pytania, na które potrzebujesz odpowiedzi przed implementacją.”*

#### Element 5 — Przykłady (gdy istotne)
Przykładowe inputy/outputy dla najmniej oczywistych części.

> *„Format wpisów RSS: każdy ma `title`, `link`, `pubDate`, `contentSnippet`. Format wiadomości Telegrama: emoji + tytuł + 3-zdaniowe streszczenie + link.”*

#### Element 6 — Anty-wzorce do uniknięcia
Reguły, które Claude często łamie.

> *„Nie używaj Code node, jeśli wystarczy Set. Nie wstawiaj kluczy w polach noda. Nie projektuj pętli, gdy wystarczy automatyczna iteracja n8n po liście.”*

#### Element 7 — Kryteria akceptacji
Jak ocenisz, że workflow jest gotowy.

> *„Akceptuję, gdy: (a) JSON się importuje bez błędu, (b) wszystkie nody mają sensowne nazwy, (c) Telegram wysyła wiadomość po Manual Execute, (d) jest retry na HTTP, (e) brak sekretów w polach.”*

### 2.2 Anti-anatomia — czego nie pisać

❌ „Zrób mi workflow który..." (zbyt ogólne)
❌ „Najlepszy workflow do X" (subiektywne, brak kryteriów)
❌ „Pomóż mi z n8n" (bez konkretu)
❌ Długi monolog bez struktury (gubi się to, co ważne)
❌ Sprzeczne wymagania (Claude wybierze losowo lub źle)

### 2.3 Dwa style prompta

#### Styl A — Pełny brief (preferowany)

Pisałeś go w sumie 5-10 minut, ale dostajesz **importowalny workflow z dokumentacją**. ROI dobre dla średnich i dużych workflow.

#### Styl B — Konwersacyjny

Krótki prompt typu „zacznij od pomysłu na X, opowiedz mi krok po kroku”. Lepszy gdy **sam jeszcze nie wiesz, czego chcesz** — używasz Claude'a jako brainstorming partnera, nie generatora gotowca.

**Kiedy A, kiedy B:** A gdy specyfikacja jasna, B gdy eksplorujesz. Czasem zaczynasz od B, kończysz na A.

### 2.4 Realność modeli — co Claude umie, czego nie

**Co umie dobrze:**
- Generować poprawne składniowo JSON workflow.
- Konfigurować HTTP node z dokumentacji API.
- Pisać prompty system/user (jak w M3).
- Sugerować architekturę (jakie nodes, w jakiej kolejności).

**Co umie średnio:**
- `typeVersion` — często wybiera nieaktualną. Sprawdzaj.
- Ekspresje cross-node — czasem literówki w nazwach.
- IDs nodów — wpisuje placeholdery, które trzeba dosypać.

**Czego nie umie:**
- Nie testuje wygenerowanego workflow (nie ma uruchomieniowego sprawdzenia).
- Nie wie, jakie masz Credentials w n8n (więc wpisuje placeholdery).
- Nie zna Twojego konta Sheets / Telegram chat_id.

**Wniosek:** workflow od Claude'a **musi być** zaimportowany, sprawdzony, dostosowany w Credentials i `chat_id`, dopiero potem testowany.

---

## 3. Tryb architekta — to JEST tryb architekta

W tym module nie ma „co Claude robi / co Ty robisz”. **Cały moduł to praca z Claude.**

Dziś na L4.1 cel: **napisać Twój własny szablon prompta, dopasowany do stylu.**

### Twój szablon (do stworzenia w `biblioteka/szablon-prompta.md`)

```markdown
## Kontekst
[Stała sekcja: Twój stack, profil, ograniczenia]

## Zadanie
[Zmienna sekcja: konkret co robić, 3-7 punktów]

## Wymagania techniczne
[Stałe + zmienne: nodes, error handling, sekrety]

## Format wyjścia
[Stała: A) diagram, B) JSON, C) tabela, D) pytania]

## Przykłady
[Zmienna: input/output dla najmniej oczywistych części]

## Anty-wzorce do uniknięcia
[Stałe: lista reguł, których Claude często łamie]

## Kryteria akceptacji
[Zmienna: jak ocenisz, że gotowe]
```

---

## 4. Hands-on

### Ćwiczenie A — Stwórz szablon

W `04-architekt-z-claude/biblioteka/szablon-prompta.md` utwórz Twój szablon. **Sekcję „Kontekst”** wypełnij dokładnie (Twój profil, stack, środowisko) — to jest stałe i będzie kopiowane do każdego prompta.

### Ćwiczenie B — Pierwszy prompt

Cel: chcesz workflow, który **codziennie o 18:00 sprawdza pogodę w 3 miastach** (Warszawa, Twoje miasto, Hurghada) i **wysyła na Telegram**.

Wypełnij szablon z A i wyślij do Claude. Skopiuj cały prompt do `biblioteka/przyklad-01-pogoda-3-miasta.md`.

### Ćwiczenie C — Ocena wyniku

Przeczytaj odpowiedź Claude'a. **W „notatki.md” odpowiedz:**
- Czy JSON się zaimportował bez błędu?
- Czy każdy node ma sensowną nazwę?
- Czy są placeholdery, które trzeba dosypać (Credentials, chat_id)?
- Czy jest retry na HTTP?
- Czy nie ma sekretów w polach?

**Zapisz ocenę** — w L4.2 będziemy ją systematyzować w checkliście.

### Ćwiczenie D — Eksperyment z brakiem elementu

Powtórz ćwiczenie B, ale **wyrzuć element 4 (format wyjścia)** z prompta. Co się stanie?
- Claude da odpowiedź w innym formacie (proza zamiast JSON, czy inaczej).
- Workflow trudniejszy do importu.
- Zwiększa czas iteracji.

**Wniosek:** każdy z 7 elementów jest tam celowo.

---

## 5. Checkpoint

**Pytanie 1.** Wymień 7 elementów dobrego prompta do workflow.

> _Odpowiedź:_ Kontekst, zadanie, wymagania techniczne, format wyjścia, przykłady (gdy istotne), anty-wzorce, kryteria akceptacji.

**Pytanie 2.** Co Claude robi DOBRZE w generowaniu workflow, a co ŚREDNIO?

> _Odpowiedź:_ Dobrze: składnia JSON, konfiguracja HTTP, prompty system/user, architektura. Średnio: typeVersion (czasem stare), ekspresje cross-node (literówki), placeholdery zamiast realnych Credentials.

**Pytanie 3.** Kiedy używać prompta typu A (pełny brief) vs B (konwersacyjny)?

> _Odpowiedź:_ A — gdy specyfikacja jasna, średni-duży workflow, chcesz w 1 iteracji. B — gdy eksplorujesz, brainstorming, jeszcze nie wiesz, czego chcesz. Często mix: zaczynasz od B, kończysz na A.

**Pytanie 4.** Twój prompt zawiera „Najlepszy workflow do X”. Co źle?

> _Odpowiedź:_ Brak konkretu, subiektywne, brak kryteriów akceptacji. Claude wymyśli „najlepszy” wedle własnej oceny — może trafić, może nie. **Definiuj „najlepszy”** przez element 7 (kryteria).

**Mikro-zadanie.** Stwórz `biblioteka/szablon-prompta.md` (z ćwiczenia A) i `biblioteka/przyklad-01-pogoda-3-miasta.md` (z ćwiczenia B). Commit.

---

## 6. Cheat box

- 📋 **7 elementów prompta:** Kontekst → Zadanie → Wymagania techniczne → Format wyjścia → Przykłady → Anty-wzorce → Kryteria akceptacji.
- 📋 **2 style:** A (pełny brief, gdy wiesz czego chcesz) vs B (konwersacyjny, gdy eksplorujesz).
- 📋 **Format wyjścia od Claude:** A) diagram Mermaid, B) JSON, C) tabela nodów, D) pytania otwarte.
- 📋 **Po wygenerowaniu** — zawsze import + dosypanie Credentials/chat_id + test.

➡️ **Następna lekcja:** [`lekcja-02-code-review-workflow.md`](./lekcja-02-code-review-workflow.md) — jak czytać i oceniać JSON od Claude'a.
