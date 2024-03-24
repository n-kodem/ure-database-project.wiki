# Omówienie procedur

## ExportTableToCSV

### Exportuje wybraną tabele do pliku CSV w lokalizacji C:/Backup/ - folder musi istnieć, aby procedura działała

```sql
DELIMITER //
CREATE PROCEDURE KoncesjeWygasnieteWxOstatnichLatach(IN x INT) BEGIN
    SET @filename = CONCAT('C:/backup/', table_name, '_', DATE_FORMAT(NOW(), '%Y-%m-%d_%H-%i-%s'), '.csv');
    SET @query = CONCAT('SELECT * INTO OUTFILE \'', @filename, '\' FIELDS TERMINATED BY \';\' OPTIONALLY ENCLOSED BY \'"\' LINES TERMINATED BY \'\\n\' FROM ', table_name);
    PREPARE stmt FROM @query;
    EXECUTE stmt;
    DEALLOCATE PREPARE stmt;
END //
DELIMITER ;
```

## ConfieteKoncesjeDanegoRodzaju

### Wyświetla cofnięte koncesje, których rodzaj jest równy temu wprowadzonemu w parametrze

```sql
DELIMITER //
CREATE PROCEDURE KoncesjeWygasnieteWxOstatnichLatach(IN x INT) BEGIN
    SELECT *
    FROM concession_withdrawn
    WHERE rodzajkoncesji = szukany_rodzaj;
END //
DELIMITER ;
```

## KoncesjeWygasnieteWxOstatnichLatach

### Wyświetla koncesje, które wygasły w ilości ostatnich lat równej wprowadzonej wartości

```sql
DELIMITER //
CREATE PROCEDURE KoncesjeWygasnieteWxOstatnichLatach(IN x INT) BEGIN
    SELECT concession_expiry.*
    FROM concession_expiry
    WHERE YEAR(current_timestamp()) - x <= YEAR(datawygasniecia);
END //
DELIMITER ;
```

## KoncesjeOdrzuconeWxOstatnichLatach

### Wyświetla koncesje, które zostały odrzucone w ilości ostatnich lat równej wprowadzonej wartości

```sql
DELIMITER //
CREATE PROCEDURE KoncesjeWygasnieteWxOstatnichLatach(IN x INT) BEGIN
    SELECT concession_refused.*
    FROM concession_refused
    WHERE YEAR(current_timestamp()) - x <= YEAR(dataWydania);
END //
DELIMITER ;
```

## KoncesjeUmorzoneWxOstatnichLatach

### Wyświetla koncesje, które zostały umorzone w ilości ostatnich lat równej wprowadzonej wartości

```sql
DELIMITER //
CREATE PROCEDURE KoncesjeUmorzoneWxOstatnichLatach(IN x INT) BEGIN
    SELECT concession_remitted.*
    FROM concession_remitted
    WHERE YEAR(current_timestamp()) - x <= YEAR(dataWydania);
END //
DELIMITER ;
```

## ZnajdzPoNazwie

### Wyszukuje we wszystkich tabelach firme po nazwie i wyświetla, w których tabelach się znajduje

```sql
DELIMITER //

CREATE PROCEDURE ZnajdzPoNazwie (IN nazwa_pattern VARCHAR(255))
BEGIN
    SELECT nazwa, dkn, GROUP_CONCAT(tablica SEPARATOR ' ') AS tablice
    FROM (
        SELECT DISTINCT nazwa, dkn, 'concession_other_fuel' AS tablica FROM concession_other_fuel WHERE nazwa LIKE CONCAT('%', nazwa_pattern, '%')
        UNION ALL
        SELECT DISTINCT nazwa, dkn, 'concession_fuel' AS tablica FROM concession_fuel WHERE nazwa LIKE CONCAT('%', nazwa_pattern, '%')
        UNION ALL
        SELECT DISTINCT nazwa, dkn, 'concession_application' AS tablica FROM concession_application WHERE nazwa LIKE CONCAT('%', nazwa_pattern, '%')
        UNION ALL
        SELECT DISTINCT nazwa, dkn, 'concession_expiry' AS tablica FROM concession_expiry WHERE nazwa LIKE CONCAT('%', nazwa_pattern, '%')
        UNION ALL
        SELECT DISTINCT nazwa, dkn, 'concession_promise' AS tablica FROM concession_promise WHERE nazwa LIKE CONCAT('%', nazwa_pattern, '%')
        UNION ALL
        SELECT DISTINCT nazwa, dkn, 'concession_refused' AS tablica FROM concession_refused WHERE nazwa LIKE CONCAT('%', nazwa_pattern, '%')
        UNION ALL
        SELECT DISTINCT nazwa, dkn, 'concession_remitted' AS tablica FROM concession_remitted WHERE nazwa LIKE CONCAT('%', nazwa_pattern, '%')
        UNION ALL
        SELECT DISTINCT nazwa, dkn, 'concession_withdrawn' AS tablica FROM concession_withdrawn WHERE nazwa LIKE CONCAT('%', nazwa_pattern, '%')
        UNION ALL
        SELECT DISTINCT nazwa, dkn, 'concession_without_recognition' AS tablica FROM concession_without_recognition WHERE nazwa LIKE CONCAT('%', nazwa_pattern, '%')
    ) AS merged_tables
    GROUP BY nazwa, dkn  
    ORDER BY `tablice` DESC;
END //

DELIMITER ;
```

