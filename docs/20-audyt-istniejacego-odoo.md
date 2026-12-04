# Audyt istniejącego wdrożenia Odoo

Audyt istniejącej instalacji Odoo sprawdza 64 kontrole w 8 obszarach: governance, instalacja i wersja, uprawnienia, własne moduły i Studio, integracje, dane, operacje oraz kopie zapasowe i uruchomienia. Każda kontrola ma status, dowód, właściciela i wpływ (P0–P3); liczba zaliczonych punktów nie zastępuje oceny ryzyka: jedno P0 przeważa nad dziesiątkami pozytywnych wyników.

Cel: zidentyfikować luki przed przejęciem utrzymania, aktualizacją wersji, rozbudową lub ponownym wdrożeniem.  
Dla kogo: audytor wdrożeniowy, właściciel procesu, security, administrator Odoo, integrator.  
Ograniczenie: to narzędzie do audytu przygotowawczego, nie certyfikacja bezpieczeństwa, opinia podatkowa ani test penetracyjny. Weryfikacja produkcji wymaga upoważnienia i uzgodnionego zakresu.

## Metoda punktacji

Dla każdej kontroli wpisz `OK`, `NIE`, `N/D` lub `NIEZWERYFIKOWANO`; dołącz dowód, właściciela, wpływ i termin działania. `N/D` wymaga uzasadnienia. Nie przyznawaj punktów tylko na podstawie deklaracji.

- P0: wyciek danych, brak możliwości odtworzenia, niekontrolowane księgowanie lub utrata integralności danych. Wymaga natychmiastowej eskalacji i ograniczenia ryzyka.
- P1: krytyczny proces albo rozbieżność finansowo-magazynowa bez uzgodnionego obejścia. Ma pierwszeństwo przed rozwojem.
- P2: utrudnia działanie, ale istnieje bezpieczne obejście.
- P3: usprawnienie lub dług technologiczny o mniejszym wpływie.

Prosty wskaźnik orientacyjny: `kontrole OK / (OK + NIE + NIEZWERYFIKOWANO)`, wyłącznie do śledzenia postępu audytu, nie do oceny bezpieczeństwa procentem. Jedno P0 ma większe znaczenie niż kilkadziesiąt pozytywnych punktów.

## A. Cel biznesowy i governance (7)

- [ ] `AUD-GOV-01` Sponsor i właściciele procesów są nazwani.
- [ ] `AUD-GOV-02` Krytyczne procesy E2E i ich wyjątki mają udokumentowane schematy.
- [ ] `AUD-GOV-03` Wymagania mają ID, priorytet, test odbiorowy i zatwierdzenie.
- [ ] `AUD-GOV-04` Istnieje historia decyzji o customizacjach i odrzuceniu standardu.
- [ ] `AUD-GOV-05` Zmiany zakresu są akceptowane przez biznes.
- [ ] `AUD-GOV-06` Znane są KPI bazowe i właściciel pomiaru.
- [ ] `AUD-GOV-07` Nie ma nieopisanych, krytycznych procesów wykonywanych poza ERP.

## B. Instalacja, wersja i utrzymanie (7)

- [ ] `AUD-ENV-01` Znane są wersja, edycja, hosting, plan licencyjny i ograniczenia.
- [ ] `AUD-ENV-02` DEV, TEST/STAGING i PROD są odseparowane.
- [ ] `AUD-ENV-03` Kopie PROD na niższych środowiskach są neutralizowane i chronione.
- [ ] `AUD-ENV-04` Zespół ma listę modułów firm trzecich i ich zgodności.
- [ ] `AUD-ENV-05` Jest kontrolowany proces publikacji zmian i wycofania wydania.
- [ ] `AUD-ENV-06` Czas aktualizacji poprawek bezpieczeństwa jest określony.
- [ ] `AUD-ENV-07` Są opisane istotne usługi zewnętrzne, ich właściciele i zależności.

## C. Uprawnienia i ochrona danych (10)

- [ ] `AUD-SEC-01` Konta ludzkie są indywidualne, a konta integracyjne oddzielne.
- [ ] `AUD-SEC-02` Uprawnienia odpowiadają rolom biznesowym, nie kopiują admina.
- [ ] `AUD-SEC-03` Przetestowano ACL i record rules na rolach z wieloma grupami.
- [ ] `AUD-SEC-04` Przetestowano izolację danych między spółkami.
- [ ] `AUD-SEC-05` Portal i załączniki przeszły negatywne testy dostępu.
- [ ] `AUD-SEC-06` Procedura odebrania uprawnień obejmuje Odoo, hosting i API.
- [ ] `AUD-SEC-07` Sekrety znajdują się poza kodem i logami, mają właściciela rotacji.
- [ ] `AUD-SEC-08` Publiczne endpointy i eksporty mają kontrolę autoryzacji.
- [ ] `AUD-SEC-09` Dostępy administracyjne i MFA/SSO sprawdzono zgodnie z możliwościami wdrożenia.
- [ ] `AUD-SEC-10` Ochrona danych i retencja zostały uzgodnione z odpowiedzialnymi osobami.

## D. Custom Python, Studio i jakość (8)

