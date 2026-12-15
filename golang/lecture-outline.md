# Go — Next Learning Roadmap

**Starting level:** Beginner to intermediate  
**Prerequisites:** Go fundamentals, structs, methods, pointers and memory management.

## Module 1 — Interfaces

1. What is an interface?
2. Defining interfaces
3. Implementing interfaces implicitly
4. Methods and interface satisfaction
5. Passing interfaces to functions
6. Interface values: dynamic type and value
7. The empty interface (`any`)
8. Type assertions
9. Type switches
10. Interface composition

## Module 2 — Error Handling

1. What is an error in Go?
2. The built-in `error` interface
3. Returning errors from functions
4. Handling errors with `if err != nil`
5. Creating errors with `errors.New`
6. Formatting errors with `fmt.Errorf`
7. Error wrapping and unwrapping
8. Custom error types
9. `panic` and `recover`
10. When to use errors vs. panics

## Module 3 — Packages and Modules

1. What is a package?
2. The `package` declaration
3. Importing packages
4. Exported vs. unexported identifiers
5. Creating your own packages
6. The `go.mod` file
7. Go modules and dependencies
8. Versioning and dependency management
9. Project structure and conventions

## Module 4 — Generics

1. What are generics?
2. Type parameters
3. Generic functions
4. Generic types
5. Type constraints
6. The `comparable` constraint
7. The `any` constraint
8. Type sets and unions
9. When to use generics vs. interfaces

## Module 5 — Concurrency in Go

1. Concurrency vs. parallelism
2. What is a goroutine?
3. Starting goroutines with `go`
4. Goroutine lifecycle
5. What is a channel?
6. Sending and receiving data through channels
7. Buffered vs. unbuffered channels
8. Closing channels
9. `select` statements
10. WaitGroups
11. Mutexes and shared memory
12. Race conditions
13. Race detector
14. Common concurrency patterns

## Module 6 — Standard Library and I/O

1. Reading and writing files
2. Working with directories
3. The `io` and `bufio` packages
4. Working with JSON
5. Encoding and decoding data
6. Working with environment variables
7. Time and dates
8. HTTP clients
9. HTTP servers
10. Context and cancellation

## Module 7 — Testing and Debugging

1. Go testing fundamentals
2. Writing unit tests
3. Table-driven tests
4. Test setup and teardown
5. Benchmarks
6. Fuzz testing
7. Debugging with Delve
8. Profiling and performance analysis

## Module 8 — Practical Go Development

1. Building a CLI application
2. Working with REST APIs
3. Structuring a larger application
4. Database connections
5. SQL operations with Go
6. Configuration management
7. Logging
8. Building and compiling applications
9. Cross-compilation
10. Building and running Go applications with Docker

---

## Recommended Learning Order

1. Interfaces
2. Error Handling
3. Packages and Modules
4. Generics
5. Concurrency
6. Standard Library and I/O
7. Testing and Debugging
8. Practical Go Development

## Teaching Approach

- One concept at a time.
- Beginner-friendly explanations.
- Practical Go code examples.
- Python comparisons when useful.
- Concise lessons with no unnecessary exercises or quizzes.
- Build understanding progressively before moving to the next topic.
