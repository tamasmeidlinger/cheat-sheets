# Pointers

The address-of operator `&` retrieves the memory address of a variable.

The dereference operator `*` accesses the value stored at the memory address held by a pointer.

```go
package main

import "fmt"

func main() {
	var num1 int16 = 32
	var ptr *int16
	ptr = &num1

	fmt.Printf("Type of num1: %T\tValue of num1: %v\n", num1, num1)
	fmt.Printf("Type of ptr: %T\n", ptr)
	fmt.Printf("Dereference *ptr: %v\n", *ptr)
}
```

## Modifying values through pointers

```go
package main

import "fmt"

func main() {
	var num1 int16 = 32
	ptr := &num1

	fmt.Println(num1)
	*ptr = 64
	fmt.Println(num1)
}
```

## Never dereference a nil pointer

In Go, the zero value of a pointer is `nil`.

`nil` means that the pointer currently doesn't point to a valid value.

```go
var ptr *int

fmt.Println(ptr)
// <nil>
```

This causes a runtime panic:

```go
var ptr *int

fmt.Println(*ptr) // Panic!
```

A runtime panic is an error that occurs during program execution and interrupts normal execution.

## Value Semantics and Functions

Go uses **pass by value**.

This means that when you pass an argument to a function, Go copies its value into the function's parameter.

```go
package main

import "fmt"

func main() {
	num := 32

	noChangeTo64(num)
	fmt.Println("Result with noChangeTo64 ", num)

	changeTo64(&num)
	fmt.Println("Result with changeTo64 ", num)
}

func noChangeTo64(num int) {
	num = 64
}

func changeTo64(num *int) {
	*num = 64
}
```

## Copying structs versus passing pointers to structs

Go automatically dereferences pointers when accessing struct fields.

In code you could've also written `(*p).age = 30` instead of `p.age = 30`

```go
package main

import "fmt"

type Person struct {
	name string
	age  int
}

func noChangeAge(p Person) {
	p.age = 30
}

func changeAge(p *Person) {
	p.age = 30
}

func main() {
	person := Person{name: "Tamas", age: 25}

	noChangeAge(person)
	fmt.Println(person.age) // 25

	changeAge(&person)
	fmt.Println(person.age) // 30
}
```

## Pointers to structs

You can access fields through a pointer using the same dot notation.

Go automatically dereferences the pointer when accessing a struct field.

```go
package main

import "fmt"

type Person struct {
	name string
	age  int
}

func main() {
	person := Person{name: "Tamas", age: 25}

	ptr := &person

	fmt.Println(ptr.name)
}
```

### Go Methods

Go also has methods. A method is a function associated with a type (commonly a struct).

```go
package main

import "fmt"

type Person struct {
	name string
	age  int
}

func (p Person) sayHello() {
	fmt.Println("Hello, I'm", p.name)
}

func main() {
	person := Person{name: "Tamas", age: 25}

	person.sayHello()
}
```

`(p Person)` is called a **value receiver**: the method operates on a `Person`. The receiver is what connects the method to the `Person` type.

### Value receivers vs. pointer receivers

A receiver determines whether a method works with a copy of the struct or the original struct through a pointer.

```go
package main

import "fmt"

type Person struct {
	name string
	age  int
}

func (p Person) birthdayWithoutPointer() {
	p.age++
}

func (p *Person) birthdayWithPointer() {
	p.age++
}

func main() {
	person := Person{name: "Tamas", age: 25}

	person.birthdayWithoutPointer()
	fmt.Println(person.age)

	person.birthdayWithPointer()
	fmt.Println(person.age)
}
```

| Situation                                   | Recommended receiver |
| ------------------------------------------- | -------------------- |
| Need to modify original struct              | Pointer              |
| Struct is large                             | Usually pointer      |
| Other methods already use pointer receivers | Usually pointer      |
| Small struct, no modification needed        | Value is fine        |

# Pointers and Go Data Structures

## Arrays

Arrays are copied when passed to functions.

```go
func change(arr [3]int) {
	arr[0] = 99
}

func main() {
	numbers := [3]int{10, 20, 30}

	change(numbers)

	fmt.Println(numbers) // [10 20 30]
}
```

## Slices

Slices are passed by value too, but the copied slice header points to the same underlying array.

