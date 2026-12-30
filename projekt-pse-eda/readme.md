# Analiza zapotrzebowania na moc w KSE (PSE, 2026)

## Pytania

1. Jak zmienia się zapotrzebowanie w ciągu doby i tygodnia?
2. Czym różni się dzień roboczy od weekendu?
3. Kiedy prognoza PSE myli się najbardziej?

## Dane

- Źródło: raport PSE „Zapotrzebowanie KSE” (prognoza i wykonanie), rozdzielczość 15 min.
- Zakres: 23.03–05.04.2026 oraz 01.09–30.11.2026 (10 080 rekordów, 105 dób).
- PSE pozwala pobierać maks. 2 tygodnie naraz, więc dane sklejono z 8 plików.
- Zmiana czasu: 29.03 (92 okresy), 25.10 (100 okresów, powtórzona godzina oznaczona przez PSE literą „a”).

## Najważniejsze wnioski

- W większości przypadków zapotrzebowanie jest przeszacowane. Niedoszacowania pojawiają się w godzinach nocnych, gdy cieżko przewidzieć ruch użytkowników.
- Błąd MAE oscyluje w okolicach 300 MW.
- Zapotrzebowanie na energie elektryczną idealnie pokazuje cykl dnia większości ludzi, który zaczyna się około godziny 7 i kończy w okolicach godziny 20.

## Narzędzia

Python, pandas, matplotlib
