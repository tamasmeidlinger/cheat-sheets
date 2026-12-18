# Reading and writing files

Go's `os` package provides straightforward functions for working with files.

The two most useful functions to start with are:

| Function | Purpose |
|-----|-------|
| `os.ReadFile()` | Reads the entire file |
| `os.WriteFile()` | Creates or overwrites a file |

**Writing a file**

```go
package main

import "os"

func main() {
    content := []byte("Hello from Go!\n")

    err := os.WriteFile("hello.txt", content, 0644)
    if err != nil {
        panic(err)
    }
}
```

A few important details:

- `"hello.txt"` is the file path. If it doesn't exist, Go creates it.
- `[]byte(...)` converts the text into bytes because file contents are handled as bytes.
- `0644` sets the file permissions on Unix-like systems: the owner can read and write; others can read.
- If the file already exists, `WriteFile` **overwrites its contents**.

The `0` in `0644` tells Go that the number is written in **octal (base 8)** rather than decimal (base 10).

In Go, a leading zero indicates an octal integer literal.

**Reading a file**

```go
package main

import (
    "fmt"
    "os"
)

func main() {
    data, err := os.ReadFile("hello.txt")
    if err != nil {
        panic(err)
    }

    fmt.Println(string(data))
}
```

Here:

- `os.ReadFile()` reads the entire file.
- data is a `[]byte` (a slice of bytes).
- `string(data)` converts those bytes into a regular Go string.

`os.ReadFile()` loads the **entire file into memory**. That's convenient for small files, such as configuration files or JSON.

# Working with directories

There are two important functions:

| Function | Purpose |
|-----|-------|
| `os.Mkdir()` | Creates one directory |
| `os.MkdirAll()` | Creates a directory and any missing parent directories |

```go
err := os.Mkdir("data", 0755)
if err != nil {
    panic(err)
}

err = os.MkdirAll("data/logs/2026", 0755)
if err != nil {
    panic(err)
}

entries, err := os.ReadDir("data")
if err != nil {
    panic(err)
}

for _, entry := range entries {
    fmt.Println(entry.Name())
}
```

This lists the entries directly inside `data`.

Each entry is a `fs.DirEntry`, which provides useful methods:

| Method | Purpose |
|------|------|
| `Name()` | Returns the entry's name |
| `IsDir()` | Checks whether it is a directory |
| `Type()` | Returns its file type information |
| `Info()` | Returns detailed file information |

## Constructing file paths

Go provides the `path/filepath` package to construct paths safely across operating systems.

Instead of manually combining strings:

```go
path := "data" + "/" + "config.json"
```

Use:

```go
import "path/filepath"

path := filepath.Join("data", "config.json")
```

# The `io` and `bufio` packages

These two packages are closely related, but they serve different purposes.

- `io` provides **interfaces and utilities** for reading and writing data.
- `bufio` provides **buffered reading and writing**, making I/O operations more efficient.

## The `io` package

The most important concept in `io` is that Go standardizes how data is read and written through interfaces.

There are two fundamental interfaces:

`io.Reader`

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}
```

A `Reader` provides data.

- `p []byte`: A byte slice where the data should be placed.
- `n int`: Number of bytes actually read.
- `err error`: Error information, if something went wrong or the stream ended.

`io.Writer`

```go
type Writer interface {
    Write(p []byte) (n int, err error)
}
```

A `Writer` receives data.

- `p []byte`: Data to write.
- `n int`: Number of bytes actually written.
- `err error`: Error information.

**Why are these interfaces useful?**

Different types can implement the same interfaces.

| Type | Implements |
|---|---|
| `*os.File` | `io.Reader`, `io.Writer` |
| `*bytes.Buffer` | `io.Reader`, `io.Writer` |
| `*strings.Reader` | `io.Reader` |
| `*os.Stdin` | `io.Reader` |

This means functions can accept an `io.Reader` without caring where the data comes from.

For example:

```go
func printContent(r io.Reader) {
    data, err := io.ReadAll(r)
    if err != nil {
        panic(err)
    }

    fmt.Println(string(data))
}
```

The function doesn't care whether `r` represents a file, an HTTP response, or a string reader.

## The `bufio` package

`bufio` stands for **buffered I/O**.

A buffer is a temporary memory area where data is collected before being processed.

Why is this useful?

Imagine reading a file containing 1,000 lines.

Without buffering, you might perform many small read operations.

With buffering, Go reads a larger chunk into memory and then lets you process that data in smaller pieces.

The `bufio` package provides three particularly useful types:

| Type | Purpose |
|------|-------|
| `bufio.Reader` | Buffered reading |
| `bufio.Writer` | Buffered writing |
| `bufio.Scanner` | Reading data piece by piece, commonly line by line |

### Reading a file line by line

```go
file, err := os.Open("hello.txt")
if err != nil {
    panic(err)
}
defer file.Close()

scanner := bufio.NewScanner(file)