The function receives a copy of the slice header, but both headers refer to the same array.

A slice is built on top of an underlying array.

Go creates an underlying array to store the elements and a slice header that describes how to access that array.

The slice itself is not the array. It's a descriptor that refers to the array.

A header is a small data structure containing metadata about another piece of data.

A Go slice header contains three fields:

| Field    | Purpose                                                               |
| -------- | --------------------------------------------------------------------- |
| Length   | Number of elements in the slice                                       |
| Pointer  | Where the underlying array starts                                     |
| Capacity | Available elements from the starting position in the underlying array |

```go
func change(numbers []int) {
	numbers[0] = 99
}

func main() {
	numbers := []int{10, 20, 30}

	change(numbers)

	fmt.Println(numbers) // [99 20 30]
}
```

## Maps

Maps are also passed by value, but the copied map value refers to the same underlying map data.

```go
func change(data map[string]int) {
	data["age"] = 30
}

func main() {
	person := map[string]int{"age": 25}

	change(person)

	fmt.Println(person["age"]) // 30
}
```

# Memory Allocation

## `new()`

Go provides a built-in function called `new()`` for allocating memory.

It takes a type and returns a pointer to a newly allocated **zero-valued** variable of that type.

```go
package main

import "fmt"

func main() {
	ptr1 := new(int)
	ptr2 := new(string)
	ptr3 := new(bool)

	fmt.Printf("Value for ptr1: %v\n", *ptr1)
	fmt.Printf("Value for ptr2: %#v\n", *ptr2)
	fmt.Printf("Value for ptr3: %v\n", *ptr3)
}
```

1. `new(int)`` allocates memory for an int.
2. Go initializes it with its zero value (0).
3. It returns a pointer to that integer.
4. ptr1 stores the returned pointer.
5. *ptr1 accesses the actual integer value.

## `make()`

Go has another built-in allocation function called `make()`.

Unlike `new()`, `make()` is specifically used to initialize three built-in types:

- Slices
- Maps
- Channels

| new()                        | make()                                     |
| ---------------------------- | ------------------------------------------ |
| Works with any type          | Only slices, maps and channels             |
| Allocates zero-valued memory | Initializes a usable slice, map or channel |
| Returns a pointer (*T)       | Returns the type itself                    |
| `new(int)` returns `*int`    | `make([]int, 3)` returns `[]int`           |

```go
nums := []int{1, 2, 3}

// Initialize with pointer
num2ptr := &[]int{4, 5, 6}

// with make
num3 := make([]int, 3, 10)

num4 := &num3

fmt.Printf("nums: %v\tlength:%v\tcapacity: %v\n", nums, len(nums), cap(nums))
fmt.Printf("nums2ptr: %v\tlength:%v\tcapacity: %v\n", *num2ptr, len(*num2ptr), cap(*num2ptr))
fmt.Printf("num3: %v\tlength:%v\tcapacity: %v\n", num3, len(num3), cap(num3))
fmt.Printf("num4: %v\tlength:%v\tcapacity: %v\n", *num4, len(*num4), cap(*num4))
```

# Advanced Pointer Concepts

## Pointers to pointers

A pointer can also store the address of another pointer.

This is called a **pointer to a pointer**.

```go
age := 25
ptr := &age
ptr2 := &ptr

fmt.Printf("address of age (ptr): %v\n", ptr)
fmt.Printf("address of ptr (ptr2): %v\n", ptr2)
fmt.Printf("value stored at the address of ptr2 (*ptr2): %v\n", *ptr2)
fmt.Printf("value stored at the address held by *ptr2 (**ptr2): %v\n", **ptr2)
```

# Interfaces

An interface defines a set of methods that a type must have to satisfy that interface.

An interface describes what something can do, rather than what it is.

Go interfaces cannot require fields or variables. They can only specify methods.

One important Go detail: unlike some languages, Go interfaces are implemented **implicitly**. You don't need to explicitly declare that Dog implements Animal.

```go
// Animal Interface
type Animal interface {
	Speak()
}

// DOG

type Dog struct {
	name string
}

func (d Dog) Speak() {
	fmt.Println("Woof")
}

// CAT

type Cat struct {
	name string
}

func (c Cat) Speak() {
	fmt.Println("Meow")
}

// makeSound     vvvvvv
func makeSound(a Animal) {
	a.Speak()
}

func main() {
	dog := Dog{name: "Muci"}
	cat := Cat{name: "Ocsi"}

	makeSound(dog)
	makeSound(cat)
}
```

