# Dodaj error handling

## Cel
Retrofit istniejącego workflow o Retry / Error Trigger / walidację, bez zmiany jego głównej logiki.

## Kiedy używać
Workflow działa „happy path", ale nie radzi sobie z padami HTTP, niejednoznacznymi odpowiedziami LLM, duplikatami webhooków.

## Prompt do skopiowania

```markdown
Mam działający workflow n8n bez error handlingu. Dodaj error handling **bez zmiany głównej logiki**.

## Workflow
{{JSON}}

## Co ma dojść

### 1. Retry on Fail
Dla każdego noda HTTP / API zewnętrznego:
- 3 próby
- Odstęp 2s, exponential backoff (jeśli n8n wspiera)

### 2. Walidacja odpowiedzi LLM (jeśli jest HTTP DeepSeek)
- Code node po HTTP — sprawdza, czy `choices[0].message.content` parsuje się jako JSON.
- Jeśli nie — log do osobnego output (`error`), kontynuacja głównego pipeline tylko dla poprawnych.

### 3. Error Trigger workflow
Osobny mini-workflow, który:
- Odpala się na error w głównym workflow.
- Wysyła alert na Telegram (chat_id przez Credentials): nazwa workflow + nazwa noda + komunikat błędu.

### 4. Idempotencja (jeśli dotyczy)
{{Wskazujesz, czy któraś operacja musi być idempotentna — np. nie wyślij tego samego maila 2× — oraz jaki jest klucz dedup (e.g. message_id, hash treści)}}

## Format odpowiedzi
A) Co zmieniłeś — lista punktowa per node.
B) **Pełny JSON głównego workflow** (z dorzuconym Retry, walidatorem, ewentualną dedup).
C) **Pełny JSON Error Trigger workflow** (osobny).
D) Diagram Mermaid przedstawiający oba workflow obok siebie.

## Anty-wzorce do uniknięcia
- Code node z try/catch, gdy wystarczy Retry on Fail w UI.
- Dedup w pamięci procesu n8n — musi być w storage (Sheets / Postgres / SQLite).
- Alerty na każdy retry — to spam. Alert dopiero, gdy 3 retries zawiodły.
```

## Wskazówki
- Po retrofit zrób re-audit. **Punkt 3 (error handling) i punkt 7 (idempotencja)** powinny przeskoczyć z ❌ na ✅.
- Error Trigger workflow ma **własną** Telegram Credentials (osobny chat z alertami) — nie ten sam, na który idą normalne powiadomienia.
- Test: ręcznie wysyp błąd w głównym workflow (np. zmień URL HTTP na zły) — sprawdź, czy Error Trigger się odpalił.
