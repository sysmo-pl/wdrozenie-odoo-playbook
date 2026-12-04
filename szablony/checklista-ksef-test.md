# Szablon: test KSeF w Odoo przed uruchomieniem

Projekt: `[PROJ]` · Odoo: `[wersja, edycja, data kodu]` · Moduł KSeF: `[l10n_pl_edi / moduł dodatkowy + wersja]` · Środowisko KSeF: `[testowe]` · Data testu: `[data]`

Checklistę wypełnia się na kopii bazy, zanim pierwsza faktura pójdzie do produkcyjnego KSeF. Odpowiedzi i dowody (zrzuty, pliki XML, numery KSeF) trzymaj w prywatnej dokumentacji projektu. Nazwy przycisków i pól Odoo podajemy za angielską dokumentacją 20.0 i kodem modułu; w polskim interfejsie mogą brzmieć inaczej.

> Faktury w testowym KSeF nie mają skutków prawnych, ale według MF podany w nich NIP, nawet wygenerowany losowo, może dać podmiotowi o tym numerze dostęp do danych. Do testów nie używaj prawdziwych danych firmy i kontrahentów.

## Przygotowanie

- [ ] Ustalone, który system wystawia faktury do KSeF (Odoo czy program księgowy), dla których spółek i od kiedy.
- [ ] Odoo 18: kod serii 18.0 jest aktualny, a moduł `l10n_pl_edi` zainstalowany. Odoo 16–17: znana nazwa, wersja i dostawca modułu dodatkowego.
- [ ] **Kopia bazy wysyła do testowego API KSeF, nie do produkcji.** W kodzie `l10n_pl_edi` (gałęzie 18.0 i 19.0) adres wybiera parametr systemowy `l10n_pl_edi_ksef.mode`. Brak parametru oznacza produkcję (`api.ksef.mf.gov.pl`), wartość `test` adres `api-test.ksef.mf.gov.pl`. Sprawdź parametr po każdym odtworzeniu bazy z produkcji. Neutralizacja bazy (w 18.0 `data/neutralize.sql`) sama ustawia `test` i usuwa wgrane certyfikaty; odtworzenie kopii bez neutralizacji zostawia produkcję.
- [ ] Zaplanowane akcje Polish eInvoice (pobieranie faktur kosztowych, sprawdzanie statusu, odświeżanie tokenów) na kopii działają tylko wtedy, gdy parametr wskazuje środowisko testowe.
- [ ] Firma: kraj Polska i prawidłowy NIP. Kontrahenci testowi: kraj i NIP.
- [ ] Numeracja własna faktur ustalona dla każdej spółki i dziennika. Numer KSeF jej nie zastępuje (MF).

## Uwierzytelnienie i role

- [ ] Certyfikat KSeF dla środowiska testowego wgrany w Accounting ‣ Configuration ‣ Settings (opcja „Allow KSeF integration”): plik `.pem`, klucz prywatny, hasło z wniosku.
- [ ] Wpisano, na kogo wystawiono certyfikat, do kiedy jest ważny (MF: najwyżej 2 lata) i kto go odnowi. Według MF z certyfikatu wydanego osobie fizycznej korzysta tylko ta osoba, więc ustal z klientem, czyj certyfikat obsługuje wysyłkę z Odoo.
- [ ] Uprawnienia nadane w KSeF 2.0. Tokeny z KSeF 1.0 w KSeF 2.0 nie działają, uprawnienia też nie (wyjątek według MF: nadane przez ZAW-FA i właścicielskie).
- [ ] Role w Odoo: kto wysyła faktury do KSeF, kto widzi pobrane faktury kosztowe, kto zmienia ustawienia certyfikatu. Użytkownik bez uprawnień dostaje odmowę.

## Scenariusze wysyłki