Any type that has a method called `Speak()` satisfies the `Animal` interface.

One function that accepts any `Animal`.

## Methods and interface satisfaction

Go methods can have two types of receivers:

```go
func (d Dog) Speak() {}   // Value receiver
func (d *Dog) Speak() {} // Pointer receiver
```

This distinction affects which types satisfy an interface.

### Value Receiver

Because `Speak()` has a value receiver, both `Dog` and `*Dog` satisfy `Animal`.

A pointer to a `Dog` can also access its value-receiver methods.

```go
type Animal interface {
	Speak()
}

type Dog struct {
	name string
}

func (d Dog) Speak() {
	fmt.Println("Woof")
}

func makeSound(a Animal) {
	a.Speak()
}

func main() {
	dog := Dog{name: "Muci"}

	makeSound(dog)
}
```

### Pointer Receiver

Now change the method:

```go
func (d *Dog) Speak() {
	fmt.Println("Woof")
}
```

Now the situation is different:

- `*Dog` satisfies `Animal`.
- `Dog` does NOT satisfy `Animal`.

```go
type Animal interface {
	Speak()
}

type Dog struct {
	name string
}

func (d *Dog) Speak() {
	fmt.Println("Woof")
}

func makeSound(a Animal) {
	a.Speak()
}

func main() {
	dog := Dog{name: "Muci"}

	makeSound(dog)
}
```

```
# command-line-arguments
./main.go:24:12: cannot use dog (variable of struct type Dog) as Animal value in argument to makeSound: Dog does not implement Animal (method Speak has pointer receiver)
```

### Key takeaway

- Value receiver: both `Dog` and `*Dog` satisfy the interface.
- Pointer receiver: only `*Dog` satisfies the interface.

This is called **method sets** in Go.

A **method set** is the set of methods that belong to a particular type and determine which interfaces that type satisfies.

## Dynamic type and value

An interface value holds two things:

1. **Dynamic type**: The concrete type stored inside the interface.
2. **Dynamic value**: The actual value stored inside the interface.

```go
type Animal interface {
	Speak();
}

type Dog struct {
	name string
}

func (d Dog) Speak() {
	fmt.Println("Woof")
}

func makeSound(a Animal) {
	a.Speak()
}

func main() {
	dog := Dog{name: "Muci"}

	var animal Animal = dog
}
```

Here:

```go
var animal Animal = dog
```

The variable `animal` is an interface value.

Internally, conceptually, it contains:

- **Interface Value**: `animal`
- **Dynamic Type**: `Dog` - Concrete type
- **Dynamic Value**: `Muci` - Stored Dog value

The interface knows that it contains a `Dog` and the value of that `Dog`.

### Why is this useful?

```go
func makeSound(a Animal) {
    a.Speak()
}
```

When we call:

```go
makeSound(Dog{name: "Buddy"})
```

The interface receives:

- Dynamic type: `Dog`
- Dynamic value: `Dog{name: "Buddy"}`

When `a.Speak()` executes, Go uses the concrete type's implementation of `Speak()`.

### `nil` interfaces

An interface value can also be `nil`.

```go
var animal Animal

fmt.Println(animal == nil) // true
```

An interface is `nil` when it has neither a dynamic type nor a dynamic value.

## Empty interface `any`

Go provides a built-in alias called `any` for `interface{}`.

That's called an empty interface.

These two declarations mean exactly the same thing:

```go
var value interface{}
var value any
```

## Type assertions

A type assertion allows you to retrieve the concrete value stored inside an interface and check whether it has a particular type.

### Basics

```
value := interfaceVariable.(ConcreteType)
```

Example:

```go
func main() {
	var value any = 25

	number := value.(int)

	fmt.Println(number) // 25
}
```

Here:

1. `value` is an interface containing an `int`.
2. `value.(int)` asserts that the concrete type is `int`.
3. The actual integer value is retrieved and assigned to number.

If type is incorrect:

```go
var value any = "Hello"

number := value.(int)
```

This causes a **runtime panic** because the interface contains a `string`, not an `int`.

