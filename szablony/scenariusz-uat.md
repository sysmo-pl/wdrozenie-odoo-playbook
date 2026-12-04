# Szablon: scenariusz testów UAT Odoo ERP

> Oryginał scenariusza w projekcie trzymaj prywatnie. Poniższy przykład nie jest rzeczywistymi danymi klienta.

## Metryka

ID UAT: `[UAT-SAL-001]` · Powiązane REQ/PROC: `[REQ-.../PROC-...]` · Release: `[v]` · Środowisko: `[staging]`

Tester / rola: `[np. magazynier]` · Spółka: `[testowa A]` · Data: `[data]` · Właściciel procesu: `[rola]`

## Warunki wstępne

- `[testowy produkt, stany, kontrahent]`
- `[właściwa rola i uprawnienia]`
- `[gotowe sandboxy integracji, brak produkcyjnych wywołań]`

## Kroki i wyniki

| Nr | Akcja użytkownika | Oczekiwany rezultat | Wynik / dowód |
|---|---|---|---|
| 1 | `[wykonaj krok]` | `[stan, dokument, wartość]` | `PASS/FAIL + ID dowodu` |
| 2 | `[wykonaj krok]` | `[stan, dokument, wartość]` | `PASS/FAIL + ID dowodu` |
| 3 | `[spróbuj zabronione działanie]` | `[odmowa, brak skutku ubocznego]` | `PASS/FAIL + ID dowodu` |

## Wyjątki / integracja

- `[brak towaru / nieprawidłowe dane / korekta]` → `[reakcja]`
- `[timeout / ponowienie]` → `[jeden skutek biznesowy]`
- `[inna spółka / brak roli]` → `[odmowa dostępu]`

## Wynik

Wynik: `PASS / FAIL / BLOCKED`

Defekt: `[BUG-...]` · Priorytet: `[P0/P1/P2/P3]` · Retest po poprawce: `[data / tester / wynik]`

Akceptacja właściciela procesu: `[osoba/data/wyjątki]`

Instrukcja: [testy i UAT](../docs/11-testy-uat.md)
