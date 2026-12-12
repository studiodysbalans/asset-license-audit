---
name: asset-license-audit
description: Audyt licencji assetów w projekcie (fonty, grafiki, ikony, audio, wideo, biblioteki) przed oddaniem lub publikacją. Używaj, gdy użytkownik pisze "audyt licencji", "czy mogę tego użyć komercyjnie" albo przygotowuje projekt dla klienta lub do publicznego repo.
---

# Audyt licencji assetów

## Wejście
- lista assetów albo folder projektu
- planowane użycie: klient, web, druk, social, odsprzedaż, publiczne repo

## Kroki
1. Spisz każdy asset: nazwa, typ, gdzie jest użyty.
2. Znajdź źródło i licencję. Czytaj treść licencji, nie tylko stronę pobierania.
3. Sprawdź względem planowanego użycia:
   - użycie komercyjne
   - modyfikacje
   - przekazanie klientowi, sublicencja
   - osadzanie na stronie i w aplikacji
   - rozpowszechnianie samych plików (np. w publicznym repo)
   - wymagane uznanie autorstwa
4. Nadaj status: ✅ w porządku / ⚠️ wymaga działania / ❌ niedozwolone lub nieznane źródło.

## Wynik
Tabela: asset | źródło | licencja | użycie dozwolone | co zrobić.
Potem krótko: co blokuje publikację i co naprawić najpierw.

## Zasady
- Nieznane źródło to ❌, dopóki nie zostanie wyjaśnione.
- Nie zgaduj licencji. Napisz "niezweryfikowane".
- To nie jest porada prawna. Zaznacz, kiedy potrzebny jest prawnik.
