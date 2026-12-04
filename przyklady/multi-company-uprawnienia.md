# Scenariusz projektowy: dwie spółki w Odoo i rozdzielenie dostępu do danych

## Kontekst

Fikcyjna grupa ma spółki A i B. Część produktów jest współdzielona, ale zamówienia, faktury i załączniki muszą być odseparowane. Dyrektor grupy ma dostęp do obu spółek, magazynier wyłącznie do A.

## Pytania do właściciela biznesowego

- Które dane są wspólne: partnerzy, produkty, cenniki, magazyny, dokumenty?
- Czy użytkownik z A może zobaczyć dokument B przez wyszukiwanie, raport, eksport lub API?
- Czy istnieją procesy między spółkami i jak są formalnie dokumentowane?
- Jak zarządzacie kontami z uprawnieniami do obu spółek?
- Czy na wiadomościach e-mail i załącznikach są dane poufne?

## Testy negatywne

| ID | Rola | Czynność | Oczekiwany wynik |
|---|---|---|---|
| `MC-01` | Magazynier A | Odczyt dokumentu magazynu B | Brak dostępu |
| `MC-02` | Handlowiec A | Pobranie załącznika faktury B | Brak dostępu do treści i pliku |
| `MC-03` | Bot sklepu A | Odczyt danych pracownika B | Odmowa |
| `MC-04` | Dyrektor A+B | Raport dla jednej wybranej spółki | Właściwa izolacja kontekstu i sum |
| `MC-05` | Pracownik A | Import danych wskazujący B | Walidacja spółki i odmowa nieuprawnionego zapisu |

Dowód: macierz ról, wyniki dla kont rzeczywistych ról testowych, lista obiektów i załączników. **NO-GO:** jakikolwiek nieautoryzowany dostęp do danych wrażliwych. **Uwaga:** poprawny widok nie dowodzi poprawnego bezpieczeństwa backendu.

Powiązane: [bezpieczeństwo](../docs/10-bezpieczenstwo.md), [audyt](../docs/20-audyt-istniejacego-odoo.md).
