# Wyjaśnij JSON-a workflow

## Cel
Zrozumieć cudzy / stary / własny zapomniany workflow w 5 minut zamiast 30. Bez ręcznego rozkminiania connections.

## Kiedy używać
- Pobrałeś workflow z https://n8n.io/workflows/ — chcesz zrozumieć przed importem.
- Wracasz do swojego workflow po 2 miesiącach.
- Code review cudzego workflow w meta-projekcie M9.

## Prompt do skopiowania

```markdown
Wyjaśnij ten workflow n8n w sposób strukturalny.

## JSON
{{JSON}}

## Format odpowiedzi

### 1. Cel workflow (1-2 zdania)
Co ten workflow tak naprawdę robi?

### 2. Diagram Mermaid
flowchart LR z nazwami nodów (Twoja interpretacja, nie literalne id).

### 3. Tabela nodów
| # | Nazwa | Typ | Co robi | Wejście | Wyjście |

### 4. Trigger i schedule
Jak ten workflow się odpala? Cron / webhook / manual? Jaką częstotliwość ma jeśli cron?

### 5. Zewnętrzne zależności
- API / serwisy: lista (np. DeepSeek, Telegram, Sheets).
- Credentials wymagane: lista (po nazwach).
- Limity / rate limits, o których trzeba pamiętać.

### 6. Punkty ryzyka
- Gdzie najprawdopodobniej coś pójdzie nie tak?
- Co się stanie, gdy któryś HTTP padnie?
- Czy jest niejawna pętla (lista N itemów → drogi node)?

### 7. Co bym zrobił inaczej (Twoja opinia)
3 rzeczy, które warto poprawić **przy adopcji do swojego stacka**.

### 8. Pytania otwarte
Czego JSON sam Ci nie powie (np. „jaki dokładnie chat_id Telegram", „jaka jest stawka cenowa tego API").
```

## Wskazówki
- Po dostaniu odpowiedzi: porównaj z faktycznym importem w n8n. Czy diagram zgadza się z tym, co widzisz?
- Punkt 7 („co bym zrobił inaczej") to świetny input do `dodaj-error-handling.md` lub `refaktoruj-workflow.md`.
- Dla bardzo dużych workflow (> 15 nodów) podziel JSON na fragmenty i wyjaśniaj per fragment.
