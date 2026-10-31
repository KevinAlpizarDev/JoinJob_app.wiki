# SQL Syntax Reference

Syntax and practice queries for `SELECT` through `UPDATE`, using the Northwind sample tables (`Customers`, `Products`).

---

## SELECT

### Syntax

```sql
SELECT column1, column2, ...
FROM table_name;
```

```sql
SELECT * FROM table_name;
```

### Practice

```sql
SELECT * FROM Customers;

SELECT CustomerName, City FROM Customers;
```

---

## SELECT DISTINCT

### Syntax

```sql
SELECT DISTINCT column1, column2, ...
FROM table_name;
```

```sql
SELECT COUNT(DISTINCT column_name)
FROM table_name;
```

### Practice

```sql
SELECT DISTINCT Country FROM Customers;

SELECT COUNT(DISTINCT Country) FROM Customers;
```

MS Access workaround (`COUNT(DISTINCT ...)` is not supported):

```sql
SELECT Count(*) AS DistinctCountries
FROM (SELECT DISTINCT Country FROM Customers);
```

---

## WHERE

### Syntax

```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

### Practice

```sql
SELECT * FROM Customers WHERE Country = 'Mexico';

SELECT * FROM Customers WHERE CustomerID > 80;

SELECT COUNT(Country) FROM Customers WHERE Country = 'Mexico';
```

---

## ORDER BY

### Syntax

```sql
SELECT column1, column2, ...
FROM table_name
ORDER BY column1, column2, ... ASC|DESC;
```

### Practice

```sql
SELECT * FROM Products ORDER BY Price;
SELECT * FROM Products ORDER BY Price ASC;
SELECT * FROM Products ORDER BY Price DESC;

SELECT * FROM Products ORDER BY ProductName DESC;

SELECT * FROM Customers ORDER BY Country, CustomerName;

SELECT * FROM Customers ORDER BY Country ASC, CustomerName DESC;
```

---

## LIKE

### Syntax

```sql
SELECT column1, column2, ...
FROM table_name
WHERE columnN LIKE pattern;
```

| Wildcard | Meaning |
| :--- | :--- |
| `%` | Zero, one, or multiple characters |
| `_` | A single character |

### Practice

```sql
SELECT * FROM Customers
WHERE City LIKE 'l_nd__';
```

---

## AND

### Syntax

```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition1 AND condition2 AND condition3 ...;
```

### Practice

```sql
SELECT * FROM Customers
WHERE Country = 'Spain' AND CustomerName LIKE 'G%';

SELECT * FROM Customers
WHERE Country = 'Brazil'
AND City = 'Rio de Janeiro'
AND CustomerID > 50;
```

---

## OR

### Syntax

```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition1 OR condition2 OR condition3 ...;
```

### Practice

```sql
SELECT * FROM Customers
WHERE Country = 'Germany' OR Country = 'Spain';

SELECT * FROM Customers
WHERE City = 'Berlin' OR CustomerName LIKE 'G%' OR Country = 'Norway';
```

---

## Combining AND and OR

### Syntax

```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition1 AND (condition2 OR condition3);
```

### Practice

With parentheses (correct):

```sql
SELECT * FROM Customers
WHERE Country = 'Spain'
AND (CustomerName LIKE 'G%' OR CustomerName LIKE 'R%');
```

Without parentheses (returns every customer starting with "R", regardless of country):

```sql
SELECT * FROM Customers
WHERE Country = 'Spain' AND CustomerName LIKE 'G%' OR CustomerName LIKE 'R%';
```

---

## NOT

### Syntax

```sql
SELECT column1, column2, ...
FROM table_name
WHERE NOT condition;
```

```sql
WHERE column NOT LIKE pattern;
WHERE column NOT BETWEEN value1 AND value2;
WHERE column NOT IN (value1, value2, ...);
```

### Practice

```sql
-- NOT
SELECT * FROM Customers WHERE NOT Country = 'Spain';

-- NOT LIKE
SELECT * FROM Customers WHERE CustomerName NOT LIKE 'A%';

-- NOT BETWEEN
SELECT * FROM Customers WHERE CustomerID NOT BETWEEN 10 AND 60;

-- NOT IN
SELECT * FROM Customers WHERE City NOT IN ('Paris', 'London');

-- NOT greater than
SELECT * FROM Customers WHERE NOT CustomerID > 50;

-- NOT less than
SELECT * FROM Customers WHERE NOT CustomerID < 50;
```

---

## INSERT INTO

### Syntax 1: specify columns and values

```sql
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...);
```

### Syntax 2: all columns (order must match the table)

```sql
INSERT INTO table_name
VALUES (value1, value2, value3, ...);
```

### Syntax 3: multiple rows

```sql
INSERT INTO table_name (column1, column2, ...)
VALUES
(value1, value2, ...),
(value1, value2, ...);
```

### Practice

Specific columns:

```sql
INSERT INTO Customers (CustomerName, City, Country)
VALUES ('Cardinal', 'Stavanger', 'Norway');
```

All columns (`CustomerID` is auto-increment, so it is omitted):

```sql
INSERT INTO Customers (CustomerName, ContactName, Address, City, PostalCode, Country)
VALUES ('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway');
```

Multiple rows:

```sql
INSERT INTO Customers (CustomerName, ContactName, Address, City, PostalCode, Country)
VALUES
('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway'),
('Greasy Burger', 'Per Olsen', 'Gateveien 15', 'Sandnes', '4306', 'Norway'),
('Tasty Tee', 'Finn Egan', 'Streetroad 19B', 'Liverpool', 'L1 0AA', 'UK');
```

---

## NULL Values

### Syntax

```sql
SELECT column_names
FROM table_name
WHERE column_name IS NULL;
```

```sql
SELECT column_names
FROM table_name
WHERE column_name IS NOT NULL;
```

> `NULL` cannot be tested with `=`, `<`, or `<>`. Use `IS NULL` / `IS NOT NULL`.

### Practice

```sql
-- IS NULL
SELECT * FROM Customers WHERE Address IS NULL;

-- IS NOT NULL
SELECT * FROM Customers WHERE Address IS NOT NULL;

SELECT * FROM Customers WHERE PostalCode IS NULL;
```

---

## UPDATE

### Syntax

```sql
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
```

> Warning: without `WHERE`, **all** records in the table are updated.

### Practice

```sql
UPDATE Customers
SET ContactName = 'Alfred Schmidt', Address = 'Oslo', PostalCode = '1299'
WHERE CustomerID = 94;

-- Check the result
SELECT * FROM Customers WHERE CustomerID = 94;
```