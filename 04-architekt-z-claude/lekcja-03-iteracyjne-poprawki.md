# L4.3 · Iteracyjne poprawki — jak komunikować błędy AI

**Czas:** ~60 min · **Wymagania:** L4.2 ukończona, masz audit jakiegoś workflow z 6–8/10.

---

## 1. Cel + diagram

**Cel:** zmienić workflow z 6–8/10 w 9–10/10 **przez dialog z Claude**, nie ręczną edycję JSON. Wiesz, kiedy iterować, a kiedy zacząć od zera.

```mermaid
flowchart LR
    AUDIT[Audit z L4.2] --> DEC{Ocena}
    DEC -->|9-10/10| TEST[Test workflow]
    DEC -->|6-8/10| ITER[Iteracja: feedback do Claude]
    DEC -->|< 6/10| REWRITE[Rewrite od zera]
    ITER --> CLAUDE2[Claude → poprawiony JSON]
    CLAUDE2 --> AUDIT2[Re-audit]
    AUDIT2 --> DEC2{Po 2 iteracjach<br/>nadal < 9/10?}
    DEC2 -->|tak| REWRITE
    DEC2 -->|nie| TEST
```

---

## 2. Koncepcja

### 2.1 Trzy strategie naprawy

| Strategia | Kiedy | Jak |
|---|---|---|
| **Iteracja przez dialog** | 6–8/10, problemy lokalne (2–4 punkty) | Wskazujesz konkretne braki, prosisz o poprawioną wersję |
| **Ręczna edycja w UI n8n** | 9–10/10 z drobiazgami (literówka w nazwie, brakujący Note) | Klikasz w n8n, zapisujesz |
| **Rewrite od zera** | < 6/10, lub po 2 nieudanych iteracjach | Nowy prompt, inne podejście, czasem inny styl (A vs B z L4.1) |

**Reguła kciuka:** **maksymalnie 2 iteracje**. Trzecia oznacza, że albo Twój prompt początkowy był zły (wróć do L4.1), albo problem przerasta Sonneta (eskalacja do Opusa, L4.4).

### 2.2 Anatomia dobrego feedbacku

Zły feedback do Claude:

> ❌ „To nie działa, popraw."
> ❌ „Dodaj error handling."
> ❌ „Workflow jest kiepski."

Dobry feedback ma **3 elementy**:

#### Element 1 — Konkretny punkt z auditu
Numer z 10-punktowej checklisty + co dokładnie nie gra.

> *„Punkt 4 (sekrety): w nodzie HTTP DeepSeek masz `Authorization: Bearer YOUR_API_KEY` — to ma być Credentials, nie wartość w polu."*

#### Element 2 — Pożądany efekt
Nie „popraw" — tylko **co konkretnie ma się zmienić**.

> *„Zmień na referencję `{{ $credentials.deepseekApi.apiKey }}` lub jeszcze lepiej — przerzuć całą autoryzację na typ `Header Auth` w Credentials node-a HTTP."*

#### Element 3 — Format odpowiedzi
Inaczej Claude da Ci długi monolog z fragmentami. Mów wprost.

> *„Daj mi: A) krótko co zmieniłeś, B) cały zaktualizowany JSON workflow, C) listę pozostałych punktów z auditu, których jeszcze nie tknąłeś."*

### 2.3 Bachowanie iteracji — jeden problem na raz vs all-at-once

**All-at-once (preferowane dla Claude):** wypisujesz wszystkie 3 problemy w jednym prompcie, Claude poprawia razem.

> Plus: 1 round-trip, spójna wersja.
> Minus: czasem przy 5+ problemach Claude pomija jeden lub dwa.

**Po jednym (dla skomplikowanych):** każda iteracja = 1 punkt z auditu.

> Plus: nic nie ginie, łatwo śledzić zmiany.
> Minus: 5× wolniej, więcej tokenów.

**Reguła:** ≤ 4 problemy → all-at-once. > 4 → po jednym (lub: rewrite).

### 2.4 Komunikat o błędzie z n8n — kopiuj cały

Gdy zaimportowałeś workflow i n8n krzyczy błędem:

> ❌ „Mam błąd przy imporcie."
> ✅ „Przy imporcie n8n zwraca: `Error: Cannot read property 'parameters' of undefined at line 47`. Tu cały JSON: [paste]. Tu mój stack: [n8n 1.x, self-host, Node.js 20]. Co poprawić?"

**Trzymaj 4 elementy:** literalny komunikat błędu + JSON workflow + środowisko + pytanie.

### 2.5 Anty-wzorce iteracji

❌ **„Claude, popraw cokolwiek."** — Claude nie wie, co według Ciebie jest błędem, więc poprawi coś losowego (a może i ulepszy coś innego niezbędnego).

❌ **„A teraz zrób to lepiej."** — vs co? brak punktu odniesienia.

❌ **Używanie nowej rozmowy do iteracji** — Claude nie pamięta poprzedniej wersji, generuje od zera. Iteracja = ten sam wątek.

❌ **Niepokazywanie aktualnego JSON-a** — Claude pamięta swoją ostatnią wersję, ale Ty mogłeś coś ręcznie zmienić w n8n. Wklej **aktualny stan**.

