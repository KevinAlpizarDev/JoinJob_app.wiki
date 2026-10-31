# SQL Syntax Reference (with Comments)

Syntax and practice queries for `SELECT` through `UPDATE`, using the Northwind sample tables (`Customers`, `Products`). Each statement includes a comment explaining what it does, following the W3Schools descriptions.

---

## SELECT

### Syntax

```sql
-- The SELECT statement is used to select data from a database.
-- column1, column2, ... are the column names of the table you want to select data from.
-- table_name represents the name of the table you want to select data from.
SELECT column1, column2, ...
FROM table_name;
```

```sql
-- To select ALL columns without specifying every column name, use SELECT *.
SELECT * FROM table_name;
```

### Practice

```sql
-- Select ALL columns from the "Customers" table.
SELECT * FROM Customers;

-- Return data from the Customers table.
SELECT CustomerName, City FROM Customers;
```

---

## SELECT DISTINCT

### Syntax

```sql
-- The SELECT DISTINCT statement is used to return only distinct (unique) values.
-- A column may contain several duplicate values, and sometimes you want to list only the unique values.
SELECT DISTINCT column1, column2, ...
FROM table_name;
```

```sql
-- COUNT() with DISTINCT counts the number of unique values.
SELECT COUNT(DISTINCT column_name)
FROM table_name;
```

### Practice

```sql
-- Select all the distinct (unique) countries from the "Customers" table.
SELECT DISTINCT Country FROM Customers;

-- If you omit DISTINCT, the statement returns the "Country" value from all the records of the "Customers" table.
SELECT Country FROM Customers;

-- Count the number of unique countries.
SELECT COUNT(DISTINCT Country) FROM Customers;

-- COUNT(DISTINCT column_name) is not supported in Microsoft Access databases.
-- Here is a workaround for MS Access.
SELECT Count(*) AS DistinctCountries
FROM (SELECT DISTINCT Country FROM Customers);
```

---

## WHERE

### Syntax

```sql
-- The WHERE clause is used to filter records.
-- It extracts only those records that fulfill a specified condition.
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

### Practice

```sql
-- Select all customers from Mexico.
SELECT * FROM Customers WHERE Country = 'Mexico';

-- You can use operators other than = to filter the search.
-- Select all customers with a CustomerID greater than 80.
SELECT * FROM Customers WHERE CustomerID > 80;

-- Count the customers from Mexico.
SELECT COUNT(Country) FROM Customers WHERE Country = 'Mexico';
```

---

## ORDER BY

### Syntax

```sql
-- The ORDER BY keyword is used to sort the result-set in ascending or descending order.
-- It sorts the result-set in ascending order (ASC) by default.
SELECT column1, column2, ...
FROM table_name
ORDER BY column1, column2, ... ASC|DESC;
```

### Practice

```sql
-- Sort the products from lowest to highest price (ascending is the default).
SELECT * FROM Products ORDER BY Price;

-- ASC explicitly sorts in ascending order.
SELECT * FROM Products ORDER BY Price ASC;

-- To sort the records in descending order, use the DESC keyword.
-- Sort the products from highest to lowest price.
SELECT * FROM Products ORDER BY Price DESC;

-- For string values, ORDER BY sorts alphabetically.
-- Sort the ProductName column in descending alphabetical order.
SELECT * FROM Products ORDER BY ProductName DESC;

-- Sort first by Country, and if some records have the same Country, sort them by CustomerName.
SELECT * FROM Customers ORDER BY Country, CustomerName;

-- Sort ASCENDING by "Country" and DESCENDING by "CustomerName".
SELECT * FROM Customers ORDER BY Country ASC, CustomerName DESC;
```

---

## LIKE

### Syntax

```sql
-- The LIKE operator is used in a WHERE clause to search for a specified pattern in a column.
SELECT column1, column2, ...
FROM table_name
WHERE columnN LIKE pattern;
```

| Wildcard | Description |
| :--- | :--- |
| `%` | Represents zero, one, or multiple characters |
| `_` | Represents a single character |

### Practice

```sql
-- Return all customers from a City that starts with 'l', followed by one wildcard character,
-- then 'nd' and then two wildcard characters.
SELECT * FROM Customers
WHERE City LIKE 'l_nd__';
```

---

## AND

### Syntax

```sql
-- The WHERE clause can contain one or many AND operators.
-- The AND operator displays a record if ALL the conditions are TRUE.
SELECT column1, column2, ...
FROM table_name
WHERE condition1 AND condition2 AND condition3 ...;
```

### Practice

```sql
-- Select all customers where Country is "Spain" AND CustomerName starts with the letter 'G'.
SELECT * FROM Customers
WHERE Country = 'Spain' AND CustomerName LIKE 'G%';

-- Select all customers where Country is "Brazil" AND City is "Rio de Janeiro" AND CustomerID is higher than 50.
-- All conditions must be true.
SELECT * FROM Customers
WHERE Country = 'Brazil'
AND City = 'Rio de Janeiro'
AND CustomerID > 50;
```

---

## OR

### Syntax

```sql
-- The WHERE clause can contain one or more OR operators.
-- The OR operator displays a record if ANY of the conditions are TRUE.
SELECT column1, column2, ...
FROM table_name
WHERE condition1 OR condition2 OR condition3 ...;
```

### Practice

```sql
-- Select all customers where Country is "Germany" OR "Spain".
SELECT * FROM Customers
WHERE Country = 'Germany' OR Country = 'Spain';

