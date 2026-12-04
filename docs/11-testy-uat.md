# Testy Odoo ERP: strategia, UAT i odbiór biznesowy

Testy akceptacyjne (UAT) potwierdzają, że użytkownicy biznesowi wykonają pełny proces na swoich rolach, na reprezentatywnych danych i z obsłużonymi wyjątkami. Każdy scenariusz ma siedem obowiązkowych pól, od powiązania z wymaganiem po podpis właściciela procesu. UAT kończy się, gdy krytyczne scenariusze przeszły, nie ma otwartych błędów blokujących (P0), a testy negatywne ról i integracji są zaliczone.

„Ekran się zapisuje” to dopiero początek testu.

## 1. Warstwy testów

| Warstwa | Wykonuje | Co jest dowodem |
|---|---|---|
| Testy modułowe / ORM | Developer | Logi automatycznych testów reguł, walidacji i bezpieczeństwa |
| Testy integracyjne | Developer/integrator | Kontrakty API, retry, duplikaty, zgubione odpowiedzi |
| Testy regresji | QA / zespół | Krytyczne ścieżki po zmianie kodu, modułów lub wersji |
| Testy end-to-end | Konsultant + biznes | Zamówienie → magazyn → faktura → płatność / korekta |
| UAT | Key users i właściciel procesu | Wykonany scenariusz, wynik, defekty, podpisany odbiór |
| Test wydajności | Tech lead / DevOps | Wynik przy realistycznym wolumenie i szczycie |
| Security test | Zespół + security | Odmowa dostępu i separacja spółek/portalu/API |
| Smoke po wdrożeniu | Zespół uruchomieniowy | Krótki test najważniejszych procesów produkcyjnych |

## 2. Każdy scenariusz ma siedem obowiązkowych pól

1. ID i powiązanie z REQ: np. `UAT-SAL-001` → `REQ-042`.
2. Cel biznesowy: co ma działać i dlaczego.
3. Warunki wejścia: użytkownik/rola, spółka, dane, integracja, status.
4. Kroki użytkownika: w języku procesu, możliwe do wykonania bez zgadywania.
5. Oczekiwany wynik: dokumenty, stan, powiadomienie, brak dostępu, log.
6. Dowód wykonania: wynik PASS/FAIL/BLOCKED, ID defektu, data, tester.
7. Akceptacja: właściciel procesu i ewentualne dopuszczalne obejście.

## 3. Przykładowe scenariusze end-to-end

### UAT-SAL-001: sprzedaż B2B z dostawą częściową

Warunki: klient ma dwie pozycje; jednej brakuje w magazynie. Użytkownik jest handlowcem w spółce A.

1. Utwórz ofertę, zastosuj właściwy cennik i potwierdź zamówienie.
2. Sprawdź rezerwację dostępnego towaru, status brakującego towaru i możliwość dostawy częściowej.
3. Wykonaj wydanie częściowe jako magazynier.
4. Sprawdź status zamówienia, stan i dane, które trafią do faktury (według reguł klienta).
5. Wygeneruj dokumenty do klienta i wykonaj uzgodnienie statusów w zewnętrznym systemie, jeśli dotyczy.

Oczekiwane: nie sprzedajemy dwóch razy tej samej partii; dokumenty mają właściwą ilość; pozostała część jest widoczna; integracja nie dubluje dokumentów.

### UAT-FIN-002: korekta po rozliczeniu częściowej płatności

Warunki: zamówienie zafakturowane, opłacone częściowo; zatwierdzone zasady księgowe przez klienta.

1. Spróbuj zmienić dokument rolą bez uprawnienia: musi zostać odrzucone.
2. Wykonaj zatwierdzony proces korekty przez uprawnionego użytkownika.
3. Potwierdź salda, zaległą kwotę i uzgodnienie w systemie księgowym / KSeF, jeśli dotyczy.

