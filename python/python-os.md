# Todo

- [ ] shutil
- [ ] os
- platform
- [ ] subprocess
- [ ] sys
- [ ] os.fstat stuff

# `pathlib` – Paths and Navigation

## Quick reference

| Method / Attribute | Description                                    |
| ------------------ | ---------------------------------------------- |
| `Path.cwd()`       | Get current working directory                  |
| `Path.home()`      | Get current user's home directory              |
| `Path(__file__)`   | Get path to current Python file                |
| `Path.resolve()`   | Resolve path into an absolute, normalized path |
| `.exists()`        | Check if path exists                           |
| `.is_dir()`        | Check if path is a directory                   |
| `.is_file()`       | Check if path is a file                        |
| `.name`            | Get final path component                       |
| `.parent`          | Get immediate parent directory                 |
| `.parents`         | Get all parent directories                     |
| `.parts`           | Get all path components as a tuple             |
| `.suffix`          | Get file extension                             |
| `.stem`            | Get filename without extension                 |
| `.iterdir()`       | Iterate over immediate directory contents      |
| `.glob()`          | Find matching entries in immediate directory   |
| `.rglob()`         | Find matching entries recursively              |
| `.match()`         | Check whether path matches a pattern           |
| `.mkdir()`         | Create directory                               |
| `.rmdir()`         | Remove an empty directory                      |
| `.unlink()`        | Delete a file or symlink                       |
| `.rename()`        | Rename or move a file or directory             |
| `.touch()`         | Create an empty file                           |
| `.write_text()`    | Create or overwrite a text file                |
| `.write_bytes()`   | Create or overwrite a binary file              |

**Remember:** `pathlib` gives you `Path` objects rather than ordinary strings. This means you can combine paths, inspect their components, and navigate the filesystem using convenient methods without manually manipulating strings.

**Remember:** Prefer `pathlib` for everyday filesystem path operations. Use `os` and `shutil` when you need additional operating-system or filesystem functionality.

## Quick code snippets

**-- Basics --**

```python
from pathlib import Path

# Current working dir
# Absolute path - relative to where you execute the script from
cwd = Path.cwd()

# Home directory
home = Path.home()

# Create paths
config = home / ".config" / "nvim"

# Check if something exists
config.exists()
config.is_dir()
config.is_file()

# Get information about a path
config.name  # nvim
config.parent  # /Users/tamasm/.config
config.suffix  # File extension, e.g. .txt
config.stem  # Filename without extension

# List directory contents
for item in config.iterdir():
    if item.is_dir():
        print("Dir: ", item)
    else:
        print("File: ", item)

# Find files recursively
for item in config.rglob("*.lua"):
    print(item)
```

**-- Parent dirs --**

```python
from pathlib import Path

# Path to current file
print(__file__)

# Path obj to get the dir the file is in
file_path = Path(__file__).parent
print(file_path)

# Iterate over all parent dirs
# a special sequence that you can iterate over or index
file_parents = Path(__file__).parents

print("Index 0: ", file_parents[0])  # Same as .parent
print("Index 1: ", file_parents[1])
print("Index 2: ", file_parents[2])
print("Index -1: ", file_parents[-1])  # Root

for parent in file_parents:
    print(parent)
```

**-- Match dir/file name --**

```python
from pathlib import Path

# nvim config
conf = Path.home() / ".config" / "nvim"

# -- 1 --
# `.name` returns only the final component of the path
print(conf.name == "nvim")

# -- 2 --
# `.parts` returns a tuple of all components of the path
# ('/', 'Users', 'tamasm', '.config', 'nvim')
print(conf.parts)
print("tamasm" in conf.parts)

# -- 3 --
# Check if the path matches a pattern
# Useful for wildcard patterns.
print(conf.match("*/.config/*"))
print(conf.match("*/.config/hello"))

# -- 4 --
# Not recommended
print("config" in str(conf))

# -- 5 --
# File
init = conf / "init.lua"

print(init.parts)
print(init.exists())
```

**-- Create dirs --**

```python
from pathlib import Path

config_dir = Path.cwd() / "config"
config_dir_nested = config_dir / "nested"

# if not config_dir.exists():
#     config_dir.mkdir()

config_dir.mkdir(exist_ok=True, parents=True)
config_dir_nested.mkdir(exist_ok=True, parents=True)

```

**-- Create files --**