for scanner.Scan() {
    fmt.Println(scanner.Text())
}

if err := scanner.Err(); err != nil {
    panic(err)
}
```

Important concepts:

- `os.Open()` opens an existing file for reading.
- `defer file.Close()` closes the file when the surrounding function returns.
- `bufio.NewScanner()` creates a scanner that reads from the file.
- `scanner.Scan()` advances to the next token (a line by default).
- `scanner.Text()` returns the current line as a string.
- `scanner.Err()` checks whether an error occurred while scanning.

### Writing with a buffer

```go
file, err := os.Create("output.txt")
if err != nil {
    panic(err)
}
defer file.Close()

writer := bufio.NewWriter(file)

_, err = writer.WriteString("Hello from Go!\n")
if err != nil {
    panic(err)
}

err = writer.Flush()
if err != nil {
    panic(err)
}
```

**You must call `Flush()` to ensure buffered data is written to the underlying writer.**

Without flushing, some data might still be sitting in the buffer when you expect it to be in the file.

The main distinction to remember:

- `io` defines common ways to read and write data.
- `bufio` adds buffering on top of existing readers and writers.
- `os` gives you access to the actual filesystem and files.

## Clarifications

**1. `os.ReadFile()` — loads the entire file**

```go
data, err := os.ReadFile("data.txt")
```

If the file is 100 MB, Go reads all 100 MB into a []byte in your program's memory.

**2. `file.Read()` — reads only the amount you request**

```go
buffer := make([]byte, 1024)

n, err := file.Read(buffer)
```

Here:

- `make([]byte, 1024)` allocates 1 KB of memory.
- `file.Read(buffer)` reads up to 1 KB into that memory.
- `n` tells you how many bytes were actually read.

You can process those bytes, then reuse the same 1 KB for the next read.

**3. `bufio.Reader` — adds another layer of buffering**

```go
reader := bufio.NewReader(file)

line, err := reader.ReadString('\n')
```

Here, `bufio.Reader` manages its own internal buffer. It reads larger chunks from the underlying file and makes the data available to your program as needed.

# Working with JSON

Go uses the standard library package `encoding/json` to work with JSON data.

There are two fundamental operations:

| Operation | Go function | Purpose |
|--------|---------|-----------|
| Encoding | `json.Marshal()` | Go data → JSON |
| Decoding | `json.Unmarshal()` | JSON → Go data |

## Encoding

```go
package main

import (
	"encoding/json"
	"fmt"
)

type User struct {
	Name string
	Age  int
}

func main() {
	user := User{
		Name: "Tamas",
		Age:  25,
	}

	data, err := json.Marshal(user)
	if err != nil {
		panic(err)
	}

	fmt.Println(string(data))
	// {"Name":"Tamas","Age":25}
}
```

- `json.Marshal()` converts the Go value into JSON.
- It returns `[]byte`, not a string.

## Decoding

```go
package main

import (
	"encoding/json"
	"fmt"
)

type User struct {
	Name string
	Age  int
}

func main() {
	jsonData := []byte(`{"name":"Alice","age":25}`)

	var user User

	err := json.Unmarshal(jsonData, &user)
	if err != nil {
		panic(err)
	}

	fmt.Println(user.Name)
	fmt.Println(user.Age)
}
```

**1. We pass `&user` to `Unmarshal()`.**

We pass a pointer because Go needs to modify the original variable and populate its fields.

**2. JSON field names are matched case-insensitively by default.**

That's why JSON's `"name"` can match Go's `Name`.

## JSON struct tags

Usually, we don't want Go's exported field names to determine our JSON property names.

Go provides struct tags for this.

```go
type User struct {
    Name string `json:"name"`
    Age  int    `json:"age"`
}
```

Now encoding produces:

```json
{"name":"Alice","age":25}
```

A few useful options:

| Tag | Purpose |
|-----|--------|
| `json:"name"` | Use name as the JSON property |
| `json:"name,omitempty"` | Omit the field when it has its zero value |
| `json:"-"` | Exclude the field entirely |

For example:

```go
type User struct {
    Name     string `json:"name"`
    Age      int    `json:"age,omitempty"`
    Password string `json:"-"`
}
```

# Encoding and decoding data

Encoding means transforming data from one representation into another.

Decoding reverses that transformation.

This is useful when:

- Sending binary data through text-based protocols.
- Representing bytes as readable text.
- Storing binary data in text files.
- Communicating between systems that expect different representations.

# Working with environment variables

Environment variables are key-value pairs provided to a running process by its environment.

They are commonly used to configure applications without hardcoding configuration directly into the source code.

For example:

```bash
DATABASE_URL=postgres://localhost:5432/mydb
PORT=8080
APP_ENV=development
```

Your Go application can read these values at runtime.

Go provides environment variable functionality through the `os` package.

## Reading environment variables

`os.Getenv()` - returns an empty string if the variable doesn't exist.

`os.LookupEnv()` - returns env variable's value and bool indicating whether the variable exists

```go
user := os.Getenv("USER")
nothing := os.Getenv("NOTHING")

