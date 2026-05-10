# Szablon iteracji — feedback po audicie

## Cel
Skuteczna iteracja workflow z 6–8/10 do 9–10/10 przez dialog (nie ręczną edycję JSON).

## Kiedy używać
Audit workflow zwrócił 6–8/10 z 2–4 problemami. **W tym samym wątku** Claude, w którym wygenerował pierwotny workflow.

## Prompt do skopiowania

```markdown
Wykonałem audit poprzedniej wersji przez 10-punktową checklistę. Tu wynik:

## Workflow (aktualny stan)
{{JSON — wklej, jeśli ręcznie coś modyfikowałeś między iteracjami; jeśli nie — Claude pamięta poprzednią wersję, ale wklej dla pewności}}

## Wynik auditu
{{AUDIT — skopiuj z checklist-code-review.md}}

## Konkretne braki do naprawienia (max 4)

1. **Punkt {{N}} — {{nazwa}}**
   - Co źle: {{cytat z workflow + opis}}
   - Pożądany efekt: {{nie „popraw" — TAK „zmień X na Y, dodaj Z przed W"}}

2. **Punkt {{M}} — {{nazwa}}**
   - Co źle: {{...}}
   - Pożądany efekt: {{...}}

3. **Punkt {{...}}**

## Format odpowiedzi
A) Krótko (max 5 zdań): co zmieniłeś i dlaczego.
B) **Cały zaktualizowany JSON workflow** (kompletny, importowalny — nie diff).
C) Pozostałe punkty z auditu, których jeszcze nie tknąłeś (jeśli są).
D) Twoje pytania, jeśli któryś z moich punktów jest niejednoznaczny.

## Anty-wzorce iteracji do uniknięcia
- Nie zmieniaj nic, czego nie poprosiłem (brak regresji w innych punktach).
- Nie wymieniaj nazwy noda, którego konfiguracja jest OK — zachowaj jego id.
- Nie skracaj JSON-a — wklej kompletny.
```

## Wskazówki
- **Maks 2 iteracje.** Jeśli druga też < 9/10 — zatrzymaj, idź na rewrite (nowy prompt) lub eskalację (`szablon-eskalacji.md`).
- Przy > 4 problemach — iteruj **po jednym** zamiast all-at-once.
- Po każdej iteracji: re-audit (`checklist-code-review.md`).