```python
from pathlib import Path

config_dir = Path(__file__).parent / "config"

# Create empty file
test_file = config_dir / "test.txt"
test_file.touch(exist_ok=True)

# Create and write to file
# Overwrites by default, unlink for demonstration purposes
test_file_2 = config_dir / "test2.txt"
if test_file_2.exists():
    test_file_2.unlink()
test_file_2.write_text("Test file", "utf-8")

# Create and write bytes to file
# Overwrites by default
test_file_3 = config_dir / "test3.txt"
test_file_3.write_bytes(bytes([84, 101, 115, 116, 32, 102, 105, 108, 101]))
```

## `Path.cwd()`

Returns the current working directory (CWD).

The current working directory is the directory from which the Python process is executed, not necessarily the directory where the Python script is stored.

```python
cwd = Path.cwd()

print(cwd)
```

## `Path.home()`

Returns the current user's home directory.

```python
home = Path.home()

print(home)
```

## Creating paths

Use the `/` operator to join path components.

```python
config = home / ".config" / "nvim"

print(config)
```

The `/` operator is overloaded by `Path` to join paths correctly. It does not perform ordinary division.

### Checking if a path exists

```python
config.exists()   # Does the path exist?
config.is_dir()   # Is it a directory?
config.is_file()  # Is it a file?
```

These methods return Boolean values (`True` or `False`).

### Getting information about a path

```python
config.name    # nvim
config.parent  # /Users/tamasm/.config
config.suffix  # File extension, e.g. .txt
config.stem    # Filename without extension
```

| Attribute  | Description                       | Example                  |
| ---------- | --------------------------------- | ------------------------ |
| `.name`    | Final component of the path       | `config.txt`             |
| `.parent`  | Immediate parent directory        | `/home/user`             |
| `.parents` | All parent directories            | Sequence of parent paths |
| `.suffix`  | File extension, including the dot | `.txt`                   |
| `.stem`    | Filename without extension        | `config`                 |
| `.parts`   | Path components as a tuple        | `('/', 'home', 'user')`  |

Note: `.suffix` and `.stem` refer to the final filename, not the directory name. For example, `Path("archive.tar.gz").suffix` returns `.gz`, while `.stem` returns `archive.tar`.

## `Path.iterdir()`

Returns an iterator over the immediate contents of a directory.

```python
for item in config.iterdir():
    if item.is_dir():
        print("Dir: ", item)
    else:
        print("File: ", item)
```

Example directory:

```text
nvim/
├── init.lua
├── lazy-lock.json
├── lua/
│   ├── config/
│   └── plugins/
└── snippets/
```

Example output:

```text
File: /Users/tamasm/.config/nvim/init.lua
File: /Users/tamasm/.config/nvim/lazy-lock.json
Dir: /Users/tamasm/.config/nvim/lua
Dir: /Users/tamasm/.config/nvim/snippets
```

**Important:**

- `.iterdir()` only returns immediate contents.
- It does not enter subdirectories recursively.
- Each `item` is itself a `Path` object, so you can use methods like `.name`, `.suffix`, `.is_dir()`, and `.is_file()` on it.

## `Path.rglob()`

Finds matching files and directories recursively, including inside subdirectories.

```python
for item in config.rglob("*.lua"):
    print(item)
```

This finds all `.lua` files inside the `nvim` directory and its subdirectories.

Common patterns:

| Pattern     | Meaning                      |
| ----------- | ---------------------------- |
| `"*.lua"`   | All Lua files                |
| `"*.py"`    | All Python files             |
| `"*.conf"`  | All `.conf` files            |
| `"config*"` | Names starting with `config` |
| `"*"`       | All entries                  |

Use `.glob()` instead of `.rglob()` when you only want to search the immediate directory.

---

## Working with the current Python file

### `__file__`

`__file__` is a special variable containing the path used to locate the current Python module.

It allows you to work with the directory where the script is located, regardless of the current working directory.

### Getting the current file's path

```python
print(__file__)
```

### `Path.parent`

Convert `__file__` into a `Path` object and use `.parent`.

```python
from pathlib import Path

file_path = Path(__file__).parent

print(file_path)
```

**Important distinction:**

- `Path.cwd()` returns the directory from which the Python process was launched.
- `Path(__file__).parent` returns the directory containing the current script.

### `Path.resolve()`

Get an absolute, normalized path

```python
file_path = Path(__file__).resolve().parent
```

