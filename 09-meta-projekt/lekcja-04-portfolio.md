# L9.4 · Portfolio na GitHub + LinkedIn

**Czas:** ~75 min · **Wymagania:** L9.3 ukończone (dashboard działa, screenshoty można robić).

---

## 1. Cel + diagram

**Cel:** zamienić repo `kurs-automatyzacji` w **portfolio** czytelne dla osoby z zewnątrz (rekruter, kolega, Ty za rok). Po lekcji README opowiada historię, każdy mini-projekt ma swój podrozdział, są screenshoty, jest 1 post na LinkedIn (lub draft w `linkedin-post.md`).

```mermaid
flowchart LR
    R[Repo<br/>9 modułów] --> RM[README.md<br/>opowieść]
    R --> S[/screenshoty/]
    R --> A[ARCHITEKTURA.md<br/>diagram ekosystemu]
    RM --> LI[Post LinkedIn<br/>(opcjonalny)]
```

---

## 2. Koncepcja

### 2.1 README jako historia, nie dokumentacja

Antywzorzec: README = lista folderów + komendy. Nikt tego nie czyta.

Wzorzec: README opowiada **w 5 minutach**:
1. **Po co to powstało** (problem, motywacja).
2. **Co to robi** (3 mini-projekty + ekosystem, 1 zdanie każdy).
3. **Jak to się robi** (Twoja filozofia: architekt + AI, dlaczego DeepSeek, dlaczego self-host).
4. **Dla kogo to jest pokazowe** (analityk IT, wycieczka po możliwościach LLM/no-code).
5. **Zacznij tu** (linki: SYLLABUS, M0, dashboard demo screenshot).

### 2.2 Sekcja per mini-projekt — 4 elementy

Każdy z M5/M6/M7 ma podrozdział:

```markdown
### M5 · Personal Research Assistant

**Problem:** scrollowanie 10 blogów branżowych dziennie = czas, który nie wraca.

**Co robi:** codziennie 7:00 pobiera wpisy z 5–8 RSS, DeepSeek streszcza i ocenia, top trafia na Telegram + archiwum w Obsidian.

**Stack:** n8n (Schedule Trigger + RSS Read + HTTP DeepSeek + Code + Telegram + Write Binary File) + Postgres (pamięć briefingów).

**Mini-efekt:**
[screenshot Telegram briefingu]
[screenshot dashboardu briefingów per tydzień]

**Koszt:** ~$0.04/dzień. **Czas oszczędzony:** ~30 min/dzień.
```

Powtórz dla M6 i M7. **Każdy ma screenshot mini-efektu** — wizualne potwierdzenie, że to działa.

### 2.3 Architektura — 1 diagram

`ARCHITEKTURA.md` z jednym dużym Mermaid — ekosystem wszystkich 3 agentów + Hub + bus. Bardziej rozbudowana wersja diagramu z L9.1 + L9.2.

### 2.4 Co MUSI być wykluczone z repo

Lista anty-leak:

| ❌ NIE w repo | Sposób |
|---|---|
| Klucze API (DeepSeek, Cloudflare) | `.env` w `.gitignore`, `.env.example` ze stub |
| Tokeny botów Telegram | jw. |
| OAuth client secrets | jw. |
| `blocklist.md` z M7 | `.gitignore` |
| Realne treści maili (testy/, notatki) | tylko syntetyczne |
| Cookies / session tokens (n8n encryption key) | jw. |
| Twój chat_id Telegrama | placeholder w workflow JSON-ach |
| Ścieżki absolutne `/srv/data/...` w configach | używaj env vars |

**Procedura przed pushem:**
```
git diff --stat HEAD
git diff HEAD | grep -iE "(api[-_]?key|token|secret|password|chat_id|@gmail\.com)"
# pusto = ok. Nie ufaj — przeczytaj diff oczami.
```

### 2.5 Branding — czego unikać

Konwencja repo:
- ✅ Nazwy fikcyjnych nadawców z `@example.com`.
- ✅ „Łukasz" lub „autor" jako protagonista.
- ❌ Nazwa pracodawcy.
- ❌ Nazwa konkretnych klientów / projektów EA.
- ❌ Real-world brand z którym pracujesz.
- ❌ Skróty / slang firmowy.

### 2.6 Post LinkedIn — szkielet

Cel: 1 post = 1 spójna myśl. Ramy:

```
[Hook — 1 zdanie, prowokujące lub ciekawe]

[3–5 zdań kontekstu — Twoja sytuacja, motywacja, problem]

[Rezultat — co teraz potrafisz, czego się nauczyłeś]

[Konkretny wynik — liczba, screenshot, link]

[Wezwanie do dyskusji — pytanie do społeczności]

#nocode #automation #LLM #n8n
```

