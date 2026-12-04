# Typowe błędy wdrożeń Odoo ERP

Z katalogu korzystamy na warsztatach FIT/GAP, przy UAT, przed Go-Live i przy audycie działającego systemu. Interfejsy i konfigurację trzeba potwierdzić dla instalacji klienta.

## Jak używać katalogu

1. Oddziel objaw zgłoszony przez użytkownika od przyczyny technicznej. „Odoo gubi zamówienia” jest objawem, a nie diagnozą.
2. Odtwórz problem na danych testowych, zachowując wersję Odoo, role, datę, integrację i sekwencję zdarzeń.
3. Zapisz dowody: ID testowe, licznik operacji, czas w systemach, komunikat błędu po anonimizacji, warunki wejścia. Nie kopiuj rzeczywistych logów na GitHub.
4. Oceń wpływ na pieniądze, stany, bezpieczeństwo i ciągłość procesu; dopiero potem wybierz obejście.
5. Zamknij problem, gdy istnieje test regresyjny i właściciel potwierdził jego wynik.

Przydatne: [karta incydentu integracji](../szablony/karta-incydentu-integracji.md), [scenariusz UAT](../szablony/scenariusz-uat.md), [rejestr ryzyk](../szablony/rejestr-ryzyk-decyzji.md).

## Szybki indeks: od objawu do dowodu

| ID | Objaw / pułapka | Co sprawdzić najpierw | Właściciel decyzji |
|---|---|---|---|
| ERR-01 | „Wymaganie jest zrobione”, a proces nie działa | Czy odbiór obejmował proces E2E i wyjątki | Właściciel procesu |
| ERR-02 | Niekończące się prośby o customizację | Czy istnieje opis problemu, FIT/GAP i próba standardu | Właściciel produktu (product owner) / PM |
| ERR-03 | Błędne kwoty po fakturowaniu | Waluta, podatki, zaokrąglenia, zasady księgowe, kolejność zdarzeń | Finanse |
| ERR-04 | Rozbieżne stany magazynowe | Jednostki miary, lokalizacje, rezerwacje, partie, moment synchronizacji | Kierownik magazynu |
| ERR-05 | Duplikaty zamówień z e-commerce | Klucz idempotencji i odpowiedź utracona po zapisie | Integrator |
| ERR-06 | Zamówienia „znikają” po błędzie API | Kolejka, stan zdarzenia, dead-letter, uzgodnienie źródło–cel | Integrator + biznes |
| ERR-07 | Migracja ma poprawną liczbę rekordów, ale złe dane | Relacje, referencje, mapowanie produktów, UoM, sumy kontrolne | Właściciel danych |
| ERR-08 | Klient portalu widzi obcy dokument | ACL, record rules, załączniki, kontroler, test IDOR | Security / tech lead |
| ERR-09 | Działa jako administrator, nie działa jako pracownik | Role, grupy, uprawnienia do powiązanych rekordów | Właściciel uprawnień |
| ERR-10 | Automatyzacja działa tylko w jednej spółce | Kontekst spółki i reguły dla danych współdzielonych | Tech lead |
| ERR-11 | Go-Live odłożony przez brak danych | Brak właściciela mapowania i próbnego importu | Sponsor + właściciel danych |
| ERR-12 | Proces działa, ale jest zbyt wolny | Wolumen, test szczytowy, zapytania, batch, harmonogram | Tech lead / IT |
| ERR-13 | Aktualizacja unieruchamia rozszerzenie | Zależności, usunięte API, migracja modelu, test upgrade'u | Tech lead |
| ERR-14 | Backup istnieje, restore nie działa | Baza + filestore, wersja, klucze, zależności, czas odtworzenia | IT / DevOps |
| ERR-15 | Dwie osoby potwierdziły ten sam dokument | Wyścig operacji, atomowość, powtórzenia, reguły biznesowe | Architekt rozwiązania |
| ERR-16 | Produkcja wystawia inne dokumenty niż UAT | Konfiguracja spółki, podatków, uprawnień, danych i środowiska | PM + finanse |
| ERR-17 | Użytkownicy obchodzą nowy proces Excelem | Wyjątki bez właściciela, szkolenie, czas realizacji i ergonomia | Właściciel procesu + lider zmiany |
| ERR-18 | Zewnętrzny system i Odoo podają inne statusy | Mapa stanów, właściciel prawdy, opóźnienie i reguła korekty | Integrator + właściciel |
| ERR-19 | Własne rozszerzenie usuwa cudze dane | Zakres `write`/`unlink`, prawa, weryfikacja domeny i skutków ubocznych | Tech lead |
| ERR-20 | Krytyczne blokady są wpisane jako „do poprawy po starcie” | Niezatwierdzony wyjątek od bramki Go/No-Go | Sponsor |