Note: `__file__` is generally available when executing a Python file as a script or importing a module. It is usually not defined in interactive Python sessions or notebooks.

### `Path.parents`

`.parents` returns a special sequence containing all parent directories, starting with the immediate parent.

```python
from pathlib import Path

file_parents = Path(__file__).parents

print("Index 0: ", file_parents[0])  # Same as .parent
print("Index 1: ", file_parents[1])
print("Index 2: ", file_parents[2])
print("Index -1: ", file_parents[-1])

# Iterate over all parent directories
for parent in file_parents:
    print(parent)
```

For example, suppose `__file__` is:

```text
/Users/tamasm/projects/python/scripts/main.py
```

Output:

```text
Index 0: /Users/tamasm/projects/python/scripts
Index 1: /Users/tamasm/projects/python
Index 2: /Users/tamasm/projects
Index -1: /

/Users/tamasm/projects/python/scripts
/Users/tamasm/projects/python
/Users/tamasm/projects
/Users/tamasm
/Users
/
```

**Remember:**

- `.parent` returns one parent directory.
- `.parents` returns all parent directories.
- `.parents[0]` is equivalent to `.parent`.
- `.parents[1]` is two levels up.
- `.parents[-1]` is the filesystem root for an absolute path with parent directories.

`.parents` uses zero-based indexing, just like lists and tuples.

---

## Checking whether a path contains a name

There are several ways to check whether a path contains a particular name. The method you choose depends on what you want to check.

```python
from pathlib import Path

# Neovim configuration
conf = Path.home() / ".config" / "nvim"
```

### `.name` – Check the final path component

`.name` returns only the final component of the path.

```python
print(conf.name == "nvim")
```

Output:

```text
True
```

This checks whether the final directory or filename is exactly `"nvim"`.

### `.parts` – Check all path components

`.parts` returns a tuple containing all components of the path.

```python
print(conf.parts)
```

Output:

```python
('/', 'Users', 'tamasm', '.config', 'nvim')
```

You can use the `in` operator to check whether an exact component exists.

```python
print("tamasm" in conf.parts)
print(".config" in conf.parts)
print("hello" in conf.parts)
```

Output:

```text
True
True
False
```

This is useful when you want to check whether a particular directory or filename exists anywhere in the path.

### `.match()` – Check whether a path matches a pattern

Useful for wildcard pattern matching.

```python
print(conf.match("*/.config/*"))
print(conf.match("*/.config/hello"))
```

Output:

```text
True
False
```

Common wildcards:

| Wildcard | Meaning                                      |
| -------- | -------------------------------------------- |
| `*`      | Matches any number of characters             |
| `?`      | Matches exactly one character                |
| `[abc]`  | Matches one character from the specified set |

**Important:** `.match()` matches the path against a pattern, starting from the right-hand end of the path. It is not a general substring search.

### `str()` – Check for a substring (less recommended)

You can convert the entire path into a string and use `in`.

```python
print("config" in str(conf))
```

Output:

```text
True
```

However, this checks for a substring anywhere in the path, not an exact path component.

For example, it could also match a directory named `"configuration"`.

Prefer `.parts` when you want to check for an exact directory or filename component.

## `Path.mkdir()`

Creates a new directory.

```python
folder.mkdir()
```

**Useful arguments:**

| Argument        | Description                                            |
| --------------- | ------------------------------------------------------ |
| `parents=True`  | Creates missing parent directories                     |
| `exist_ok=True` | Doesn't raise an error if the directory already exists |

```python
# Create nested directories
path = home / "projects" / "python" / "scripts"
path.mkdir(parents=True, exist_ok=True)
```

Without `parents=True`, the operation fails if parent directories don't exist.

Without `exist_ok=True`, Python raises `FileExistsError` if the directory already exists.

## `Path.rmdir()`

Removes an **empty directory**.

```python
folder.rmdir()
```

- Only works on empty directories.
- Raises `OSError` if the directory contains files or other directories.
- Does not recursively delete directory contents.

## `Path.unlink()`

Deletes a file.

```python
file.unlink()
```

Equivalent to `rm` in Linux.

**Useful argument:**

`missing_ok=True` prevents an error if the file doesn't exist.

```python
file.unlink(missing_ok=True)
```

- Default: `missing_ok=False`.
- Intended for deleting files and symlinks, not directories.

## `Path.glob()`

Finds files and directories matching a specified pattern.

```python
for item in folder.glob("*.txt"):
    print(item)
```

