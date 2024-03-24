# Projekt Bazodanowy - Analiza Danych Energetycznych - Rejestry i wykazy dotyczące koncesjonowania URE

Wszystkie dane wykorzystane w tym projekcie pochodzą ze strony [Urzędu Regulacji Energetyki](https://rejestry.ure.gov.pl/).

## Opis Projektu

Projekt ten zakłada stworzenie bazy danych oraz zestawu procedur, triggerów, widoków, eventów i funkcji na podstawie danych dostarczonych przez Urząd Regulacji Energetyki.

## Instrukcje Importu Bazy Danych

Aby zaimportować bazę danych do swojego środowiska, wykonaj następujące kroki:

1. Pobierz plik `ure.sql`.
2. Zaimportuj ten plik do swojego systemu zarządzania bazą danych, np. używając narzędzia MySQL Workbench lub polecenia `mysql` w terminalu.

## Załączniki projektu

- **procedury.sql**: Rozpisane 7 procedór napisanych w ramach projektu.
- **triggery.sql**: Wszystkie 27 triggerów logujących akcje użytkowników do tabeli logów.
- **widoki.sql**: 6 widoków danych.
- **event.sql**: Event wywołujący procedure raz w tygodniu w celu backupu danych w ścieżce "C:/backup", żeby działało folder musi istnieć.
- **funkcje.sql**: Zawiera funkcje do obliczania ilości numerów akcyzowych w komórce danych - wykorzystywane w jednym z widoków.
- **ure.sql**: Wyeksportowany plik całej bazy.

## Przykłady Zastosowań Projektu

1. Analiza danych w ramach OSINTU
2. Generowanie statystych dot. koncesji w Polsce
3. Możliwość sprawdzenia wiarygodności firmy, przed zawarciem umowy
4. Możliwość przeprowadzania badań rynkowych na podstawie danych zawartych w projekcie

## Licencja

Projekt jest udostępniany na licencji [MIT License](https://github.com/n-kodem/ure-database-project/blob/main/LICENSE).

---

Autorzy: Nikodem Reszka, Kacper Hnatyszyn
