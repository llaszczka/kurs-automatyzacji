# Audit workflow — Claude jako sanity check

## Cel
Niezależna ocena workflow przez Claude przez 10-punktową checklistę. Sanity check Twojego własnego auditu.

## Kiedy używać
- Po Twoim audicie z `checklist-code-review.md` — czy nie przeoczyłeś czegoś.
- Workflow z internetu / od kogoś innego — szybka ocena.

## Prompt do skopiowania

```markdown
Jesteś senior n8n architektem. Przeprowadź audit workflow przez 10-punktową checklistę.

## Workflow do auditu
{{JSON}}

## 10-punktowa checklist
1. Trigger pasuje do scenariusza
2. Brak niejawnych pętli (listy N itemów wpadające w drogi node bez Limit/Filter/Aggregate)
3. Error handling (Retry on Fail dla HTTP, Error Trigger dla krytycznych)
4. Sekrety w Credentials, NIE w polach noda
5. Ekspresje czyste (`=` na początku, poprawne `$node["X"]`)
6. Nazwy nodów czytelne (opisowe, nie „HTTP Request 3")
7. Idempotencja na operacjach z efektem zewnętrznym
8. Kontrola kosztów dla nodów LLM (limit + logowanie)
9. Dokumentacja (`notes`) na nodach nietrywialnych
10. Wykonalność z dostępnymi zasobami (bez płatnych nieujętych integracji)

## Dla każdego punktu zwróć
- Status: ✅ / ⚠️ / ❌
- Cytat z workflow (nazwa noda + fragment konfiguracji), który uzasadnia ocenę
- Jeśli ⚠️ lub ❌: konkretna sugestia poprawy

## Format odpowiedzi
A) Tabela 10 wierszy: punkt | status | cytat | sugestia.
B) **Łączny wynik** N/10.
C) **Top 3 priorytety** do poprawy (jeśli wynik < 9).
D) **Pytanie kontrolne:** czy któryś z 10 punktów jest niejednoznaczny dla tego workflow? Wymień.

## Twoja uwaga końcowa
Nie uprzedzaj się, że workflow jest dobry „bo działa". Checklist eliminuje **typowe** problemy zanim coś zacznie wybuchać w produkcji.
```

## Wskazówki
- Wklej wynik **obok Twojego własnego auditu** w `notatki.md`. Porównaj.
- Rozbieżności (Ty ⚠️, Claude ✅, lub odwrotnie) — zazwyczaj Twoje są dokładniejsze (znasz kontekst). Ale czasem Claude widzi to, co Ty pominąłeś.
- Jeśli Claude da 10/10 dla wyraźnie kiepskiego workflow — zmień prompt na bardziej wymagający („bądź surowy, próg ⚠️ niski").