Searches only the immediate directory, not its subdirectories.

**Common patterns:**

| Pattern       | Meaning                           |
| ------------- | --------------------------------- |
| `"*.txt"`     | All `.txt` files                  |
| `"*.py"`      | All Python files                  |
| `"config*"`   | Names starting with `config`      |
| `"*.conf"`    | All `.conf` files                 |
| `"file?.txt"` | `?` matches exactly one character |
| `"*"`         | All immediate entries             |

**Find directories:**

```python
for item in folder.glob("*"):
    if item.is_dir():
        print(item)
```

## `Path.rename()`

Renames a file or directory.

**Rename a file:**

```python
file.rename(folder / "new_name.txt")
```

**Rename a directory:**

```python
folder.rename(home / "new-folder")
```

**Move a file:**

```python
file.rename(home / "Documents" / "example.txt")
```

Can rename or move files and directories.

**Important:** Behavior when the destination already exists can differ between operating systems. It can also fail when moving across filesystems. For general-purpose moving and copying, consider `shutil.move()` and `shutil.copy()`.

## `Path.resolve()`

Converts a path into an absolute, normalized path.

```python
path = Path("./scripts/../config/settings.txt")

print(path.resolve())
```

Example output:

```text
/home/tamas/config/settings.txt
```

Resolves:

- Relative paths into absolute paths.
- `.` (current directory).
- `..` (parent directory).
- Symbolic links by default.

**Useful argument: `strict`**

```python
path.resolve(strict=True)
```

| Value          | Description                                            |
| -------------- | ------------------------------------------------------ |
| `strict=False` | Default. Doesn't require the target to exist           |
| `strict=True`  | Raises `FileNotFoundError` if the target doesn't exist |

**Example:**

```python
path = Path("../Documents/file.txt")

print(path.is_absolute())  # False

absolute = path.resolve()

print(absolute)
print(absolute.is_absolute())  # True
```

## `Path.touch()`

Creates an empty file at the specified path.

```python
from pathlib import Path

file = Path.home() / "python-test" / "example.txt"

file.touch()
```

Creates:

```text
python-test/
└── example.txt
```

**Useful argument: `exist_ok`**

```python
file.touch(exist_ok=True)
```

| Value            | Behaviour                                                   |
| ---------------- | ----------------------------------------------------------- |
| `exist_ok=True`  | Doesn't raise an error if the file already exists (default) |
| `exist_ok=False` | Raises `FileExistsError` if the file already exists         |

**Important:**

- The parent directory must already exist.
- `.touch()` creates an empty file if it doesn't exist.
- If the file already exists, `.touch()` updates its modification time by default.

## `Path.write_text()`

Creates a file and writes text into it.

```python
file = Path.home() / "python-test" / "example.txt"

file.write_text("Hello, world!")
```

Contents of `example.txt`:

```text
Hello, world!
```

**Important:**

- Creates the file if it doesn't exist.
- Overwrites the entire contents if the file already exists.
- The parent directory must already exist.
- Returns the number of characters written.

**Specify encoding:**

```python
file.write_text("Hello, world!", encoding="utf-8")
```

Using `encoding="utf-8"` is recommended when working with text files.

## `Path.write_bytes()`

Similar to `.write_text()`, but writes bytes instead of text.

```python
file = Path.home() / "python-test" / "example.bin"

file.write_bytes(b"Hello, world!")
```

**Important:**

- Creates the file if it doesn't exist.
- Overwrites existing contents.
- The parent directory must already exist.
- Requires a `bytes` object, usually written with the `b` prefix.
- Returns the number of bytes written.

## `pathlib` vs `os.path`

### Comparison

| `pathlib`        | `os.path`                 | Description                                                      |
| ---------------- | ------------------------- | ---------------------------------------------------------------- |
| `Path()`         | —                         | Create a `Path` object                                           |
| `Path.cwd()`     | `os.getcwd()`             | Get current working directory                                    |
| `Path.home()`    | `os.path.expanduser("~")` | Get home directory                                               |
| `/` operator     | `os.path.join()`          | Join path components                                             |
| `.exists()`      | `os.path.exists()`        | Check if path exists                                             |
| `.is_file()`     | `os.path.isfile()`        | Check if path is a file                                          |
| `.is_dir()`      | `os.path.isdir()`         | Check if path is a directory                                     |
| `.name`          | `os.path.basename()`      | Get final path component                                         |
| `.parent`        | `os.path.dirname()`       | Get parent directory                                             |
| `.suffix`        | `os.path.splitext()`      | Get file extension (with `os.path`, returns a tuple)             |
| `.stem`          | `os.path.splitext()`      | Get filename without extension (with `os.path`, returns a tuple) |
| `.resolve()`     | `os.path.realpath()`      | Resolve absolute path and symbolic links                         |
| `.relative_to()` | `os.path.relpath()`       | Get relative path (different behaviour)                          |

