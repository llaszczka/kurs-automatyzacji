# L1.4 · Anty-wzorce automatyzacji — kiedy NIE robić

**Czas:** ~45 min · **Wymagania:** L1.1, L1.2, L1.3 ukończone.

---

## 1. Cel + diagram

**Cel:** poznać 8 najczęstszych anty-wzorców, w które wpadają początkujący „automatyzatorzy AI”. Każdy anty-wzorzec ma alternatywę, którą zastosujesz zamiast.

```mermaid
flowchart LR
    P[Pomysł na automatyzację] --> T{Czy wpadasz<br/>w jeden z 8 anty-wzorców?}
    T -->|tak| ALT[Zastosuj alternatywę]
    T -->|nie| GO[Buduj]
    ALT --> R[Refleksja:<br/>czy faktycznie potrzebne?]
    R --> GO
    R --> SKIP[Pomiń — nie warto]
```

---

## 2. Koncepcja — 8 anty-wzorców

### AW1 — „Automatyzacja procesu, którego jeszcze nie zrozumiałem ręcznie”

**Symptom:** „Mam pomysł na nowy proces. Od razu zbuduję go w n8n.”

**Dlaczego źle:** automatyzujesz wyobrażenie, nie rzeczywistość. Po 2 tygodniach okazuje się, że proces wygląda inaczej niż myślałeś, a workflow już działa „nie tak”.

**Alternatywa:** **Najpierw 5–10 razy ręcznie.** Notuj, co się powtarza, co się zmienia, gdzie są wyjątki. Dopiero potem automatyzuj.

### AW2 — „Wszystko w jednym wielkim workflow”

**Symptom:** monorepo workflow z 30 nodami, gdzie każda zmiana grozi awarią całości.

**Dlaczego źle:** brak modularności = brak możliwości testowania, brak ponownego użycia, każdy bug zatrzymuje cały system.

**Alternatywa:** **Sub-workflows** (Execute Workflow node). Podziel logicznie:
- 1 workflow = 1 zadanie biznesowe.
- Wspólne fragmenty (np. „wyślij alert na Telegram”) jako sub-workflow wywoływany z wielu miejsc.

### AW3 — „Klucze i sekrety w polach nodów”

**Symptom:** w polu URL nodu HTTP wpisałeś `https://api.deepseek.com/v1/chat?api_key=sk-...`.

**Dlaczego źle:** klucz ląduje w eksporcie workflow. Eksport trafia na GitHub. **Klucz wycieka.**

**Alternatywa:** **Zawsze Credentials.** Klucz w `Credentials Manager`, autoryzacja przez header. Workflow widzi tylko nazwę („DeepSeek API”), nie wartość.

### AW4 — „Brak error handlingu, bo działa”

**Symptom:** workflow działa na demo. W produkcji po 3 dniach zewnętrzne API zwraca 503 → workflow pada → cisza, nikt się nie dowiedział.

**Dlaczego źle:** automatyzacja, której nie monitorujesz, **kłamie**. Powie „działam” aż przestanie i się o tym nie dowiesz.

**Alternatywa:** **3 mechanizmy obronne** (z L1.3): retry + error trigger + alerting. **Każda** automatyzacja produkcyjna.

### AW5 — „Uruchamiam co minutę, bo tak na pewno”

**Symptom:** Schedule Trigger ustawiony na każdą minutę „dla bezpieczeństwa”.

**Dlaczego źle:**
- 60 razy / godz. × 24 h = 1440 wywołań / dzień.
- Każde wywołanie kosztuje (jeśli woła API).
- Większość uruchomień nie ma nic do roboty (nic się nie zmieniło).
- Hałas w logach utrudnia debug.

**Alternatywa:** **Realny rytm biznesowy + push, gdzie się da.**
- „Codzienny briefing” — Cron raz dziennie o 7:00, nie co minutę.
- „Reaguj na nowy mail” — Gmail Trigger w trybie poll co 15 min, **nie** Cron co minutę.
- „Reaguj na webhook” — webhook jest „push”, działa natychmiast.

