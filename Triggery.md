# Omówienie triggerów

## Triggery zaimplementowane w bazie dotyczą każdej tabeli poza `data_changes_logs`

Celem każdego z triggerów jest logowanie zmian INSERT/UPDATE/DELETE w tabeli `data_changes_logs` tak, aby w razie potrzeby administrator bazy danych miał możliwość sprawdzenia, kto i kiedy dokonywał zmian w tych tabelach.

```sql
DELIMITER //

-- Trigger na INSERT dla każdej tabeli
CREATE TRIGGER TABELA_insert
AFTER INSERT ON concession_application
FOR EACH ROW
BEGIN
    INSERT INTO data_changes_logs (operacja, uzytkownik, tabela, czas)
    VALUES ('INSERT', CURRENT_USER(), 'TABELA', NOW());
END //

-- Trigger na UPDATE dla każdej tabeli
CREATE TRIGGER TABELA_update
AFTER UPDATE ON concession_application
FOR EACH ROW
BEGIN
    INSERT INTO data_changes_logs (operacja, uzytkownik, tabela, czas)
    VALUES ('UPDATE', CURRENT_USER(), 'TABELA', NOW());
END //

-- Trigger na DELETE dla każdej tabeli
CREATE TRIGGER TABELA_delete
AFTER DELETE ON concession_application
FOR EACH ROW
BEGIN
    INSERT INTO data_changes_logs (operacja, uzytkownik, tabela, czas)
    VALUES ('DELETE', CURRENT_USER(), 'TABELA', NOW());
END //

DELIMITER ;
```

Nazwa `TABELA` w powyższym kodzie służy za placeholder dla nazw tabel dla których działają powyższe triggery.