### Getting a File Path with `os`

| Function                 | Description                                                 |
| ------------------------ | ----------------------------------------------------------- |
| `os.path.abspath(file)`  | Get the absolute path of a file                             |
| `os.path.realpath(file)` | Get the absolute path, resolving symbolic links             |
| `os.path.basename(file)` | Get the filename (including extension)                      |
| `os.path.dirname(file)`  | Get the directory containing the file                       |
| `os.path.exists(file)`   | Check if the file or path exists                            |
| `os.path.isfile(file)`   | Check if the path is a file                                 |
| `os.path.getsize(file)`  | Get file size in bytes                                      |
| `os.path.getmtime(file)` | Get last modification time (Unix timestamp)                 |
| `os.path.getctime(file)` | Get creation time on Windows / metadata change time on Unix |
| `os.path.splitext(file)` | Split filename into name and extension                      |

### Key differences

| `pathlib`                                            | `os.path`                    |
| ---------------------------------------------------- | ---------------------------- |
| Object-oriented                                      | Function-based               |
| Works with `Path` objects                            | Primarily works with strings |
| Uses `/` to join paths                               | Uses `os.path.join()`        |
| Combines path manipulation and filesystem operations | Focuses on path manipulation |
| Generally more readable                              | Common in older Python code  |

**-- Example: Joining paths --**

```python
from pathlib import Path
import os

# pathlib
config = Path.home() / ".config" / "nvim"

# os.path
home = os.path.expanduser("~")
config = os.path.join(home, ".config", "nvim")
```

**Remember:** `pathlib` works with `Path` objects, while `os.path` primarily works with strings.

# File Handling

## `open()` and `close`

Python uses the built-in `open()` function to open files.

The `open()` function returns a **file object**. This object gives you methods to read, write, and interact with the file.

When you open a file, Python allocates resources to work with it.

You should close the file when you're finished.

**-- CHANGE --**
VVVVVVVVVVVVVVV
Why close files?

- Releases system resources.
- Ensures buffered data is flushed when writing.
- Prevents leaving unnecessary open file handles.

```python
file = open("example.txt", "r")

content = file.read()

file.close()
```

## File modes

| Mode   | Description                                       |
| ------ | ------------------------------------------------- |
| `"r"`  | Read (default). File must exist.                  |
| `"w"`  | Write. Creates file or overwrites existing file.  |
| `"a"`  | Append. Creates file or adds content to the end.  |
| `"x"`  | Exclusive creation. Fails if file already exists. |
| `"b"`  | Binary mode. Used with another mode.              |
| `"t"`  | Text mode (default).                              |
| `"r+"` | Read and write. File must exist.                  |
| `"w+"` | Read and write. Overwrites existing file.         |
| `"a+"` | Read and append. Creates file if missing.         |

## `with open()` Context managers

This is the recommended way to open files in Python.

```python
with open("example.txt", "r") as file:
    content = file.read()
    print(content)
```

1. Python opens the file.
2. The file object is assigned to file.
3. Your code inside the block executes.
4. Python automatically closes the file when the block exits.

**Even if an exception occurs, Python still closes the file.**

You don't need to call `file.close()` manually.

## Reading files

### Example file

`example.txt`

```
Hello, Python!
Learning file handling.
This is the third line.
```

### `read()` - Read the entire file

`read()` reads the entire file and returns its contents as a string `str`.

```python
from pathlib import Path

file_name = "example.txt"

path_lib = Path(__file__).parent / file_name

with open(path_lib, "r") as file:
    content = file.read()

print(content)
```

Specify how many characters to read:

> [!IMPORTANT]
> Reading moves the file pointer forward. If you call `read()` again, it continues from the current position.

```python
with open(path_lib, "r") as file:
    print(file.read(5))
    print(file.read(5))

# Hello
# , Pyt
```

#### `seek()`

You can reset the position using `seek()`