-- Select all customers where City is "Berlin", OR CustomerName starts with "G", OR Country is "Norway".
-- At least one condition must be true.
SELECT * FROM Customers
WHERE City = 'Berlin' OR CustomerName LIKE 'G%' OR Country = 'Norway';
```

---

## Combining AND and OR

### Syntax

```sql
-- You can combine the AND and OR operators.
-- Make sure to use parentheses to get the correct result.
SELECT column1, column2, ...
FROM table_name
WHERE condition1 AND (condition2 OR condition3);
```

### Practice

```sql
-- Select all Spanish customers that start with either "G" or "R".
SELECT * FROM Customers
WHERE Country = 'Spain'
AND (CustomerName LIKE 'G%' OR CustomerName LIKE 'R%');

-- Without parentheses, this returns all customers from Spain that start with "G",
-- plus all customers that start with "R", regardless of the country value.
SELECT * FROM Customers
WHERE Country = 'Spain' AND CustomerName LIKE 'G%' OR CustomerName LIKE 'R%';
```

---

## NOT

### Syntax

```sql
-- The NOT operator is used in the WHERE clause to return all records that DO NOT match the specified criteria.
-- It reverses the result of a condition from true to false and vice-versa.
SELECT column1, column2, ...
FROM table_name
WHERE NOT condition;
```

```sql
-- NOT is also used in combination with other operators to exclude data.
WHERE column NOT LIKE pattern;                   -- excludes rows that match a character pattern
WHERE column NOT BETWEEN value1 AND value2;      -- selects rows outside an inclusive range
WHERE column NOT IN (value1, value2, ...);       -- excludes rows that match any value in a list
```

### Practice

```sql
-- Select only the customers that are NOT from Spain.
SELECT * FROM Customers WHERE NOT Country = 'Spain';

-- Select customers whose name does not start with the letter 'A'.
SELECT * FROM Customers WHERE CustomerName NOT LIKE 'A%';

-- Select customers with a CustomerID not between 10 and 60.
SELECT * FROM Customers WHERE CustomerID NOT BETWEEN 10 AND 60;

-- Select customers that are not from Paris or London.
SELECT * FROM Customers WHERE City NOT IN ('Paris', 'London');

-- Select customers with a CustomerID not greater than 50.
SELECT * FROM Customers WHERE NOT CustomerID > 50;

-- Select customers with a CustomerID not less than 50.
SELECT * FROM Customers WHERE NOT CustomerID < 50;
```

---

## INSERT INTO

### Syntax

```sql
-- The INSERT INTO statement is used to insert new records in a table.
-- Syntax 1: specify both the column names and the values to be inserted.
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...);
```

```sql
-- Syntax 2: if you insert values for ALL the columns of the table, you can omit the column names.
-- The order of the values must be the same as the order of the columns in the table.
INSERT INTO table_name
VALUES (value1, value2, value3, ...);
```

```sql
-- To insert multiple rows, use the same INSERT INTO statement with multiple values.
INSERT INTO table_name (column1, column2, ...)
VALUES
(value1, value2, ...),
(value1, value2, ...);
```

### Practice

```sql
-- Insert values only in specific columns.
-- CustomerID is an auto-increment field and is generated automatically.
INSERT INTO Customers (CustomerName, City, Country)
VALUES ('Cardinal', 'Stavanger', 'Norway');

-- Insert a record specifying the columns and all their values.
INSERT INTO Customers (CustomerName, ContactName, Address, City, PostalCode, Country)
VALUES ('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway');

-- Insert three new records in the "Customers" table.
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
-- A NULL value represents an unknown, missing, or inapplicable value in a database field.
-- A NULL value is different from zero (0) or an empty string ('').
-- It is not possible to test for NULL values with comparison operators such as =, <, or <>.
-- Use the IS NULL and IS NOT NULL operators instead.
SELECT column_names
FROM table_name
WHERE column_name IS NULL;
```

```sql
SELECT column_names
FROM table_name
WHERE column_name IS NOT NULL;
```

### Practice

```sql
-- The IS NULL operator is used to test for empty values (NULL values).
-- List all customers with a NULL value in the "Address" field.
SELECT * FROM Customers
WHERE Address IS NULL;

-- The IS NOT NULL operator is used to test for non-empty values (NOT NULL values).
-- List all customers with a value in the "Address" field.
SELECT * FROM Customers
WHERE Address IS NOT NULL;

-- List all customers with a NULL value in the "PostalCode" field.
SELECT * FROM Customers
WHERE PostalCode IS NULL;
```

---

## UPDATE

### Syntax

```sql
-- The UPDATE statement is used to update or modify one or more records in a table.
-- Be careful: the WHERE clause specifies which record(s) should be updated.
-- If you omit the WHERE clause, ALL records in the table will be updated!
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
```

### Practice

```sql
-- Update the record with CustomerID = 94 with a new contact person, a new address and a new postal code.
UPDATE Customers
SET ContactName = 'Alfred Schmidt', Address = 'Oslo', PostalCode = '1299'
WHERE CustomerID = 94;

-- Check the result.
SELECT * FROM Customers WHERE CustomerID = 94;
```