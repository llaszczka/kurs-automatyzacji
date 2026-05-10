# L7.6 · Bezpieczniki: blocklist, daily cap, rate limit

**Czas:** ~75 min · **Wymagania:** L7.5 ukończone (pamięć + lookup + append).

---

## 1. Cel + diagram

**Cel:** wbudować **3 bezpieczniki** chroniące przed scenariuszami z `RYZYKO.md`. Po lekcji workflow v4 ma:
- `blocklist.md` — twarde NIE dla wskazanych nadawców (bypass LLM).
- daily cap — max N akcji nie-IGNORE/dzień.
- rate limit DeepSeek — max M wywołań/godzinę.

```mermaid
flowchart LR
    M[Mail] --> B[Blocklist?]
    B -->|TAK| X[FLAG_REVIEW<br/>label Agent-Blocked]
    B -->|NIE| C[Daily cap?]
    C -->|przekroczony| Q[Kolejka Pending<br/>+ alert TG]
    C -->|ok| R[Rate limit<br/>DeepSeek?]
    R -->|przekroczony| Q
    R -->|ok| L[LLM decyzja]
```

---

## 2. Koncepcja

### 2.1 Trzy warstwy bezpieczników — różne cele

| Bezpiecznik | Co chroni | Mechanizm |
|---|---|---|
| **Blocklist** | Konkretni nadawcy (R1: VIP, R5: phishing) | Sprawdzenie `from` przed LLM, bypass |
| **Daily cap** | Lawina maili / runaway agent | Liczbnik akcji per dzień, po przekroczeniu = pause |
| **Rate limit** | Koszt + Twoja uwaga (TG nie zalany) | Sliding window 60 min |

**Nie zastępują się — uzupełniają.** Blocklist = whitelistowa zasada. Daily cap = soft limit. Rate limit = throttle.

### 2.2 `blocklist.md` — format i zarządzanie

Plik prosty, edytowalny ręcznie:

```markdown
# Blocklist — Inbox Agent
> Lista nadawców i wzorców, których agent NIGDY nie obsługuje LLM-em.
> Każdy taki mail → FLAG_REVIEW + label `Agent-Blocked`.

## Exact match (lower-case)
- mama@example.com
- szef@example.com
- noreply@bank.com

## Domain match
- @bank.com
- @irs.gov

## Subject regex
- /(otp|2fa|kod|code)\s+\d{4,8}/i
- /pilne|urgent|natychmiast/i

## Lista VIP (zawsze FLAG_REVIEW)
- (te same co Exact + Domain — zostawiamy do przeglądu człowieka)
```

### 2.3 Mechanizm dodawania — Block przycisk z L7.4

Pamiętaj — w L7.4 mieliśmy 4. callback `BLOCK`. Teraz materializujemy:

1. User klika `🚫 Block sender`.
2. Workflow B → wywołuje workflow C `add-to-blocklist` (lub bezpośrednio Code w workflow A na ścieżce BLOCK).
3. Code: czyta `blocklist.md`, dopisuje `from` do sekcji „Exact match" (z timestampem komentarzem).
4. Commit do repo? **NIE** (blocklist nie powinien być publiczny — może zawierać prywatne maile). `.gitignore` na ten plik. Trzymamy tylko lokalnie.

### 2.4 Daily cap — strategia

Cel: jeśli coś idzie nie tak (np. 200 maili nagle wpada do `Pending-Agent`), agent **nie wykonuje** lawinowych akcji. Ty masz czas zareagować.

Limit:
- **N = 30 akcji/dzień** (akcje nie-IGNORE) na M7.
- IGNORE liczymy osobno (do 100/dzień), bo to „nic się nie wykonuje".

Implementacja:
- Sheets formula: `=COUNTIFS(decisions!ts, ">="&TODAY(), decisions!status, "<>TIMEOUT", decisions!final_action, "<>IGNORE")`.
- Lub Code w workflow: zlicz wpisy z dzisiaj.
- Po przekroczeniu: workflow **nie idzie do LLM** — od razu label `Agent/Pending` (specjalny) + alert TG „Daily cap. Pauza do 00:00".

### 2.5 Rate limit DeepSeek

Cel: ochrona przed nieoczekiwanym kosztem (np. coś zaczyna spamować skrzynkę).

Limit: **20 wywołań DeepSeek/godzinę**.

