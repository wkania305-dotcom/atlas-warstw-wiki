# Dziennik użycia AI

Zapisuj tu każde istotne pytanie do narzędzia AI (czat, generator kodu, asystent w edytorze). Deklaracja jest obowiązkowa, także wtedy, gdy z AI nie korzystasz: wpisz wtedy wiersz „nie korzystałem” przy danym ćwiczeniu.

Odpowiedź AI nie jest źródłem, dopóki jej nie sprawdzisz. Wpis z wynikiem **błąd** zostaw — nie kasuj go po poprawce. Takie wpisy przydają się na ćwiczeniu 6 i w muzeum błędów.

Data w postaci `RRRR-MM-DD`. W kolumnie „wynik” wpisz `OK` albo `błąd`.

| Data | Ćwiczenie | Narzędzie | Czego zapytałem (prompt) | Skrót odpowiedzi | Jak sprawdziłem | Wynik |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-13 | 1 | Gemini | Napisz funkcje naBity i naHex w JavaScript zwracające tekst bez przedrostków dla pliku index.html | liczba.toString(2) oraz liczba.toString(16).toUpperCase() | Uruchomiłam „Sprawdź przykłady” na GitHub Pages (5/5 OK) i przeliczyłam ręcznie: 13 = 8 + 4 + 1, czyli binarnie 1101, hex D | OK |
| 2026-12-13 | 1 | Gemini | Jak dodać informację o parzystości liczby do wyniku konwertera w index.html (poziom 1)? | Warunek odczyt.liczba % 2 === 0 dopisany do miejsce.textContent | Przetestowałam na GitHub Pages dla 13 (nieparzysta) oraz sprawdziłam, że przykłady z karty nadal dają 5/5 OK | OK |
| 2026-12-13 | 1 | Gemini | Pomóż dobrać i zapisać własne przypadki testowe do tablicy mojeTesty w index.html (poziom 2) | Trzy obiekty w tablicy mojeTesty dla liczb 0, 256 i 30 | Przeliczyłam ręcznie (256 = 2^8, czyli binarnie 100000000, hex 100; 30 = 16 + 8 + 4 + 2, czyli binarnie 11110, hex 1E) i kliknęłam „Sprawdź przykłady” — 3/3 OK | OK |
| 2026-12-13 | 1 | Gemini | Dodaj do cw1-bity/index.htm, hex na kolor RGB z podglądem koloru | Formularz formularz-rgb oraz funkcja hexNaRgb dzieląca 6 znaków hex na pary R, G, B przez parseInt(..., 16) | Sprawdziłam na GitHub Pages dla #FF8000 (FF = 255, 80 = 128, 00 = 0, więc rgb(255, 128, 0) i pomarańczowy podgląd) oraz potwierdziłam, że stare testy nadal dają OK | OK |
| 2026-12-13 | 2 | Gemini | Pomóż uzupełnić dwa pola „uzupełnij” w schemacie blokowym i napisać sekcję „Mój opis” dla wyszukiwania liniowego i binarnego w cw2-algorytmy/README.md (poziom 0) | Wpisanie zwrotu „nie znaleziono” oraz zwiększania i i kroków o 1 w schemacie, a także cztery zdania opisujące oba algorytmy | Prześledziłam kroki na schemacie blokowym i sprawdziłam w podglądzie na GitHubie, czy opis i schemat poprawnie się wyświetlają | OK |
## Czego tu nie wpisuj

- haseł, kluczy API, tokenów, ciasteczek sesji,
- imienia i nazwiska, numeru albumu, adresu, numeru PESEL, prywatnych wiadomości,
- całych zrzutów czatu, jeśli zawierają cokolwiek z listy powyżej — wystarczy skrót.