| ID | Kroki | Oczekiwany wynik | Wynik / dowód |
|---|---|---|---|
| KSEF-01 | Zatwierdzona faktura krajowa, Send → „Send via KSeF (e-Faktura)” | Status „Sent (In Progress)”, kopia XML w historii (chatter) faktury; po „Check invoice status” status „Accepted” i numer KSeF | `[ ]` |
| KSEF-02 | Na fakturze z KSEF-01 przycisk „Check invoice UPO” | UPO do pobrania | `[ ]` |
| KSEF-03 | Faktura z kilkoma stawkami VAT używanymi przez firmę, w tym zwolnienie | Pozycje i stawki w XML zgodne z mapowaniem zatwierdzonym przez księgowość | `[ ]` |
| KSEF-04 | Faktura z danymi, które KSeF powinien odrzucić (`[jaki błąd]`) | Status „Rejected” z kodem i opisem; komunikat trafia do wyznaczonej osoby | `[ ]` |
| KSEF-05 | Odrzucona faktura: przywrócenie do szkicu, poprawa, ponowna wysyłka | Jedna faktura z jednym numerem KSeF, numer własny bez zmian | `[ ]` |
| KSEF-06 | Próba przywrócenia do szkicu faktury wysłanej lub przyjętej | Odmowa; błąd poprawia się korektą | `[ ]` |
| KSEF-07 | Korekta faktury z KSEF-01 | Rodzaj KOR, wskazana faktura pierwotna i jej numer KSeF | `[ ]` |
| KSEF-08 | Faktura zaliczkowa, potem rozliczeniowa, potem korekty obu | Rodzaje ZAL, ROZ, KOR_ZAL, KOR_ROZ | `[ ]` |
| KSEF-09 | Brak odpowiedzi KSeF w trakcie wysyłki (np. przerwane połączenie) | Faktura nie dostaje statusu „Accepted” bez potwierdzenia; przed ponowieniem sprawdzany jest status, a nie wysyłka drugi raz | `[ ]` |
| KSEF-10 | „Export FA(3) XML” | Plik zgodny z tym, co poszło do KSeF | `[ ]` |
| `[...]` | `[scenariusz klienta: waluta, kilka spółek, faktura do osoby fizycznej]` | `[ ]` | `[ ]` |

Statusy, przejścia do szkicu i rodzaje faktur KOR, ZAL, ROZ i ich korekty (KOR_ZAL, KOR_ROZ) sprawdziliśmy w kodzie modułu w gałęzi 18.0. W innej wersji lub module dodatkowym zachowanie może być inne.

## Niedostępność KSeF i tryby offline

Terminy przesłania faktury według MF:

| Tryb | Termin przesłania do KSeF |
|---|---|
| offline24 | nie później niż następnego dnia roboczego po dniu wystawienia |
| offline (niedostępność KSeF) | nie później niż następnego dnia roboczego po zakończeniu niedostępności |
| awaryjny (awaria ogłoszona w BIP MF) | w ciągu 7 dni roboczych od zakończenia awarii |
| awaria całkowita (komunikat np. w mediach, art. 106ng ustawy o VAT) | faktury wystawionej poza KSeF nie przesyła się po ustaniu awarii |

Faktura offline, której jeszcze nie przesłano, ma na wizualizacji dwa kody QR: „OFFLINE” i „CERTYFIKAT”. Do drugiego potrzebny jest certyfikat KSeF typu 2.

W kodzie `l10n_pl_edi` 18.0 funkcja wysyłki przyjmuje znacznik trybu offline, ale standardowa reakcja na niedostępność KSeF to błąd wysyłki. Sprawdź, co robi wersja klienta, zanim obiecasz wystawianie offline z Odoo.

