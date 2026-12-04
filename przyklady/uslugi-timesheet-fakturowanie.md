# Scenariusz projektowy: firma usługowa, timesheets i fakturowanie Odoo

## Kontekst

Firma usługowa rozlicza projekty według czasu pracy oraz wybranych etapów ryczałtowych. Cel: godziny zaakceptowane przez klienta trafiają do właściwego rozliczenia, a po zamknięciu miesiąca nie można ich niejawnie przepisać.

## Pytania podczas discovery

1. Czy rozliczamy faktyczny czas, limit godzin czy etapy umowy?
2. Co jest jednostką akceptacji: dzień, zadanie, sprint, etap czy miesiąc?
3. Kto zatwierdza godziny, a kto ma prawo je korygować po zatwierdzeniu?
4. Czy istnieją stawki zależne od roli, klienta, kontraktu lub waluty?
5. Jak obsługujemy godziny niebillable, przekroczenia budżetu i korekty?
6. Który dokument jest dowodem akceptacji klienta?

## Warianty realizacji

- Najpierw sprawdzić aplikacje standardowe projektów, ewidencji czasu i fakturowania odpowiedniej wersji/edycji.
- Konfiguracją rozdzielić typy usług i kontrakty, jeśli pozwala na to proces.
- Custom Python rozważać dopiero dla niespełnionej reguły zatwierdzania lub rozliczenia, z kontrolą ról i nieodwracalności skutków.

## UAT: trzy przypadki graniczne

| ID | Wejście | Oczekiwany wynik |
|---|---|---|
| `UAT-SRV-01` | 8 godzin zaakceptowane i 2 niezaakceptowane | Rozlicza się tylko ilość przewidziana regułą zatwierdzenia |
| `UAT-SRV-02` | Korekta godziny po wystawieniu faktury | Nie ma cichej zmiany zaksięgowanego wyniku; wymagana procedura korekty |
| `UAT-SRV-03` | Pracownik firmy A przypisuje czas do firmy B | Odpowiednia kontrola spółki i uprawnień blokuje niedozwolony zapis |

KPI do ustalenia: liczba korekt rozliczeń / miesiąc, czas od akceptacji czasu do faktury, godziny nierozliczone powyżej 30 dni. Nie wpisywać „0 błędów” bez definicji pomiaru.

Powiązane: [pytania discovery](../docs/03-pytania-do-klienta.md), [testy UAT](../docs/11-testy-uat.md).
