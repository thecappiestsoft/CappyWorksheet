# Dostępność – CappyWorksheet

Cel: WCAG 2.2, poziom AA. Wzorzec: cappy-a11y v1.
Ostatni przegląd: 2026-12-26 (axe-core w Chrome, obsługa klawiaturą sprawdzona skryptem, szerokość 320 px czyli powiększenie 400%, zwiększone odstępy tekstu, czytanie kodu).
Czytnik ekranu (NVDA) i test ręczny: jeszcze nie wykonane.

Błędy WCAG w axe przed i po poprawkach: 116 → 0. Liczone łącznie na wszystkich ekranach, po polsku i angielsku, przy 1280 i 320 px. Test automatyczny wykrywa tylko część problemów.

## Spełnione

- [x] Język strony zmienia się razem z przełącznikiem PL/EN (3.1.1)
- [x] Tytuł z nazwą aplikacji i bieżącego ekranu (2.4.2)
- [x] Jeden nagłówek główny na każdym ekranie, `<main>`, link „Przejdź do treści” (1.3.1, 2.4.1)
- [x] Fokus zostaje na miejscu po przerysowaniu ekranu, a po zmianie ekranu przechodzi na treść (2.4.3)
- [x] Widoczny fokus: niebieska obwódka, co najmniej 3 : 1 na tle strony (2.4.7, 1.4.11)
- [x] Obsługa klawiaturą, także w krzyżówce i wykreślance na karcie ucznia; brak pułapek (2.1.1, 2.1.2)
- [x] Brak skrótów jednoklawiszowych (2.1.4)
- [x] Kontrast tekstu co najmniej 4,5 : 1 (1.4.3)
- [x] Pola krzyżówki mają nazwę z numerem hasła, kierunkiem, numerem litery i wskazówką (1.3.1, 3.3.2)
- [x] Dobre i złe odpowiedzi mają znak ✓ albo ✗, nie tylko kolor (1.4.1, 3.3.1)
- [x] Znalezione słowo, połączona para, luka, fiszka i wynik są ogłaszane (4.1.3)
- [x] Słowa w obcym języku mają oznaczony język (3.1.2)
- [x] „Mniej ruchu” w oknie „Dane i ustawienia” zatrzymuje animacje (2.2.2)
- [x] Powiększenie 400% (320 px) bez przewijania strony w poziomie (1.4.10)
- [x] Zwiększone odstępy tekstu nie psują układu (1.4.12)
- [x] Cele kliknięcia co najmniej 24 px (2.5.8)

## Do zrobienia

- [ ] Test z NVDA i test ręczny klawiaturą.

## Znane ograniczenia

- Wydrukowana karta nie ma warstwy dla czytnika. Dostępna wersja to karta online.
- Na wąskim ekranie duża krzyżówka przewija się w bok we własnej ramce.

## Zgłaszanie problemów

Problemy z dostępnością: zakładka Issues w tym repozytorium albo kontakt przez cappysoft.pl.
