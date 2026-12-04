# Input and Output Streams

I/O stands for **Input/Output**.

It describes how a program receives information from somewhere and sends information somewhere else.

A **stream** is a flow of data between two places.

Think of it like water flowing through a pipe.

- Data enters the program through an input stream.
- Data leaves the program through an output stream.

# `sys`

Python exposes the 3 standard streams through the `sys` module.

```python
import sys

sys.stdin
sys.stdout
sys.stderr
```

## `readline()`, `write()`, `flush()`

`flush()` forces buffered output to be passed to its underlying destination.

- Without `flush()` `"Input: "` may not show up.

- `stdout.write()` does not add `\n` new lines automatically

- When you press `enter` that maybe read as a newline character

```python
import sys

sys.stdout.write("Input: ")
sys.stdout.flush()
entered = sys.stdin.readline()
sys.stdout.write(entered)
sys.stdout.write(entered.upper())

# Input: input
# input
# INPUT
```

```python
import sys

sys.stdout.write("first")
sys.stdout.write("second")

# firstsecond%
```


## Redirect

Notice `stderr`

```python
import sys

sys.stdout.write("Enter something > ")
sys.stdout.flush()
something = sys.stdin.readline()

sys.stdout.write(f"You entered: {something}")
sys.stderr.write("This is an error message")
```

Running it with: `python3 file.py`

```
Enter something > hello
You entered: hello
This is an error message%
```

Running it with: `python3 file.py > test.txt`

Terminal:

```bash
❯ python3 streams.py > test.txt
hello
This is an error message%
```

test.txt
```
Enter something > You entered: hello
```

# `TextIO`

`TextIO` represents a text stream — an object that allows you to read or write text.

```python
import sys
from typing import TextIO

stream: TextIO = sys.stdin
output: TextIO = sys.stdout

to_print = stream.readline()

output.write(to_print)

# ❯ python3 main.py
# I typed this
# I typed this
```

# `input()` vs `sys.stdin.readline()`

| Behaviour | `input()` | `sys.stdin.readline()` |
|---|---|---|
| Reads input | Yes | Yes |
| Returns | `str` | `str` |
| Removes trailing newline | Yes | No |
| Displays a prompt | Optional | No |
| Raises `EOFError` at EOF | Yes | Returns `""` |

# `isasatty()`

Checks whether a stream is connected to a terminal device.

```python
import sys

print(sys.stdin.isatty())
print(sys.stdout.isatty())
print(sys.stderr.isatty())
```

Run it directly in the terminal with `python3 file.py`:

```
True
True
True
```

Redirect stdout with `python3 file.py > output.txt`

```
True
False
True
```
