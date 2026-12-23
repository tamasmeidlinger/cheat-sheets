## Todo

- [ ] fCC - Add 'SQL and Bash' topics
- [ ] Subqueries
- [ ] foreign keys references syntax
- [ ] transactions
- [ ] psql - set password and setup
- [ ] This stuff:

```postgres
WITH new_book AS (
    INSERT INTO books (
      title,
      format_id,
      price,
      page_count,
      publication_date,
      publisher_id,
      isbn_13,
      series_id,
      width,
      height,
      depth
    )
    VALUES (
      'The Scorch Trials (Maze Runner Series #2)',
      2,
      20.99,
      400,
      '2011-09-13',
      2,
      '9780385738750',
      2,
      5.5,
      8.3,
      0.8
    )
    RETURNING id
)
INSERT INTO book_authors (book_id, author_id)
SELECT id, 2
FROM new_book;
```

## Key Concepts

**Relational Databases**: Organize data into related tables made of rows and columns. Each row represents a **record**, and each column represents an **attribute** of the data.

**Schema**: A relational database requires a schema that defines its structure—tables, columns, data types, constraints, and relationships.

**Primary Keys**: Unique identifiers for each row in a table. They are essential for data integrity and are used to relate records between tables via foreign keys.

**Foreign Keys**: References to primary keys in another table, used to link related data across tables.

**Relationships**: By connecting tables through primary and foreign keys, you can structure normalized data and perform meaningful queries.

**Entity Relationship Diagrams (ERDs)**: Visualize how entities (tables) relate to each other in a database schema.

**Data Integrity**: Enforced using keys and data types. Ensures consistency and accuracy of stored data.

**RDBMS**: Relational Database Management Systems

**DDL**: Data Definition Language is a subset of SQL used to define and manage the structure of database objects.

**DML**: Data Manipulation Language (DML) is a subset of SQL used to manage data within database objects.

## Order of execution of a Query

```postgres
SELECT DISTINCT column, AGG_FUNC(column_or_expression), …
FROM mytable
    JOIN another_table
      ON mytable.column = another_table.column
    WHERE constraint_expression
    GROUP BY column
    HAVING constraint_expression
    ORDER BY column ASC/DESC
    LIMIT count OFFSET COUNT;
```

<!-- ```mermaid -->

flowchart TD
A["1. FROM and JOINs"] -->|"Working set of rows assembled"| B["2. WHERE"]
B -->|"Rows filtered by conditions"| C["3. GROUP BY"]
C -->|"Rows grouped by common values"| D["4. HAVING"]
D -->|"Groups filtered by conditions"| E["5. SELECT"]
E -->|"Expressions computed; columns selected"| F["6. DISTINCT"]
F -->|"Duplicate rows removed"| G["7. ORDER BY"]
G -->|"Rows sorted"| H["8. LIMIT / OFFSET"]
H -->|"Requested range of rows retained"| I(["Final Result"])

    classDef step fill:#e8f0fe,stroke:#4285f4,color:#1a1a1a
    classDef result fill:#d9ead3,stroke:#6aa84f,color:#1a1a1a

    class A,B,C,D,E,F,G,H step
    class I result

<!-- ``` -->

Each query begins with **finding** the data that we need in a database, and then **filtering** that data down into something that can be processed and understood as quickly as possible.

**1. FROM and JOINs**

The `FROM` clause, and subsequent `JOINs` are first executed to determine the total working set of data that is being queried. This includes subqueries in this clause, and can cause temporary tables to be created under the hood containing all the columns and rows of the tables being joined.

**2. WHERE**

Once we have the total working set of data, the first-pass `WHERE` constraints are applied to the individual rows, and rows that do not satisfy the constraint are discarded. Each of the constraints can only access columns directly from the tables requested in the `FROM` clause. Aliases in the SELECT part of the query are not accessible in most databases since they may include expressions dependent on parts of the query that have not yet executed.

**3. GROUP BY**

