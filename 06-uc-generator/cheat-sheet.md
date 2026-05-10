# Cheat sheet — M6 Generator szkiców UC

> Jednostronicowa ściąga. Drukuj, trzymaj przy biurku.

---

## Filozofia modułu

> **Domena B + dane syntetyczne + sprzęt prywatny.** Workflow generuje szkice, nie produkcyjne UC. Granica regulaminowa = `REGULAMIN.md`.

## Pipeline 3-etapowy

```
notatka MD → Etap 1: aktorzy + cel → Etap 2: scenariusz → Etap 3: GUI
                ↓ walidator           ↓ walidator         ↓ walidator
                                                       agregacja → Docs + Mermaid + MD
```

Każdy etap:
- DeepSeek HTTP, `temperature: 0.2`, `response_format: json_object`.
- Code-walidator: required + types + patterns + enums; throw `ETAP_X_INVALID|<errs>|input=...`.
- Etap N+1 dostaje **output etapu N + oryginalną notatkę**.

## Anatomia prompta (L6.3)

`[ROLA] / [KONTEKST] / [ZADANIE] / [KONTRAKT WYJŚCIA] / [PRZYKŁAD] / [ANTY-WZORCE] / [INSTRUKCJA WYJŚCIA]`

Zawsze:
- Klucze ENG, wartości PL.
- 1-shot przykład.
- Zakaz markdown w response (`Bez znaczników kodu`).
- Wersjonowanie `version: X.Y` + 1-linijkowa notatka zmian.

## Konwencje UC (z `konwencje-uc.md`)

- Nazwa = **czasownik + dopełnienie**, nigdy rzeczownik.
- Aktor główny = **pojedyncza rola**, nigdy zbiorowy.
- Scenariusz: 5–12 kroków, naprzemiennie aktor/system.
- Min. 2 alternatywne (A1, A2), min. 2 wyjątki (E1, E2).
- GUI: każde pole ma typ + walidacja + obowiązkowe + domyślne.
- GUI: każde pole walidowane MA komunikat błędu.

## Anty-wzorce LLM → konwencja

| Anty-wzorzec | Naprawa |
|---|---|
| „System sprawdza poprawność" | „System waliduje pole X regex `...`, błąd → E1" |
| Scenariusz 3-krokowy | Min. 5 kroków |
| Brak alternatywnych | Min. 2 A + 2 E |
| Aktor zbiorowy „Użytkownicy" | Pojedyncza rola |

## Wyjście (L6.4)

- **Plik MD** = źródło prawdy (`wyniki/{uc_id}/uc.md` + `diagram.md` + `gui.md`).
- **Google Docs** = shareable kopia.
- **Mermaid:** aktor `[...]`, system `[/.../]`.

## Strategia retry (L6.6)

| Błąd | Retry? | Strategia |
|---|---|---|
| 5xx, 429 | TAK | 2× / 5s + 30s |
| 4xx (zły body) | NIE | → Error Trigger |
| `ETAP_X_INVALID` | 1× z temp=0 | Po fail → Error Trigger |
| Auth 401 | NIE | Manual re-auth |

## Granica regulaminowa

| Sytuacja | Legalna? |
|---|---|
| UC z prawdziwej notatki w pracy | ❌ NIE (dopóki brak zgody IT-Security) |
| UC z notatki fikcyjnej, prywatnie | ✅ TAK |
| Biblioteka 30 wzorców jako ściąga | ✅ TAK (wiedza ogólnobranżowa) |
| Repo publiczne, dane syntetyczne | ✅ TAK |
| Sprzedaż / freelance | ⚠️ Sprawdź umowę pracy |

## Biblioteka 30 wzorców — kategorie

1. **Auth & sesja** (1–5)
2. **CRUD + lista** (6–10)
3. **Workflow zatwierdzania** (11–15)
4. **Płatności / księgowość** (16–20)
5. **Komunikacja** (21–25)
6. **Operacje masowe / raporty** (26–30)

Próg jakości: **25/30 zatwierdzonych** po pierwszym przejściu. Niżej → wracaj do L6.3.

## Koszty — punkty referencyjne

- Średni przebieg (3 etapy): ~$0.012 / UC.
- 35 przebiegów (5 notatek + 30 wzorców): ~$0.42.
- Porównanie: 1h analityka = ~$36 → workflow ~3000× tańszy.

## Checkpoint M6 — must have

✅ 5 notatek + workflow 9-10/10 + 3 walidatory + 35 end-to-end + Error Trigger + 30 wzorców (≥25 ok) + `REGULAMIN.md` + monitoring + commit bez śladów pracodawcy.

➡️ Po Checkpoincie: **M7 — Inbox Agent** (human-in-the-loop, domena F).
