# Intro

Go provides a standard library package called `os`.

Its purpose is to interact with the operating system.

You can think of it as Go's interface to things such as:
- Files
- Directories
- Environment variables
- Processes
- Command-line arguments
- Standard input/output

```go
import "os"
```

The `os` package provides functions and types for interacting with the OS.

One particularly important type is:

```go
os.File
```

## `os.File`

`os.File` is a Go type representing an open file.

```go
file, err := os.Open("notes.txt")
```

What happens here?

1. Go asks the operating system to open `notes.txt`.
2. The operating system gives Go access to the file.
3. Go creates an `*os.File` value representing that open file.
4. You can now read from or interact with the file.

**Important: Opening is not reading**

It does NOT automatically read its contents. You have to explicitly read the data.

## Closing files

When you open a file, you're using an operating-system resource.

You should close it when you're finished.

Go commonly uses `defer` for this:

```go
file, err := os.Open("notes.txt")

if err != nil {
    return
}

defer file.Close()
```

What does `defer` do?

It schedules a function call to execute when the surrounding function returns.

So:

```go
defer file.Close()
```

means:

Close this file when the current function finishes.

This is particularly useful because you don't have to remember to close the file at every possible exit point.

Common pattern:

```go
file, err := os.Open("notes.txt")
if err != nil {
    return err
}
defer file.Close()
```

## File descriptors and file handles

When you open a file:

```go
file, err := os.Open("notes.txt")
```

Go doesn't directly manage the physical file on your disk.

Instead, Go asks the operating system to open it.

On Linux, the operating system gives the **process** a **file descriptor**.

A file descriptor (FD) is simply an integer identifying an open resource.

For example, a process might have:

| File descriptor | Meaning |
|-----|-----|
| 0 | Standard input (stdin) |
| 1 | Standard output (stdout) |
| 2	| Standard error (stderr) |
| 3	| An opened file |
| 4	| Another opened file |

**File descriptor vs file handle**

- **File descriptor**: Typically an integer used by Unix-like operating systems.
- **File handle**: A more general term for a reference to an open resource.

In Go, `*os.File` is the abstraction you normally work with. You generally don't need to manipulate the underlying file descriptor yourself.

# Paths

## Current Working Directory

`os.Getwd()` - absolute path of the cwd, string

```go
cwd, err := os.Getwd()
if err != nil {
    return
}
fmt.Printf("%v\t%T\n", cwd, cwd)
// /absolute/path/cwd	string
```

## Change the working dir

```go
err := os.Chdir("/Users/tamasm/code/language-testing")
if err != nil {
    return
}
```

## `path/filepath` package

`path/filepath` Its purpose is to manipulate filesystem paths.

**Useful filepath functions**

| Function | Purpose |
|----| -------|
| filepath.Join() | Join path components |
| filepath.Base() | Get the final path component |
| filepath.Dir() |Get the directory portion |
| filepath.Ext() | Get the file extension |
| filepath.IsAbs() | Check whether a path is absolute |
| filepath.Abs() | Convert a path to absolute |
| filepath.Clean() | Clean and normalize a path |

```go
	path := filepath.Join("code", "language-testing", "golang")
	fmt.Println(path) // code/language-testing/golang

	name := filepath.Base("/home/user/projects/main.go")
	fmt.Println(name) // main.go

	dir := filepath.Dir("/home/user/projects/main.go")
	fmt.Println(dir) // /home/user/projects

	ext := filepath.Ext("report.pdf")
	fmt.Println(ext) // .pdf

	absolute := filepath.IsAbs("/home/user/file.txt")
	fmt.Println(absolute) // true

	absolute2, err := filepath.Abs("main.go")
	if err != nil {
		return
	}
	fmt.Println(absolute2) // c/w/d/main.go
```

# File handling

## `os.ReadFile()`

Read the entire content of a file.

```go
data, err := os.ReadFile("data.txt")
if err != nil {
    fmt.Println(err)
    return
}

fmt.Println(string(data))
```

## `os.Open()`

```go
file, err := os.Open("data.txt")
if err != nil {
    fmt.Println(err)
    return
}
defer file.Close()

buffer := make([]byte, 13)

n, err := file.Read(buffer)
if err != nil {
    fmt.Println(err)
    return
}

fmt.Println(string(buffer[:n]))
```

## `io.ReadAll()`

```go
package main

import (
	"fmt"
	"io"
	"os"
)

func main() {
	file, err := os.Open("data.txt")
	if err != nil {
		fmt.Println(err)
		return
	}
	defer file.Close()

	data, err := io.ReadAll(file)
	if err != nil {
		fmt.Println(err)
		return
	}

	fmt.Println(string(data))
}
```

`io.ReadAll()` can also read from:

- An open file.
- An HTTP response body.
- A byte buffer.
- Other types implementing io.Reader.