Oczekiwane: zachowana historia, brak „cichej edycji”, stan zgodny z zatwierdzonymi regułami finansów.

### UAT-INT-003: timeout po utworzeniu zamówienia przez API

Warunki: zewnętrzny system nadał stabilny identyfikator. Odpowiedź HTTP po stronie klienta gubi się po skutecznym zapisie.

1. Wyślij żądanie z testowym identyfikatorem.
2. Wymuś timeout po utworzeniu dokumentu.
3. Ponów żądanie z tym samym identyfikatorem.
4. Sprawdź liczbę dokumentów, referencje i monitoring.

Oczekiwane: jeden wynik biznesowy, oznaczenie ponowienia i brak potrzeby ręcznego usuwania dubletów.

### UAT-SEC-004: separacja danych spółek

Warunki: istnieją dwa testowe dokumenty, po jednym w spółce A i B; użytkownik A nie ma prawa do B.

1. Zaloguj się jako A i sprawdź listę, wyszukiwarkę, eksport, bezpośredni adres, raport i dostęp API odpowiedni do roli.
2. Spróbuj odczytać załącznik firmy B.

Oczekiwane: brak dostępu do dokumentu i jego danych, bez przypadkowego ujawnienia metadanych wrażliwych.

## 4. Dodatkowe przypadki, o których łatwo zapomnieć

- Korekta zamówienia po wydaniu, zwrot częściowy i ponowne wystawienie dokumentu.
- Zamówienie z 0 ilości, nietypową jednostką i produktem z numerem seryjnym.
- Różnica kursowa i zamówienie w innej walucie.
- Nieaktywny kontrahent / brak uprawnienia / nieprawidłowa firma.
- Awaria dostawcy API, wygaśnięcie klucza, retry po 429, worker offline.
- Szczytowy import 10× standardowego wolumenu.
- Zamknięcie okresu, korekty i historia zmian przy migracji.
- Druk/eksport i uprawnienia do załączników dla portalu oraz wewnętrznych grup.

## 5. Zarządzanie defektami

| Pole | Reguła |
|---|---|
| ID | `BUG-001` połączony z `UAT-XXX` i `REQ-XXX` |
| Reprodukcja | Kroki, dane testowe, rola, spółka, środowisko, wersja |
| Skutek | Utrata danych, brak procesu, błąd finansowy, opóźnienie, UX |
| Priorytet | Uzgodniony z biznesem i PM, nie tylko przez autora zgłoszenia |
| Naprawa | Właściciel, termin, test regresji i test ponowny przez zgłaszającego |
| Zamknięcie | Dowód retestu + akceptacja właściciela |

**Nie maskuj defektu przez zmianę oczekiwanego wyniku po fakcie.** Zmienione kryterium wymaga decyzji właściciela procesu.

## 6. Exit criteria: zakończenie UAT

- [ ] 100% krytycznych scenariuszy UAT wykonano albo mają formalnie zaakceptowany wyjątek, który nie narusza bezpieczeństwa, danych i prawa.
- [ ] Brak otwartych defektów blokujących (P0), a dla P1 istnieje uzgodniona decyzja GO/NO-GO.
- [ ] Przeprowadzono testy negatywne: role, spółki, błędne dane, ponowienia integracji.
- [ ] UAT wykonały właściwe osoby klienta, a nie tylko konsultanci.
- [ ] Akceptacja zawiera numer wersji/release, listę odchyleń i osobę podpisującą.
- [ ] Plan szkolenia i pomocy w pierwszych dniach jest gotowy.

Szablon: [scenariusz UAT](../szablony/scenariusz-uat.md) · [szkolenia](14-zmiana-i-szkolenia.md)

Scenariusze do ćwiczeń: [timeout sklepu](../przyklady/sklep-zamowienia-timeout.md) · [BOM i produkcja](../przyklady/produkcja-bom-zmiana.md) · [fakturowanie usług](../przyklady/uslugi-timesheet-fakturowanie.md).
