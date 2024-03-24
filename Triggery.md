# Omówienie triggerów

## Triggery zaimplementowane w bazie dotyczą każdej tabeli poza `data_changes_logs`

Celem każdego z triggerów jest logowanie zmian INSERT/UPDATE/DELETE w tabeli `data_changes_logs` tak, aby w razie potrzeby administrator bazy danych miał możliwość sprawdzenia, kto i kiedy dokonywał zmian w tych tabelach.