# FAQ: wdrożenie Odoo ERP

Pytania, które często słyszymy przy wdrożeniach Odoo. Każda odpowiedź odsyła do rozdziału ze szczegółami.

## 1. Od czego zacząć wdrożenie Odoo w firmie?

Od ustalenia celów, właścicieli procesów, zakresu pierwszej fazy oraz danych i integracji, które wpływają na start. Pierwszy rezultat to karta projektu i lista procesów krytycznych, nie lista ekranów do zrobienia. [Etapy wdrożenia](01-etapy-wdrozenia.md) i [pytania discovery](03-pytania-do-klienta.md).

## 2. Jakie pytania zadać klientowi na pierwszym warsztacie?

Zapytaj o najdroższe problemy, typowe i wyjątkowe przypadki, wolumeny, rolę decydenta, moment księgowania oraz kryterium udanego wdrożenia. Poproś o konkretny przykład dokumentu i jego przebiegu. [Bank 214 pytań](03-pytania-do-klienta.md).

## 3. Kiedy tworzyć własny moduł Python zamiast używać Odoo Studio?

Gdy wymagana jest nowa logika serwerowa lub spójna reguła biznesowa, której nie zapewnia standard, konfiguracja ani Studio w danej wersji i hostingu. Przed decyzją porównaj koszt utrzymania i ryzyka uprawnień. [Drzewo decyzji](19-drzewo-decyzyjne-customizacja.md).

## 4. Jak ograniczyć ryzyko przy dedykowanych modułach Odoo?

Wymagaj kryteriów odbioru, minimalnego zakresu modułu, testów ACL/record rules i multi-company, przeglądu `sudo()`, testów wydajności oraz planu aktualizacji. [Wzorce Python](23-wzorce-antywzorce-python.md).

## 5. Jak zapobiec zdublowaniu zamówień w integracji Odoo ze sklepem?

