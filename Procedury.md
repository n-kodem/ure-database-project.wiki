# Omówienie procedur

## WygasnieteKoncesjeNaTenMiesiac

### Wyszukuje koncesje, które wygasły w tym miesiącu

```sql
DELIMITER //
CREATE PROCEDURE WygasnieteKoncesjeNaTenMiesiac() BEGIN
    SELECT concession_expiry.*
    FROM concession_expiry
    WHERE YEAR(datawygasniecia) = YEAR(current_timestamp())
    AND MONTH(datawygasniecia) = MONTH(current_timestamp());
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
    WHERE YEAR(current_timestamp()) - x <= datawygasniecia;
END //
DELIMITER ;
```

## IloscKoncesjiPaliwowychWydaneNaWojewodztwo

### Wyświetla ilość koncesji paliwowych wydanych na dane województwo

```sql
DROP PROCEDURE IF EXISTS IloscKoncesjiPaliwowychWydaneNaWojewodztwo;
DELIMITER //
CREATE PROCEDURE IloscKoncesjiPaliwowychWydaneNaWojewodztwo() BEGIN
    SELECT wojewodztwo, COUNT(*) ilosc
    FROM concession_fuel
    GROUP BY wojewodztwo;
END //
DELIMITER ;
```

## IloscInnychKoncesjiWydanychNaWojewodztwo

### Wyświetla ilość innych koncesji niż paliwowe wydanych na dane województwo

```sql
DELIMITER //
CREATE PROCEDURE IloscInnychKoncesjiWydanychNaWojewodztwo() BEGIN
    SELECT concession_other_fuel.wojewodztwo, COUNT(*) ilosc
    FROM concession_other_fuel
    GROUP BY wojewodztwo;
END //
DELIMITER ;
```
