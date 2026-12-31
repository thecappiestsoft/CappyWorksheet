# CappyWorksheet – karty pracy z listy słów

🌐 **Opis, zrzuty ekranu i wskazówki dla nauczycieli:** [CappyWorksheet na CappySoft.pl](https://cappysoft.pl/2026/12/25/cappyworksheet/)

**Aplikacja: https://app.cappysoft.pl/CappyWorksheet/**

Narzędzie dla nauczyciela. Wpisujesz słowa i ich wyjaśnienia albo tłumaczenia, a program układa z nich całą kartę pracy: na papier i online.

Otwórz `index.html` w przeglądarce. Nie trzeba niczego instalować ani zakładać konta. Aplikacja działa po polsku i po angielsku.

## Co jest w środku

- **Słowa:** wpisywanie, wklejanie dwóch kolumn z arkusza, plik CSV, 11 gotowych list.
- **Krzyżówka:** zwykła albo z hasłem w kolumnie.
- **Wykreślanka:** trzy poziomy kierunków, lista słów albo samych wyjaśnień, filtr przypadkowych brzydkich słów.
- **Dopasowanka:** łączenie liniami albo wpisywanie liter.
- **Luki w tekście:** klikasz słowa, które mają zniknąć; bank słów z mylącymi dodatkami.
- **Test ABC(D):** złe odpowiedzi pochodzą z tej samej listy.
- **Fiszki:** druk dwustronny (tył trafia w przód) albo jednostronny do złożenia.
- **Wydruk:** A4, miejsce na imię, klucz na osobnej stronie, kod QR do wersji online.
- **Online:** cała karta mieści się w adresie po znaku `#`, więc nie trafia na serwer. Uczeń rozwiązuje ją na telefonie lub komputerze i od razu widzi, co jest dobrze.

Polskie znaki są w siatkach zachowane. Można je też wyłączyć (Ł → L).

## Dobrze wiedzieć

- Wynik karty online widać tylko na ekranie ucznia. Odpowiedzi da się odczytać z adresu, więc jest to ćwiczenie, a nie sprawdzian.
- Bardzo długa lista daje długi link i nie mieści się w kodzie QR. Program o tym uprzedza.
- Karty zostają w przeglądarce nauczyciela. Na inny komputer przenosi się je plikiem.

## Testy

    node tools/test.js
    node tools/przegladarka.js

Drugi wymaga Chrome. `node tools/ogladanie.js` zapisuje zrzuty ekranów w `tools/out`.

Licencja MIT. © 2026 [CappySoft.pl](https://cappysoft.pl/)

## Program na Windows, macOS i Linux

Gotowe wersje, które działają bez internetu i przeglądarki, są w [wydaniach](https://github.com/thecappiestsoft/CappyWorksheet/releases/latest). Nie mają płatnego podpisu, więc przy pierwszym uruchomieniu system pokaże ostrzeżenie.

Buduje je GitHub Actions z folderu [`desktop/`](desktop): podnieś wersję w `desktop/package.json`, scal zmianę i dodaj tag z tym samym numerem, np. `v1.0.1`. Paczki trafią do szkicu wydania.
