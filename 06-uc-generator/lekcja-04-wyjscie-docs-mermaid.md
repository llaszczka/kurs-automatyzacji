# L6.4 · Wyjście: Google Docs + Mermaid + Markdown

**Czas:** ~90 min · **Wymagania:** L6.3 ukończone (3 prompty działają, workflow generuje 3 walidowane JSON-y).

---

## 1. Cel + diagram

**Cel:** zamienić 3 JSON-y z L6.3 w **3 publikowalne artefakty**: dokument Google Docs (UC), kod Mermaid (diagram aktywności) i plik Markdown (opis GUI). Po lekcji workflow tworzy je automatycznie po każdym uruchomieniu.

```mermaid
flowchart LR
    AGG[Agregacja<br/>{etap_1, etap_2, etap_3}] --> R1[Render UC<br/>→ Markdown body]
    AGG --> R2[Render Mermaid<br/>→ kod diagramu]
    AGG --> R3[Render GUI<br/>→ Markdown ekrany]
    R1 --> D[Google Docs<br/>create + insert]
    R2 --> M[Plik MD<br/>+ blok mermaid]
    R3 --> G[Plik MD<br/>opis GUI]
```

---

## 2. Koncepcja

### 2.1 Format docelowy — UC w Markdown / Google Docs

Docs nie ma natywnej tabeli z lukami w UML, więc używamy **Markdownu** jako lingua franca, który:
- ładnie czyta się w VS Code / Obsidian (lokalna kopia),
- da się skonwertować do Docs przez Google Docs API (insertText) z zachowaniem struktury,
- jest commit-friendly (diff w git ma sens).

Szablon Markdown (renderowany z `{etap_1, etap_2}`):

```markdown
# {uc_id} · {nazwa}

**Aktor główny:** {aktor_glowny}
**Aktorzy wspierający:** {aktorzy_wspierajacy.join(", ")}
**Cel:** {cel}

## Warunki wstępne
- {warunki_wstepne[0]}
- ...

## Wyzwalacz
{wyzwalacz}

## Scenariusz główny
1. **[{strona}]** {tekst}
2. ...

## Scenariusze alternatywne
### {A.id} (od kroku {A.od_kroku})
{A.tekst}

## Scenariusze wyjątków
### {E.id} (od kroku {E.od_kroku})
{E.tekst}

## Warunki końcowe
- {warunki_koncowe[0]}
- ...

---
*Wygenerowano: {meta.generated_at} · Tokens: {meta.tokens} · Koszt: ${meta.cost_usd}*
```

### 2.2 Diagram Mermaid — z czego się rodzi

Z `etap_2.scenariusz_glowny` budujemy **diagram aktywności**:
- każdy krok = node;
- alternatywne (A) = forks (decyzje);
- wyjątki (E) = end states.

Wzorzec rendera (Code node w n8n):

```javascript
function renderMermaid(etap_2) {
  const lines = ['flowchart TD', '  start([Start])'];
  let prev = 'start';
  for (const k of etap_2.scenariusz_glowny) {
    const id = `s${k.krok}`;
    const shape = k.strona === 'aktor' ? `[${k.tekst}]` : `[/${k.tekst}/]`;
    lines.push(`  ${prev} --> ${id}${shape}`);
    prev = id;
  }
  lines.push(`  ${prev} --> done([Koniec])`);
  for (const a of etap_2.alternatywne) {
    lines.push(`  s${a.od_kroku} -.${a.id}.-> a${a.id}[${a.tekst}]`);
  }
  for (const e of etap_2.wyjatki) {
    lines.push(`  s${e.od_kroku} -.${e.id}.-> e${e.id}[/${e.tekst}/]`);
  }
  return lines.join('\n');
}
```

Wynik: blok ```mermaid w pliku `diagram.md`.

### 2.3 Opis GUI — Markdown z tabelami

Z `etap_3.ekrany[]` renderujemy ekran-po-ekranie:

```markdown
## EKRAN: {nazwa}

**Cel:** {cel}
**Wejście:** {wejscie}
**Wyjście:** {wyjscie}

### Pola