The compiler allows the assertion, but it cannot guarantee that it will succeed at runtime.

### Safe type assertions

```go
func main() {
	var value any = "Hello"

	number, ok := value.(int)

	fmt.Println(number) // 0
	fmt.Println(ok)     // false
}
```

### Type switches

```go
switch v := value.(type) {
case int:
    // value contains an int
case string:
    // value contains a string
case bool:
    // value contains a bool
default:
    // Other types
}
```

Notice this syntax:

```go
value.(type)
```

This is special syntax that can only be used in a type switch.

Example:

```go
func printValue(value any) {
    switch v := value.(type) {
    case int:
        fmt.Println("Integer:", v)

    case string:
        fmt.Println("String:", v)

    case bool:
        fmt.Println("Boolean:", v)

    default:
        fmt.Println("Unknown type")
    }
}
```

## Interface Composition

Interface composition means combining multiple smaller interfaces into one larger interface.

```go
package main

import "fmt"

type Speaker interface {
	Speak()
}

type Swimmer interface {
	Swim()
}

type Animal interface {
	Speaker
	Swimmer
}

type Dog struct{}

func (d Dog) Speak() {
	fmt.Println("Woof")
}

func (d Dog) Swim() {
	fmt.Println("Swimming...")
}

type Fish struct{}

func (f Fish) Swim() {
	fmt.Println("Swimming...")
}

func swimAndSpeak(a Animal) {
	a.Speak()
	a.Swim()
}

func swim(s Swimmer) {
	s.Swim()
}

func main() {
	dog := Dog{}
	fish := Fish{}

	fmt.Println("DOG:")
	swimAndSpeak(dog)
	swim(dog)
	fmt.Println()

	fmt.Println("FISH:")
	swim(fish)
}
```

### Explanation

Seperate interfaces:

```go
type Speaker interface {
    Speak()
}

type Swimmer interface {
    Swim()
}
```

Combining interfaces:

```go
type Animal interface {
    Speaker
    Swimmer
}
```

Now `Animal` requires both methods:

- `Speak()`
- `Swim()`

Equivalent to:

```go
type Animal interface {
    Speak()
    Swim()
}
```

`Dog` satisfies:

- Speaker
- Swimmer
- Animal

`Fish` satisfies `Swimmer`, but not `Animal`, because it doesn't implement `Speak()`.

# Error Handling

Go generally handles errors by returning them as values.

Common pattern:

```go
file, err := os.Open("data.txt")

if err != nil {
    fmt.Println(err)
    return
}
```

## Built-in `error` interface

Its definition is surprisingly simple:

```go
type error interface {
    Error() string
}
```

### Create your own error type

```go
package main

import (
	"fmt"
)

type MyError struct {
	Message string
}

func (e MyError) Error() string {
	return e.Message
}

func main() {
	var err error = MyError{
		Message: "Something went wrong.",
	}

	fmt.Println(err)
}
```

### Returning errors from functions

```go
package main

import (
	"fmt"
)

func divide(a, b float64) (float64, error) {
	if b == 0 {
		return 0, fmt.Errorf("Cannot divide by zero")
	}
	return a / b, nil
}

func main() {
	result, err := divide(10, 2)
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(result)

	result2, err := divide(10, 0)
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(result2)
}
```

**Custom Errors**

```go
package main

import (
	"fmt"
)

type DivisionByZeroError struct {
	Message string
}

func (e DivisionByZeroError) Error() string {
	return e.Message
}

func divide(a, b float64) (float64, error) {
	if b == 0 {
		var err error = DivisionByZeroError{
			Message: "Cannot divide by zero",
		}
		return 0, err
	}
	return a / b, nil
}

func main() {
	result, err := divide(10, 2)
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(result)

	result2, err := divide(10, 0)
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(result2)
}
```

### Creating erros with `errors.New`

```go
import "errors"
```

```go
package main

import (
	"errors"
	"fmt"
)

func validateAge(age int) (bool, error) {
	if age < 18 {
		return false, errors.New("Must be at least 18")
	}

	return true, nil
}

func main() {
	age := 16

	isOldEnough, err := validateAge(age)
	if err != nil {
		fmt.Println(isOldEnough)
		fmt.Println(err)
		return
	}

	fmt.Println(isOldEnough)
	fmt.Println(err)
}
```

