# Checkpoint M1 · Fundamenty automatyzacji

> Test zaliczeniowy modułu **M1 — Fundamenty (myślenie procesowe)**.
> **Czas:** ~45 min · **Forma:** 4 pytania kontrolne + 1 zadanie praktyczne (artefakt).

---

## Część A — Pytania kontrolne (15 min)

Odpowiedz pisemnie w `01-fundamenty/checkpoint-odp.md`. Nie patrz w lekcje. Po odpowiedziach wróć do M1 i sam sobie sprawdź — to nie quiz, to retro Twojego rozumienia.

### Pytanie 1.
Czym **strukturalnie** różni się trigger od akcji? Odpowiedź w 2-3 zdaniach.

> _Odp. wzorcowa:_ Trigger inicjuje wykonanie i zwykle nie ma poprzednika; akcja konsumuje dane od poprzedniego nodu i produkuje wyjście. Trigger może być cykliczny / zdarzeniowy / ręczny; akcja zawsze sekwencyjna w obrębie wykonania. W diagramie aktywności trigger to „Start", akcja to „Activity Node".

### Pytanie 2.
Wymień 4 anty-wzorce automatyzacji. Dla każdego: 1-zdaniowe wyjaśnienie + 1 zdanie konsekwencji.

> _Odp. wzorcowe:_ (1) **Automatyzacja procesu, którego nie powinno być** — zamiast usunąć krok, zautomatyzowałeś jego wykonanie; konsekwencja: utrwalasz zły proces. (2) **Brak idempotencji** — drugie uruchomienie ten sam input → inne side-effecty; konsekwencja: dane się rozjeżdżają, debug niemożliwy. (3) **Automation debt** — workflow rośnie, nikt go nie przegląda; konsekwencja: pad bez ostrzeżenia po roku. (4) **Człowiek w pętli pominięty** — automatyzujesz krytyczną decyzję; konsekwencja: jeden bug w prompcie = realna szkoda.

### Pytanie 3.
Co znaczy „idempotencja" w kontekście n8n workflow? Daj 1 przykład workflow idempotentnego i 1 nieidempotentnego.

> _Odp. wzorcowa:_ Idempotencja: wielokrotne wykonanie z tym samym inputem daje ten sam stan systemu. **Idempotentny:** workflow „upsert maila do Sheets po `mail_id`" — drugi run nic nie psuje. **Nieidempotentny:** workflow „append wiadomość do Telegrama" — drugi run = duplikat na Telegramie.

### Pytanie 4.
Co to jest „granica odpowiedzialności" między automatyzacją a człowiekiem? Daj przykład złego i dobrego podziału.

> _Odp. wzorcowa:_ Granica = decyzja, kto ostatecznie podejmuje akcję. **Zły:** agent maila wysyła odpowiedź klientowi bez review. **Dobry:** agent proponuje odpowiedź, człowiek zatwierdza (HITL z M7). Reguła: im większa konsekwencja akcji, tym silniej człowiek w pętli.

---

## Część B — Zadanie praktyczne (30 min)

### Mapa procesów

W pliku `01-fundamenty/moja-mapa-procesow.md` masz **3 codzienne czynności jako diagramy aktywności (Mermaid) + propozycje automatyzacji**. Sprawdź obecność:

- [ ] **3 diagramy Mermaid** (każdy `flowchart` lub `stateDiagram`).
- [ ] Dla każdego: **trigger** wyróżniony (Manual / Cron / Event).
- [ ] Dla każdego: min. **3 kroki** (nie 1-stepowe procesy).
- [ ] Dla każdego: **propozycja automatyzacji** (co mógłby zrobić agent / workflow).
- [ ] Dla każdego: **świadoma granica** — co decyduje agent, co Ty (sekcja na końcu, 2-3 zdania).
- [ ] **1 anty-wzorzec** zauważony w którymś z procesów (np. „nie automatyzuj — proces sam w sobie jest zły").

---

## Kryterium zaliczenia

✅ 4/4 pytania mają odpowiedź zgodną semantycznie ze wzorcową (nie musi być co do słowa).
✅ Mapa procesów spełnia wszystkie 6 kryteriów listy z części B.

Zaliczone? — wpisz `M1 ✅ <data>` do `POSTĘP.md`. Idziesz do M2.

Nie zaliczone? — wróć do lekcji L1.X, w której temat sprawiał problem (najczęściej L1.3 idempotencja lub L1.4 anty-wzorce).