| Etykieta | Typ | Walidacja | Obowiązkowe | Domyślne |
|---|---|---|---|---|
| {etykieta} | {typ} | {walidacja} | {tak/nie} | {domyslne} |

### Akcje

| Etykieta | Wariant | Efekt |
|---|---|---|
| ... | ... | ... |

### Komunikaty

- **{warunek}** → "{tekst}" ({typ})
```

### 2.4 Decyzja: Google Docs API czy tylko pliki?

| Wariant | Plus | Minus |
|---|---|---|
| **A** Tylko pliki MD (lokalnie) | Brak OAuth, działa offline, szybko | Brak shareable linka |
| **B** Tylko Google Docs | Shareable link | OAuth setup, koszt API, edycja w Docs ≠ MD |
| **C** Hybryda (rekomendowana) | Plik MD = źródło prawdy + Docs jako shareable kopia | Trochę więcej węzłów |

**Rekomendacja M6:** **Wariant C**. Plik MD ląduje w `06-uc-generator/wyniki/{uc_id}/uc.md`, a do Google Docs idzie **kopia**.

---

## 3. Tryb architekta

### 3.1 Generowanie 3 Code nodów rendera

Trzy prompty do Claude (po jednym per render). Wzorzec:

```markdown
Wygeneruj funkcję JS (n8n Code node, modus „Run Once for All Items")
która z `$input.all()[0].json` (struktura: {etap_1, etap_2, etap_3, meta})
zbuduje:

A) `uc_md` — string Markdown wg szablonu poniżej.
B) `mermaid_md` — string z blokiem ```mermaid wg algorytmu poniżej.
C) `gui_md` — string Markdown z tabelami pól/akcji/komunikatów.

Zwróć obiekt `{json: {uc_md, mermaid_md, gui_md, uc_id}}`.

[SZABLON UC] (wklej z 2.1)
[ALGORYTM MERMAID] (wklej z 2.2)
[SZABLON GUI] (wklej z 2.3)

Zasady:
- Bez bibliotek zewnętrznych (czysty JS).
- Zabezpiecz przed pustymi tablicami (alternatywne/wyjątki mogą być [], ale nie undefined).
- Daty formatuj `YYYY-MM-DD`.
```

### 3.2 Setup Google Docs w n8n

Krok-po-kroku (jednorazowo):

1. **Google Cloud Console:** nowy projekt → włącz **Google Docs API** + **Google Drive API**.
2. OAuth Consent Screen → External → Test user: Twój Gmail.
3. Credentials → OAuth Client ID → Web application → redirect: `https://YOUR-N8N-URL/rest/oauth2-credential/callback` (lokalnie: `http://localhost:5678/rest/oauth2-credential/callback`).
4. n8n → Credentials → Google Docs OAuth2 API → wklej Client ID/Secret → Connect.
5. Test: prosty workflow Manual → Google Docs „Create" → tytuł „test" → Execute. Czy dokument powstał na Drive?

### 3.3 Zapis pliku MD lokalnie (Wariant C)

W workflow: **Write Binary File** node, ścieżka:
```
06-uc-generator/wyniki/{{ $json.uc_id }}/uc.md
06-uc-generator/wyniki/{{ $json.uc_id }}/diagram.md
06-uc-generator/wyniki/{{ $json.uc_id }}/gui.md
```

Wcześniej: Code node tworzący folder, jeśli nie istnieje (`fs.mkdirSync(path, {recursive:true})`).

---

## 4. Hands-on

### Ćwiczenie A — Wygeneruj rendery
1. Po jednym promptcie z 3.1 — daj Claude pełne szablony.
2. Wstaw wynik jako 3 Code nody w workflow (po node agregującym).
3. Test: Execute. Czy wszystkie 3 stringi (`uc_md`, `mermaid_md`, `gui_md`) wyglądają sensownie w outputu Code noda?

### Ćwiczenie B — Setup Google Docs
1. Przejdź 3.2.
2. Hello-world dokument — niech powstanie pusty Doc na Drive.
3. Zapisz folder ID w n8n jako parametr workflow (`gdocs_folder_id`).