Przykład:

> **3 godziny dziennie odzyskane przez 3 darmowe narzędzia.**
>
> Jestem analitykiem IT z 10-letnim stażem w UML/EA. Programisty ze mnie nie zrobiono i nie aspiruję — ale n8n + DeepSeek + Telegram pokazały mi, że nie trzeba.
>
> 3 mini-projekty zbudowałem w 6 tygodni, w roli „architekta + AI": projektowałem, Claude generował, ja recenzowałem.
>
> Wynik: research-assistant (codzienny briefing), generator szkiców UC (na danych syntetycznych), inbox-agent (z bezpiecznikiem człowieka).
>
> Wszystko 24/7 na home-serverze za 250 zł.
>
> [screenshot]
>
> Pytanie: czy ktoś z Was budował podobne rzeczy w „trybie architekta"? Co Was zaskoczyło?
>
> #nocode #automation #LLM #n8n

### 2.7 Mode hybrydowy — publiczne + prywatne

Z `PROFIL_UCZNIA.md`: tryb mieszany. **Publiczna część repo:**
- README, ARCHITEKTURA, SYLLABUS, MENTOR_SONNET (po L9.5).
- Workflow JSON-y M5/M6/M7 (oczyszczone z credentials).
- 5 syntetycznych notatek M6, regression set M7.
- Cheat sheety, lekcje (`MODUŁ.md` + `lekcja-*.md`).

**Prywatna część** (osobne repo lub branch `private`):
- `RYZYKO.md` z M7 (Twoja deklaracja granic).
- `REGULAMIN.md` z M6 (Twoja prywatna deklaracja).
- `notatki-m9.md`, `decyzje.md`, retrospektywy.
- `RETROSPEKTYWA.md` (Twoje wnioski).
- `runbook.md` (zawiera ścieżki do hostowania).

---

## 3. Tryb architekta

### 3.1 Audyt repo

Skrypt `scripts/audit-repo.sh`:
```bash
#!/usr/bin/env bash
echo "== Sekrety w plikach =="
grep -rEi "(api[-_]?key|token|secret|password|bearer)" --include="*.json" --include="*.md" --include="*.yml" .
echo "== Email-like =="
grep -rE "[a-z0-9._-]+@(gmail|outlook|wp|onet|interia)\.[a-z]{2,4}" --include="*.json" --include="*.md" .
echo "== Twój chat_id =="
grep -rE "chat_id.*[0-9]{6,12}" --include="*.json" .
echo "== /srv/ ścieżki =="
grep -rE "/srv/[a-z]+/" --include="*.md" --include="*.yml" .
```

Run przed każdym pushem.

### 3.2 README — szkielet końcowy

Plik `README.md`:
1. Tytuł + 1-zdaniowy podtytuł.
2. Hero screenshot (dashboard 360°).
3. Sekcja „Po co to powstało" (3 paragrafy).
4. Sekcja „Co tu znajdziesz" (3 mini-projekty + ekosystem) — każdy z 4 elementami z 2.2.
5. Sekcja „Jak to się robi" (filozofia architekt+AI, dlaczego DeepSeek, dlaczego self-host).
6. Sekcja „Stack" — bullet list (n8n, Postgres, NocoDB, Caddy, Cloudflare, Docker, T630).
7. Sekcja „Zacznij tu" (linki do SYLLABUS, MENTOR_SONNET, demo).
8. Sekcja „Granice" — krótko: M6 dane syntetyczne, M7 prywatna skrzynka, brak danych pracodawcy.
9. Sekcja „Licencja" (MIT lub CC-BY).

### 3.3 Screenshoty — 5 minimum

1. Dashboard 360°.
2. Telegram briefing M5.
3. Telegram propozycja akcji M7 z przyciskami.
4. Workflow w n8n (jeden ładny).
5. Wygenerowany szkic UC w Google Docs (M6).

Każdy w `screenshots/<nazwa>.png`, max 1MB, blur na realnych mailach/imionach.

### 3.4 Generuj README przez Claude

Prompt:

```markdown
Wygeneruj README.md dla repo „kurs-automatyzacji" wg szkieletu poniżej.

Profil autora: analityk IT, 10+ lat UML/EA, niedeveloper, filozofia architekt+AI.
Projekt: 6-tygodniowy kurs no-code automation z LLM.
3 mini-projekty + ekosystem na home-server T630.

[wklej szkielet 3.2 + materiały z PROFIL_UCZNIA.md]

Ton: zwięzły, fachowy, ale ciepły. Po polsku.
Bez korpomarketingu („game-changer", „rewolucyjny" — out).
Każda sekcja max 1–2 paragrafy.

Format MD, gotowy do wklejenia.
```