## Pięć kart diagnostycznych do przećwiczenia na zespole

### ERR-05: duplikat po timeoutcie API

Objaw: jedno zamówienie sklepu utworzyło dwa dokumenty Odoo. Hipotezy: brak jednoznacznego klucza z systemu źródłowego; retry działa na zasadzie „wyślij jeszcze raz”; pierwsza odpowiedź nie dotarła mimo zapisu w Odoo.

Pytania: Czy w bazie są oba identyfikatory zewnętrzne? Czy timeout nastąpił przed czy po zatwierdzeniu transakcji? Czy numer nadany w Odoo służy błędnie jako klucz importu?

Działanie: zatrzymaj automatyczne ponowienia dla tej grupy zdarzeń, uzgodnij listę external IDs i powiązanych dokumentów; korekty dokumentów wykonuj zgodnie z procedurą biznesową (nie usuwaj w ciemno). Dodaj trwałe odwzorowanie `(system, external_id, typ)` i test powtórzenia po utraconej odpowiedzi. Warunek zamknięcia: trzy powtórzenia zdarzenia dają jeden skutek biznesowy i widoczne potwierdzenie przetworzenia.

### ERR-07: pozornie udana migracja produktów

Objaw: 10 000 produktów w źródle i 10 000 produktów w Odoo, ale część zamówień wskazuje niewłaściwy wariant. Hipotezy: błędny join po nazwie, pomylenie szablonu i wariantu, ponowne użycie SKU lub brak mapowania jednostki miary.

Działanie: porównaj relacje `source_id → target_id`, warianty, UoM, waluty i powiązania w otwartych zamówieniach. Warunek zamknięcia: uzgodnione próbki krytycznych kategorii, 100% mapowań wymaganych identyfikatorów, brak niewyjaśnionych różnic w wartościach i ilościach.

### ERR-08: wyciek przez załącznik mimo poprawnego widoku

Objaw: użytkownik nie widzi faktury, ale jej załącznik można pobrać inną ścieżką. Hipotezy: uprawnienie do obiektu głównego nie jest respektowane w sposobie udostępniania pliku lub w kontrolerze; nieprawidłowa autoryzacja portalu.

Działanie: ogranicz ekspozycję zgodnie z procedurą incydentową, sprawdź wszystkie kanały dostępu (UI, eksport, bezpośredni adres, API, e-mail). Nie publikuj instrukcji wykorzystania podatności ani danych. Warunek zamknięcia: negatywne testy na kontach z różnych spółek/partnerów i przegląd powiązanych obiektów.

### ERR-12: spowolnienie po uruchomieniu automatyzacji

Objaw: potwierdzenie zamówienia zajmuje kilkanaście sekund zamiast kilku. Hipotezy: kosztowna reguła na każdym rekordzie, nadmiarowe odczyty, pętla wywołań, duży payload integracji lub blokady współbieżne.

Działanie: zbierz profil czasu wykonania na danych testowych odpowiadających produkcyjnym wolumenom; oddziel koszt ORM, SQL, sieci i kolejki. Nie naprawiaj wydajności przez wyłączanie kontroli dostępu. Warunek zamknięcia: z góry uzgodniony próg p95/p99 dla reprezentatywnego testu szczytowego.

### ERR-14: backup bez skutecznego odtworzenia

Objaw: administrator ma kopię bazy, lecz po restore brakuje części dokumentów i plików. Hipotezy: brak filestore, niezgodna wersja modułów, nieodtworzone klucze/usługi lub kopia niespójna czasowo.

Działanie: przeprowadź odtwarzanie na izolowanym środowisku, potwierdź otwarcie losowej próbki załączników, wykonaj krytyczny proces i zmierz czas. Warunek zamknięcia: udokumentowany test spełnia uzgodnione RTO/RPO.

## Klasyfikacja problemów na Go-Live

- **NO-GO bez dyskusji o obejściu:** możliwy wyciek danych, niezgodność finansowa lub magazynowa bez wyjaśnienia, brak sprawdzonego przywracania, brak kontroli duplikacji operacji krytycznych.
- Warunkowe GO wyłącznie z formalną akceptacją: istnieje bezpieczne obejście, określony właściciel, termin, monitoring i jasny zakres ryzyka.
- Po starcie: kwestie kosmetyczne i optymalizacyjne, które nie naruszają danych ani podstawowego procesu.

Zobacz także [testy UAT](11-testy-uat.md), [Go-Live](12-go-live.md) i [ryzyka](15-ryzyka-antywzorce.md). Po każdym incydencie dopisz test regresyjny i odpowiednią pozycję do rejestru ryzyk.