### Error wrapping and unwrapping

Go's `fmt.Errorf` supports a special formatting verb:

```go
%w
```

It wraps an existing error.

```go
package main

import (
	"errors"
	"fmt"
)

func databaseQuery() error {
	return errors.New("Connection Refused")
}

func getUser() error {
	err := databaseQuery()

	if err != nil {
		return fmt.Errorf("Failed to get user: %w", err)
	}

	return nil
}

func main() {
	err := getUser()

	if err != nil {
		fmt.Println(err)
		// Unwrap error
		fmt.Println(errors.Unwrap(err))
	}
}
```

### Sentinel Errors

```go
package main

import (
	"errors"
	"fmt"
)

// Sentinel Errors
var (
	ErrNotFound   = errors.New("Not found")
	ErrConnection = errors.New("Connection Error")
	ErrDefault    = errors.New("Default Error")
)

func returnError(num int) error {
	switch num {
	case 1:
		return ErrNotFound
	case 2:
		return ErrConnection
	default:
		return ErrDefault
	}
}

func main() {
	err := returnError(2)

	if err != nil {
		if errors.Is(err, ErrNotFound) {
			fmt.Println("User NOT FOUND")
		} else if errors.Is(err, ErrConnection) {
			fmt.Println("Connection Failed")
		} else {
			fmt.Println("Something went wrong:", err)
		}
	}
}
```

### `errors.Is()`

`errors.Is()`

```go
package main

import (
	"errors"
	"fmt"
)

var ErrNotFound = errors.New("Account Not Found")

type InsufficientFundsError struct {
	Balance float64
	Amount  float64
}

func (e InsufficientFundsError) Error() string {
	return fmt.Sprintf("Not enough money\nBalance: %v\nAmount: %v", e.Balance, e.Amount)
}

func withdraw(account string, amount float64) (bool, error) {
	if account != "tamas" {
		return false, ErrNotFound
	}

	if amount > 100 {
		return false, InsufficientFundsError{Balance: 100, Amount: amount}
	}

	return true, nil
}

func main() {
	_, err := withdraw("tomi", 99)
	if err != nil {
		if errors.Is(err, ErrNotFound) {
			wrappedErr := fmt.Errorf("Account Error: %w", err)
			fmt.Println(wrappedErr)
		} else {
			fmt.Println("Error Unknown")
		}
		fmt.Println()
	}

	_, err = withdraw("tamas", 101)
	if err != nil {
		fmt.Println(err)
	}
}
```

### `defer`, `panic`, `recover`

#### `defer`

`defer` schedules a function call to execute when the surrounding function returns.

One interesting detail: deferred calls execute in **LIFO order** (Last In, First Out).

```go
defer fmt.Println("Fourth")
defer fmt.Println("Third")
defer fmt.Println("Second")

fmt.Println("First")
// First
// Second
// Third
// Fourth
```

#### `panic`, `recover`

`panic` stops normal execution of the current function and starts unwinding the call stack.

Think of it as Go's mechanism for dealing with situations where normal execution cannot continue.

`recover` allows a program to regain control after a panic.

It is normally used inside a deferred function.

```go
defer func() {
    if r := recover(); r != nil {
        fmt.Println("Recovered from panic:", r)
    }
}()

fmt.Println("Before panic")

panic("Something went wrong")

fmt.Println("After panic")
// Before panic
// Recovered from panic: Something went wrong
```

General rule:

- Use errors for expected failures that your program should handle.
- Use panics for exceptional situations where normal execution cannot reasonably continue.

# Packages and Modules

## Package

A package is a way of grouping related Go source files together.

```
.
├── database
│   └── database.go     --> package database
├── myapp
│   └── main.go         --> package main
└── users
    ├── users.go        --> package users
    └── validation.go   --> package users
```

## Special `package main`

This package has a special purpose.

When you want to build an executable application, Go needs an entry point.

That entry point is:

```go
func main() {
    // Program starts here
}
```

For an executable program:

- The package must be named `main`.
- It must contain a `main()` function.

But not every package needs to be executable.

For example:

```go
package users

func GetUser() string {
    return "Tamas"
}
```

This is a regular library package. It provides functionality that other packages can use.

## Package vs. Module

