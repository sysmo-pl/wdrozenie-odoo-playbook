# Zarządzanie zmianą i szkolenia użytkowników Odoo

Wdrożenie Odoo zmienia codzienną pracę ludzi, dlatego dla każdej roli trzeba ustalić, co przestaje robić, co zaczyna i jak potwierdzimy gotowość. Szkolenia prowadzi się na środowisku testowym, na zadaniach z rzeczywistej pracy, a adopcję mierzy się po starcie (np. odsetek procesów wykonanych w Odoo bez arkuszy).

Często problemem nie jest sam przycisk, tylko rozjazd między nowym procesem, odpowiedzialnością ludzi i ich wiedzą.

## 1. Mapa wpływu

Dla każdej roli ustal: co dziś robi, co przestaje robić, co musi zacząć robić, do jakich danych będzie mieć dostęp, kto zatwierdza, jak mierzymy adopcję. Nie zakładaj, że jeden film szkoleniowy wystarczy dla magazynu, finansów, produkcji i handlowców.

| Rola | Przykład zmiany | Jak potwierdzić gotowość |
|---|---|---|
| Handlowiec | Oferta i rabat według reguł, bez arkusza Excel | Sam wykonuje pełny scenariusz sprzedaży |
| Magazynier | Skanowanie partii i zatwierdzenie wydania | Obsłuży brak, zwrot, wydanie częściowe |
| Księgowa | Uzgodnienie faktur, korekt i płatności | Potwierdza wynik i ślad dla audytu |
| Kierownik | Decyzje i raporty, a nie ręczne obchodzenie procesu | Zatwierdza i sprawdza wyjątki |
| Administrator | Użytkownicy, uprawnienia, incydenty, backup | Przechodzi scenariusz operacyjny i eskalację |

## 2. Plan szkoleń

1. Zidentyfikuj grupy, ich liczbę i poziom znajomości systemów.
2. Dla każdej roli przygotuj 3–5 rzeczywistych zadań i przypadki błędne.
3. Przeprowadź szkolenie na STAGING z fikcyjnymi lub zanonimizowanymi danymi, bez efektów w produkcyjnych usługach zewnętrznych.
4. Przygotuj krótkie instrukcje „co zrobić, gdy…” z właściwym kanałem zgłoszeń.
5. Wykonaj próbę samodzielną użytkownika: trener nie może prowadzić każdego kliknięcia.
6. Po pierwszym tygodniu sprawdź, co nadal dzieje się poza Odoo i dlaczego.

## 3. Komunikacja wdrożenia

- Przed UAT: użytkownik wie, co będzie testował i co oznacza akceptacja.
- Przed Go-Live: termin, czas niedostępności, nowe zasady, dostęp do instrukcji, numer zgłoszeń, dostępność wsparcia.
- W dniu startu: jeden kanał statusowy, jasny sposób raportowania problemu i opublikowany właściciel.
- Po starcie: tygodniowe podsumowanie najczęstszych błędów i wskazówek.

## 4. Jak mierzyć adopcję

Przykładowe miary: odsetek zamówień wykonanych w Odoo bez Excela; liczba ręcznych korekt na 100 dokumentów; czas wykonania procesu; odsetek niezrealizowanych kroków; jakość danych obowiązkowych; liczba zgłoszeń szkoleniowych per rola. Porównuj do punktu odniesienia sprzed wdrożenia i nie używaj metryk do karania pojedynczych pracowników.

## 5. Bramka przed Go-Live

- [ ] Każda rola P0/P1 przeszła szkolenie oparte o proces, nie tylko o menu.
- [ ] Key users potrafią wykonać samodzielnie scenariusze UAT i obejścia awaryjne.
- [ ] Dostępy i instrukcje są gotowe, a kanał wsparcia działa.
- [ ] Użytkownicy rozumieją, które działania od dnia startu są zabronione w starym systemie.
- [ ] Właściciel biznesowy potwierdził przygotowanie organizacji.
