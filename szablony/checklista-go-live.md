# Szablon: checklista Go-Live i decyzja GO/NO-GO

Projekt / wydanie: `[PROJ/release]` · Data i strefa: `[data i godzina]` · Go-Live manager: `[rola]`

> Zasada: wypełniaj w prywatnej dokumentacji. Zgoda na start nie powinna być oparta tylko na „zielonym statusie” bez dowodów.

## Biznes i UAT

- [ ] Zakres fazy 1 potwierdzony, wyjątki opisane.
- [ ] Właściciele procesów zaakceptowali krytyczne UAT.
- [ ] Brak P0, dla innych defektów istnieją decyzje / obejścia / właściciel.
- [ ] Szkolenia i instrukcje gotowe, key users dostępni.
- [ ] Sponsor i osoby decyzyjne dostępne w oknie startu.

## Dane i procesy

- [ ] Ostatni dry-run migracji uzgodniony, odchylenia wyjaśnione.
- [ ] Zweryfikowano salda, stany, otwarte zamówienia i relacje.
- [ ] Plan freeze, delta, moment przełączenia i powrotu jest znany.
- [ ] Ustalono obsługę dokumentów/zdarzeń „w locie”.

## Technologia i security

- [ ] Backup bazy i filestore dostępny; restore sprawdzony.
- [ ] Wersja Odoo, modułów, integracji i licencji potwierdzona.
- [ ] Role, spółki, załączniki, portal i API przeszły testy odmowy.
- [ ] Konta techniczne, sekrety, rotacja, domeny, TLS i certyfikaty gotowe.
- [ ] Monitoring, alerty, kolejki błędów i sposób odtworzenia wiadomości gotowe.
- [ ] Staging i produkcja mają właściwe endpointy; brak próbnych wysyłek do usług urzędowych i płatności.

## Runbook T0

| Kolejność | Krok | Właściciel | Start/koniec | Wynik/dowód | Stop jeśli |
|---|---|---|---|---|---|
| 1 | Freeze źródła | `[rola]` | `[czas]` | `[dowód]` | `[warunek]` |
| 2 | Backup + delta | `[rola]` | `[czas]` | `[dowód]` | `[warunek]` |
| 3 | Finalna migracja | `[rola]` | `[czas]` | `[dowód]` | `[warunek]` |
| 4 | Uzgodnienia danych | `[rola]` | `[czas]` | `[dowód]` | `[warunek]` |
| 5 | Integracje + smoke | `[rola]` | `[czas]` | `[dowód]` | `[warunek]` |
| 6 | Decyzja GO/NO-GO | `[sponsor]` | `[czas]` | `[podpis]` | `[warunek]` |

## Decyzja

Status: `GO / NO-GO / GO WARUNKOWE`

Wyjątki (ID, skutek, właściciel, termin): `[lista]`

Punkt bezpiecznego odwrotu i plan kompensacji: `[opis]`

Zgoda sponsora: `[osoba, data, kanał]` · Tech lead: `[osoba/data]` · Właściciel danych: `[osoba/data]`

Instrukcja: [Go-Live](../docs/12-go-live.md)