### AW6 — „Optymalizuję workflow, którego jeszcze nie ma”

**Symptom:** 3 dni nad architekturą, bo „chcę żeby było skalowalne na 10 000 itemów”.

**Dlaczego źle:** YAGNI (You Ain't Gonna Need It). Tworzysz złożoność, której nie potrzebujesz, a pomijasz prostotę, która wystarczy.

**Alternatywa:** **Pierwsza wersja: najprostsza działająca.** Pomierz. **Optymalizuj tylko gdy faktycznie boli.**

### AW7 — „Magic prompt do LLM zwracający tekst, parsowany regex-em”

**Symptom:** prompt: „Streszcz ten artykuł i powiedz kategorię.” → LLM zwraca tekst → próbujesz wyciągnąć kategorię regex-em z prozą.

**Dlaczego źle:** LLM jest niedeterministyczny w formacie (chyba że wymusisz). Czasem zwróci „Kategoria: tech”, czasem „Ten artykuł zalicza się do tech”, czasem „uważam to za tech-news”. Twój regex pada.

**Alternatywa:** **Zawsze structured output (JSON).** Prompt: „Zwróć JSON: `{summary: string, category: 'tech'|'biz'|'sport'|'inne', confidence: 0-1}`”. Walidator schema w n8n. Determinizm wzrasta z 60% do 95%+.

### AW8 — „Automatyzacja, której nikt nie zrozumie za rok”

**Symptom:** workflow działa, ale po 6 miesiącach nawet Ty go nie rozumiesz. Nazwa: „workflow_3_v2_final_FINAL”.

**Dlaczego źle:** automatyzacja, której nie da się utrzymać, jest długiem technicznym. Lepiej jej nie mieć.

**Alternatywa:** **Higiena dokumentacji.**
- Workflow ma sensowną nazwę: `M5: Daily Briefing — RSS → DeepSeek → Telegram`.
- Każdy nietrywialny node ma „Note” (n8n ma takie pole).
- README w repo opisujące cel, triggery, wyjścia, znane ograniczenia.
- W repo trzymasz aktualny eksport JSON — historia w git pokazuje ewolucję.

---

## 3. Tryb architekta

**Co tu robi Claude:** świetny **detektor anty-wzorców**. Po projekcie workflow zadaj prompt:

```
Oto mój workflow [JSON / opis / diagram].

Sprawdź pod kątem 8 anty-wzorców:
1. Procesu nieuporządkowanego ręcznie.
2. Mega-workflow zamiast modularyzacji.
3. Sekretów w polach nodów.
4. Braku error handlingu.
5. Zbyt częstego triggera.
6. Przedwczesnej optymalizacji.
7. LLM bez structured output.
8. Braku dokumentacji.

Dla każdego: czy występuje? Jeśli tak — co poprawić?
```

Claude jest tu **dobry**, bo to zadanie czysto analityczne. **Nie zawsze ma rację** — czasem wykryje fałszywe alarmy. Twoje zadanie: zaakceptować poprawki słuszne, odrzucić te nadmiarowe.

**Co decydujesz Ty:** stosunek „prostota vs solidność”. Anty-wzorce to wskazówki, nie reguły. Czasem AW6 (przedwczesna optymalizacja) wygrywa z AW4 (brak error handlingu) — bo w prototypie testowym error handling też jest „przedwczesny”.

---

## 4. Tryb hands-on

### Ćwiczenie A — Audit Hello World

Hello World z M0. Sprawdź każdy z 8 anty-wzorców. Które występują, które nie?

**Spoiler/wskazówki:**
- AW1: nie dotyczy (proces trywialny).
- AW2: OK (3 nody, mały).
- AW3: OK (token Telegrama w Credentials).
- AW4: **WYSTĘPUJE** — brak retry, brak error trigger. Akceptujemy w demo, w produkcji byśmy dodali.
- AW5: nie dotyczy (Manual Trigger, nie Cron).
- AW6: OK (najprostsza wersja).
- AW7: nie dotyczy (brak LLM).
- AW8: nazwa OK, ale brak dokumentacji w repo (README dla workflow).

**Wniosek:** Hello World jako demo jest OK. Jako produkcja — wymagałby +retry +error trigger +README.

### Ćwiczenie B — Audit własnego diagramu z L1.2

Twój diagram z L1.2 (proces ze swojego życia). Przejdź przez 8 anty-wzorców. Zidentyfikuj **min. 2 ryzyka** i napisz, jak ich unikniesz.

### Ćwiczenie C — Refaktor

Wyobraź sobie, że workflow ma 25 nodów: pobiera dane, przetwarza w 4 etapach, wysyła w 3 kanałach. Zaproponuj **podział** na sub-workflows. Narysuj diagram.

---

## 5. Checkpoint

**Pytanie 1.** Wymień 3 anty-wzorce, które uważasz za najważniejsze dla siebie i wytłumacz dlaczego.

> _Odpowiedź subiektywna._ Dla profilu analityka zwykle: AW1 (automatyzacja niezrozumianego procesu — analityk nawykowo zaczyna od projektu, nie od obserwacji), AW7 (brak structured output — bo LLM jest dla analityka „magią” bez JSON-owej dyscypliny), AW8 (brak dokumentacji — paradoksalnie, analitycy często ją sobie odpuszczają we własnym kodzie).

**Pytanie 2.** Pseudokod: workflow Cron co minutę → HTTP get → Telegram. Co jest źle?

> _Odpowiedź:_ AW5 — zbyt częsty trigger. Realny rytm to raz dziennie, raz na godzinę, lub w ogóle webhook. Co minuta to 1440 wywołań/dzień, w 99% przypadków bez nowych danych.

**Pytanie 3.** Prompt do LLM: „Powiedz mi, czy ten mail to spam.” → LLM zwraca: „Tak, wygląda na spam, ponieważ…”. Co poprawić?

> _Odpowiedź:_ AW7 — wymaga structured output. Prawidłowo: „Zwróć JSON: `{is_spam: true|false, confidence: 0-1, reasoning: string}`. Nic poza JSON-em.” Plus walidator w n8n.

**Pytanie 4.** Workflow odpowiada za wysyłanie SMS-ów do klientów. Jednorazowa pętla wysłała 5000 SMS-ów (rachunek 1500 zł). Co przeoczyłeś?

> _Odpowiedź:_ Zabezpieczenie liczbowe (max N akcji/godz.) z L1.3 + nieidempotentność (wszystkie SMS-y wyszły). Połączenie idempotencji + bezpieczników jest kluczowe dla operacji o realnym koszcie.

**Mikro-zadanie.** Dodaj do `01-fundamenty/notatki.md` wynik ćwiczenia B — które anty-wzorce zidentyfikowałeś w swoim diagramie i jak je obsłużysz.

---

## 6. Cheat box

- 🚫 **AW1** Automatyzuj dopiero **po** ręcznym zrozumieniu procesu (5-10 powtórzeń).
- 🚫 **AW2** Modularność: 1 workflow = 1 zadanie. Wspólne fragmenty jako sub-workflows.
- 🚫 **AW3** Klucze **zawsze** w Credentials, nigdy w polach nodów.
- 🚫 **AW4** 3 mechanizmy obronne: retry + error trigger + alerting.
- 🚫 **AW5** Trigger w realnym rytmie biznesowym, nie „co minutę dla bezpieczeństwa”.
- 🚫 **AW6** Pierwsza wersja: najprostsza działająca. YAGNI.
- 🚫 **AW7** LLM zwraca **JSON ze schematem**, nie prozę.
- 🚫 **AW8** Higiena: czytelne nazwy + Notes w nodach + README w repo.

➡️ **Następna lekcja:** [`lekcja-05-mapa-procesow.md`](./lekcja-05-mapa-procesow.md) — ćwiczenie projektowe, mapa Twoich procesów.