## ZnajdzPoNip

### Wyszukuje w jakich tabelach znajduje się informacja o firmie na podstawie wprowadzonego nipu

```sql
DELIMITER //

CREATE PROCEDURE ZnajdzPoNip (IN szukany_nip VARCHAR(255))
BEGIN
    SELECT nazwa, nip, GROUP_CONCAT(tablica SEPARATOR ' ') AS tablice
    FROM (
        SELECT DISTINCT nazwa, nip, 'concession_other_fuel' AS tablica FROM concession_other_fuel WHERE nip = szukany_nip
        UNION ALL
        SELECT DISTINCT nazwa, nip, 'concession_fuel' AS tablica FROM concession_fuel WHERE nip = szukany_nip
        UNION ALL
        SELECT DISTINCT nazwa, nip, 'concession_application' AS tablica FROM concession_application WHERE nip = szukany_nip
        UNION ALL
        SELECT DISTINCT nazwa, nip, 'concession_expiry' AS tablica FROM concession_expiry WHERE nip = szukany_nip
        UNION ALL
        SELECT DISTINCT nazwa, nip, 'concession_promise' AS tablica FROM concession_promise WHERE nip = szukany_nip
        UNION ALL
        SELECT DISTINCT nazwa, nip, 'concession_refused' AS tablica FROM concession_refused WHERE nip = szukany_nip
        UNION ALL
        SELECT DISTINCT nazwa, nip, 'concession_remitted' AS tablica FROM concession_remitted WHERE nip = szukany_nip
        UNION ALL
        SELECT DISTINCT nazwa, nip, 'concession_withdrawn' AS tablica FROM concession_withdrawn WHERE nip = szukany_nip
        UNION ALL
        SELECT DISTINCT nazwa, nip, 'concession_without_recognition' AS tablica FROM concession_without_recognition WHERE nip = szukany_nip
    ) AS merged_tables
    GROUP BY nazwa, nip  
    ORDER BY `tablice` DESC;
END //

DELIMITER ;
```

## ZnajdzPoRegon

### Wyszukuje w jakich tabelach znajduje się informacja o firmie na podstawie wprowadzonego REGONU

```sql
DELIMITER //

CREATE PROCEDURE ZnajdzPoRegon (IN szukany_regon VARCHAR(255))
BEGIN
    SELECT nazwa, nip, regon, GROUP_CONCAT(tablica SEPARATOR ' ') AS tablice
    FROM (
        SELECT DISTINCT nazwa, nip, regon, 'concession_other_fuel' AS tablica FROM concession_other_fuel WHERE regon = szukany_regon
        UNION ALL
        SELECT DISTINCT nazwa, nip, regon, 'concession_fuel' AS tablica FROM concession_fuel WHERE regon = szukany_regon
        UNION ALL
        SELECT DISTINCT nazwa, nip, regon, 'concession_application' AS tablica FROM concession_application WHERE regon = szukany_regon
        UNION ALL
        SELECT DISTINCT nazwa, nip, regon, 'concession_expiry' AS tablica FROM concession_expiry WHERE regon = szukany_regon
        UNION ALL
        SELECT DISTINCT nazwa, nip, regon, 'concession_promise' AS tablica FROM concession_promise WHERE regon = szukany_regon
        UNION ALL
        SELECT DISTINCT nazwa, nip, regon, 'concession_refused' AS tablica FROM concession_refused WHERE regon = szukany_regon
        UNION ALL
        SELECT DISTINCT nazwa, nip, regon, 'concession_withdrawn' AS tablica FROM concession_withdrawn WHERE regon = szukany_regon
        UNION ALL
        SELECT DISTINCT nazwa, nip, regon, 'concession_without_recognition' AS tablica FROM concession_without_recognition WHERE regon = szukany_regon
    ) AS merged_tables
    GROUP BY nazwa, nip, regon  
    ORDER BY `tablice` DESC;
END //

DELIMITER ;
```