- [ ] Procedura spisana: kto decyduje o trybie offline, gdzie to zapisuje, kto przesyła zaległe faktury i kto pilnuje terminu.
- [ ] Jeśli firma wystawia offline z Odoo: wizualizacja ma oba kody QR, certyfikat typu 2 jest wgrany, a po przesłaniu faktura dostaje numer KSeF.
- [ ] Jeśli nie wystawia: użytkownik widzi błąd wysyłki i wie, co robić dalej (zob. [AWR-06](../docs/21-incydenty-integracji-api.md#scenariusz-awr-06-niedostępność-ksef-lub-systemu-finansowego)).

## Faktury kosztowe

- [ ] Faktura wystawiona na firmę testową w testowym KSeF pojawia się w Odoo jako faktura dostawcy. Dokumentacja 20.0: pobieranie domyślnie co trzy godziny, częstotliwość w zaplanowanej akcji.
- [ ] Faktura wcześniej wpisana ręcznie nie tworzy duplikatu albo duplikat jest łatwo wykryć.
- [ ] Błąd pobrania (status „Fetch Failed”) ktoś zauważa i obsługuje.
- [ ] Księgowość wie, z którego pola Odoo wziąć datę otrzymania. Według MF faktura jest otrzymana w dniu nadania numeru KSeF.

## VAT, JPK i archiwum

- [ ] Od 1 lutego 2026 r. (JPK_V7M(3), JPK_V7K(3)) każda faktura w ewidencji ma numer KSeF albo oznaczenie OFF, BFK lub DI. Sprawdzone, czy numer KSeF z Odoo trafia tam, gdzie powstaje JPK (raport Odoo albo program księgowy).
- [ ] Faktura odrzucona i poprawiona ma w ewidencji jeden numer KSeF.
- [ ] XML zostaje w historii (chatter) faktury. UPO nie trzeba przechowywać poza KSeF (MF), firma zdecydowała, czy chce kopię.

## Przejście na produkcję

- [ ] Parametr `l10n_pl_edi_ksef.mode` na produkcji ustawiony na `prod` albo usunięty.
- [ ] Wgrany certyfikat produkcyjny; certyfikat testowy nie jest używany.
- [ ] Pierwsze faktury produkcyjne wysyła osoba z księgowości przy kimś z zespołu wdrożenia; status i numer KSeF sprawdzone ręcznie.
- [ ] Wynik testu dopisany do [checklisty Go-Live](checklista-go-live.md).

Wynik: `PASS / FAIL / PASS WARUNKOWY` · Wyjątki i właściciele: `[lista]` · Akceptacja księgowości: `[osoba/data]`

## Źródła (dostęp 4 grudnia 2026 r.)

- [Odoo 20.0: Poland](https://www.odoo.com/documentation/20.0/applications/finance/fiscal_localizations/poland.html): konfiguracja certyfikatu, wysyłka, status, UPO, pobieranie faktur kosztowych.
- Kod modułu `l10n_pl_edi`, repozytorium [odoo/odoo](https://github.com/odoo/odoo/tree/18.0/addons/l10n_pl_edi), gałąź 18.0 (`models/account_move.py`, `tools/ksef_api_service.py`, `data/neutralize.sql`, `data/ir_cron_data.xml`) i 19.0 (`tools/ksef_api_service.py`).
- [ksef.podatki.gov.pl: pytania i odpowiedzi KSeF 2.0](https://ksef.podatki.gov.pl/pytania-i-odpowiedzi-ksef-20/): środowiska, certyfikaty i tokeny, uprawnienia, tryby offline, kody QR, UPO, numer KSeF.
- ksef.podatki.gov.pl, KSeF 2.0: [tryb awaryjny](https://ksef.podatki.gov.pl/informacje-ogolne-ksef-20/tryb-awaryjny/) i [awaria całkowita](https://ksef.podatki.gov.pl/informacje-ogolne-ksef-20/awaria-calkowita/).
- [podatki.gov.pl: nowe wzory struktur JPK_VAT](https://www.podatki.gov.pl/aktualnosci/nowe-wzory-struktur-jpk_vat-dostepne-na-epuap): numer KSeF i oznaczenia OFF, BFK, DI od 1 lutego 2026 r.

Terminy obowiązku KSeF i decyzje do podjęcia z klientem: [rozdział 06, sekcja 6](../docs/06-konfiguracja-obszarow.md#6-ksef-w-odoo). To nie jest porada podatkowa; ustawienia zatwierdza księgowość klienta.