Implementacja:
- Sliding window 60 min liczony z Sheets (`COUNTIFS(decisions!ts, ">="&NOW()-1/24)`).
- Po przekroczeniu: workflow czeka 5 min (Wait) + retry. Jeśli ciągle przekroczony → kolejka Pending + alert TG.

### 2.6 Kolejka Pending + ręczne uruchamianie

Gdy bezpiecznik blokuje:
- Mail dostaje label `Agent/Pending` (różne od `INBOX/Pending-Agent`).
- Następnego dnia / po reset rate limit: ręcznie wracasz `Agent/Pending` → `INBOX/Pending-Agent` (filtr Gmail) lub uruchamiasz workflow „resume-pending" jednorazowo.

Bez auto-cron, bo: jeśli bezpiecznik się włączył, **chcesz przegląd**, nie automatu.

---

## 3. Tryb architekta

### 3.1 Plik `blocklist.md`

1. Stwórz `07-inbox-agent/blocklist.md` ze szkielety 2.2.
2. Wpisz min. 5 wpisów (VIP-y, banki, bot otp, jeden ulubiony spam-domain).
3. Dodaj do `.gitignore` — `07-inbox-agent/blocklist.md`.

### 3.2 Code „check-blocklist"

W workflow A, **bezpośrednio po Gmail Trigger / normalize**, **przed lookup**:

```javascript
const fs = require('fs');
const block = fs.readFileSync('/path/to/blocklist.md', 'utf8');
const exact = []; // parsuj sekcję Exact
const domains = []; // parsuj sekcję Domain
const regexes = []; // parsuj sekcję Subject regex

// (Albo prościej: trzymamy blocklist w Sheets, jedna kolumna `pattern`, druga `type`.)

const m = $input.first().json;
const fromLc = m.from.toLowerCase();
let blocked = false;
let reason = '';

if (exact.includes(fromLc)) { blocked = true; reason = 'exact'; }
else for (const d of domains) if (fromLc.endsWith(d)) { blocked = true; reason = `domain:${d}`; break; }
if (!blocked) for (const r of regexes) if (r.test(m.subject)) { blocked = true; reason = `subject:${r}`; break; }

if (blocked) {
  return [{ json: { ...m, blocked: true, blocked_reason: reason } }];
}
return [{ json: { ...m, blocked: false } }];
```

W IF node po Code: jeśli `blocked` → ścieżka „BLOCKED" (label `Agent-Blocked` + Telegram notify). Else → dalej do `lookup-history`.

### 3.3 Code „check-daily-cap"

W workflow A, po `check-blocklist` (gałąź NIE-BLOCKED), **przed `lookup-history`**:

```javascript
// Liczba dzisiejszych nie-IGNORE
const today = new Date().toISOString().slice(0,10);
// Sheets API: count rows WHERE ts LIKE today AND final_action != 'IGNORE' AND status != 'TIMEOUT'
const count = /* Sheets query */;
const cap = 30;
if (count >= cap) {
  return [{ json: { ...m, capped: true, daily_count: count } }];
}
return [{ json: { ...m, capped: false } }];
```

IF: jeśli `capped` → label `Agent/Pending` + alert TG „Daily cap przekroczony. Pauza."

### 3.4 Code „check-rate-limit"

W workflow A, **bezpośrednio przed HTTP Request DeepSeek**:

```javascript
const oneHourAgo = new Date(Date.now() - 60*60*1000).toISOString();
// Sheets: count rows WHERE ts >= oneHourAgo (liczy wszystkie wywołania DeepSeek)
const count = /* Sheets query */;
const limit = 20;
if (count >= limit) {
  // Wait 5 min + retry, max 2x
  return [{ json: { ...m, rate_limited: true, recent_count: count } }];
}
return [{ json: { ...m, rate_limited: false } }];
```

IF: jeśli `rate_limited` → Wait 5 min → recheck. Po 2 nieudanych: label `Agent/Pending` + alert.

### 3.5 Telegram alert format dla bezpieczników

```
⚠️ Inbox Agent — bezpiecznik
Typ: BLOCKLIST | DAILY_CAP | RATE_LIMIT
Mail: <id>
Od: <from>
Powód: <blocked_reason / count / window>
Akcja: label `Agent/<status>`. Pauza do <do_kiedy>.
```