| Package                              | Module                                          |
| ------------------------------------ | ----------------------------------------------- |
| Organizes Go source code             | Organizes and versions a collection of packages |
| Usually corresponds to one directory | Usually corresponds to a module root directory  |
| Declared using `package`             | Defined by `go.mod`                             |
| Used to organize functionality       | Used for dependency management and distribution |

Example:

```
myapp/                 <- Module
├── go.mod
├── main.go            <- Package main
├── users/             <- Package users
│   └── users.go
└── database/          <- Package database
    └── database.go
```

## `package` declaration

Every Go source file starts with a `package` clause.

This tells the Go compiler which package the source file belongs to.

Go conventionally uses the directory name as the package name.

The package name doesn't have to match the directory name, although matching them is the convention.

For example:

```
myapp/
├── main.go
└── users/
    ├── users.go
    └── validation.go
```

`users/users.go`:

```go
package users
```

`users/validation.go`:

```go
package users
```

All Go source files in the same directory must belong to the same package.

There is one notable exception: test files can use an external test package with a name ending in `_test`.

### Example

```
package-example/
├── main.go
└── calculator.go
```

`main.go`:

```go
package main

func main() {
    Add()
}
```

`calculator.go`:

```go
package main

func Add() {
    println(10 + 20)
}
```

Run:

```bash
go run .
```

Files belonging to the same package can access each other's package-level declarations.

**Important**: You don't import another file in the same package. Go compiles the package's source files together.

## Import aliases

```go
import (
    f "fmt"
)

// Now you can write:
f.Println("Hello")
```

### Blank imports

You might occasionally encounter something like this:

```go
import _ "some/package"
```

It means:

Import this package only for its initialization side effects.

We don't intend to directly use its exported identifiers.

A common example is registering database drivers.

You don't need to memorize this yet. Just recognize the syntax.

## `go.mod`

`go.mod` is the configuration file at the root of a Go module.

It defines things like:

- The module's identity (module path).
- The Go language version.
- Dependencies required by the module.
- Dependency version requirements.

**Module Directive**:

```go
module example.com/myapp
```

This defines the module path.

Think of it as the module's unique identifier and the base of its import paths.

For example:

```go
import "example.com/myapp/calculator"
import "example.com/myapp/users"
```

Go combines the module path with the package's directory.

**Go version directive**

This specifies the Go language version that the module is written for.

It influences language compatibility and certain module/toolchain behaviors.

It does not necessarily mean Go automatically installs that exact Go version.

For example, your installed Go version could be newer than the version specified in go.mod.

**The `require` directive**

Imagine we want to use an external package for UUID generation.

We could add a dependency to go.mod:

```go
module example.com/myapp

go 1.25

require github.com/google/uuid v1.6.0
```

| Part                    | Meaning               |
| ----------------------- | --------------------- |
| require                 | Declares a dependency |
| github .com/google/uuid | Module path           |
| v1.6.0                  | Required version      |

This tells Go that our project depends on that particular module version.

**Indirect Directive**

Sometimes you'll see:

```go
require (
    github.com/google/uuid v1.6.0
    golang.org/x/sys v0.28.0 // indirect
)
```

`// indirect` indicates that your module depends on this module indirectly, through another dependency, rather than importing it directly.

`go.sum`

When you download external dependencies, Go typically creates another file: `go.sum`

This file contains cryptographic checksums associated with dependency versions.

Its purpose is to help verify that downloaded module content matches the expected content.

### Init a module

```bash
go mod init example.com/module
```

### Project Structure

```
.
├── calculator
│   └── calculator.go
├── go.mod
└── main.go
```

`calculator.go`:

```go
package calculator

func Add(a, b int) int {
	return a + b
}

func Multiply(a, b int) int {
	return a * b
}

```

`main.go`:

```go
package main

import (
	"fmt"

	"example.com/module/calculator"
)

func main() {
	sum := calculator.Add(10, 20)
	product := calculator.Multiply(10, 20)

	fmt.Println("Sum:", sum)
	fmt.Println("Product:", product)
}
```

### What is happening

```go
// main.go
"example.com/module/calculator"
```

```
// go.mod
module example.com/module

go 1.27.5
```

Go combines:

```
Module path:       example.com/go-modules
Package directory: calculator
                   -------------------
Import path:       example.com/go-modules/calculator
```

