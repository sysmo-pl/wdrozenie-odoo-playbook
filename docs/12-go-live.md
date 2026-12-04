# Go-Live Odoo ERP: cutover, bramka GO/NO-GO i plan awaryjny

Uruchomienie produkcyjne (Go-Live) to operacja biznesowa z harmonogramem od T-14 do T+30, listą kontrolną T-1, scenariuszem dnia startu (runbook) i formalną decyzją GO/NO-GO sponsora. Startu nie rekomenduje się bez sprawdzonego odtworzenia danych z kopii (baza i filestore), uzgodnionych sald i stanów, poprawnej separacji uprawnień i integracji odpornych na duplikaty.

## Role podczas uruchomienia

- Go-Live manager / PM: harmonogram, komunikaty, rejestr zdarzeń, koordynacja.
- Sponsor / właściciel biznesowy: ostateczna decyzja GO/NO-GO.
- Właściciel danych i finansów: potwierdza migrację, salda, podatki, otwarte dokumenty.
- Tech lead / DevOps: kontrola wydania, backup/restore, monitoring, logi.
- Właściciel integracji: wyłączenie, przełączenie i rekonsyliacja wszystkich kanałów.
- Key users: szybkie testy kluczowych procesów i wsparcie pierwszej linii.

Dla każdej roli wyznacz zastępstwo i sposób eskalacji; dane kontaktowe trzymaj poza publicznym repozytorium.

## Harmonogram próbny: dostosuj do projektu

| Kiedy | Działania | Warunek zakończenia |
|---|---|---|
| T-14 | Zakończ pełny dry-run migracji i test wszystkich interfejsów | Raport odchyleń i plan naprawczy |
| T-7 | Próba generalna całego cutover, decyzja o backlogu defektów | Wiadomo, ile trwa każda czynność i kto wykonuje |
| T-3 | Potwierdzenie szkolenia, licencji, uprawnień, instrukcji i komunikacji | Właściciele procesów gotowi |
| T-1 | Zamrożenie zmian, walidacja backupów/restore i release candidate | Podpisane checklisty techniczne |
| T0 | Freeze źródła → delta → migracja → uzgodnienie → smoke → GO | Potwierdzona integralność i ścieżki krytyczne |
| T+1 | Kontrola operacji produkcyjnych i integracji | Nadzór, alerty, żadnych utraconych zdarzeń |
| T+7 | Odbiór stabilizacji i lista długofalowych zmian | Znany właściciel każdej sprawy |
| T+30 | KPI i przekazanie do utrzymania (przykład) | Zaakceptowane mierniki stabilności |

## Checklista bramki T-1

### Biznes

- [ ] Zakres startu i wyłączenia zostały potwierdzone.
- [ ] Key users i właściciele procesów wykonali wymagane UAT.
- [ ] Zamknięto defekty blokujące, wyjątki formalnie zaakceptowano.
- [ ] Pracownicy wiedzą, gdzie zgłaszać problemy i jak działa obejście awaryjne.
- [ ] Potwierdzono zależności z podmiotami trzecimi (kurier, e-commerce, księgowość, bank itp.).

### Dane

- [ ] Dry-run migracji zaliczony; raport liczności, sald, wartości i relacji zaakceptowany.
- [ ] Ustalono freeze, zakres delty i odcięcie zapisu w systemie źródłowym.
- [ ] Mamy plan obsługi dokumentów, które są „w locie” w czasie przełączenia.
- [ ] Istnieje plan odtworzenia i kompensacji, gdy nowe transakcje zostaną już utworzone.

### Technologia i bezpieczeństwo

- [ ] Backup baza + filestore oraz ostatni test restore są potwierdzone.
- [ ] Dostępy, licencje, certyfikaty, domeny, e-mail, integracje i konta botów gotowe.
- [ ] Staging używa sandboxów, a produkcja prawdziwych endpointów, w sposób kontrolowany.
- [ ] Monitoring i alerty są aktywne, wskaźniki zdefiniowane, lista kontaktów aktualna.
- [ ] Test uprawnień i separacji spółek przeszedł; brak tajemnic w logach.

## T0: runbook operacyjny

Zapisz faktyczny czas każdego kroku i właściciela. Każdy krok posiada warunek wejścia, oczekiwany wynik i punkt zatrzymania.

1. Otwórz mostek komunikacyjny i dziennik działań; potwierdź dostępność decydentów.
2. Włącz freeze starego systemu / kanałów zapisu i poinformuj użytkowników.
3. Wykonaj finalny eksport/deltę; zabezpiecz spójne kopie, w tym stan ostatniej transakcji.
4. Uruchom wersję produkcyjną i finalną migrację, bez niekontrolowanych automatycznych wysyłek.
5. Wykonaj uzgodnienia: liczby, relacje, salda, dostępność załączników, uprawnienia.
6. Włącz zewnętrzne integracje w uzgodnionej kolejności, uważając na kolejki oczekujących zdarzeń.
7. Wykonaj smoke test: logowanie, dokument sprzedaży, magazyn, faktura (bez prawdziwego wysyłania testowych transakcji do usług zewnętrznych), monitoring.
8. PM przedstawia ryzyka i wynik checklisty sponsorowi: decyzja GO/NO-GO.
9. Otwórz dostęp użytkownikom, komunikuj uruchomienie i rozpocznij hypercare.

## Twarde kryteria NO-GO

- Nie ma sprawdzonej możliwości odtworzenia danych lub brakuje filestore.
- Kluczowe salda/stany/dokumenty nie zgadzają się i nie ma zaakceptowanej przyczyny.
- Użytkownik ma nieautoryzowany dostęp do danych wrażliwych albo innej spółki.
- Integracja może spowodować podwójne fakturowanie, duplikaty płatności lub utratę zamówień.
- Nie ma właściciela krytycznego procesu / zgody sponsora.
- Kluczowe procesy są niedostępne, a obejście jest nieskuteczne lub niezgodne z wymaganiami.

## Plan powrotu: co to znaczy w praktyce

Przed pierwszą transakcją produkcyjną rozważ przełączenie z powrotem na system źródłowy zgodnie z testowaną procedurą. Po pierwszych nowych dokumentach zwykły restore może utracić legalne operacje lub stworzyć duplikaty w systemach zewnętrznych. Zdefiniuj więc:

- graniczny moment decyzji o bezpiecznym odwrocie;
- wykaz transakcji, które powstały już w Odoo lub zostały wysłane poza ERP;
- sposób zablokowania kolejnych zapisów i ponownego uzgodnienia/kompensacji;
- właścicieli potwierdzenia spójności systemów i komunikacji do użytkowników;
- zakaz „napraw przez ręczną edycję w bazie” bez zatwierdzonej procedury.

## Protokół decyzji GO/NO-GO

| Element | Zapis |
|---|---|
| Wersja wydania | [release, wersja Odoo, zestaw custom modułów: prywatnie] |
| Data i okno | [data/godzina/strefa] |
| Wynik migracji | [raport, odchylenia, podpis właściciela danych] |
| Wynik UAT/smoke/security | [PASS/FAIL/wyjątki] |
| Zgoda integracji i DevOps | [osoby i wynik] |
| Otwarte defekty | [ID, priorytet, obejście, właściciel] |
| Decyzja | GO / NO-GO / GO warunkowe z warunkami |
| Podpis sponsora | [imię, data, kanał potwierdzenia: prywatnie] |

Do wykorzystania: [szablon checklisty Go-Live](../szablony/checklista-go-live.md) · [migracja](07-migracja-danych.md) · [hypercare](13-hypercare-utrzymanie.md)