```python
with open(path_lib, "r") as file:
    print(file.read(5))
    print(file.read(5))
    file.seek(0)
    print(file.read(5))

# Hello
# , Pyt
# Hello
```

### `readline()` - Read one line

```python
with open(path_lib, "r") as file:
    print(file.readline())
    print(file.readline())
    file.seek(0)
    print(file.readline())

# Hello, Python!
#
# Learning file handling.
#
# Hello, Python!
```

### `readlines()` - Read all lines into a list

```python
with open(path_lib, "r") as file:
    lines = file.readlines()

print(lines)
# ['Hello, Python!\n', 'Learning file handling.\n', 'This is the third line.\n']
```

### File iteration

`readlines()` loads all remaining lines into memory at once.

For small files, that's perfectly fine.

For very large files, it can consume a lot of memory.

That's why iterating directly over a file is generally preferable for large files.

```python
with open(path_lib, "r") as file:
    for ln_num, line in enumerate(file, start=1):
        line_stripped = line.rstrip()
        print(ln_num, line_stripped, sep="\t")

# 1       Hello, Python!
# 2       Learning file handling.
# 3       This is the third line.
```

## Writing to files

### `write()`

```python
from pathlib import Path

file_name = "write.txt"

path_lib = Path(__file__).parent / file_name

with open(path_lib, "w") as file:
    file.write("First line\n")
    file.write("Second Line")
    file.seek(0)
    file.write("Change")

# Changeline
# Second Line
```

### writelines() - Write multiple strings

```python
lines = ["First line\n", "Second line\n", "Third line\n"]

with open(path_lib, "w") as file:
    file.writelines(lines)

# First line
# Second line
# Third line
```

### Append mode

```python
lines = ["Fourth line\n", "Fifth line\n"]

with open(path_lib, "a") as file:
    file.writelines(lines)

# BEFORE:
# First line
# Second line
# Third line

# AFTER:
# First line
# Second line
# Third line
# Fourth line
# Fifth line
```

> [!IMPORTANT]
> append mode writes at the end even if you move the file position using `seek()`.

## File pointers - `tell()` and `seek()`

When Python reads or writes a file, it maintains a position within that file.

This is commonly called the **file pointer** or file position.

### `tell()`

`tell()` returns the current file position.

```python
with open(path_lib, "r") as file:
    print(file.tell())
    file.read(5)
    print(file.tell())
    print(type(file.tell()))
# 0
# 5
# <class 'int'>
```

### `seek()`

`seek()` moves the file pointer.

```python
with open(path_lib, "r") as file:
    file.seek(5)
    print(file.read(5))

# , Pyt
```

#### Arguments

| Argument | Description                      |
| -------- | -------------------------------- |
| `offset` | Number of bytes to move          |
| `whence` | Reference position to start from |

`whence` accepts three values:

| Value | Meaning                         |
| ----- | ------------------------------- |
| `0`   | Beginning of the file (default) |
| `1`   | Current position                |
| `2`   | End of the file                 |

```python
# Notice binary mode
with open(path_lib, "rb") as file:
    file.seek(-12, 2)
    print(file.readline())
```

### `truncate()`

`truncate()` removes content beyond a specified size.

If no size is provided, `truncate()` uses the current file position.

```python
with open(path_lib, "r+") as file:
    file.seek(10)
    file.truncate()

# BEFORE
# First line
# Second line
# Third line
# Fourth line
# Fifth line

# AFTER
# First line
```

```python
with open(path_lib, "r+") as file:
    file.truncate(10)

# BEFORE
# First line
# Second line
# Third line
# Fourth line
# Fifth line

# AFTER
# First line
```

## File Object Attributes and Methods

### `name`, `mode`, `closed`

```python
with open(path_lib, "r") as file:
    print(file.name)  # /abs/path/to/example.txt
    print(file.mode)  # r
    print(file.closed)  # False

print(file.closed)  # True
```

### File object methods

| Method            | Description                               |
| ----------------- | ----------------------------------------- |
| `file.close()`    | Closes the file                           |
| `file.readable()` | Checks if reading is supported            |
| `file.writable()` | Checks if writing is supported            |
| `file.seekable()` | Checks if seeking is supported            |
| `file.flush()`    | Flushes the write buffer                  |
| `file.fileno()`   | Returns the underlying OS file descriptor |
| `file.truncate()` | Resizes the file                          |
| `file.tell()`     | Returns current file position             |
| `file.seek()`     | Changes file position                     |