That's how Go finds your local package

Run with:

```bash
go run .
```

## Go Commands

| Command            | What it does                                      |
| ------------------ | ------------------------------------------------- |
| `go mod init NAME` | Creates a new module                              |
| `go run .`         | Compiles and runs the current package             |
| `go build .`       | Compiles the current package                      |
| `go build ./...`   | Builds packages throughout the module             |
| `go test ./...`    | Tests packages throughout the module              |
| `go mod tidy`      | Adds missing dependencies and removes unused ones |
| `go list ./...`    | Lists packages in the module                      |
| `go list -m`       | Prints current module path                        |

## Exported vs. unexported identifiers

It determines what other packages can access.

In Go, an identifier is exported if its name starts with an uppercase letter.

An identifier can be:

- A function
- A variable
- A constant
- A type
- A struct field
- Other declared names

```go
package calculator

func Add(a, b int) int {
    return a + b
}

func subtract(a, b int) int {
    return a - b
}
```

Notice the difference:

| Identifier | Exported? |
| ---------- | --------- |
| Add        | Yes       |
| subtract   | No        |

`subtract` is not private tho.

This works:

```go
package calculator

func CalculateSomething() int {
    return subtract(10, 5)
}
```

Same with structs:

```go
package users

type User struct {
    Name     string
    password string
}
```

## Installing dependencies

**Install a dependency**:

```go
go get github.com/google/uuid
```

Now inspect `go.mod` and `go.sum`:

```go
module tamas

go 1.27.5

require github.com/google/uuid v1.6.0 // indirect
```

```go
github.com/google/uuid v1.6.0 h1:NIvaJDMOsjHA8n1jAhLSgzrAzy1Hgr+hNrb57e+94F0=
github.com/google/uuid v1.6.0/go.mod h1:TIyPZe4MgqvfeYDBFedMoGGpEw/LqOeaOT+nhxU+yHo=
```

Notice that Go doesn't put the downloaded package inside your project directory.

Go maintains a module cache on your machine, which is where downloaded dependencies are stored.

**Use the dependency**:

```go
package main

import (
	"fmt"

	"tamas/private"

	"github.com/google/uuid"
)

func main() {
	id := uuid.New()
	pers1 := private.InitPerson(id, "Tamas", 25)
	fmt.Println(pers1)
}
```

When you run:

```bash
go get github.com/google/uuid
```

Go doesn't normally copy the dependency into your project.

Instead, it downloads it into the Go module cache.

You can find the cache location by running:

```bash
go env GOMODCACHE
```

On macOS, it is commonly:

```
~/go/pkg/mod
```

Inside, you'll find downloaded module versions.

For example:

```
~/go/pkg/mod/
└── github.com/
    └── google/
        └── uuid@v1.6.0/
```

Your project references the dependency through its module path and version.

This avoids having separate copies of the same dependency in every project.

`go get` - adds or updates dependencies

`go mod tidy`:

Synchronizes your module dependencies with the packages your project actually uses.

It can:

- Add missing required dependencies.
- Remove dependencies that are no longer needed.
- Update go.sum accordingly.

## Versioning and dependency management

### Semantic Verioning (SemVer)

Go modules commonly follow a versioning convention called Semantic Versioning.

A version looks like this:

```
v1.6.2

vMAJOR.MINOR.PATCH
```

`1` = **Major**: Breaking changes
`6` = **Minor**: New functionality
`2` = **Patch**: Bug Fixes

**Go doesn't simply download the latest version every time you run your application.**

Your dependencies are managed through go.mod and the module graph.

### Checking available verions

```bash
go list -m -versions github.com/google/uuid
```

**Check current version selected by your module:**

```go
go list -m github.com/google/uuid
```

### Updating dependencies

```go
go get github.com/google/uuid@latest
```

Or specify an exact version:

```bash
go get github.com/google/uuid@v1.6.0
```

### List all modules in your dependency graph

```bash
go list -m all
```

### Other useful commands

| Command | What it shows |
|-------|-------|
| `go list -m all` | All dependencies and their selected versions |
| `go list -m` | Current module |
| `go list -m -json all` | All modules with detailed JSON information |
| `go mod graph` | Dependency relationships (who depends on whom) |
| `go mod why -m PACKAGE` | Why your module needs a particular dependency |
| `go mod download` | Downloads dependencies |