- [ ] `AUD-DEV-01` Każdy własny moduł ma właściciela i powód biznesowy.
- [ ] `AUD-DEV-02` Nie ma nieuzasadnionego nadpisywania logiki standardu.
- [ ] `AUD-DEV-03` Nadmierne użycie `sudo()` i operacje bez kontroli ACL zostały przejrzane.
- [ ] `AUD-DEV-04` Zmiany modelu danych mają strategię migracji.
- [ ] `AUD-DEV-05` Testy obejmują role, multi-company i błędy transakcji.
- [ ] `AUD-DEV-06` Zmiany Studio są zinwentaryzowane i testowane po aktualizacjach.
- [ ] `AUD-DEV-07` Wydajność sprawdzano na realistycznych wolumenach.
- [ ] `AUD-DEV-08` Aktualizacja własnych modułów ma plan testów regresyjnych.

## E. Integracje API (9)

- [ ] `AUD-INT-01` Każdy przepływ ma właściciela danych i opis kierunku.
- [ ] `AUD-INT-02` Pola, statusy, podatki i jednostki miar są zmapowane.
- [ ] `AUD-INT-03` Istnieje trwały klucz deduplikacji skutków biznesowych.
- [ ] `AUD-INT-04` Retry i obsługa timeoutów nie tworzą duplikatów.
- [ ] `AUD-INT-05` Zdarzenia błędne trafiają do widocznej kolejki do rozpatrzenia.
- [ ] `AUD-INT-06` Uzgodnienie źródło–cel wykrywa pominięte i rozbieżne rekordy.
- [ ] `AUD-INT-07` Monitoring mierzy opóźnienie, błędy i najstarsze zaległe zdarzenie.
- [ ] `AUD-INT-08` Klucze API mają minimalne role i procedurę rotacji.
- [ ] `AUD-INT-09` Zależności od wersji interfejsu i planu Odoo są zapisane.

## F. Dane i migracja (7)

- [ ] `AUD-DAT-01` Istnieje inwentaryzacja źródeł i właścicieli danych.
- [ ] `AUD-DAT-02` Zdefiniowano stabilne identyfikatory i zasady łączenia duplikatów.
- [ ] `AUD-DAT-03` Uzgodniono liczby, ilości i wartości, nie tylko licznik rekordów.
- [ ] `AUD-DAT-04` Sprawdzono warianty produktów, UoM, partie i lokalizacje.
- [ ] `AUD-DAT-05` Powiązania w otwartych dokumentach są poprawne.
- [ ] `AUD-DAT-06` Finanse zatwierdziły salda i wymagane dokumenty.
- [ ] `AUD-DAT-07` Odchylenia po migracji mają status, właściciela i termin.

## G. Operacje sprzedaży, magazynu, finansów i produkcji (8)

- [ ] `AUD-OPS-01` Istnieje test od zapytania klienta do rozliczenia sprzedaży.
- [ ] `AUD-OPS-02` Obsłużono dostawę częściową, anulację, zwrot i reklamację.
- [ ] `AUD-OPS-03` Reguły rezerwacji i definicje stanów są uzgodnione.
- [ ] `AUD-OPS-04` Księgowość zaakceptowała podatki, waluty i zaokrąglenia.
- [ ] `AUD-OPS-05` Raporty pokazują uzgadnialne wartości.
- [ ] `AUD-OPS-06` Dla MRP sprawdzono BOM, jednostki, operacje i wyjątki, jeśli dotyczy.
- [ ] `AUD-OPS-07` Kontrole zatwierdzeń ograniczają możliwość obejścia procesu.
- [ ] `AUD-OPS-08` Testy odzwierciedlają szczytowe wolumeny i role.

## H. Backup, testy i Go-Live (8)

- [ ] `AUD-REL-01` Kopia obejmuje bazę, filestore i niezbędne zależności.
- [ ] `AUD-REL-02` Odtworzenie przetestowano na izolowanym środowisku.
- [ ] `AUD-REL-03` Znane są RPO i RTO, zaakceptowane przez biznes.
- [ ] `AUD-REL-04` Najważniejsze testy UAT mają dowód, wynik i podpis właściciela.
- [ ] `AUD-REL-05` Jest plan GO/NO-GO z kryteriami blokującymi.
- [ ] `AUD-REL-06` Jest plan cutover, właściciele okien i sposób wycofania.
- [ ] `AUD-REL-07` Po starcie określono dyżury i kanały zgłaszania incydentów.
- [ ] `AUD-REL-08` Krytyczne procesy mają runbook awaryjny.

Łącznie: 64 kontrole (7+7+10+8+9+7+8+8). Zakres jest celowo szeroki; wybierz sekcje istotne dla danej instalacji, ale nie pomijaj krytycznych kontroli bezpieczeństwa, spójności i odtwarzania.

## Przykładowy wynik audytu

> Instalacja hurtowni B2B: 64 kontrole, 51 `OK`, 9 `NIE`, 4 `NIEZWERYFIKOWANO`, 0 `N/D`. Wskaźnik kompletności potwierdzonych kontroli = 51/64 = 79,7%, ale nie jest to ocena bezpieczeństwa. Zidentyfikowano `P0`: brak testu restore oraz `P1`: retry importu zamówień tworzy duplikaty. Rekomendacja: przed rozwojem nowych raportów wykonać restore i naprawić import.

Ustalenia zapisuj w [karcie audytu](../szablony/karta-audytu.md).