#### `readable()`, `writeable()`, `seekable()`

```python
with open(path_lib, "r") as file:
    print(file.readable())  # True
    print(file.writable())  # False
    print(file.seekable())  # True
```

#### `fileno()`

`fileno()` gets the OS file descriptor.

`os.fstat()` retrieves metadata about the opened file.

```python
with open(path_lib, "r") as file:
    file_desc = file.fileno()
    metadata = os.fstat(file_desc)

print(file_desc)  # 3
print(metadata)
# os.stat_result(st_mode=33188, st_ino=14969334, st_dev=16777229, st_nlink=1, st_uid=501, st_gid=20, st_size=63, st_atime=1796178102, st_mtime=1796178101, st_ctime=1796178101)
```

## Buffering and `flush()`

### `flush()`

Buffering means temporarily storing data in memory before passing it to its destination.

When writing to files, Python can collect multiple small writes in a buffer and send them together.

`flush()` pushes pending data from Python's I/O buffer to the underlying operating system.

**Important**: `flush()` doesn't guarantee that data has physically reached the storage device. The OS may still cache it.

```python
import os

with open("example.txt", "w", encoding="utf-8") as file:
    file.write("Important data")

    file.flush()
    os.fsync(file.fileno())
```

| Operation    | What happens                                |
| ------------ | ------------------------------------------- |
| `write()`    | Writes data to the file object's I/O stream |
| `flush()`    | Pushes Python-buffered data to the OS       |
| `os.fsync()` | Requests synchronization with storage       |

### `os.fsync()`

`fsync()` requests that the OS synchronize the file's data and required metadata with storage.

`fsync` stands for **file synchronization**.

## Using `pathlib` with `open()`

Methods such as `Path.read_text()`, `Path.write_text()`, `Path.read_bytes()`, and `Path.write_bytes()` handle opening and closing the file internally.

### `Path.open()`

```python
from pathlib import Path

file_name = "example.txt"

path = Path(__file__).parent / file_name

with path.open("r", encoding="utf-8") as file:
    content = file.read()

print(content)
# Hello, Python!
# Learning file handling.
# This is the third line.
```

### `read_text()`

Read an entire text file

```python
from pathlib import Path

file_name = "example.txt"

path = Path(__file__).parent / file_name

content = path.read_text(encoding="utf-8")

print(content)
```

### `write_text()`

Write text to a file

This creates the file if it doesn't exist or overwrites it if it does.

```python
file_name = "write.txt"

path = Path(__file__).parent / file_name

path.write_text("Using Path.write_text to write this", encoding="utf-8")
```

### Binary shortcuts

`pathlib` also supports binary operations.

#### `read_bytes()`

```python
# This returns a `bytes` object.
data = path.read_bytes()

for byte in data:
    print(format(byte, "02X"), end=" ")
# 55 73 69 6E 67 20 50 ...

print("")

for byte in data:
    print(format(byte - 1, "02X"), end=" ")

# 54 72 68 6D 66 1F 4F ...
```

#### `write_bytes()`

```python
from pathlib import Path

file_name = "write.txt"

path = Path(__file__).parent / file_name
backup_file = Path(__file__).parent / f"{file_name}.bak"

# Read data from write.txt
data = path.read_bytes()
# Create backup - write.txt.bak
backup_file.write_bytes(data)

# Change bytes
data_changed = bytearray()
for byte in data:
    byte -= 1
    data_changed.append(byte)

# Write to write.txt
path.write_bytes(data_changed)

# write.txt
# Gdkkneqnlvqhsd-sws

# write.txt.bak
# Hello from write.txt
```

## File errors and exception handling

```python
from pathlib import Path

file_name = "write.txt"

path = Path(__file__).parent / file_name

try:
    with open(path, "r") as file:
        content = file.read()
except FileNotFoundError as error:
    print(f"File not found: {error.filename}")

except PermissionError:
    print("Permission denied.")
```

```python
file_name = "missing.txt"

path = Path(__file__).parent / file_name

if not path.exists():
    raise FileNotFoundError("The requested file does not exist.")
```

