# Rejestr ryzyk wdrożenia Odoo i typowe antywzorce

Ryzyko wdrożenia Odoo jest zarządzane tylko wtedy, gdy ma właściciela, sygnał ostrzegawczy, działanie zapobiegawcze i plan reakcji. Poniżej przykładowy rejestr, skala oceny i zdania, które na warsztacie powinny zapalić czerwoną lampkę.

Ryzyka przeglądamy na cotygodniowym statusie i przed każdą bramką jakości.

## Przykładowy rejestr ryzyk

| ID | Ryzyko | Sygnał ostrzegawczy | Plan zapobiegawczy | Decyzja w razie wystąpienia |
|---|---|---|---|---|
| RISK-01 | Brak sponsora i decydenta | Decyzje nie zapadają >7 dni | Imienny właściciel, termin decyzji, eskalacja | Wstrzymaj zamrożenie zakresu i eskaluj |
| RISK-02 | Customizacja przed FIT/GAP | Zespół pyta o kod przed pokazem Odoo | Demo standardu i ADR | Wstrzymaj development |
| RISK-03 | Zła jakość master data | Duplikaty SKU, brak NIP/UoM | Profilowanie, właściciel danych, dry-run | Wstrzymaj import obszaru |
| RISK-04 | „Wszystko jest priorytetem” | Brak odrzuconych wymagań | MoSCoW i podpis fazy 1 | Eskalacja zakresu/budżetu |
| RISK-05 | Integracja nie ma API sandbox | Próby na produkcji dostawcy | Dostęp testowy/kontrakt/symulator | Nie uruchamiaj bez testów |
| RISK-06 | Duble zamówień po retry | Brak stabilnego klucza i historii prób | Idempotencja, uzgadnianie | Zatrzymaj automatyczne zapisy |
| RISK-07 | Uprawnienia „na adminie” | UAT robi jeden administrator | Role, ACL, record rules, test negatywny | NO-GO przy dostępie nieuprawnionym |
| RISK-08 | Nieprzetestowany restore | Backup jest, ale nie ma odtworzenia | Próba bazy + filestore | NO-GO przy niepewnym odzysku |
| RISK-09 | Brak UAT biznesowego | Akceptuje tylko zespół IT | Plan czasu key users i testów | Przesunięcie Go-Live |
| RISK-10 | Brak właściciela księgowości | Nikt nie zatwierdza podatków | Dedykowany ekspert i sign-off | Wstrzymaj konfigurację finansów |
| RISK-11 | Niezgodna edycja/hosting | Potrzeba Python na Online | Decyzja przed zamówieniem hostingu | Zmiana architektury |
| RISK-12 | Nieznany wolumen szczytowy | Import testowany na 100 rekordach | Wolumeny i performance test | Ogranicz zakres lub skaluj |
| RISK-13 | Dane wrażliwe na stagingu | Surowa kopia z produkcji | Neutralizacja i dostęp minimalny | Zablokuj dostęp do środowiska |
| RISK-14 | Powrót bez rekonsyliacji | Produkcja utworzyła już dokumenty | Punkt bezpiecznego odwrotu, kompensacje | Kontrolowany stop + plan danych |
| RISK-15 | Zależność od jednego programisty | Brak dokumentacji/właścicieli | Review, runbook, przekazanie | Uzupełnij operacyjną wiedzę |

## Jak oceniać ryzyko

Proponowany schemat: prawdopodobieństwo 1–5 × wpływ 1–5, z jawnym progiem eskalacji ustalonym w projekcie. Wpływ analizuj osobno na: integralność danych, poufność, zgodność z prawem, ciągłość procesu, koszt i termin. Nie sprowadzaj ryzyka P0 (np. wyciek) do „średniego” przez uśrednienie z małym prawdopodobieństwem.

## Dziesięć zdań alarmowych na warsztatach

1. „Zrobimy to po swojemu, choć nikt nie widział standardu Odoo”. → Wróć do FIT/GAP.
2. „To tylko mała zmiana w fakturze”. → Sprawdź księgowanie, podatki, KSeF i testy.
3. „Wszyscy mogą być administratorami”. → Zatrzymaj projektowanie ról.
4. „Po prostu przegramy całą bazę”. → Inwentaryzacja, mapa i właściciel danych.
5. „Gdy API zwróci błąd, wyślemy jeszcze raz”. → Idempotencja i stan niepewny.
6. „Nie potrzebujemy testów, programista sprawdził”. → UAT właściciela procesu.
7. „Wszystko skończymy tydzień przed startem”. → Brakuje prób migracji i cutover.
8. „Mamy backup, ale nigdy nie odtwarzaliśmy”. → Restore w środowisku izolowanym.
9. „Nie robimy zmian zakresu, tylko drobne poprawki”. → Rejestr CR i wpływ na budżet.
10. „Rollback zawsze wystarczy”. → Sprawdź dokumenty i integracje, które już wyszły do świata.

## Dyscyplina ryzyka

- Przypisz ryzyko do etapu i procesu, a nie tylko do technologii.
- Wskaż sygnał ostrzegawczy: jak dowiesz się, że ryzyko się materializuje?
- Zapisz mitigację oraz fallback / plan reakcji; mają różne role.
- Aktualizuj status po każdym warsztacie, testach i zmianie zakresu.
- Nie zamykaj ryzyka na podstawie deklaracji; wymagaj dowodu (np. protokół restore).

Szablon: [ryzyka i decyzje](../szablony/rejestr-ryzyk-decyzji.md) · [Go-Live](12-go-live.md)
