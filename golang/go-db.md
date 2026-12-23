- [ ] `sqlx`
- [ ] `sqlc`

In Go, you use:

1. `database/sql` – Go's standard library for working with SQL databases.
2. **A database driver** - an external package that actually communicates with SQLite.

# Install and initialize

```bash
go mod init <module_name>
go get modernc.org/sqlite
```

`modernc.org/sqlite` is a pure Go SQLite driver (no CGO required).

Import:

```go
import (
    "database/sql"

    _ "modernc.org/sqlite"
)
```

The `_` means it is a **blank import**. It loads the SQLite driver and registers it with database/sql, without importing its functions directly.

# Connect to a database

```go
package main

import (
	"database/sql"
	"log"

	_ "modernc.org/sqlite"
)

func main() {
	db, err := sql.Open("sqlite", "database.db")
	if err != nil {
		log.Fatal(err)
	}

	defer db.Close()

	err = db.Ping()
	if err != nil {
		log.Fatal(err)
	}
}
```

- `db`: A database handle (*sql.DB).
- `err`: An error, if opening the database handle fails.

Unlike Python's `sqlite3.Connection`, Go's `*sql.DB` manages a pool of database connections.

Also, `sql.Open()` doesn't necessarily establish a physical connection immediately.

`Ping()` checks whether Go can successfully communicate with the database.

# Create users table

`insert-user.go`

```go
package dbfunc

import "database/sql"

func CreateUsersTable(db *sql.DB) error {
	_, err := db.Exec(`
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY,
            name TEXT NOT NULL,
            birthday TEXT NOT NULL
        )
    `)

	return err
}
```

- `db *sql.DB`: Receives a database handle.

`main.go`

```go
package main

import (
	"database/sql"
	"example/database/dbfunc"
	"log"

	_ "modernc.org/sqlite"
)

func main() {
	db, err := sql.Open("sqlite", "database.db")
	if err != nil {
		log.Fatal(err)
	}

	defer db.Close()

	err = db.Ping()
	if err != nil {
		log.Fatal(err)
	}

	if err := dbfunc.CreateUsersTable(db); err != nil {
		log.Fatal(err)
	}
}
```

# Insert user

`insert-user.go`

```go
package dbfunc

import "database/sql"

func InsertUser(conn *sql.DB, name string, birthday string) error {
	_, err := conn.Exec(
		`
        INSERT INTO users (name, birthday)
        VALUES (?, ?)
        `,
		name,
		birthday,
	)

	return err
}
```

`Exec()` is a method provided by Go's `database/sql` package.

You typically use Exec() for statements that **don't return rows**.

`Exec()` returns two values:

- `result`: An sql.Result containing execution information.
- `err`: An error if execution failed, otherwise nil.

We use `_` because we don't need the result. But for example, you could retrieve the inserted ID.

`INSERT` is committed automatically because we're executing it directly through `db.Exec()` without an explicit transaction.

```go
package main

import (
	"database/sql"
	"example/database/dbfunc"
	"log"

	_ "modernc.org/sqlite"
)

func main() {
	db, err := sql.Open("sqlite", "database.db")
	if err != nil {
		log.Fatal(err)
	}

	defer db.Close()

	err = db.Ping()
	if err != nil {
		log.Fatal(err)
	}

	if err := dbfunc.InsertUser(db, "Tamas", "2001-08-08"); err != nil {
		log.Fatal(err)
	}
}
```

# Get all users

`get_all_users.go`

```go
package dbfunc

import "database/sql"

type User struct {
	ID       int
	Name     string
	Birthday string
}

func GetAllUsers(db *sql.DB) ([]User, error) {
	rows, err := db.Query("SELECT * FROM users")
	if err != nil {
		return nil, err
	}
	defer rows.Close()

	var users []User

	for rows.Next() {
		var user User

		if err := rows.Scan(
			&user.ID,
			&user.Name,
			&user.Birthday,
		); err != nil {
			return nil, err
		}

		users = append(users, user)
	}

	if err := rows.Err(); err != nil {
		return nil, err
	}

	return users, nil
}
```

| Function | Purpose |
|-----|-------|
| `db.Query()` | Executes SQL that returns multiple rows. |
| `rows.Next()` | Moves to the next row; returns false when finished or an error occurs. |
| `rows.Scan()` | Copies the current row's column values into Go variables. |
| `rows.Close()` | Releases resources associated with the query result. |
| `rows.Err()` | Checks whether an error occurred during iteration. |

How the function works

1. `db.Query()` executes the `SELECT` statement.
2. `defer rows.Close()` schedules cleanup.
3. `rows.Next()` iterates through the result set.
4. `rows.Scan()` copies each row into a User struct.
5. `append()` adds each user to the slice.
6. `rows.Err()` checks for iteration errors.
7. Returns the completed `[]User` slice.

`main.go`

```go
package main

import (
	"database/sql"
	"example/database/dbfunc"
	"fmt"
	"log"

	_ "modernc.org/sqlite"
)

func main() {
	db, err := sql.Open("sqlite", "database.db")
	if err != nil {
		log.Fatal(err)
	}

	defer db.Close()

	err = db.Ping()
	if err != nil {
		log.Fatal(err)
	}

	users, err := dbfunc.GetAllUsers(db)
	if err != nil {
		log.Fatal(err)
	}

	for _, user := range users {
		fmt.Println(user.Name, user.Birthday)
	}
}
```