Stosuj stabilny klucz z systemu źródłowego, trwałe powiązanie ze skutkiem w Odoo, kontrolę współbieżności oraz bezpieczne wznowienie po timeoutcie. Sam retry bez deduplikacji nie wystarcza. [Scenariusz AWR-01](21-incydenty-integracji-api.md#scenariusz-awr-01-zamówienie-utworzone-odpowiedź-http-zaginęła).

## 6. Czy dwa wywołania JSON-2 API w Odoo tworzą jedną transakcję?

Nie. Według dokumentacji Odoo każde wywołanie JSON-2 (Odoo 19 i nowsze) działa we własnej transakcji SQL, zatwierdzanej po sukcesie i wycofywanej po błędzie. Krytyczny proces trzeba więc zaprojektować jako jedną metodę po stronie serwera (np. w module dedykowanym) albo jako jawny proces wieloetapowy z kompensacją. [Scenariusz AWR-04](21-incydenty-integracji-api.md), [oficjalna dokumentacja](https://www.odoo.com/documentation/20.0/developer/reference/external_api.html).

## 7. Jak sprawdzić poprawność migracji danych do Odoo?

Nie wystarczy policzyć rekordów. Uzgodnij klucze, relacje, ilości per magazyn/partia, wartości per spółka/waluta i otwarte dokumenty; biznes musi podpisać wynik próbnego importu. [Kontrola migracji](22-migracja-problemy-kontrola.md).

## 8. Jak przeprowadzić testy UAT Odoo?

Pokaż pełny proces E2E, a następnie przetestuj wyjątki: brak towaru, błędne uprawnienie, opóźnioną płatność, timeout API i korektę dokumentu. Każdy przypadek musi mieć rolę, dane wejściowe, oczekiwany wynik i dowód. [Testy UAT](11-testy-uat.md).

## 9. Kiedy wstrzymać Go-Live Odoo?

Gdy istnieje ryzyko niekontrolowanego wycieku, poważnej rozbieżności danych, zdublowania krytycznych operacji albo gdy nie sprawdzono przywracania systemu. Decyzję podejmuje uprawniony sponsor na podstawie bramek jakości. [Go-Live](12-go-live.md).

## 10. Jak audytować istniejącą instalację Odoo przed rozbudową?

Sprawdź procesy, edycję i hosting, role, moduły Python, integracje, migracje, backup, proces wydawniczy i testy. Każdej kontroli przypisz dowód oraz wpływ; liczba odhaczonych punktów nie zastępuje oceny ryzyka. [Audyt: 64 kontrole](20-audyt-istniejacego-odoo.md).

## 11. Skąd biorą się rozbieżności magazynowe?

Nie ma jednej przyczyny. Weryfikuj definicję dostępności, rezerwacje, jednostki miar, lokalizacje, partie i opóźnienie integracji, zanim zmienisz logikę Odoo. [Katalog błędów](18-katalog-bledow-wdrozen.md).

## 12. Jak chronić dane różnych spółek w jednej instalacji Odoo?

Zaprojektuj reguły dostępu do rekordów, relacje, załączniki i raporty, a następnie przetestuj użytkowników mających jedną i wiele spółek. Ukrycie widoku nie jest mechanizmem bezpieczeństwa. [Bezpieczeństwo](10-bezpieczenstwo.md).

## 13. Czy Odoo Online pozwala instalować własne moduły Python?

Nie. Dokumentacja Odoo stwierdza, że Odoo Online nie jest kompatybilne z niestandardowymi aplikacjami; zmiany w granicach Studio są możliwe w planie, który obejmuje Studio. Jeśli projekt wymaga własnych modułów Python, wybierz Odoo.sh albo instalację własną (on-premise). [Architektura i hosting](05-architektura-srodowiska.md).

## 14. Jak prowadzić decyzje architektoniczne, aby upgrade był łatwiejszy?

Dla każdej niestandardowej decyzji zapisz kontekst, warianty, wybór, ryzyko, właściciela i moment ponownego przeglądu. To pozwala ponownie ocenić decyzję po zmianie wersji, zamiast zgadywać intencje poprzedniego zespołu. [Przykłady ADR](24-decyzje-architektoniczne-adr.md).

## 15. Czy KSeF można traktować jak zwykłą integrację faktur?

Nie w pełni. Poza interfejsem technicznym liczą się znaczenie statusów (wysłano, przyjęto, odrzucono), potwierdzenia, tryby awaryjne i obowiązki prawno-księgowe, które muszą potwierdzić odpowiedzialne osoby. Nie ponawiaj automatycznie wysyłki bez sprawdzenia stanu dokumentu w KSeF. [Scenariusz AWR-06](21-incydenty-integracji-api.md) i [KSeF w Odoo](06-konfiguracja-obszarow.md#6-ksef-w-odoo).

## 16. Czy Odoo obsługuje KSeF?

Tak. Od Odoo 18 lokalizacja polska zawiera standardowy moduł `l10n_pl_edi` (Community i Enterprise), który generuje fakturę w strukturze FA(3), wysyła ją do KSeF i pobiera faktury kosztowe; w dokumentacji Odoo 20.0 uwierzytelnienie opisano certyfikatem KSeF. Moduł jest w aktualnym kodzie serii 18.0: starsze instalacje Odoo 18 wymagają aktualizacji kodu. W Odoo 16–17 standardowej obsługi nie ma: potrzebny jest moduł dodatkowy (zewnętrzny lub dedykowany) albo aktualizacja do wersji 18 lub nowszej. Terminy obowiązku KSeF i zasady trybów awaryjnych sprawdzaj na [ksef.podatki.gov.pl](https://ksef.podatki.gov.pl/). [KSeF w Odoo](06-konfiguracja-obszarow.md#6-ksef-w-odoo).

## 17. Odoo Community czy Enterprise?

Odoo opisuje Community jako wersję open source, a Enterprise jako wersję licencjonowaną, zbudowaną na Community. Różnica ma znaczenie projektowe, nie tylko kosztowe. Odoo Studio jest tylko w Enterprise, a hosting u producenta (Odoo Online, Odoo.sh) działa w ramach planów z cennika Odoo (Odoo.sh tylko w planie Custom). Community instaluje się na własnym serwerze; za aktualizacje, kopie zapasowe i bezpieczeństwo odpowiada wtedy firma albo jej dostawca. Moduł KSeF `l10n_pl_edi` jest w obu edycjach (od Odoo 18).

Przed wyborem sprawdź na [porównaniu edycji](https://www.odoo.com/page/editions), czy aplikacje z procesów krytycznych są w Community. Przejście z Community na Enterprise na własnym serwerze dokumentacja Odoo 20.0 opisuje jako: kopia zapasowa bazy, dołożenie kodu Enterprise (pakiet, instalator albo ścieżka addons), instalacja modułu `web_enterprise` i wpisanie kodu subskrypcji ([instrukcja](https://www.odoo.com/documentation/20.0/administration/on_premise/community_to_enterprise.html)). Decyzję zapisz jako ADR. [Architektura i hosting](05-architektura-srodowiska.md), [ADR](24-decyzje-architektoniczne-adr.md).

## 18. Odoo Online, Odoo.sh czy własny serwer?

Zacznij od pytania, czy projekt potrzebuje własnych modułów Python. Odoo Online ich nie przyjmie: dokumentacja Odoo 20.0 stwierdza, że nie jest kompatybilne z aplikacjami niestandardowymi (zob. pytanie 13). Odoo.sh to platforma chmurowa producenta, w której własne moduły trafiają do gałęzi repozytorium GitHub; do uruchomienia projektu potrzebny jest kod subskrypcji Enterprise obejmującej Odoo.sh. Własny serwer (on-premise) daje pełną kontrolę nad modułami i infrastrukturą, ale też pełną odpowiedzialność za aktualizacje, backup i monitoring.

Zmiana hostingu później jest możliwa, z ograniczeniami. Przed przeniesieniem do Odoo Online trzeba odinstalować aplikacje niestandardowe, a wersje pośrednie Odoo Online nie są obsługiwane przez Odoo.sh ani on-premise (baza wymaga najpierw aktualizacji do kolejnej wersji głównej). Źródła: [hosting (20.0)](https://www.odoo.com/documentation/20.0/administration/hosting.html), [Odoo.sh: tworzenie projektu (20.0)](https://www.odoo.com/documentation/20.0/administration/odoo_sh/getting_started/create.html). [Architektura i hosting](05-architektura-srodowiska.md).

## 19. Jak wygląda licencjonowanie Odoo i kto ma prawa do własnych modułów?

Według strony licencji w dokumentacji Odoo 20.0 (opis dla Odoo 19) Community jest na licencji LGPLv3, a Enterprise na Odoo Enterprise Edition License v1.0. Licencja Enterprise pozwala tworzyć moduły oparte na oprogramowaniu i rozpowszechniać je na wybranej licencji, pod warunkiem że jest ona zgodna z warunkami licencji Enterprise. Samo oprogramowanie Enterprise można używać tylko z ważną subskrypcją na właściwą liczbę użytkowników. Licencja Odoo nie rozstrzyga, czy prawa do kodu dedykowanego modułu ma klient, czy wykonawca. To ustala umowa, więc zapisz w niej przeniesienie praw lub licencję oraz dostęp do repozytorium. To opis licencji producenta, nie porada prawna; przy umowie skonsultuj się z prawnikiem. Aplikacje publikowane przez Odoo SA (w tym motywy stron) mają, o ile nie zaznaczono inaczej, Odoo Proprietary License v1.0. Licencję każdego modułu z rynku aplikacji sprawdź osobno.

Subskrypcja Enterprise to osobna sprawa: cennik Odoo pokazuje plany One App Free, Standard i Custom, płatne za użytkownika miesięcznie (poza planem darmowym). Hosting Odoo.sh, instalacja własna Enterprise, zewnętrzne API i Studio są w planie Custom (Studio także w One App Free, jako jedyna wybrana aplikacja), a koszt hostingu Odoo.sh nie wchodzi w cenę planu. Kwoty i warunki sprawdź w [cenniku Odoo](https://www.odoo.com/pricing) w dniu decyzji. Źródła: [licencje](https://www.odoo.com/documentation/20.0/legal/licenses.html), [cennik](https://www.odoo.com/pricing) (odczyt 10 grudnia 2026 r.).

---

Stan na 14 listopada 2026 r., pytania 17–19: 10 grudnia 2026 r. Źródła: [rozdział 17](17-zrodla-wersje.md).
