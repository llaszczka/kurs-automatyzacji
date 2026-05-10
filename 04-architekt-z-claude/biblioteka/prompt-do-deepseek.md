# Prompt do DeepSeek — meta-prompt do generowania system promptów

## Cel
Wygenerować dobry **system prompt** dla noda HTTP DeepSeek (M3 stylem). Output: prompt + suggested params + walidator JSON.

## Kiedy używać
Budujesz workflow, w którym DeepSeek ma wykonać konkretne zadanie tekstowe (klasyfikacja, ekstrakcja, podsumowanie, transformacja). Chcesz **structured output**, nie luźnego tekstu.

## Prompt do skopiowania

```markdown
Pomóż mi napisać **system prompt dla DeepSeek**, którego użyję w nodzie HTTP w n8n.

## Zadanie LLM
{{Co konkretnie ma robić — np. „klasyfikować maile do 5 kategorii", „ekstraktować dane z PDF do schematu X", „streszczać artykuł do 3 zdań po polsku"}}

## Wejście
- Format: {{plain text / HTML / JSON / inne}}
- Długość typowa: {{liczba znaków / tokenów}}
- Przykładowy input: {{wklej 1-3 przykłady}}

## Wyjście
- Format: **JSON** (response_format `json_object`).
- Schemat (TypeScript-like):
  ```
  {
    {{POLE_1}}: {{TYP}},
    {{POLE_2}}: {{TYP}},
    {{...}}
  }
  ```
- Przykład poprawnego output: {{wklej 1 przykład}}

## Ograniczenia
- Język wyjścia: {{polski / angielski / inny}}.
- Maks tokens: {{300 / 500 / 1000}}.
- Temperatura: {{0.0-0.3 dla klasyfikacji, 0.5-0.7 dla streszczeń}}.

## Format odpowiedzi
A) **System prompt** — gotowy do wklejenia w pole `messages[0].content`. Po polsku, z jasnym zakazem markdown / komentarzy.
B) **User prompt template** — z {{ tekst_wejsciowy }} jako placeholder.
C) **Sugerowane parametry HTTP** — temperature, max_tokens, response_format.
D) **Walidator (Code node)** — JS sprawdzający `JSON.parse` + każde pole z schematu (typ, zakres). Output: `{ ...parsed, _valid: bool, _errors: [] }`.
E) **3 testowe inputy + oczekiwany output** — do mikro-testu po implementacji.

## Anty-wzorce do uniknięcia
- System prompt po angielsku, gdy zadanie po polsku (gorsza jakość).
- Prompt dłuższy niż 200 słów (gubi cache hit).
- Brak jednoznacznego „nie pisz nic poza JSON" (model wstawi markdown).
- Walidator bez fallbacku na nie-JSON (workflow padnie przy 1 dziwnej odpowiedzi).
```

## Wskazówki
- Zachowaj dobry system prompt w `03-deepseek/prompty/{{nazwa}}.md` — buduje Twoją bibliotekę.
- Stały system prompt = **cache hit** w DeepSeek = niższy koszt. Trzymaj ten sam dla wielu wywołań.
- Mikro-test: 3 inputy, sprawdź `_valid` z walidatora. Akceptujesz, gdy 3/3 ✅.