Bez przycisków — to tylko info, nic nie do zatwierdzenia.

---

## 4. Hands-on

### Ćwiczenie A — `blocklist.md`
1. Stwórz wg 3.1.
2. Dodaj do `.gitignore` osobnym wpisem: `07-inbox-agent/blocklist.md`.
3. Verify: `git status` → blocklist nie jest tracked.

### Ćwiczenie B — Wstaw `check-blocklist`
1. Wykonaj 3.2.
2. Test: wyślij sobie mail z `from` = jednego z exact-match. Workflow → label `Agent-Blocked` + alert TG, **bez** wywołania DeepSeeka.

### Ćwiczenie C — `check-daily-cap`
1. Wykonaj 3.3, ale **z capem 3** (nie 30) na potrzeby testu.
2. Wyślij 4 maile testowe. Pierwsze 3 idą normalnie, czwarty → `Agent/Pending` + alert „Daily cap".
3. Po teście — przywróć cap 30.

### Ćwiczenie D — `check-rate-limit`
1. Wykonaj 3.4, ale z limitem 3/godz na test.
2. Wyślij 4 maile szybko (manualne label przerzucenie). Czwarty → Wait 5 min + retry.
3. Po teście — przywróć 20.

### Ćwiczenie E — Block z Telegram callback (z L7.4)
1. Wyślij mail.
2. Po propozycji LLM klikasz `🚫 Block sender`.
3. Workflow C dodaje `from` do `blocklist.md` (lub Sheets blocklist).
4. Wyślij drugi mail z tego samego adresu. Workflow → straight do `Agent-Blocked`.

---

## 5. Checkpoint

**Pytanie 1.** Dlaczego blocklist sprawdzasz **przed** LLM, nie po decyzji?

> _Odpowiedź:_ Bo blocklist = twarde NIE, niezależne od LLM. Sprawdzenie po LLM = niepotrzebny koszt + ryzyko, że LLM zaproponuje akcję, którą walidator odrzuci, ale Telegram już wyśle propozycję (mylący UX). Bezpieczniki = pierwsze gardło.

**Pytanie 2.** `blocklist.md` w `.gitignore`. Czemu?

> _Odpowiedź:_ Może zawierać prywatne adresy (mama, szef, bank). Repo publiczne — zero powodu, by ich pokazywać. Bezpieczniki ≠ konfiguracja workflow, są **danymi**.

**Pytanie 3.** Daily cap = 30 nie-IGNORE/dzień. IGNORE oddzielnie do 100. Po co rozdzielenie?

> _Odpowiedź:_ IGNORE = nic się nie dzieje. Wzrost IGNORE = po prostu więcej szumu w skrzynce, nie ryzyko. Cap głównie chroni przed lawinowym wykonywaniem **rzeczywistych akcji** (REPLY/FORWARD/FLAG).

**Pytanie 4.** Po `BLOCK` z Telegrama, czy agent powinien skasować historyczne wpisy z Sheeta dla tego nadawcy?

> _Odpowiedź:_ NIE. Pamięć (Sheets) to log historii, nie konfiguracja. `BLOCK` zmienia **przyszłe** zachowanie. Stare wpisy zostają — przydadzą się np. do retro „kogo blokowałem ostatni miesiąc".

**Mikro-zadanie.** `blocklist.md` + `.gitignore`, 3 Code-bezpieczniki w workflow, 4 testy bezpieczników (B/C/D/E).

---

## 6. Cheat box

- 🛡️ **3 warstwy:** blocklist (twarde NIE) / daily cap (soft) / rate limit (throttle).
- 🛡️ **Bezpieczniki = przed LLM.** Oszczędzają koszt + UX.
- 🛡️ **`blocklist.md` w `.gitignore`** — to dane, nie konfig.
- 🛡️ **Daily cap N=30** (nie-IGNORE), IGNORE osobno do 100.
- 🛡️ **Rate limit 20 DeepSeek/h** — sliding window, po przekroczeniu → Pending.
- 🛡️ **Po BLOCK** — kolejne maile od X bypass LLM-a od razu.

➡️ **Następna lekcja:** [`lekcja-07-dry-run-checkpoint.md`](./lekcja-07-dry-run-checkpoint.md) — dry-run, regression set, włączenie produkcyjne, Checkpoint M7.