The remaining rows after the `WHERE` constraints are applied are then grouped based on common values in the column specified in the `GROUP BY` clause. As a result of the grouping, there will only be as many rows as there are unique values in that column. Implicitly, this means that you should only need to use this when you have aggregate functions in your query.

**4. HAVING**

If the query has a `GROUP BY` clause, then the constraints in the `HAVING` clause are then applied to the grouped rows, discard the grouped rows that don't satisfy the constraint. Like the `WHERE` clause, aliases are also not accessible from this step in most databases.

**5. SELECT**

Any expressions in the `SELECT` part of the query are finally computed.

**6. DISTINCT**

Of the remaining rows, rows with duplicate values in the column marked as `DISTINCT` will be discarded.

**7. ORDER BY**

If an order is specified by the `ORDER BY` clause, the rows are then sorted by the specified data in either ascending or descending order. Since all the expressions in the `SELECT` part of the query have been computed, you can reference aliases in this clause.

**8. LIMIT / OFFSET**

Finally, the rows that fall outside the range specified by the `LIMIT` and `OFFSET` are discarded, leaving the final set of rows to be returned from the query.

## Data Definition Language

### CREATE

#### Create Table

```postgres
CREATE TABLE IF NOT EXISTS mytable (
    column DataType TableConstraint DEFAULT default_value,
    another_column DataType TableConstraint DEFAULT default_value,
    …
);
```

OR

```postgres
CREATE TABLE table_name();
```

### DROP

#### Drop Table

```postgres
DROP TABLE table_name;
```

### TRUNCATE

Remove All Records From a Table

```postgres
TRUNCATE TABLE table_name;
```

### ALTER

#### Rename Database/Table

```postgres
ALTER DATABASE database_name RENAME TO new_database_name;
```

```postgres
ALTER TABLE table_name RENAME COLUMN column_name TO new_name;
```

#### Add Column to Existing Table

```postgres
ALTER TABLE table_name ADD COLUMN column_name DATATYPE;
```

#### Drop a Column From an Existing Table

```postgres
ALTER TABLE table_name DROP COLUMN column_name;
```

#### Add a Column With a Constraint

```postgres
ALTER TABLE table_name ADD COLUMN column_name DATATYPE CONSTRAINT;
```

#### Add a Primary Key to a Table

```postgres
ALTER TABLE table_name ADD PRIMARY KEY(column_name);
```

#### Add a Foreign Key Column

```postgres
ALTER TABLE table_name ADD COLUMN column_name DATATYPE REFERENCES referenced_table_name(referenced_column_name);
```

#### Drop a Constraint

```postgres
ALTER TABLE table_name DROP CONSTRAINT constraint_name;
```

## Data Manipulation Language

### SELECT

```postgres
SELECT column, another_column, …
FROM mytable;
```

```postgres
SELECT *
FROM mytable;
```

### Queries with constraints

#### WHERE

```postgres
SELECT column, another_column, …
FROM mytable
WHERE condition
    AND/OR another_condition
    AND/OR …;
```

#### Operators

|      Operator       | Condition                                            | SQL Example                     |
| :-----------------: | ---------------------------------------------------- | ------------------------------- |
| =, !=, <, <=, >, >= | Standard numerical operators                         | `col_name != 4`                 |
|   BETWEEN … AND …   | Number is within range of two values (inclusive)     | `col_name BETWEEN 1.5 AND 10.5` |
| NOT BETWEEN … AND … | Number is not within range of two values (inclusive) | `col_name NOT BETWEEN 1 AND 10` |
|       IN (…)        | Number exists in a list                              | `col_name IN (2, 4, 6)`         |
|     NOT IN (…)      | Number does not exist in a list                      | `col_name NOT IN (1, 3, 5)`     |

