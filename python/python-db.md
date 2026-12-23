# SQLite

## Basics

### Connect to a database

```python
import sqlite3

conn = sqlite3.connect("database.db")
```

- `sqlite3.connect()` opens a connection to SQLite.
- If `database.db` doesn't exist, SQLite creates it.
- `conn` represents our connection to the database.

### Create a table

```python
conn.execute("""
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY,
        name TEXT NOT NULL,
        birthday TEXT NOT NULL
    )
""")

conn.commit()
conn.close()
```

`execute()` sends an SQL statement to the database and executes it.

**Important**: Executing a statement does not necessarily mean the change is permanently committed.

`commit()` confirms the transaction, making its changes permanent.

A **transaction** is a group of database operations treated as one unit.

`close()` closes the connection.

**Important**: `close()` is not the same as `commit()`. Closing a connection does not mean you have explicitly committed your changes.

### `commit()` and `rollback()`

Imagine inserting two users:

```python
conn.execute(
    "INSERT INTO users (name, birthday) VALUES (?, ?)",
    ("Tamas", "2001-08-08")
)

conn.execute(
    "INSERT INTO users (name, birthday) VALUES (?, ?)",
    ("Alice", "1998-05-12")
)

conn.commit()
```

Both `INSERT` statements execute, and then `commit()` confirms the transaction containing those changes.

If something goes wrong before committing, you can use:

```python
conn.rollback()
```

This undoes the uncommitted changes in the transaction.

## Error handling without context management

```python
import sqlite3

conn = sqlite3.connect("database.db")

try:
    # Execute database operations
    conn.execute(
        """
        INSERT INTO users (name, birthday)
        VALUES (?, ?)
        """,
        ("Tamas", "2001-08-08")
    )

    # Commit transaction
    conn.commit()

except sqlite3.Error as e:
    # Handle database errors
    print(f"Database error: {e}")

    # Undo uncommitted changes
    conn.rollback()

finally:
    # Always close the connection
    conn.close()
```

## Context management

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect("database.db")) as conn:
    with conn:
        conn.execute(
            "INSERT INTO users (name, birthday) VALUES (?, ?)",
            ("Tamas", "2001-08-08")
        )
```

`closing()` comes from Python's `contextlib` module.

It ensures that `conn.close()` is called when execution leaves the `with` block, including when an exception occurs.

This part:

```python
with conn:
    conn.execute(
        "INSERT INTO users (name, birthday) VALUES (?, ?)",
        ("Tamas", "2001-08-08")
    )
```

This is SQLite's connection context manager.

It handles the transaction:

- If everything succeeds, it commits.
- If an exception occurs, it rolls back.

## Complete Example

Users table:

`id`, `name`, `birthday`

### Creating the table

`users_table.py`

```python
import sqlite3


def create_users_table(conn: sqlite3.Connection) -> None:
    conn.execute("""
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY,
            name TEXT NOT NULL,
            birthday TEXT NOT NULL
        )
    """)
```

`main.py`

```python
import sqlite3
from create_tables.users_table import create_users_table


conn = sqlite3.connect("database.db")

try:
    create_users_table(conn)
    conn.commit()
except sqlite3.Error as e:
    conn.rollback()
    print(f"Database error: {e}")
finally:
    conn.close()
```

Check:

```bash
sqlite3 database.db ".schema users"
```

### Inserting users

`insert_user.py`

```python
import sqlite3


def insert_user(conn: sqlite3.Connection, name: str, birthday: str) -> None:
    conn.execute(
        """
        INSERT INTO users (name, birthday)
        VALUES (?, ?)
        """,
        (name, birthday),
    )
```

`main.py`

```python
import sqlite3
from insert_users.insert_user import insert_user


conn = sqlite3.connect("database.db")

try:
    insert_user(conn, "Tamas", "2001-08-08")
    conn.commit()
except sqlite3.Error as e:
    conn.rollback()
    print(f"Database error: {e}")
finally:
    conn.close()
```

Check:

```bash
sqlite3 database.db "SELECT * FROM users"
```

### Get all users

`get_all_users.py`

```python
import sqlite3


def get_all_users(conn: sqlite3.Connection) -> list:
    cursor_obj = conn.execute("SELECT * FROM users")
    users = cursor_obj.fetchall()
    return users
```

`conn.execute()` returns a `sqlite3.Cursor` object.

`.fetchall()` retrieves the actual rows.

`main.py`

```python
import sqlite3
import sys
from get_users.get_all_users import get_all_users

conn = sqlite3.connect("database.db")

try:
    users = get_all_users(conn)
except sqlite3.Error as e:
    print(f"Database error: {e}")
    sys.exit(1)
finally:
    conn.close()

if users:
    for user in users:
        print(user)
else:
    print("No users")
```

### Get user by id

`get_user_by_id.py`

```python
import sqlite3


def get_user_by_id(conn: sqlite3.Connection, id: int) -> tuple | None:
    cursor = conn.execute(
        """
        SELECT * FROM users
        WHERE id = ?
        """,
        (id,),
    )

    return cursor.fetchone()
```

`main.py`

```python
import sqlite3
from contextlib import closing
from get_users.get_user_by_id import get_user_by_id

with closing(sqlite3.connect("database.db")) as conn, conn:
    user_id = 2
    user = get_user_by_id(conn, user_id)
    if user:
        print(user)
    else:
        print(f"No user with id: {user_id}")
```

Functionally, this is equivalent to a nested version.

Same as:

```python
with closing(sqlite3.connect("database.db")) as conn:
    with conn:
        user_id = 1
        user1 = get_user_by_id(conn, user_id)
```

### Seed

`seed.py`

```python
from typing import TypedDict
from datetime import date


class UserInsert(TypedDict):
    name: str
    birthday: date


users: list[UserInsert] = [
    {"name": "Anna", "birthday": date(2001, 7, 9)},
    {"name": "Muci", "birthday": date(2016, 4, 12)},
    {"name": "Ocsi", "birthday": date(2017, 8, 9)},
    {"name": "Panda", "birthday": date(2005, 1, 22)},
]
```

`main.py`

```python
import sqlite3
from contextlib import closing
from insert_users.insert_user import insert_user
from seed import users

with closing(sqlite3.connect("database.db")) as conn, conn:
    for user in users:
        insert_user(conn, user["name"], user["birthday"].isoformat())
```

The `with conn` part manages the transaction:

- **All inserts succeed**: SQLite commits the transaction when the block finishes.
- **One insert raises an exception**: SQLite rolls back the transaction. None of the inserts in that transaction are committed.

# SQLAlchemy Core
