# Checkpointy kursu

> 5 standalone testów zaliczeniowych po wybranych modułach.
> Format: pytania kontrolne (semantyczne, nie quiz) + zadanie praktyczne / lista weryfikacyjna.

| Plik | Po module | Czas | Forma |
|---|---|---|---|
| [`M1-checkpoint.md`](./M1-checkpoint.md) | M1 Fundamenty | ~45 min | 4 pytania + mapa procesów |
| [`M2-checkpoint.md`](./M2-checkpoint.md) | M2 Wokabular n8n | ~60 min | 4 pytania + mini-projekt API→TG |
| [`M3-checkpoint.md`](./M3-checkpoint.md) | M3 DeepSeek | ~75 min | 4 pytania + Kategoryzator |
| [`M5-checkpoint.md`](./M5-checkpoint.md) | M5 Research Assistant | 3 dni produkcyjne | 4 pyt. + 10-pkt + obserwacja |
| [`M7-checkpoint.md`](./M7-checkpoint.md) | M7 Inbox Agent | 7 dni produkcyjne | 4 pyt. + regression + procedura włączenia |

## Dlaczego nie 9 checkpointów (po jednym per moduł)?

- **M0** — to przygotowanie środowiska, „działa / nie działa" wystarczy.
- **M4** — Decision Point #1 (filozofia architekt+AI) zastępuje checkpoint.
- **M6** — checkpoint w `MODUŁ.md` jest wystarczający (regulamin + 30 wzorców = artefakty oceniane same w sobie).
- **M8** — checkpoint w `MODUŁ.md` (10 pkt operacyjnych: Debian / Docker / backup / migracja / Kuma).
- **M9** — Checkpoint końcowy + Decision Point #2 (świadoma decyzja zamykająca kurs).

5 wybranych = punkty, w których **musisz mieć działający artefakt**, by iść dalej. Reszta to ciągłość projektowa.

## Jak używać

1. Wykonujesz moduł (lekcje + ćwiczenia).
2. Otwierasz `M<N>-checkpoint.md`.
3. **Solo**: odpowiadasz na pytania, robisz zadanie praktyczne.
4. Porównujesz z odpowiedziami wzorcowymi (w pliku checkpointu).
5. Oznaczasz `M<N> ✅ <data>` w `POSTĘP.md`.

## Filozofia checkpointów

- **Pytania semantyczne, nie quiz.** Cel: czy rozumiesz, nie czy znasz cytat z lekcji.
- **Zadanie praktyczne = artefakt.** Coś, co możesz pokazać (workflow JSON, mapa, log w Sheets).
- **Brak ocen, brak punktów.** Zaliczone = idziesz dalej. Nie zaliczone = wracasz do konkretnej lekcji (każdy checkpoint wskazuje pułapki).
- **Dni produkcyjne (M5, M7) = czas, nie liczba ćwiczeń.** Sygnał, że ekosystem nie psuje się sam z siebie.