# Get user by ID

`db.QueryRow()` - Executes a query that is expected to return one row.

Unlike `Query()`, it doesn't return an iterator that you need to loop through.

`get_user_by_id.go`

```go
package dbfunc

import (
	"database/sql"
	"errors"
)

func GetUserByID(db *sql.DB, id int) (*User, error) {
	var user User

	err := db.QueryRow(
		"SELECT id, name, birthday FROM users WHERE id = ?",
		id,
	).Scan(
		&user.ID,
		&user.Name,
		&user.Birthday,
	)

	if errors.Is(err, sql.ErrNoRows) {
		return nil, nil
	}

	if err != nil {
		return nil, err
	}

	return &user, nil
}
```

`main.go`

```go
package main

import (
	"database/sql"
	"example/database/dbfunc"
	"fmt"
	"log"

	_ "modernc.org/sqlite"
)

func main() {
	db, err := sql.Open("sqlite", "database.db")
	if err != nil {
		log.Fatal(err)
	}

	defer db.Close()

	err = db.Ping()
	if err != nil {
		log.Fatal(err)
	}

	user, err := dbfunc.GetUserByID(db, 1)
	if err != nil {
		log.Fatal(err)
	}

	if user != nil {
		fmt.Println(user.ID, user.Name, user.Birthday)
	} else {
		fmt.Println("User not found")
	}
}
```

| Function        | Returns             | Use                            |
| --------------- | ------------------- | ------------------------------ |
| `db.Exec()`     | `sql.Result, error` | INSERT, UPDATE, DELETE, CREATE |
| `db.Query()`    | `*sql.Rows, error`  | Multiple rows                  |
| `db.QueryRow()` | `*sql.Row`          | Single row                     |

# Transactions

The goal is to execute multiple SQL statements as **one transaction**.

```go
tx, err := db.Begin()
if err != nil {
    return err
}
```

`db.Begin()` starts a new transaction and returns:

- `tx`: A `*sql.Tx` transaction object.
- `err`: An error if starting the transaction failed.

From this point, execute your SQL through `tx`, not `db`.

```go
_, err = tx.Exec(
    "INSERT INTO users (name, birthday) VALUES (?, ?)",
    "Tamas",
    "2001-08-08",
)
if err != nil {
    tx.Rollback()
    return err
}
```

`Rollback()` undoes the uncommitted changes in the transaction.

When all operations succeed:

```go
err = tx.Commit()
if err != nil {
    return err
}
```

`Commit()` confirms the transaction, making its changes permanent.

Example with InsertUsers:

`insert_user.go`

```go
package dbfunc

import "database/sql"

func InsertUser(db *sql.DB, name string, birthday string) error {
	tx, err := db.Begin()
	if err != nil {
		return err
	}

	defer tx.Rollback()

	_, err = tx.Exec(
		"INSERT INTO users (name, birthday) VALUES (?, ?)",
		name,
		birthday,
	)
	if err != nil {
		return err
	}

	return tx.Commit()
}
```

Once you call `tx.Commit()` the transaction is finished. Its changes are committed permanently. Calling `tx.Rollback()` afterwards does nothing to undo those committed changes.

`main.go`

```go
package main

import (
	"database/sql"
	"example/database/dbfunc"
	"log"

	_ "modernc.org/sqlite"
)

func main() {
	db, err := sql.Open("sqlite", "database.db")
	if err != nil {
		log.Fatal(err)
	}

	defer db.Close()

	err = db.Ping()
	if err != nil {
		log.Fatal(err)
	}

	if err := dbfunc.InsertUser(db, "Anna", "2001-07-09"); err != nil {
		log.Fatal(err)
	}
}
```

# Seed

`seed.go`

```go
package dbfunc

import "database/sql"

type UserInsert struct {
	Name     string
	Birthday string
}

var users = []UserInsert{
	{Name: "Muci", Birthday: "2016-04-16"},
	{Name: "Ocsi", Birthday: "2017-08-09"},
}

func SeedUsers(db *sql.DB) error {
	tx, err := db.Begin()
	if err != nil {
		return err
	}
	defer tx.Rollback()

	for _, user := range users {
		_, err := tx.Exec(
			"INSERT INTO users (name, birthday) VALUES (?, ?)",
			user.Name,
			user.Birthday,
		)
		if err != nil {
			return err
		}
	}

	return tx.Commit()
}
```

```go
package main

import (
	"database/sql"
	"example/database/dbfunc"
	"fmt"
	"log"

	_ "modernc.org/sqlite"
)

func main() {
	db, err := sql.Open("sqlite", "database.db")
	if err != nil {
		log.Fatal(err)
	}

	defer db.Close()

	err = db.Ping()
	if err != nil {
		log.Fatal(err)
	}

	err = dbfunc.SeedUsers(db)
	if err != nil {
		log.Fatal(err)
	}

	users, err := dbfunc.GetAllUsers(db)
	if err != nil {
		log.Fatal(err)
	}

	for _, user := range users {
		fmt.Println(user.ID, user.Name, user.Birthday)
	}
}
```
