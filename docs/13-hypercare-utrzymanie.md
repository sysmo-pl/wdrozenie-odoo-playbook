# Hypercare, utrzymanie i aktualizacje Odoo

Okres wzmożonego wsparcia po starcie (hypercare) kończy się po spełnieniu uzgodnionych mierników stabilności, a nie po określonej liczbie dni. W tym czasie zespół codziennie przegląda integracje, dokumenty w stanach pośrednich i zgłoszenia, odróżniając awarie od luk szkoleniowych i nowych wymagań. Utrzymanie obejmuje regularne przeglądy uprawnień i kopii oraz plan aktualizacji wersji Odoo, w którym własne moduły testuje się osobno.

## Cel

Przejść od „system wystartował” do „system jest przewidywalny, monitorowany i utrzymywany”. Poniższe priorytety i czasy to przykładowy model, nie oferta ani umowa o poziomie usług (SLA).

## 1. Jak pracuje zespół w hypercare

1. Jedna ścieżka zgłoszeń i widoczna kolejka; nie naprawiamy incydentów wyłącznie przez prywatne wiadomości.
2. Każdy ticket ma: proces, objaw, skutki biznesowe, rolę, środowisko, czas, przykład zanonimizowany, właściciela i status.
3. Codziennie przeglądaj: niewysłane zdarzenia, brakujące dokumenty, różnice stanów, kolejki, uprawnienia i defekty krytyczne.
4. Odróżniaj awarię od brakującego szkolenia i od nowego wymagania.
5. Dla zmian „hotfix” stosuj minimalny zakres, test regresji i plan przywrócenia/kompensacji.
6. Na koniec dnia komunikuj: co naprawiono, co blokuje i co zmienia sposób pracy użytkowników.

## 2. Triage incydentów: model do uzgodnienia

| Poziom | Przykład | Typowa decyzja |
|---|---|---|
| P0: krytyczny | Utrata danych, wyciek, zatrzymanie całej sprzedaży, niekontrolowana podwójna faktura | Natychmiastowa eskalacja, ograniczenie skutków, w razie potrzeby stop procesów |
| P1: wysoki | Nie działa kluczowy proces części organizacji; obejście drogie lub ryzykowne | Wyznaczony właściciel, pilne obejście i weryfikacja danych |
| P2: średni | Problem ze znanym bezpiecznym obejściem | Plan poprawki i termin, komunikacja |
| P3: niski / rozwój | Usprawnienie, kosmetyka, nowy raport | Backlog zmian / CR |

W umowie ustal osobno: godziny świadczenia pomocy, czas reakcji, cel czasu rozwiązania, kanały i wyłączenia. Nie obiecuj jednego czasu naprawy dla wszystkich integracji zależnych od dostawców.

## 3. Monitorowanie po starcie

- Liczba zamówień / dokumentów / płatności dzisiaj vs oczekiwany zakres.
- Wiek najstarszego niedostarczonego zdarzenia integracji i liczba błędów trwałych.
- Liczba odrzuceń dokumentów lub nieuzgodnionych sald (jeśli dotyczy).
- Błędy serwera, czas odpowiedzi krytycznych ekranów, wydajność operacji batch.
- Wyniki zadań cyklicznych, zapas przestrzeni, status backupów i ostatnie udane przywrócenie.
- Zgłoszenia o braku dostępu i nieoczekiwanie szerokich uprawnieniach.

## 4. Procedura incydentu P0

1. Potwierdź wpływ i zakres, wskaż incident managera.
2. Zabezpiecz dowody i wyizoluj niebezpieczny proces (np. wyłącz tylko dublującą integrację).
3. Zdecyduj, czy uruchomić obejście, wycofanie zmiany lub procedurę odtworzenia.
4. Komunikuj status w uzgodnionym rytmie; nie ujawniaj danych osobowych w ogólnym kanale.
5. Po opanowaniu: uzgodnij kompletność danych / dokumentów we wszystkich systemach.
6. Przeprowadź post-mortem bez szukania winnego: przyczyna, wykrycie, poprawka, prewencja, właściciel.

## 5. Warunki zakończenia hypercare

- [ ] Brak otwartych P0 i brak niezaakceptowanych problemów P1.
- [ ] Każda krytyczna integracja ma monitoring i kolejkę błędów obsługiwaną przez właściciela.
- [ ] Procesy biznesowe wykonują użytkownicy bez ręcznego „czuwania programisty”.
- [ ] Uzgodnienia danych i dokumentów mieszczą się w akceptowanych granicach.
- [ ] Przekazano administratorom dostęp, runbook, listę zależności i ścieżkę eskalacji.
- [ ] Wykonano szkolenie obsługi incydentów i plan najbliższych patchy.
- [ ] Zakończenie potwierdzili właściciele procesów i zespół utrzymania.

## 6. Utrzymanie i aktualizacje

- Co miesiąc / kwartał według ryzyka: przegląd uprawnień i kont technicznych, wyniku kopii zapasowych, błędów integracji, statusu certyfikatów/kluczy.
- Każdy upgrade Odoo obejmuje analizę zmian frameworka, kompatybilność custom modułów, wersję zależności oraz test procesów i danych na stagingu.
- Przy aktualizacji między wersjami nie zakładaj, że automatyczny upgrade bazy zaktualizuje własne moduły. Potrzebny jest osobny plan zgodności i testów.
- Plan major upgrade obejmuje UAT, próbę migracji, backup i procedurę wycofania/kompensacji.
- Rejestruj dług technologiczny i wymagania odłożone, nie zamieniaj incydentów w niekontrolowany development.

Przy powtarzających się problemach: [katalog błędów](18-katalog-bledow-wdrozen.md) · [scenariusze awarii integracji](21-incydenty-integracji-api.md) · [audyt przed przejęciem utrzymania](20-audyt-istniejacego-odoo.md).
