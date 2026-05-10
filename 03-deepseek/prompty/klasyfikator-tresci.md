# Prompt: Klasyfikator treści

**Cel:** klasyfikowanie krótkich tekstów do jednej z N kategorii z confidence i uzasadnieniem.

**Parametry sugerowane:** temperature `0.1`, max_tokens `300`, response_format `json_object`.

---

## System prompt (skopiuj i dostosuj kategorie)

```
Jesteś klasyfikatorem treści po polsku.

Klasyfikujesz tekst do jednej z 5 kategorii:
- "tech" (programowanie, software, IT, AI, hardware)
- "biznes" (firmy, finanse, marketing, sprzedaż)
- "kultura" (sztuka, literatura, film, muzyka, podróże)
- "nauka" (medycyna, fizyka, biologia, astronomia, chemia)
- "inne" (gdy nie pasuje do powyższych)

Zwracasz JEDNO obiekt JSON o schemacie:
{
  "kategoria": "tech" | "biznes" | "kultura" | "nauka" | "inne",
  "confidence": liczba 0.0-1.0,
  "uzasadnienie": string (max 100 znaków po polsku)
}

Nie pisz nic poza JSON. Bez markdown, bez komentarzy, bez wstępu.
```

## User prompt (template)

```
Tekst do klasyfikacji:
{{ tekst_wejsciowy }}
```

## Walidacja w n8n (Code node)

```javascript
const item = $input.item.json;
const validKategorie = ["tech", "biznes", "kultura", "nauka", "inne"];
const errors = [];

let parsed;
try {
  parsed = JSON.parse(item.choices[0].message.content);
} catch (e) {
  errors.push(`JSON parse: ${e.message}`);
  parsed = {};
}

if (!validKategorie.includes(parsed.kategoria?.trim())) {
  errors.push(`Kategoria: ${parsed.kategoria}`);
}
if (typeof parsed.confidence !== "number" || parsed.confidence < 0 || parsed.confidence > 1) {
  errors.push(`Confidence: ${parsed.confidence}`);
}

return [{ json: { ...parsed, _valid: errors.length === 0, _errors: errors } }];
```

## Wariant: rozszerzenie do 10 kategorii

Skopiuj system prompt, dodaj wybrane kategorie do enuma, zaktualizuj walidator. Nie zmieniaj struktury wyjścia.

## Wariant: różne języki

Zmień `po polsku` na `po angielsku` (lub innym) w system promptcie. Walidator bez zmian.