|   Operator   | Condition                                                                       | Example                                                                  |
| :----------: | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
|     `=`      | Case-sensitive exact string comparison (depending on database/collation)        | `col_name = 'abc'`                                                       |
| `!=` or `<>` | String inequality comparison                                                    | `col_name != 'abcd'`                                                     |
|    `LIKE`    | Pattern matching; case sensitivity depends on database/collation                | `col_name LIKE 'ABC'`                                                    |
|  `NOT LIKE`  | Negated pattern matching; case sensitivity depends on database/collation        | `col_name NOT LIKE 'ABCD'`                                               |
|   `ILIKE`    | Case-insensitive pattern matching (PostgreSQL-specific)                         | `col_name ILIKE 'abc'`                                                   |
| `NOT ILIKE`  | Case-insensitive negated pattern matching (PostgreSQL-specific)                 | `col_name NOT ILIKE 'abc'`                                               |
|     `%`      | Matches a sequence of zero or more characters (used with `LIKE`, `ILIKE`, etc.) | `col_name LIKE '%AT%'` (matches `'AT'`, `'ATTIC'`, `'CAT'`, or `'BATS'`) |
|     `_`      | Matches exactly one character (used with `LIKE`, `ILIKE`, etc.)                 | `col_name LIKE 'AN_'` (matches `'AND'`, but not `'AN'`)                  |
|   `IN (…)`   | Checks whether a string matches any value in a list                             | `col_name IN ('A', 'B', 'C')`                                            |
| `NOT IN (…)` | Checks whether a string matches none of the values in a list                    | `col_name NOT IN ('D', 'E', 'F')`                                        |

### Filtering and sorting Query results

#### DISTINCT

The `DISTINCT` keyword will blindly remove duplicate rows, to discard duplicates based on specific columns use grouping and the GROUP BY clause.

```postgres
SELECT DISTINCT column, another_column, …
FROM mytable
WHERE condition(s);
```

#### ORDER BY

```postgres
SELECT column, another_column, …
FROM mytable
WHERE condition(s)
ORDER BY column ASC/DESC;
```

#### LIMIT & OFFSET

```postgres
SELECT column, another_column, …
FROM mytable
WHERE condition(s)
ORDER BY column ASC/DESC
LIMIT num_limit OFFSET num_offset;
```

### Queries with aggregates

```postgres
SELECT AGG_FUNC(column_or_expression) AS aggregate_description, …
FROM mytable
WHERE constraint_expression;
```

#### Common aggregate functions

| Function                    | Description                                                                                                                                      |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `COUNT(*)`, `COUNT(column)` | Counts the number of rows in the group if `*` is specified. Otherwise, counts the number of rows with non-`NULL` values in the specified column. |
| `MIN(column)`               | Finds the smallest numerical value in the specified column for all rows in the group.                                                            |
| `MAX(column)`               | Finds the largest numerical value in the specified column for all rows in the group.                                                             |
| `AVG(column)`               | Finds the average numerical value in the specified column for all rows in the group.                                                             |
| `SUM(column)`               | Finds the sum of all numerical values in the specified column for all rows in the group.                                                         |

#### GROUP BY

The `GROUP BY` clause works by grouping rows that have the same value in the column specified.

```postgres
SELECT AGG_FUNC(column_or_expression) AS aggregate_description, …
FROM mytable
WHERE constraint_expression
GROUP BY column;
```

#### HAVING

`HAVING` clause: used specifically with the `GROUP BY` clause to allow us to filter grouped rows from the result set.

The `HAVING` clause constraints are written the same way as the `WHERE` clause constraints, and are applied to the grouped rows.

```postgres
SELECT group_by_column, AGG_FUNC(column_expression) AS aggregate_result_alias, …
FROM mytable
WHERE condition
GROUP BY column
HAVING group_condition;
```

### JOINs

#### INNER JOIN

Returns only rows that have matching values in both tables.

```postgres
SELECT column, another_table_column, …
FROM mytable
INNER JOIN another_table
    ON mytable.id = another_table.id
WHERE condition(s)
ORDER BY column, … ASC/DESC
LIMIT num_limit OFFSET num_offset;
```

#### OUTER JOINs

When joining table A to table B:

1. a **LEFT JOIN** simply includes rows from A regardless of whether a matching row is found in B.
2. The **RIGHT JOIN** is the same, but reversed, keeping rows in B regardless of whether a match is found in A.
3. Finally, a **FULL JOIN** simply means that rows from both tables are kept, regardless of whether a matching row exists in the other table.