| Exception            | Description                                         | Example situation                             |
| -------------------- | --------------------------------------------------- | --------------------------------------------- |
| `FileNotFoundError`  | File or directory doesn't exist                     | Opening a missing file                        |
| `PermissionError`    | Insufficient permissions                            | Reading a protected file                      |
| `IsADirectoryError`  | Expected a file, got a directory                    | Opening a directory as a file                 |
| `NotADirectoryError` | Expected a directory, got a file                    | Accessing a file as a directory               |
| `FileExistsError`    | File already exists                                 | Creating a file using `"x"` mode              |
| `OSError`            | General operating-system error                      | Disk or filesystem problems                   |
| `UnicodeDecodeError` | Bytes cannot be decoded using the selected encoding | Reading invalid UTF-8 data                    |
| `UnicodeEncodeError` | Text cannot be encoded using the selected encoding  | Encoding unsupported characters               |
| `ValueError`         | Invalid operation or object state                   | Performing an operation on a closed file      |
| `TypeError`          | Incorrect data type                                 | Passing an integer where a string is expected |
| `IsADirectoryError`  | Attempting a file operation on a directory          | Writing to a directory path                   |

# `sys`

## `sys.platform`

`sys.platform` - tells you which operating system platform your Python interpreter is running on.

- Returns a string.

| OS | sys.platform |
|---|---|
| Linux | "linux" |
| Windows | "win32" |
| macOS | "darwin" |

```python
import sys

print(sys.platform)
```

## `sys.argv`

`sys.argv` is a list containing the command-line arguments passed to your Python script.

- `sys.argv[0]` is the script name.
- `sys.argv[1]` is the first argument.
- `sys.argv[2]` is the second argument.

Run: `python3 file.py first second third`

```
['file.py', 'first', 'second', 'third']
```

## `sys.exit()`

`sys.exit()` tells Python to terminate the current program.

You can also provide an exit code. Check it with `echo $?`

`$?` contains the exit status of the most recently executed command.

```python
import sys

command_line_args = sys.argv

if len(command_line_args) < 2:
    sys.exit(1)

print(command_line_args)
```

# `subprocess`

The `subprocess` module allows Python to start and interact with other programs and processes.

## `subprocess.run()`

| Argument | Purpose |
|---|---|
| args | Command and arguments to execute |
| check | Raise an exception if the process fails |
| capture_output | Capture stdout and stderr |
| text | Return captured output as strings |
| cwd | Set the working directory |
| env | Set environment variables for the child process |
| timeout | Maximum time allowed for execution |
| shell | Execute through a system shell |
| input | Provide input to the subprocess |

Executes a command and waits for it to finish.

```python
import sys
import subprocess

if sys.platform in ("darwin", "linux"):
    subprocess.run(["ls", "-lh"])
else:
    print("No windows support")
```

### `check=bool`

It controls what happens when the executed program returns a non-zero exit code.

```python
# If the command fails, Python doesn't automatically raise an exception.
subprocess.run(["some-command"], check=False)

# Raises a CalledProcessError if the command returns a non-zero exit status.
subprocess.run(["some-command"], check=True)
```

## `CompletedProcess`

`subprocess.run()` returns an object called `CompletedProcess`.

| Attribute / Argument | Meaning |
|---|---|
| `args` | Command and arguments used |
| `returncode` | Process exit status |
| `stdout` | Captured standard output, if requested |
| `stderr` | Captured standard error, if requested |

Without `text=True`, captured output is returned as `bytes`.

```python
import sys
import subprocess

if sys.platform in ("darwin", "linux"):
    result = subprocess.run(["ls", "-lh"], capture_output=True, text=True)
    subprocess.run(["clear"])
    print(type(result))
    print(result.args)
    print(result.returncode)
    print(result.stdout)
    print(result.stderr)
else:
    print("No windows support")
```

# `time`

The time module provides functions for working with time.

## `sleep()`

It pauses the execution of the current thread for a specified number of seconds.

```python
import time

print("Waiting 3 seconds")
time.sleep(3)
print("Done")
```

```python
for num in range(1, 6):
    print(num)
    time.sleep(0.5)
```

## `perf_counter()` - Measuring performance

```python
import time

start = time.perf_counter()

time.sleep(2)

end = time.perf_counter()

elapsed = end - start

print("END:", end, sep=" ")
print("START:", start, sep=" ")
print("ELAPSED:", elapsed, sep=" ")
print(f"EXECUTED IN: {elapsed:.2f} seconds")
```

```python
import time

start = time.perf_counter()

arr = []

for i in range(100_000_000):
    arr.append(i)

end = time.perf_counter()

elapsed = end - start

print(f"EXECUTED IN: {elapsed:.2f} seconds")
```
