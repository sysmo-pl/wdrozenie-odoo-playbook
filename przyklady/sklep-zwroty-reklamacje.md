# Scenariusz projektowy: zwroty i reklamacje w sklepie zintegrowanym z Odoo

Fikcyjny sklep B sprzedaje akcesoria rowerowe konsumentom i małym firmom. Zamówienia przychodzą ze sklepu internetowego, a Odoo prowadzi magazyn, faktury wysyłane do KSeF i rozrachunki. Około 4% zamówień wraca jako zwrot albo reklamacja. Cel: każdy zwrot ma w Odoo komplet, czyli przyjęcie towaru, korektę, zwrot pieniędzy i status widoczny dla klienta w sklepie, a księgowość nie uzgadnia tego ręcznie w arkuszu.

## Zwrot, reklamacja i zwrot B2B

Na pierwszym warsztacie rozdzielamy trzy sprawy, bo każda kończy się inaczej:

- odstąpienie od umowy przez konsumenta: towar wraca do sklepu, a sklep oddaje pieniądze;
- reklamacja: towar ocenia magazyn lub serwis, a wynikiem może być naprawa, wymiana, obniżenie ceny albo zwrot pieniędzy;
- zwrot od klienta firmowego na podstawie umowy handlowej, często rozliczany potrąceniem z kolejną fakturą.

Terminy i obowiązki wobec konsumenta wynikają z przepisów. Ustala je klient ze swoim prawnikiem, zespół wdrożeniowy przenosi je do konfiguracji.

## Jak to wygląda w standardowym Odoo

Dokumentacja Odoo 20.0 (strona „Returns and refunds” w aplikacji Sales) opisuje dwie ścieżki. Nazwy przycisków podajemy jak w angielskiej dokumentacji.

1. Zwrot przed fakturą: na zatwierdzonym wydaniu przycisk Return tworzy operację przyjęcia zwracanego towaru (reverse transfer). Po zatwierdzeniu przyjęcia ilość dostarczona na zamówieniu spada, więc przy fakturowaniu według ilości dostarczonych późniejsza faktura obejmie tylko to, co klient zatrzymał.
2. Zwrot po fakturze: przyjęcie w magazynie tak samo, a potem przycisk Credit Note na fakturze. Opcja Reverse tworzy szkic korekty, który można zmienić, np. zostawić tylko zwracane pozycje. Reverse and Create Invoice tworzy zatwierdzoną korektę rozliczoną z fakturą i nowy szkic faktury.

Według strony „Credit notes and refunds” (20.0) sama korekta nie przesyła pieniędzy, zwrot trzeba zarejestrować jako płatność. Strona „Payment providers” (20.0) dodaje, że jeśli operator płatności to obsługuje, zwrot zleca się z Odoo przyciskiem Refund na płatności klienta. Tabela na tej stronie podaje zwroty pełne i częściowe dla Stripe i Adyen, a tylko pełne dla Authorize.Net. Dla operatora, z którego korzysta sklep klienta, trzeba sprawdzić obsługę w wersji klienta albo założyć zwrot poza Odoo.

Jeżeli klient używa aplikacji Helpdesk (edycja Enterprise), ze zgłoszenia można wystawić korektę, utworzyć zwrot produktu albo zlecić naprawę (strona „After-Sales services”, 20.0); naprawa wymaga aplikacji Repairs. Numer zgłoszenia zwrotu, powód i decyzję reklamacyjną trzeba gdzieś przechowywać: w zgłoszeniu Helpdesk, w polu na dokumencie zwrotu albo w module dodatkowym. To decyzja z analizy, nie szczegół implementacji.

## KSeF: korekta zamiast poprawiania faktury

Faktury przyjętej przez KSeF nie poprawia się ani nie cofa do szkicu, zmianę robi się fakturą korygującą. W module `l10n_pl_edi` (kod gałęzi 18.0, sprawdzony 4 grudnia 2026 r.) korekta ma rodzaj KOR i wskazuje fakturę pierwotną z jej numerem KSeF, a korekty faktur zaliczkowych i rozliczeniowych mają osobne rodzaje KOR_ZAL i KOR_ROZ. Przebieg testujemy według [szablonu testu KSeF](../szablony/checklista-ksef-test.md), punkty KSEF-06 do KSEF-08.

Dla integracji ze sklepem wynika z tego kilka rzeczy:

- korekta nie powstaje w sklepie; sklep może o nią poprosić, a dokument i jego wysyłkę prowadzi Odoo;
- trzeba zdecydować, czy zwrot pieniędzy czeka na przyjęcie korekty przez KSeF; jeśli tak, potrzebna jest obsługa odrzucenia (komunikat dla księgowości, ponowna wysyłka, status w sklepie);
- kilka zwrotów częściowych z jednej faktury to kilka korekt albo jedna korekta obejmująca kilka zwrotów, i to rozstrzyga księgowość klienta, nie integrator.

## Statusy w sklepie

Każdy status ma jednego właściciela. Sklep nie wylicza „zwrócono pieniądze” z własnych danych, jeśli zwrot zlecił Odoo.