### Ćwiczenie C — Zapis lokalny + Docs
1. Po Code-renderach dołącz:
   - Code „mkdir-uc" → tworzy `wyniki/{uc_id}/`.
   - 3× Write Binary File (uc/diagram/gui).
   - Google Docs „Create" → tytuł `{uc_id} · {nazwa}` → folder `gdocs_folder_id`.
   - Google Docs „Update" (insertText) → wklej `uc_md`.
2. Execute pełny workflow. Sprawdź:
   - Pliki w `wyniki/{uc_id}/`?
   - Doc na Drive z treścią?

### Ćwiczenie D — Test diagramu Mermaid
1. Otwórz `wyniki/{uc_id}/diagram.md` w VS Code z extension Mermaid Preview (albo wklej do mermaid.live).
2. Czy diagram się renderuje? Czy strzałki idą w sensowną stronę?
3. Jeśli nie — dopracuj algorytm w 2.2 (typowo: złe szyne dla alternatywnych — `-.A1.->` vs `-->|A1|`).

### Ćwiczenie E — End-to-end na 5 notatkach
1. Zmień parametr `notatka_path` na każdą z 5 notatek po kolei (lub zrób Code „lista plików" + SplitInBatches — szybciej).
2. 5× Execute → 5 folderów w `wyniki/` + 5 Docsów.
3. **Notatka jakości** w `notatki.md`:
   - Które notatki dały najlepszy szkic?
   - Które wymagałyby najwięcej ręcznej poprawki?

---

## 5. Checkpoint

**Pytanie 1.** Dlaczego plik MD lokalnie + kopia w Docs (Wariant C), a nie tylko Docs?

> _Odpowiedź:_ Docs nie ma sensownego diff w git, edycja w Docs niszczy strukturę MD, brak Docs = brak workflow. Plik MD lokalnie = źródło prawdy, Docs = shareable.

**Pytanie 2.** W algorytmie Mermaid 2.2 użyto `[/.../]` dla strony „system" i `[...]` dla „aktor". Po co?

> _Odpowiedź:_ Konwencja diagramu aktywności: aktor = prostokąt (rola), system = równoległobok (akcja systemu / dane). Ta forma od razu komunikuje czytającemu, kto wykonuje krok.

**Pytanie 3.** Workflow zwraca pełny Doc na Drive. Co byś zrobił, żeby URL Doca trafił do Telegrama jako notyfikacja „gotowe"?

> _Odpowiedź:_ Po Google Docs Create node — Telegram node z message: `Gotowy szkic {{ $json.uc_id }}: {{ $json.webViewLink }}`. (Drive zwraca `webViewLink` w odpowiedzi.)

**Pytanie 4.** Po pełnym przebiegu na 5 notatkach widzisz, że 2 z 5 dokumentów mają chaos w GUI (pomieszane ekrany). Gdzie jest błąd?

> _Odpowiedź:_ Najpewniej w **Etapie 3 prompta** (L6.3), nie w renderze. Render mechanicznie kopiuje strukturę. Wracasz do `prompty/03-gui.md`, dodajesz silniejszą regułę „1 ekran = 1 obiekt w `ekrany`, NIE łącz" i bumpujesz wersję.

**Mikro-zadanie.** 3 rendery + Google Docs OAuth + 5× end-to-end → 5 folderów w `wyniki/` + 5 Docsów + notatka jakości.

---

## 6. Cheat box

- 📄 **Plik MD = źródło prawdy** — Docs to shareable kopia.
- 📄 **Mermaid: aktor `[]` / system `[/.../]`** — czytelność per pierwszy rzut oka.
- 📄 **Wariant C** — lokalnie + Docs = best of both.
- 📄 **`webViewLink`** — pole z Drive API do udostępniania (Telegram, mail).
- 📄 **Bug w wyniku ≠ bug w renderze** — najpierw sprawdź, czy JSON Etapu N jest poprawny; render to mechaniczna kopia.

➡️ **Następna lekcja:** [`lekcja-05-regulamin-i-biblioteka.md`](./lekcja-05-regulamin-i-biblioteka.md) — granica regulaminowa + biblioteka 30 wzorców.
