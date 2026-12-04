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

---

Stan na 14 listopada 2026 r. Źródła: [rozdział 17](17-zrodla-wersje.md).