| Status widoczny dla klienta | Zdarzenie źródłowe | Kierunek |
|---|---|---|
| Zgłoszony | Formularz zwrotu w sklepie | sklep → Odoo |
| Przyjęty w magazynie | Zatwierdzone przyjęcie zwrotu | Odoo → sklep |
| Reklamacja uznana / odrzucona | Decyzja zapisana w zgłoszeniu | Odoo → sklep |
| Korekta wystawiona | Korekta zatwierdzona (i przyjęta w KSeF, jeśli tak ustalono) | Odoo → sklep |
| Pieniądze zwrócone | Płatność zwrotna potwierdzona przez operatora | Odoo albo operator → sklep |

## Typowe błędy integracji

1. Podwójny zwrot pieniędzy. Sklep oddaje pieniądze przez panel bramki płatniczej, a księgowość niezależnie klika Refund w Odoo. Zlecać zwrot może tylko jedna ścieżka, druga go odnotowuje.
2. Ponowiony webhook zwrotu tworzy drugie przyjęcie na magazyn. Potrzebny jest trwały klucz zgłoszenia zwrotu, tak jak klucz zamówienia w [przykładzie z utraconą odpowiedzią API](sklep-zamowienia-timeout.md).
3. Korekta bez fizycznego przyjęcia towaru albo przyjęcie bez korekty. Pomaga codzienny raport zwrotów niedomkniętych dłużej niż ustalony termin.
4. Rabat na całe zamówienie (kupon) rozłożony na pozycje inaczej w sklepie i w Odoo. Kwota korekty różni się wtedy o grosze od kwoty zwróconej klientowi.
5. Uszkodzony towar wraca od razu na stan sprzedażny, bo zwrot ma jedną lokalizację docelową. Lepiej przyjmować go na osobną lokalizację i przesuwać po ocenie.
6. Wymiana obsłużona w sklepie jako edycja starego zamówienia, które w Odoo jest już wydane i zafakturowane. Wymiana to zwrot plus nowe zamówienie.

## Decyzje na etapie analizy

- Gdzie klient zgłasza zwrot i który system nadaje numer zgłoszenia?
- Kto decyduje o reklamacji i gdzie zapisuje się wynik?
- Kiedy powstaje korekta: po przyjęciu w magazynie czy po decyzji reklamacyjnej?
- Którą drogą wracają pieniądze: przez operatora z Odoo, z panelu operatora czy przelewem?
- Dokąd trafia zwrócony towar: stan sprzedażny, kwarantanna, serwis, utylizacja?
- Czy klient firmowy z odroczoną płatnością dostaje zwrot, czy potrącenie?

Punktem wyjścia są pytania SAL-14, WH-14, ECOM-05 i KSEF-09 z [listy pytań do klienta](../docs/03-pytania-do-klienta.md). Odpowiedzi zapisujemy w [karcie procesu](../szablony/karta-procesu.md) i [karcie integracji](../szablony/karta-integracji.md).

## Scenariusz akceptacyjny

| ID | Wejście | Oczekiwany wynik |
|---|---|---|
| `UAT-RET-01` | Zwrot 1 z 3 sztuk przed fakturą (fakturowanie według ilości dostarczonych) | Faktura na 2 sztuki, 1 sztuka w lokalizacji zwrotów |
| `UAT-RET-02` | Zwrot całości po fakturze przyjętej w KSeF | Korekta KOR z numerem KSeF faktury pierwotnej, zwrot płatności, status „Pieniądze zwrócone” w sklepie |
| `UAT-RET-03` | Ten sam webhook zwrotu wysłany trzy razy | Jedno przyjęcie, jedna korekta |
| `UAT-RET-04` | Reklamacja odrzucona | Brak korekty i zwrotu pieniędzy, status w sklepie zgodny z decyzją |
| `UAT-RET-05` | KSeF odrzuca korektę | Sklep nie pokazuje zwrotu jako zakończonego, księgowość dostaje zadanie |
| `UAT-RET-06` | Zamówienie z kuponem, zwrot jednej pozycji | Kwota korekty równa kwocie zwróconej klientowi |

**NO-GO:** zwrot pieniędzy, którego nie da się powiązać z korektą i przyjęciem towaru ani z zapisaną decyzją, dlaczego ich nie ma.

Źródła (dokumentacja Odoo 20.0): [Returns and refunds](https://www.odoo.com/documentation/20.0/applications/sales/sales/products_prices/returns.html), [Credit notes and refunds](https://www.odoo.com/documentation/20.0/applications/finance/accounting/customer_invoices/credit_notes.html), [Payment providers](https://www.odoo.com/documentation/20.0/applications/finance/payment_providers.html), [Helpdesk: After-Sales services](https://www.odoo.com/documentation/20.0/applications/services/helpdesk/advanced/after_sales.html); rodzaje korekt KSeF: [kod `l10n_pl_edi`, gałąź 18.0](https://github.com/odoo/odoo/tree/18.0/addons/l10n_pl_edi). Stan na 7 grudnia 2026 r.