```sql
SELECT column, another_column, …
FROM mytable
INNER/LEFT/RIGHT/FULL JOIN another_table
    ON mytable.id = another_table.matching_id
WHERE condition(s)
ORDER BY column, … ASC/DESC
LIMIT num_limit OFFSET num_offset;
```

### INSERT

```postgres
INSERT INTO table_name(column_a) VALUES(NULL);
-- or
INSERT INTO table_name(column_b) VALUES('value'); -- if column_a allows nulls

-- insert multiple records
INSERT INTO authors (name)
VALUES ('J.K. Rowling'),
       ('James Dashner'),
       ('George R. R. Martin');

-- record has more than one attribute
INSERT INTO table_name(column_1, column_2) VALUES(value1, value2);
```

### UPDATE

```postgres
UPDATE table_name SET column_name=new_value WHERE condition;

UPDATE table_name
SET column1 = new_value1,
    column2 = new_value2,
    column3 = new_value3
WHERE condition;
```

### DELETE

```postgres
DELETE FROM table_name WHERE condition;
```

## Data Types

- [ ] Generate identity

[PostgreSQL Docs](https://www.postgresql.org/docs/9.4/datatype.html)

| Data Type        | Description                                                                                             | Example                                    |
| ---------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| `NUMERIC(p, s)`  | Stores precise decimal numbers with specified precision and scale.                                      | `price NUMERIC(10, 2)`                     |
| `TEXT`           | Stores variable-length character strings with no specific length limit.                                 | `column_name TEXT`                         |
| `INTEGER`        | Stores whole numbers without decimal places.                                                            | `units_sold INTEGER`                       |
| `SMALLINT`       | Stores whole numbers using less storage than `INTEGER`, with a smaller range.                           | `quantity SMALLINT`                        |
| `BIGINT`         | Stores whole numbers with a larger range than `INTEGER`.                                                | `population BIGINT`                        |
| `SERIAL`         | Creates an auto-incrementing integer column in PostgreSQL.                                              | `id SERIAL`                                |
| `AUTO_INCREMENT` | MySQL attribute used to create auto-incrementing integer columns.                                       | `id INT AUTO_INCREMENT`                    |
| `VARCHAR(n)`     | Stores variable-length character strings with a specified maximum length.                               | `name VARCHAR(50)`                         |
| `DATE`           | Stores date values (year, month, day).                                                                  | `event_date DATE`                          |
| `TIME`           | Stores time values (hour, minute, second).                                                              | `start_time TIME`                          |
| `TIMESTAMP`      | Stores date and time values without time zone information.                                              | `event_timestamp TIMESTAMP`                |
| `TIMESTAMPTZ`    | PostgreSQL shorthand for `TIMESTAMP WITH TIME ZONE`; stores a timestamp with time zone-aware semantics. | `event_timestamp TIMESTAMP WITH TIME ZONE` |
| `BOOLEAN`        | Stores logical values: `TRUE`, `FALSE`, or `NULL`.                                                      | `is_active BOOLEAN`                        |

## Constraints

[PostgreSQL Docs](https://www.postgresql.org/docs/18/ddl-constraints.html)

### CHECK

It allows you to specify that the value in a certain column must satisfy a Boolean (truth-value) expression.

```postgres
CREATE TABLE products (
    product_no integer,
    name text,
    price numeric CHECK (price > 0)
);
```

```postgres
CREATE TABLE products (
    product_no integer,
    name text,
    price numeric,
    CHECK (price > 0),
    discounted_price numeric,
    CHECK (discounted_price > 0),
    CHECK (price > discounted_price)
);
```

```
CREATE TABLE products (
    product_no integer,
    name text,
    price numeric CHECK (price > 0),
    discounted_price numeric,
    CHECK (discounted_price > 0 AND price > discounted_price)
);
```

You can also give the constraint a separate name. This clarifies error messages and allows you to refer to the constraint when you need to change it.

```postgres
CREATE TABLE products (
    product_no integer,
    name text,
    price numeric CONSTRAINT positive_price CHECK (price > 0)
);
```

### NOT NULL

```postgres
CREATE TABLE products (
    product_no integer NOT NULL,
    name text NOT NULL,
    price numeric
);
```

### UNIQUE

```postgres
CREATE TABLE products (
    product_no integer UNIQUE,
    name text,
    price numeric
);
```

### PRIMARY KEY

```postgres
CREATE TABLE products (
    product_no integer PRIMARY KEY,
    name text,
    price numeric
);
```

**Composite Primary Key**: This constraint defines a primary key that consists of multiple columns.

```postgres
CREATE TABLE course_enrollments (
    student_id INT,
    course_id INT,
    PRIMARY KEY (student_id, course_id)
);
```

```postgres
CREATE TABLE IF NOT EXISTS book_authors (
  book_id BIGINT NOT NULL,
  author_id BIGINT NOT NULL,

  PRIMARY KEY (book_id, author_id),

  FOREIGN KEY (book_id)
  REFERENCES books(id)
  ON DELETE CASCADE,

  FOREIGN KEY (author_id)
  REFERENCES authors(id)
  ON DELETE CASCADE
);
```

### FOREIGN KEYS

```postgres
CREATE TABLE products (
    product_no integer PRIMARY KEY,
    name text,
    price numeric
);

CREATE TABLE orders (
    order_id integer PRIMARY KEY,
    product_no integer REFERENCES products (product_no),
    quantity integer
);
```

```postgres
CREATE TABLE IF NOT EXISTS formats (
  id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE IF NOT EXISTS books (
  id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  format_id BIGINT NOT NULL,

  CONSTRAINT fk_books_format
    FOREIGN KEY (format_id)
    REFERENCES formats(id),
);
```

## Identity Columns

### GENERATED AS IDENTITY

`GENERATED ALWAYS AS IDENTITY`: PostgreSQL generates the ID. Manually supplying an ID is rejected by default.

`GENERATED BY DEFAULT AS IDENTITY`: PostgreSQL generates the ID when you don't supply one, but allows you to provide an ID manually.

```postgres
CREATE TABLE IF NOT EXISTS formats (
  id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name VARCHAR(50) NOT NULL UNIQUE
);
```

## psql

### Login Command

```bash
psql --username=username --dbname=postgres

psql -U username -d database_name

psql -h localhost -p 5432
```

### List All Databases

```
\l
```

### Connect to Database

```
\c database_name
```

### Create a Database

```sql
CREATE DATABASE database_name;
```

### List All Relations

```
\d
```

### List All Tables

```
\dt
```

### Display schema/structure of a table

```
\d table_name
```

### Quit

```
\q
```

# SQLite

## Create or open a database

```bash
sqlite3 data.db
```

- Opens `data.db` if it exists
- Creates it if it doesn't

## Commands

SQLite has two types of commands:

1. SQL statements
2. Dot commands - SQLite CLI-specific commands

| Command             | Purpose                           |
| ------------------- | --------------------------------- |
| `.help`             | Show available commands           |
| `.databases`        | Show attached databases           |
| `.tables`           | List tables                       |
| `.schema`           | Show database schema              |
| `.schema users`     | Show schema for a specific table  |
| `.headers on`       | Show column names                 |
| `.mode column`      | Display results in columns        |
| `.mode box`         | Display results in boxes          |
| `.mode csv`         | Display results as CSV            |
| `.output file.txt`  | Redirect output to a file         |
| `.read file.sql`    | Execute SQL from a file           |
| `.dump`             | Export database as SQL statements |
| `.backup backup.db` | Create a database backup          |
| `.quit`             | Exit SQLite                       |

### Execute SQL without entering the interactive shell

```bash
sqlite3 data.db "SELECT * FROM students;"
```

**Execute an entire SQL file:**

```bash
sqlite3 university.db < schema.sql
```

## Data Types

PostgreSQL has a traditional static type system. SQLite uses **dynamic typing**.

SQLite has 5 fundamental **storage classes**.

| Storage class | Description            | Example        |
| ------------- | ---------------------- | -------------- |
| NULL          | Missing value          | `NULL`         |
| INTEGER       | Whole numbers          | `42`           |
| REAL          | Floating-point numbers | `3.14`         |
| TEXT          | Text                   | `'Alice'`      |
| BLOB          | Binary data            | Binary content |

Unlike PostgreSQL, SQLite doesn't have a separate `DATE`, `BOOLEAN`, or `VARCHAR` storage class.

### Type affinity

SQLite columns have something called **type affinity**.

Affinity is SQLite's recommendation for which storage class a column should use. It doesn't necessarily enforce that type.

### STRICT tables

SQLite introduced STRICT tables in version 3.37.0.

They provide stricter type enforcement, which is useful when coming from PostgreSQL.

```sql
CREATE TABLE students (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    age INTEGER,
    grade REAL
) STRICT;
```

### SQLite-specific data types

#### Boolean

PostgreSQL:

```sql
active BOOLEAN DEFAULT TRUE
```

SQLite:

```sql
active INTEGER DEFAULT 1
```

SQLite represents booleans using integers:

- `0` = FALSE
- `1` = TRUE

You can still write `TRUE` and `FALSE` in SQL. SQLite interprets them as integer values.

#### Dates and timestamps

SQLite has no dedicated `DATE` or `TIMESTAMP` storage class.

You typically store dates in one of three formats:

| Format | Example |
|-------|--------|
| `TEXT` | '2026-12-23' |
| `REAL` | Julian day number |
| `INTEGER` | Unix timestamp |

```sql
INSERT INTO events
VALUES (1, 'Lecture', '2026-12-23 14:30:00');
```

**SQLite provides useful date functions:**

```bash
SELECT date('now');

SELECT datetime('now');

SELECT strftime('%Y-%m-%d', 'now');
```

#### Primary keys and AUTOINCREMENT

PostgreSQL:

```sql
id SERIAL PRIMARY KEY
-- or
id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
```

SQLite:

```sql
CREATE TABLE students (
    id INTEGER PRIMARY KEY,
    name TEXT
);
```

**`INTEGER PRIMARY KEY` automatically generates an integer ID.**

It aliases SQLite's internal `ROWID`.

With `AUTOINCREMENT`:

```sql
id INTEGER PRIMARY KEY AUTOINCREMENT
```

It prevents SQLite from reusing previously allocated `ROWIDs` from deleted rows.

Without `AUTOINCREMENT`, SQLite normally generates a new `ROWID` based on the largest current `ROWID`.

With `AUTOINCREMENT`, SQLite tracks previously used `ROWID`s to ensure they aren't reused.

**Recommendation**: Use `INTEGER PRIMARY KEY` by default. `AUTOINCREMENT` has additional overhead and is rarely necessary.

### Foreign keys

```sql
CREATE TABLE departments (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL
);

CREATE TABLE employees (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    department_id INTEGER REFERENCES departments(id)
);
```

**Foreign key enforcement is disabled by default in many SQLite configurations.**

Enable it explicitly:

```sql
PRAGMA foreign_keys = ON;
```


Check the setting:

```sql
PRAGMA foreign_keys;
```

**This is a per-connection setting, so enable it for every connection that needs foreign key enforcement.**

### PRAGMA - SQLite configuration and introspection

PostgreSQL has system catalogs and configuration settings.

SQLite has something called `PRAGMA`.

`PRAGMA` statements let you inspect and configure SQLite-specific behavior.

Some useful examples:

| PRAGMA                         | Purpose                         |
| ------------------------------ | ------------------------------- |
| `PRAGMA foreign_keys;`          | Check foreign key enforcement   |
| `PRAGMA foreign_keys = ON;`     | Enable foreign keys             |
| `PRAGMA table_info(students);`  | Inspect table columns           |
| `PRAGMA database_list;`         | List attached databases         |
| `PRAGMA journal_mode;`           | Check journaling mode            |
| `PRAGMA integrity_check;`       | Check database integrity        |
| `PRAGMA user_version;`           | Read application schema version |