fmt.Printf("%#v\n", user)    // "tamasm"
fmt.Printf("%#v\n", nothing) // ""

nothing2, exists := os.LookupEnv("NOTHING2")
if exists {
    fmt.Printf("NOTHING2 exists: %v\tValue: %#v\n", exists, nothing2)
} else {
    fmt.Printf("NOTHING2 exists: %v\tValue: %#v\n", exists, nothing2)
    // NOTHING2 exists: false  Value: ""
}
```

## Setting environment variables

`os.Setenv()` - sets the environment variable for the current process.

It doesn't permanently modify your operating system's environment or your shell configuration.

```go
package main

import (
	"fmt"
	"os"
)

func main() {
	port, exists := os.LookupEnv("PORT")

	if !exists {
		err := os.Setenv("PORT", "8080")
		if err != nil {
			panic(err)
		}
	}

	port, exists = os.LookupEnv("PORT")
	if !exists {
		panic("Env variable \"PORT\" couldn't be set")
	}
	fmt.Println(port)
}
```

## Removing environment variables

`os.Unsetenv()` - removes the variable from the current process's environment.

```go
package main

import (
	"fmt"
	"os"
)

func main() {
	user, exists := os.LookupEnv("USER")
	if exists {
		os.Unsetenv("USER")
		fmt.Println("Old user:", user)
		// Old user: <username>
	}

	user, exists = os.LookupEnv("USER")
	if exists {
		fmt.Printf("Unset value: %#v\n", user)
	} else {
		fmt.Println("Env USER does not exist anymore")
		// Env USER does not exist anymore
	}
}
```

## Reading all environment variables

`os.Environ()`

It returns a slice of strings containing all environment variables in `KEY=value` format.

```go
for _, variable := range os.Environ() {
    fmt.Println(variable)
}
```

# Time and dates `time`

`time.Now()` returns a `time.Time` value representing the current date and time.

A `time.Time` value provides methods for accessing individual components.

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	// Get current time
	now := time.Now()
	// UTC format
	utf_now := now.UTC()

	year := now.Year()
	month := now.Month()
	day := now.Day()

	hour := now.Hour()
	minute := now.Minute()
	second := now.Second()

	fmt.Println(now)
	fmt.Println(utf_now)
	fmt.Println(year)
	fmt.Println(month)
	fmt.Println(day)
	fmt.Println(hour)
	fmt.Println(minute)
	fmt.Println(second)
}
```

## Formatting dates and times

Instead of using formatting tokens like `YYYY-MM-DD`, Go uses a special reference date:

`Mon Jan 2 15:04:05 MST 2006`

You use the corresponding components to define your desired format.

# HTTP Clients

Go provides the `net/http` package for communicating with HTTP servers.

An HTTP client is a program that sends HTTP requests to a server and receives HTTP responses.

For example, your Go application might:

- Fetch data from an API.
- Send JSON to another application.
- Download files.
- Communicate with external services.

## Making a GET request

A `GET` request is used to retrieve data from a server.

Go provides `http.Get()`:


```go
package main

import (
	"fmt"
	"io"
	"net/http"
)

func main() {
	resp, err := http.Get("https://dummyjson.com/test")
	if err != nil {
		panic(err)
	}
	defer resp.Body.Close()

	body, err := io.ReadAll(resp.Body)
	if err != nil {
		panic(err)
	}

	fmt.Println(string(body))
	// {"status":"ok","method":"GET"}
}
```

1. `http.Get()` sends an HTTP GET request.
2. The server responds with an HTTP response.
3. `resp` contains the response information.
4. `resp.Body` contains the response body as a stream.
5. `io.ReadAll()` reads the entire response body into memory.
6. `defer resp.Body.Close()` ensures the response body is closed.

**Important**: Always close the response body when you're finished with it. This allows resources to be released.

### HTTP Response

| Field | Purpose |
|------|------|
| `resp.StatusCode` | HTTP status code |
| `resp.Status` | Status text, e.g. `200 OK` |
| `resp.Header` | Response headers |
| `resp.Body` | Response body |

For example:

```go
fmt.Println(resp.StatusCode)
fmt.Println(resp.Status)
fmt.Println(resp.Header.Get("Content-Type"))
```

One important detail: **An HTTP error status does not automatically produce a Go error**.

### HTTP client

Instead of directly using `http.Get()`, you can create your own `http.Client`.

```go
client := &http.Client{
    Timeout: 10 * time.Second,
}

resp, err := client.Get("https://example.com")
```

Why create your own client?

You can configure:

- Request timeouts.
- Redirect behavior.
- Transport settings.
- Other HTTP behavior.

A timeout is particularly important because you don't want your application waiting indefinitely for a server.