---

## 3. Tryb architekta

W L4.3 Twój główny ruch: **przekształcanie auditu w prompt-feedback**. To jest **Twoja kompetencja architekta** — umieć precyzyjnie zakomunikować, czego chcesz.

### Twój szablon iteracji (do `biblioteka/szablon-iteracji.md`)

```markdown
## Workflow do poprawy

[Wklej AKTUALNY JSON workflow — ten, który ostatnio masz]

## Audit (10-punktowa checklist)

Punkt X: [✅/⚠️/❌] — [opis]
Punkt Y: [✅/⚠️/❌] — [opis]
...

## Konkretne braki do naprawienia

1. [Punkt N] — [co źle] → [pożądany efekt]
2. [Punkt M] — [co źle] → [pożądany efekt]
3. [...]

## Format odpowiedzi

A) Krótko (max 5 zdań): co zmieniłeś.
B) Cały zaktualizowany JSON workflow.
C) Pozostałe punkty z auditu, które JEszcze nie tknięte.
D) Twoje pytania, jeśli któryś z moich punktów jest niejasny.
```

---

## 4. Hands-on

### Ćwiczenie A — Iteracja na „pogoda 3 miast"

Workflow z L4.1.B masz audit z L4.2.A. Wybierz 3 najważniejsze ⚠️/❌ punkty, napisz prompt-feedback w szablonie z 3.

Wklej do Claude. Powinieneś dostać poprawioną wersję, w której **te 3 punkty** są ✅.

**Re-audit:** przejdź ponownie checklistę. Cel: **9–10/10** po 1 iteracji.

### Ćwiczenie B — Iteracja po jednym

Weź ten sam workflow, ale tym razem zrób iterację po jednym punkcie. Każdą iterację to nowa wiadomość w tym samym wątku Claude.

**Porównaj:** który styl Ci pasuje? Ile tokenów zużyłeś all-at-once vs po jednym?

### Ćwiczenie C — Komunikacja błędu z n8n

Spróbuj zaimportować JSON workflow ze złamaną składnią (np. usuń jeden `}` na końcu). n8n zwróci błąd. Skopiuj **cały** komunikat + JSON + opis środowiska, wklej do Claude. Notuj: ile dodatkowych pytań Claude zadał? Idealnie — 0.

### Ćwiczenie D — Próg rewrite

Weź workflow z internetu (https://n8n.io/workflows/) o niskiej jakości — najlepiej > 4 ❌ w audicie. Spróbuj iterować. Gdy po 2 iteracjach **wciąż < 9/10**, **przerwij** i napisz nowy prompt od zera (Styl A z L4.1).

**Notatka:** ile wynosił ostatni wynik audytu vs wynik z rewrite? Jeśli rewrite jest szybciej do dobrego wyniku — w przyszłości od razu rewrite.

---

## 5. Checkpoint

**Pytanie 1.** Audit zwrócił 7/10 z 3 ⚠️. Co robisz: iteracja czy rewrite?

> _Odpowiedź:_ Iteracja, all-at-once (≤ 4 problemy). Jeśli po niej nadal < 9/10 → druga iteracja. Po dwóch nieudanych — rewrite.

**Pytanie 2.** Wymień 3 elementy dobrego prompta-feedbacku.

> _Odpowiedź:_ (1) konkretny punkt z auditu, (2) pożądany efekt (nie „popraw"), (3) wymuszony format odpowiedzi.

**Pytanie 3.** Czy iteracja powinna być w nowej rozmowie, czy w tym samym wątku? Dlaczego?

> _Odpowiedź:_ W tym samym. Claude pamięta poprzednią wersję workflow i kontekst. Nowa rozmowa = generowanie od zera, marnowanie tokenów i ryzyko regresji.

**Pytanie 4.** Po imporcie JSON-a n8n zwraca: `Error: Cannot read property 'parameters' of undefined`. Twój prompt-feedback?

> _Odpowiedź:_ Wklej (a) literalny komunikat błędu, (b) cały JSON, który próbowałeś importować, (c) wersję n8n + środowisko, (d) pytanie „co konkretnie powoduje ten błąd, i daj poprawiony JSON".

**Mikro-zadanie.** Stwórz `biblioteka/szablon-iteracji.md` (z sekcji 3). Zapisz w `notatki.md` audit Twoich 2 iteracji (przed/po) z ćwiczenia A.

---

## 6. Cheat box

- 🔁 **Maks 2 iteracje** — trzecia = rewrite albo eskalacja do Opusa.
- 🔁 **Feedback ma 3 elementy** — punkt z auditu, pożądany efekt, format odpowiedzi.
- 🔁 **All-at-once dla ≤ 4 problemów**, po jednym dla > 4 (lub rewrite).
- 🔁 **Iteracja w tym samym wątku** — Claude pamięta poprzednie wersje.
- 🔁 **Błąd z n8n: 4 elementy** — komunikat + JSON + środowisko + pytanie.

➡️ **Następna lekcja:** [`lekcja-04-eskalacja-sonnet-opus.md`](./lekcja-04-eskalacja-sonnet-opus.md) — kiedy mała sesja nie wystarczy i Decision Point M4.
