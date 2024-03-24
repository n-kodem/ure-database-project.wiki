# Omówienie widoków

## Poniżej znajdują się ponumerowane i omówione widoki sql, które zostały zaimplementowane w projekcie

Oto pięć dodatkowych widoków wraz z ich omówieniem:

### 3. Widok Koncesji Paliwowych z Terminem Ważności (FuelConcessionsWithExpiryDate)

```sql
CREATE VIEW FuelConcessionsWithExpiryDate AS
SELECT *, TIMESTAMPDIFF(DAY, NOW(), datado) AS days_until_expiry
FROM concession_fuel;
```

**Omówienie:** Ten widok oblicza liczbę dni pozostałych do wygaśnięcia koncesji paliwowych. Jest przydatny do monitorowania terminów ważności koncesji.

### 4. Widok Koncesji Wycofanych z Uwagami (WithdrawnConcessionsWithNotes)

```sql
CREATE VIEW WithdrawnConcessionsWithNotes AS
SELECT *, CONCAT_WS(' ', nazwa, uwagi) AS full_description
FROM concession_withdrawn;
```

**Omówienie:** Ten widok łączy nazwę koncesji z uwagami, tworząc pełen opis koncesji wycofanych. Jest przydatny do szybkiego dostępu do informacji o koncesjach wraz z ich dodatkowymi uwagami.

### 5. Widok Koncesji Paliwowych z Numerem Akcyzowym (FuelConcessionsWithExciseNumber)

```sql
CREATE VIEW FuelConcessionsWithExciseNumber AS
SELECT dkn, nazwa, nrakcyzowy
FROM concession_fuel;
```

**Omówienie:** Ten widok wyświetla tylko numer akcyzowy oraz inne istotne informacje dla koncesji paliwowych. Może być używany do szybkiego uzyskania dostępu do informacji akcyzowych.