# Project structure and conventions

## The `cmd/` directory

A common convention is to use cmd/ for application entry points.

```
myapp/
└── cmd/
    ├── server/
    │   └── main.go
    ├── worker/
    │   └── main.go
    └── cli/
        └── main.go
```

Each directory contains a separate executable.

You can build them individually:

```bash
go build ./cmd/server
go build ./cmd/worker
go build ./cmd/cli
```

## The `internal/` directory

This is an especially interesting Go convention.

Go has a special rule for directories named internal.

Packages inside an internal directory can only be imported by code within the permitted parent directory tree.

## The `pkg/` directory

Historically, pkg/ has been used for packages intended to be reusable by other projects.

However, here's something important:

Go does not give pkg/ any special compiler behavior.

It's simply a directory convention.

# Generics

Generics allow you to write reusable code that works with different types without sacrificing Go's static type safety.

```go
package main

import "fmt"

func Max[T int | int64 | float64](a, b T) T {
	if a > b {
		return a
	}
	return b
}

func main() {
	fmt.Println(Max(10, 20))
	fmt.Println(Max(10.5, 20.5))
	fmt.Println(Max(int64(200), int64(100)))
}
```

## Type parameters

A type parameter is a placeholder for a type.

Instead of writing a function for a specific type, we define a parameter that represents a type we haven't specified yet.

```go
package main

import (
	"fmt"
	"strconv"
)

func ChangeAge[N string | []byte, A string | int](name N, age A) {
	// Convert value to interface so you can
	// use value.(type)
	// var `v` contains the value with the matching concrete type

	nameStr := fmt.Sprint(name)
	var ageInt int

	switch v := any(name).(type) {
	case string:
		nameStr = v
	case []byte:
		nameStr = string(v)
	}

	switch v := any(age).(type) {
	case int:
		ageInt = v
	case string:
		parsed, err := strconv.Atoi(v)
		if err != nil {
			fmt.Println("Age conversion failed")
			return
		}
		ageInt = parsed
	}

	fmt.Printf("%s is %d years old\n", nameStr, ageInt+1)
}

func main() {
	ChangeAge("Tamas", 25)
	ChangeAge([]byte{84, 97, 109, 97, 115}, "25")
	ChangeAge([]byte{84, 97, 109, 97, 115}, "f25")
	// Tamas is 26 years old
	// Tamas is 26 years old
	// Age conversion failed
}
```

## Generic types

```go
type Box[T any] struct {
	Value T
}

type Pair[T, U any] struct {
	First  T
	Second U
}

type Pair2[T string | int, U string] struct {
	First  T
	Second U
}

func main() {
	// Box
	intBox := Box[int]{Value: 42}
	stringBox := Box[string]{Value: "forty-two"}

	// Pair
	pair1 := Pair[int, string]{First: 1, Second: "one"}
	pair2 := Pair2[string, string]{First: "one", Second: "1"}
	pair3 := Pair2[int, string]{First: 1, Second: "1"}

	fmt.Println(intBox)
	fmt.Println(stringBox)
	fmt.Println(pair1)
	fmt.Println(pair2)
	fmt.Println(pair3)
}
```

## Reusable type constraints

```go
package main

import "fmt"

type Number interface {
	int | float64
}

func Double[T Number](value T) T {
	return value * 2
}

func main() {
	fmt.Println(Double(2)) // 4
}
```

## `comparable`

```go
package main

import "fmt"

func Contains[T comparable](values []T, target T) bool {
	for _, v := range values {
		if v == target {
			return true
		}
	}
	return false
}

func main() {
	fmt.Println(Contains([]int{1, 2, 3}, 3))                      // true
	fmt.Println(Contains([]int{1, 2, 3}, 4))                      // false
	fmt.Println(Contains([]string{"one", "two", "three"}, "two")) // true
}
```

## Type sets and unions

### Type union

```go
type Number interface {
    int | float64
}
```

### `~` underlying types

```go
type Number interface {
    ~int | ~float64
}
```

The `~` means any type whose underlying type is `int` or `float64`.

```go
type Age int

func Double[T Number](value T) T {
    return value * 2
}
```

```go
Double(10)       // int
Double(Age(20))  // Age
```