Recenzuj. Edytuj rzeczy, które brzmią jak bot. Zostaw rzeczy, które brzmią jak Ty.

### 3.5 LinkedIn post draft

W `linkedin-post.md` napisz 1 wersję wg 2.6. Decyzja **publikować czy nie** — Twoja, w L9.5 Decision Point #2.

---

## 4. Hands-on

### Ćwiczenie A — Audyt repo
1. Stwórz `scripts/audit-repo.sh`.
2. Run. Napraw każdy hit (move do `.gitignore` lub anonimizuj).

### Ćwiczenie B — README
1. Wykonaj 3.4.
2. Edytuj. Min. 30 minut na ton.

### Ćwiczenie C — Screenshoty
Wykonaj 3.3. Każdy screen blur na sensitive.

### Ćwiczenie D — ARCHITEKTURA.md
Skopiuj diagram ekosystemu z L9.2 (rozszerzony) + opis 200–400 słów.

### Ćwiczenie E — Hybryda public/private
1. `git filter-repo` lub osobny branch `private` dla `RYZYKO.md`, `REGULAMIN.md`, `runbook.md`, `RETROSPEKTYWA.md`, notatki.
2. Albo: drugie repo lokalne (np. `kurs-automatyzacji-private`) z osobnym remote.
3. Sprawdź, że publiczne repo NIE zawiera tych plików.

### Ćwiczenie F — LinkedIn draft
1. `linkedin-post.md` wg 2.6.
2. **Nie publikuj** dziś. Decyzja w L9.5.

### Ćwiczenie G — Push
1. Commit z message: `docs(m9): finalizacja portfolio + README + screenshoty`.
2. Push do `main` (publiczne).
3. Otwórz repo na github.com w incognito → czy README się otwiera, czy screenshoty się ładują, czy linki wewnętrzne działają?

---

## 5. Checkpoint

**Pytanie 1.** README jako historia vs README jako dokumentacja. Co masz w docelowym?

> _Odpowiedź:_ Historia: motywacja → co robi → jak (filozofia) → dla kogo → zacznij tu. Dokumentacja (komendy, struktura folderów, instalacja) jest **dodatkiem** w modułach M0/M8 — nie w głównym README.

**Pytanie 2.** Audyt-skrypt znalazł 3 hits z `chat_id`. Co robisz, jeśli to są prawdziwe ID Twoich chatów Telegram?

> _Odpowiedź:_ chat_id w workflow JSON → zamień na placeholder `${TELEGRAM_CHAT_ID}` + dodaj do `.env.example` z dummy. n8n credentials wczyta z env. Plus: `git filter-repo` żeby usunąć z historii (chat_id = niskie ryzyko, ale higiena).

**Pytanie 3.** Tryb hybrydowy: dlaczego `RYZYKO.md` w prywatnym, a `MENTOR_SONNET.md` w publicznym?

> _Odpowiedź:_ `RYZYKO.md` zawiera Twoje konkretne ryzyka i akceptowalne kompromisy — to deklaracja personalna. `MENTOR_SONNET.md` to **uniwersalny artefakt** (prompt + protokół), z którego inny analityk mógłby skorzystać po lekkim adaptowaniu. Oba mają wartość, ale różną widoczność.

**Pytanie 4.** Co byś dodał do README po 6 miesiącach używania ekosystemu?

> _Odpowiedź:_ Sekcję „Co dalej" / „Lessons learned" — co zmieniłem, co odpadło, co weszło, co kosztuje więcej niż się spodziewałem. To zamienia README ze statycznego artefaktu w żywy dokument.

**Mikro-zadanie.** Repo czyste (audyt OK), README opowiada historię, 5 screenshotów, ARCHITEKTURA.md, prywatna część odseparowana, LinkedIn draft gotowy, repo zpushowane i otwiera się w incognito.

---

## 6. Cheat box

- 📚 **README = historia, nie dokumentacja.** Po co → co → jak → dla kogo → zacznij.
- 📚 **Każdy mini-projekt: problem / co robi / stack / mini-efekt + screenshot.**
- 📚 **Audyt-skrypt** przed każdym pushem.
- 📚 **Hybryda public/private** — `RYZYKO`/`REGULAMIN`/`runbook` w prywatnym.
- 📚 **LinkedIn 1 post = 1 myśl.** Hook → kontekst → wynik → liczba → pytanie.

➡️ **Następna lekcja:** [`lekcja-05-mentor-sonnet-koniec.md`](./lekcja-05-mentor-sonnet-koniec.md) — finalny artefakt + Checkpoint końcowy.
