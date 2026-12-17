# Declaring variables

## Example

```go
package main

import "fmt"

func main() {
	// var + type
	var variable1 string = "Variable1"

	// type inferred
	var variable2 = "Variable2"

	// Without initial value
	var variable3 string
	variable3 = "Variable3"

	// with :=
	variable4 := "Variable4"

	fmt.Println(variable1, variable2, variable3, variable4)
}
```

## Difference Between `var` and `:=`

| `var` | `:=` |
|------|-----|
| Can be used **inside** and **outside** of functions | Can only be used **inside** functions |
| Variable declaration and value assignment **can be done separately** | Variable declaration and value assignment **cannot be done separately** (must be done in the same line) |

## Declaring multiple variables

```go
package main

import "fmt"

func main() {
	// Same type only
	var a, b, c int = 1, 2, 3

	// different types
	var d, name = 4, "Tamas"
	e, name2 := 5, "Muci"

	fmt.Println(a)
	fmt.Println(b)
	fmt.Println(c)
	fmt.Println(d)
	fmt.Println(e)
	fmt.Println(name)
	fmt.Println(name2)
}
```

**Declaration in a Block**

```go
package main

import "fmt"

func main() {
	var (
		a int
		b int    = 1
		c string = "hello"
	)

	fmt.Println(a)
	fmt.Println(b)
	fmt.Println(c)
}
```

## Constants

```go
package main

import "fmt"

func main() {
	var (
		a int
		b int    = 1
		c string = "hello"
	)

	fmt.Println(a)
	fmt.Println(b)
	fmt.Println(c)
}
```

# Type Conversion

```
type(value)
```

Use the `strconv` package (standard library).

| Function | Description | Example |
| -------- | ----------- | ------- |
| `strconv.Itoa(i)` | Convert `int` to `string` | `strconv.Itoa(42)` → `"42"` |
| `strconv.Atoi(s)` | Convert `string` to `int` | `strconv.Atoi("42")` → `42, nil` |
| `strconv.FormatInt(i, base)` | Convert `int64` to string using a base | `strconv.FormatInt(42, 2)` → `"101010"` |
| `strconv.ParseInt(s, base, bitSize)` | Convert string to `int64` using a base | `strconv.ParseInt("101010", 2, 64)` → `42, nil` |
| `strconv.FormatUint(i, base)` | Convert `uint64` to string using a base | `strconv.FormatUint(42, 16)` → `"2a"` |
| `strconv.ParseUint(s, base, bitSize)` | Convert string to `uint64` using a base | `strconv.ParseUint("42", 10, 64)` → `42, nil` |
| `strconv.FormatFloat(f, fmt, prec, bitSize)` | Convert `float` to string | `strconv.FormatFloat(3.14, 'f', 2, 64)` → `"3.14"` |
| `strconv.ParseFloat(s, bitSize)` | Convert string to `float64` | `strconv.ParseFloat("3.14", 64)` → `3.14, nil` |
| `strconv.FormatBool(b)` | Convert `bool` to string | `strconv.FormatBool(true)` → `"true"` |
| `strconv.ParseBool(s)` | Convert string to `bool` | `strconv.ParseBool("true")` → `true, nil` |

Example:

```go
package main

import (
    "fmt"
    "strconv"
)

func main() {
    // STRING → INT
    age, err := strconv.Atoi("25")
    if err != nil {
        fmt.Println(err)
        return
    }
    fmt.Println(age) // 25

    // INT → STRING
    ageStr := strconv.Itoa(25)
    fmt.Println(ageStr) // "25"

    // STRING → FLOAT
    price, err := strconv.ParseFloat("19.99", 64)
    if err != nil {
        fmt.Println(err)
        return
    }
    fmt.Println(price) // 19.99

    // FLOAT → STRING
    priceStr := strconv.FormatFloat(19.99, 'f', 2, 64)
    fmt.Println(priceStr) // "19.99"

    // STRING → BOOL
    active, err := strconv.ParseBool("true")
    if err != nil {
        fmt.Println(err)
        return
    }
    fmt.Println(active) // true

    // BOOL → STRING
    activeStr := strconv.FormatBool(true)
    fmt.Println(activeStr) // "true"
}
```


# Output Function

## `fmt.Print()`

The `Print()` function prints its arguments with their default format.

`Print()` inserts a space between the arguments if neither are strings.

```go
package main

import "fmt"

func main() {
	var a, b string = "Hello", "World"
	var c, d int = 1, 2

	fmt.Print(a)
	fmt.Print(b)

	fmt.Print("\n", a, "\n")
	fmt.Print(c, d)

	// HelloWorld
	// Hello
	// 1 2%
}
```

## `fmt.Println()`

The `Println()` function is similar to Print() with the difference that a whitespace is added between the arguments, and a newline is added at the end.

```go
package main

import "fmt"

func main() {
	var a, b string = "Hello", "World"
	var c, d int = 1, 2

	fmt.Println(a, b, c)
	fmt.Println(c, d)
	// Hello World 1
	// 1 2
}
```

## `fmt.Printf()`

The `Printf()` function first formats its argument based on the given formatting verb and then prints them.

Here we will use two formatting verbs:

- `%v` is used to print the value of the arguments
- `%T` is used to print the type of the arguments

```go
package main

import "fmt"

func main() {
	a := "Hello"
	b := 15

	fmt.Printf("a has value: \"%v\" and type: %T\n", a, a)
	fmt.Printf("b has value: \"%v\" and type: %T\n", b, b)
	// a has value: "Hello" and type: string
	// b has value: "15" and type: int
}
```

## Formatting Verbs for `Printf()`

### All data types

| Verb | Description                            |
| ---- | -------------------------------------- |
| `%v` | Prints the value in the default format |
| `%#v` | Prints the value in Go-syntax format   |
| `%T` | Prints the type of the value           |
| `%%` | Prints the `%` sign                     |

### Integer Formatting Verbs

| Verb  | Description                                |
| ----- | ------------------------------------------ |
| `%b`  | Base 2                                     |
| `%d`  | Base 10                                    |
| `%+d` | Base 10 and always show sign               |
| `%o`  | Base 8                                     |
| `%O`  | Base 8, with leading `0o`                   |
| `%x`  | Base 16, lowercase                         |
| `%X`  | Base 16, uppercase                         |
| `%#x` | Base 16, with leading `0x`                  |
| `%4d` | Pad with spaces (width 4, right justified) |
| `%-4d`| Pad with spaces (width 4, left justified)  |
| `%04d`| Pad with zeroes (width 4)                  |

### String Formatting Verbs

| Verb  | Description                                                 |
| ----- | ----------------------------------------------------------- |
| `%s`  | Prints the value as plain string                            |
| `%q`  | Prints the value as a double-quoted string                  |
| `%8s` | Prints the value as plain string (width 8, right justified)  |
| `%-8s`| Prints the value as plain string (width 8, left justified)   |
| `%x`  | Prints the value as hex dump of byte values                 |
| `% x` | Prints the value as hex dump with spaces                    |

### Boolean Formatting Verbs

| Verb | Description                                                        |
| ---- | ------------------------------------------------------------------ |
| `%t` | Prints the boolean value in `true` or `false` format (same as `%v`) |

### Float Formatting Verbs

| Verb   | Description                              |
| ------ | ---------------------------------------- |
| `%e`   | Scientific notation with `e` as exponent |
| `%f`   | Decimal point, no exponent               |
| `%.2f` | Default width, precision 2               |
| `%6.2f`| Width 6, precision 2                      |
| `%g`   | Exponent as needed, only necessary digits |

# Data types

## String, Raw String, Rune

### String

A string is a data type declared with the `string` keyword. It represents a sequence of bytes, typically used to store text.

The default value of a string is an empty string `""`.

Double quotes `" "` are used to represent strings.

### Raw String

A raw string is a string enclosed in backticks.

Unlike interpreted strings, raw strings do not process escape sequences such as `\n` or `\t`.

```go
package main

import "fmt"

func main() {
	var rawStr string = `Hello\n`
	var str string = "World"

	fmt.Print(rawStr, str)

	var multiLine = `
Hello
What is up`

	fmt.Println(multiLine)

	// Hello\nWorld
	// Hello
	// What is up
}
```

### Rune

A rune is a data type declared with the `rune` keyword. It represents a single Unicode code point (character).

A rune is an alias for `int32`, meaning it uses 32 bits (4 bytes).

The default value of a rune is `0`.

Single quotes (`' '`) are used to represent rune values.

```go
package main

import "fmt"

func main() {
	var char rune = 'A'

	fmt.Printf("char is %v, type is %T\n", char, char)
	// char is 65, type is int32
}
```

## Boolean

A boolean data type is declared with the `bool` keyword and can only take the values `true` or `false`.

The default value of a boolean data type is `false`.

```go
package main

import "fmt"

func main() {
	var b1 bool
	var b2 = true
	b3 := true

	fmt.Println(b1, b2, b3)
	// false true true
}
```

## Integer Data Types

The integer data type has two categories:

- **Signed integers** - can store both positive and negative values
- **Unsigned integers** - can only store non-negative values

The default type for integer is `int`. If you do not specify a type, the type will be `int`.

```go
package main

import "fmt"

func main() {
	x := 500
	y := -500

	fmt.Printf("x is %v of type %T\n", x, x)
	fmt.Printf("y is %v of type %T\n", y, y)
	// x is 500 of type int
	// y is -500 of type int
}
```

### Signed Integers

| Type   | Size                                     | Range                                                        |
| ------ | --------------------------------------- | ------------------------------------------------------------ |
| `int`  | Depends on platform (32 or 64 bits)     | -2147483648 to 2147483647 (32-bit) or -9223372036854775808 to 9223372036854775807 (64-bit) |
| `int8` | 8 bits / 1 byte                          | -128 to 127                                                   |
| `int16`| 16 bits / 2 bytes                         | -32768 to 32767                                               |
| `int32`| 32 bits / 4 bytes                        | -2147483648 to 2147483647                                     |
| `int64`| 64 bits / 8 bytes                        | -9223372036854775808 to 9223372036854775807                   |

```go
package main

import "fmt"

func main() {
	var x int8 = 127
	var y int8 = 128

	fmt.Printf("x int8 is %v\n", x)
	fmt.Printf("y int8 is %v\n", y)
	// # command-line-arguments
	// ./main.go:7:15: cannot use 128 (untyped int constant) as
	//
	//	int8 value in variable declaration (overflows)
}
```

### Unsigned Integers

| Type    | Size                                  | Range                                                        |
| ------- | ------------------------------------- | ------------------------------------------------------------ |
| `uint`  | Depends on platform (32 or 64 bits)  | 0 to 4294967295 (32-bit) or 0 to 18446744073709551615 (64-bit) |
| `uint8` | 8 bits / 1 byte                       | 0 to 255                                                     |
| `uint16`| 16 bits / 2 bytes                     | 0 to 65535                                                   |
| `uint32`| 32 bits / 4 bytes                    | 0 to 4294967295                                               |
| `uint64`| 64 bits / 8 bytes                    | 0 to 18446744073709551615                                     |

```go
package main

import "fmt"

func main() {
	var x uint8 = 127
	var y uint8 = -1

	fmt.Printf("x int8 is %v\n", x)
	fmt.Printf("y int8 is %v\n", y)

	// # command-line-arguments
	// ./main.go:7:16: cannot use -1 (untyped int constant) as uint8
	// value in variable declaration (overflows)
}
```

## Float Data Types

The float data types are used to store positive and negative numbers with a decimal point, like `35.3`, `-2.34`, or `3597.34987`.

The float data type has two keywords:


| Type      | Size    | Range                    |
| --------- | ------- | ------------------------ |
| `float32` | 32 bits | -3.4e+38 to 3.4e+38      |
| `float64` | 64 bits | -1.7e+308 to +1.7e+308   |

`-3.4e+38` means: $-3.4 \times 10^{38}$

The default type for float is `float64`. If you do not specify a type, the type will be `float64`.

# Arrays

## Syntax

```
array_name := [length]datatype{values} // here length is defined

or

array_name := [...]datatype{values} // here length is inferred
```

## Declaring Arrays

```go
package main

import "fmt"

func main() {
	// Length defined
	var arr1 = [3]int{1, 2, 3}

	// With :=
	arr2 := [5]int{4, 5, 6, 7, 8}

	//Typed
	var arr3 [3]int = [3]int{9, 10, 11}

	// Inferred length
	arr4 := [...]string{"Hello", "World"}

	fmt.Println(arr1)
	fmt.Println(arr2)
	fmt.Println(arr3)
	fmt.Println(arr4)
}
```

## Access Elements of an Array

```go
package main

import "fmt"

func main() {
	var arr1 = [3]int{1, 2, 3}

	fmt.Println(arr1[0])
	fmt.Println(arr1[1])
}
```

## Change Elements of an Array

```go
package main

import "fmt"

func main() {
	var arr1 = [3]int{1, 2, 3}

	fmt.Println(arr1)
	arr1[0] = 0
	fmt.Println(arr1)
}
```

## Array Initialization

```go
package main

import "fmt"

func main() {
	// Not initialized
	var arr1 [5]int
	arr2 := [5]int{}

	// Partially initialized
	arr3 := [5]int{1, 2}

	// Fully initialized
	arr4 := [5]int{1, 2, 3, 4, 5}

	fmt.Println(arr1)
	fmt.Println(arr2)
	fmt.Println(arr3)
	fmt.Println(arr4)

	// [0 0 0 0 0]
	// [0 0 0 0 0]
	// [1 2 0 0 0]
	// [1 2 3 4 5]
}
```

### Initialize Only Specific Elements

```go
package main

import "fmt"

func main() {
	arr1 := [5]int{1: 10, 2: 40}

	fmt.Println(arr1)
	// [0 10 40 0 0]
}
```

## Find the Length of an Array

```go
package main

import "fmt"

func main() {
	arr1 := [4]int{1, 2, 3, 4}
	arr2 := [...]int{1, 2, 3, 4, 5}

	fmt.Println(len(arr1))
	fmt.Println(len(arr2))
	// 4
	// 5
}
```

# Slices

Slices are similar to arrays, but are more powerful and flexible.

Like arrays, slices are also used to store multiple values of the same type in a single variable.

However, unlike arrays, **the length of a slice can grow and shrink as you see fit**.

In Go, there are several ways to create a slice:

- Using the `[]datatype{values}` format
- Create a slice from an array
- Using the `make()` function

## Create a Slice With []datatype{values}

- `len()` function - returns the length of the slice (the number of elements in the slice)
- `cap()` function - returns the capacity of the slice (the number of elements the slice can grow or shrink to)

```go
package main

import "fmt"

func main() {
	slice1 := []int{}
	slice2 := []int{1, 2, 3}

	arr1 := [3]int{1, 2, 3}

	fmt.Printf("slice1 value: %v; type: %T; length: %v; capacity: %v\n", slice1, slice1, len(slice1), cap(slice1))

	fmt.Printf("slice2 value: %v; type: %T; length: %v; capacity: %v\n", slice2, slice2, len(slice2), cap(slice2))

	fmt.Printf("arr1 value: %v; type: %T; length: %v; capacity: %v\n", arr1, arr1, len(arr1), cap(arr1))

	// slice1 value: []; type: []int; length: 0; capacity: 0
	// slice2 value: [1 2 3]; type: []int; length: 3; capacity: 3
	// arr1 value: [1 2 3]; type: [3]int; length: 3; capacity: 3
}
```

## Create a Slice from an Array

```go
package main

import "fmt"

func main() {
	arr1 := [5]int{1, 2, 3, 4, 5}
	slice1 := arr1[1:4]

	fmt.Printf("%v\t%T\n", arr1, arr1)
	fmt.Printf("%v\t\t%T\n", slice1, slice1)
	// [1 2 3 4 5]     [5]int
	// [2 3 4]         []int
}
```

## `make()`

### Syntax

```
slice_name := make([]type, length, capacity)
```

### Example

```go
package main

import "fmt"

func main() {
	slice1 := make([]int, 5, 10)
	fmt.Printf("slice1 = %v\n", slice1)
	fmt.Printf("length = %d\n", len(slice1))
	fmt.Printf("capacity = %d\n", cap(slice1))

	fmt.Println("")

	// capacity omitted
	slice2 := make([]int, 5)
	fmt.Printf("slice2 = %v\n", slice2)
	fmt.Printf("length = %d\n", len(slice2))
	fmt.Printf("capacity = %d\n", cap(slice2))

	// slice1 = [0 0 0 0 0]
	// length = 5
	// capacity = 10
	//
	// slice2 = [0 0 0 0 0]
	// length = 5
	// capacity = 5
}
```

## Access/Change Elements of a Slice

```go
package main

import "fmt"

func main() {
	slice1 := []int{1, 2, 3}
	fmt.Println(slice1[0])
	slice1[0] = 0
	fmt.Println(slice1[0])
	// 1
	// 0
}
```

## Append Elements to a Slice

### Syntax

```
slice_name = append(slice_name, element1, element2, ...)
```

### Append elements

```go
package main

import "fmt"

func main() {
	slice1 := []int{1, 2, 3}
	fmt.Printf("slice1 = %v\n", slice1)
	fmt.Printf("length = %d\n", len(slice1))
	fmt.Printf("capacity = %d\n", cap(slice1))
	fmt.Println()

	slice1 = append(slice1, 4, 5)
	fmt.Printf("slice1 = %v\n", slice1)
	fmt.Printf("length = %d\n", len(slice1))
	fmt.Printf("capacity = %d\n", cap(slice1))
}

// slice1 = [1 2 3]
// length = 3
// capacity = 3

// slice1 = [1 2 3 4 5]
// length = 5
// capacity = 6
```

### Append One Slice to Another Slice

Notice the `...`. It is necessary.

```go
package main

import "fmt"

func main() {
	slice1 := []int{1, 2, 3}
	fmt.Printf("slice1 = %v\n", slice1)
	fmt.Printf("length = %d\n", len(slice1))
	fmt.Printf("capacity = %d\n", cap(slice1))
	fmt.Println()

	slice2 := []int{4, 5}

	slice1 = append(slice1, slice2...)
	fmt.Printf("slice1 = %v\n", slice1)
	fmt.Printf("length = %d\n", len(slice1))
	fmt.Printf("capacity = %d\n", cap(slice1))
}

// slice1 = [1 2 3]
// length = 3
// capacity = 3

// slice1 = [1 2 3 4 5]
// length = 5
// capacity = 6
```

## Change the length of a Slice

```go
package main

import "fmt"

func main() {
	arr1 := [6]int{9, 10, 11, 12, 13, 14} // An array
	myslice1 := arr1[1:5]                 // Slice array
	fmt.Printf("myslice1 = %v\n", myslice1)
	fmt.Printf("length = %d\n", len(myslice1))
	fmt.Printf("capacity = %d\n", cap(myslice1))
	fmt.Println()

	myslice1 = arr1[1:3] // Change length by re-slicing the array
	fmt.Printf("myslice1 = %v\n", myslice1)
	fmt.Printf("length = %d\n", len(myslice1))
	fmt.Printf("capacity = %d\n", cap(myslice1))
	fmt.Println()

	myslice1 = append(myslice1, 20, 21, 22, 23) // Change length by appending items
	fmt.Printf("myslice1 = %v\n", myslice1)
	fmt.Printf("length = %d\n", len(myslice1))
	fmt.Printf("capacity = %d\n", cap(myslice1))
	fmt.Println()
}

// myslice1 = [10 11 12 13]
// length = 4
// capacity = 5

// myslice1 = [10 11]
// length = 2
// capacity = 5

// myslice1 = [10 11 20 21 22 23]
// length = 6
// capacity = 10
```

## Memory Efficiency

When using slices, Go loads all the underlying elements into the memory.

If the array is large and you need only a few elements, it is better to copy those elements using the `copy()` function.

The `copy()` function creates a new underlying array with only the required elements for the slice. This will reduce the memory used for the program.

The distinction is that **the entire underlying array remains in memory** unless you use `copy()`.

### Syntax

The `copy()` function takes in two slices `dest` and `src`, and copies data from `src` to `dest`. It returns the number of elements copied.

```
copy(dest, src)
```

### Example

```go
package main

import "fmt"

func main() {
	numbers := []int{1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15}

	// Original Slice
	fmt.Printf("numbers = %v\n", numbers)
	fmt.Printf("length = %d\n", len(numbers))
	fmt.Printf("capacity = %d\n", cap(numbers))
	fmt.Println()

	// No copy used
	noCopySlice := numbers[:len(numbers)-10]
	fmt.Printf("noCopySlice = %v\n", noCopySlice)
	fmt.Printf("length = %d\n", len(noCopySlice))
	fmt.Printf("capacity = %d\n", cap(noCopySlice))
	fmt.Println()

	// The first element changes for both numbers and noCopySlice
	noCopySlice[0] = 0
	fmt.Println("[0] changed from 1 to 0")
	fmt.Printf("noCopySlice = %v\n", noCopySlice)
	fmt.Printf("numbers = %v\n", numbers)
	fmt.Println()

	// Create copy with only needed numbers
	neededNumbers := numbers[:len(numbers)-10]
	numbersCopy := make([]int, len(neededNumbers))
	copy(numbersCopy, neededNumbers)

	numbersCopy[0] = 1

	fmt.Println("numbersCopy[0] changed back to 1")
	fmt.Printf("noCopySlice = %v\n", noCopySlice)
	fmt.Printf("numbers = %v\n", numbers)
	fmt.Printf("numbersCopy = %v\n", numbersCopy)
	fmt.Printf("length = %d\n", len(numbersCopy))
	fmt.Printf("capacity = %d\n", cap(numbersCopy))
}
```

**Output:**

```
numbers = [1 2 3 4 5 6 7 8 9 10 11 12 13 14 15]
length = 15
capacity = 15

noCopySlice = [1 2 3 4 5]
length = 5
capacity = 15

[0] changed from 1 to 0
noCopySlice = [0 2 3 4 5]
numbers = [0 2 3 4 5 6 7 8 9 10 11 12 13 14 15]

numbersCopy[0] changed back to 1
noCopySlice = [0 2 3 4 5]
numbers = [0 2 3 4 5 6 7 8 9 10 11 12 13 14 15]
numbersCopy = [1 2 3 4 5]
length = 5
capacity = 5
```

# Operators

## Arithmetic Operators

| Operator | Name           | Description                            | Example |
| -------- | -------------- | -------------------------------------- | ------- |
| +        | Addition       | Adds together two values               | x + y   |
| -        | Subtraction    | Subtracts one value from another       | x - y   |
| *        | Multiplication | Multiplies two values                  | x * y   |
| /        | Division       | Divides one value by another           | x / y   |
| %        | Modulus        | Returns the division remainder         | x % y   |
| ++       | Increment      | Increases the value of a variable by 1 | x++     |
| --       | Decrement      | Decreases the value of a variable by 1 | x--     |

## Assignment Operators

| Operator | Example | Same As    |
| -------- | ------- | ---------- |
| =        | x = 5   | x = 5      |
| +=       | x += 3  | x = x + 3  |
| -=       | x -= 3  | x = x - 3  |
| *=       | x *= 3  | x = x * 3  |
| /=       | x /= 3  | x = x / 3  |
| %=       | x %= 3  | x = x % 3  |
| &=       | x &= 3  | x = x & 3  |
| \|=      | x \|= 3 | x = x \| 3 |
| ^=       | x ^= 3  | x = x ^ 3  |
| >>=      | x >>= 3 | x = x >> 3 |
| <<=      | x <<= 3 | x = x << 3 |

## Comparison Operators

| Operator | Name                     | Example |
| -------- | ------------------------ | ------- |
| ==       | Equal to                 | x == y  |
| !=       | Not equal                | x != y  |
| >        | Greater than             | x > y   |
| <        | Less than                | x < y   |
| >=       | Greater than or equal to | x >= y  |
| <=       | Less than or equal to    | x <= y  |

## Logical Operators

| Operator | Name        | Description                                             | Example            |
| -------- | ----------- | ------------------------------------------------------- | ------------------ |
| &&       | Logical and | Returns true if both statements are true                | x < 5 && x < 10   |
| \|\|     | Logical or  | Returns true if one of the statements is true           | x < 5 \|\| x < 4   |
| !        | Logical not | Reverse the result, returns false if the result is true | !(x < 5 && x < 10) |

## Bitwise Operators

| Operator | Name                 | Description                                                                                             | Example |
| -------- | -------------------- | ------------------------------------------------------------------------------------------------------- | ------- |
| &        | AND                  | Sets each bit to 1 if both bits are 1                                                                   | x & y   |
| \|       | OR                   | Sets each bit to 1 if one of two bits is 1                                                              | x \| y  |
| ^        | XOR                  | Sets each bit to 1 if only one of two bits is 1                                                         | x ^ y   |
| <<       | Zero fill left shift | Shift left by pushing zeros in from the right                                                           | x << 2  |
| >>       | Signed right shift   | Shift right by pushing copies of the leftmost bit in from the left, and let the rightmost bits fall off | x >> 2  |

# Conditions

## `if`, `else`, `else if`

```go
package main

import "fmt"

func main() {
	num := 36
	num2 := 10

	if num > 100 {
		fmt.Println("Bigger than 100")
	} else if num > 10 && num2 > 40 {
		fmt.Println("Num is bigger than 10, num2 bigger than 40")
	} else if num > 40 || !(num2 == 10) {
		fmt.Println("num2 is 10, num is unknown")
	} else {
		if !(num == 35) {
			fmt.Println("num is not 35")
		} else {
			fmt.Println("num is 35")
		}
	}
}
```

## `switch`

The `switch` statement in Go is similar to the ones in C, C++, Java, JavaScript, and PHP. The difference is that **it only runs the matched case so it does not need a break statement**.

### Single-case

```go
package main

import "fmt"

func main() {
	day := 8

	switch day {
	case 1:
		fmt.Println("Monday")
	case 2:
		fmt.Println("Tuesday")
	case 3:
		fmt.Println("Wednesday")
	case 4:
		fmt.Println("Thursday")
	case 5:
		fmt.Println("Friday")
	case 6:
		fmt.Println("Saturday")
	case 7:
		fmt.Println("Sunday")
	default:
		fmt.Println("Not a weekday")
	}
}
```

### Multi-case

```go
package main

import "fmt"

func main() {
	day := 5

	switch day {
	case 1, 3, 5:
		fmt.Println("Odd weekday")
	case 2, 4:
		fmt.Println("Even weekday")
	case 6, 7:
		fmt.Println("Weekend")
	default:
		fmt.Println("Invalid day of day number")
	}
}
```

# For Loops

## Basics

The `for` loop is the only loop available in Go.

The `continue` statement is used to skip one or more iterations in the loop. It then continues with the next iteration in the loop.

The `break` statement is used to break/terminate the loop execution.

```go
package main

import "fmt"

func main() {
	for i := 0; i < 5; i++ {
		if i == 0 {
			continue
		} else if i == 4 {
			break
		}
		fmt.Println(i)
	}
}
```

## `range`

The `range` keyword is used to more easily iterate through the elements of an array, slice or map. **It returns both the index and the value**.

```
for index, value := range array|slice|map {
   // code to be executed for each iteration
}
```

```go
package main

import "fmt"

func main() {
	fruits := [3]string{"orange", "banana", "strawberry"}

	for i, val := range fruits {
		fmt.Printf("%v\t%v\n", i, val)
	}
	// 0       orange
	// 1       banana
	// 2       strawberry
}
```

To only show the value or the index, you can omit the other output using an underscore `_`.

```go
package main

import "fmt"

func main() {
	fruits := [3]string{"orange", "banana", "strawberry"}

	for _, val := range fruits {
		fmt.Printf("%v\n", val)
	}
	// orange
	// banana
	// strawberry
}
```

# Functions

## Basics

```go
package main

import "fmt"

func main() {
	introduceSelf("Tamas", 25)
	introduceSelf("Muci", 10)

	fmt.Println(addNums(1, 2))
}

// No return value
func introduceSelf(firstName string, age int) {
	fmt.Printf("My name is %v, I'm %v years old\n", firstName, age)
}

// With return value
func addNums(num1 int, num2 int) int {
	return num1 + num2
}
```

## Named Return Values

```go
package main

import "fmt"

func main() {
	fmt.Println(addNums(1, 2))
	fmt.Println(addNums2(2, 2))
	fmt.Println(addNums3(3, 2))
}

// Named return
func addNums(num1 int, num2 int) (result int) {
	result = num1 + num2
	return
}

// Named return 2
func addNums2(num1 int, num2 int) (result int) {
	result = num1 + num2
	return result
}

// Not named return
func addNums3(num1 int, num2 int) int {
	result := num1 + num2
	return result
}
```

## Multiple Return Values

```go
package main

import "fmt"

func addAndSubtract(x int, y int) (add int, subtract int) {
	add = x + y
	if x > y {
		subtract = x - y
	} else if y > x {
		subtract = y - x
	} else {
		subtract = x - y
	}
	return
}

func exponentiation(x int) (int, int) {
	exponent2 := x * x
	exponent3 := x * x * x
	return exponent2, exponent3
}

func main() {
	a, b := addAndSubtract(10, 15)
	fmt.Println(a, b)
	e2, e3 := exponentiation(2)
	fmt.Println(e2, e3)
}
```

## Variadic Functions

Go supports variadic functions, which accept multiple arguments of the same type.

```go
func addAll(nums ...int) (result int) {
	for _, n := range nums {
		result += n
	}

	return
}

func main() {
	nums := []int{2, 2, 6}

	result1 := addAll(1, 2, 3)
	result2 := addAll(nums...)

	fmt.Println(result1)
	fmt.Println(result2)
}
```

# Recursion

```go
package main

import "fmt"

func addXTimes(num int, times int) (result int) {
	if times == 0 {
		return 0
	}

	result = num + addXTimes(num, times-1)
	return
}

func main() {
	result := addXTimes(10, 9)
	fmt.Println(result)
}
```

# Struct

A struct (short for structure) is used to create a collection of members of different data types, into a single variable.

While arrays are used to store multiple values of the same data type into a single variable, structs are used to store multiple values of different data types into a single variable.

A struct can be useful for grouping data together to create records.

## Declare a Struct

```
type struct_name struct {
  member1 datatype;
  member2 datatype;
  member3 datatype;
  ...
}
```

```go
type Person struct {
	name string
	age int
	hobby string
}
```

## Access Struct Members

```go
package main

import "fmt"

type Person struct {
	name  string
	age   int
	hobby string
}

func main() {
	var pers1 Person
	var pers2 Person

	pers1.name = "Muci"
	pers1.age = 10
	pers1.hobby = "Eating"

	pers2.name = "Ocsi"
	pers2.age = 9
	pers2.hobby = "Jumping"

	fmt.Println("Name:", pers1.name)
	fmt.Println("Age:", pers1.age)
	fmt.Println("Hobby:", pers1.hobby)
	fmt.Println()
	fmt.Println("Name:", pers2.name)
	fmt.Println("Age:", pers2.age)
	fmt.Println("Hobby:", pers2.hobby)
}
```

## Pass Struct as Function Arguments

```go
package main

import "fmt"

type Person struct {
	name  string
	age   int
	hobby string
}

func main() {
	var pers1 Person
	var pers2 Person

	pers1.name = "Muci"
	pers1.age = 10
	pers1.hobby = "Eating"

	pers2.name = "Ocsi"
	pers2.age = 9
	pers2.hobby = "Jumping"

	printPersonInfo(pers1)
	printPersonInfo(pers2)

}

func printPersonInfo(pers Person) {
	fmt.Println("Name:", pers.name)
	fmt.Println("Age:", pers.age)
	fmt.Println("Hobby:", pers.hobby)
	fmt.Println()
}
```

## Initialize using a struct literal

```go
package main

import "fmt"

type Person struct {
	name  string
	age   int
	hobby string
}

func main() {
	pers1 := Person{
		name:  "Muci",
		age:   10,
		hobby: "Eating",
	}

	pers2 := Person{
		name:  "Ocsi",
		age:   9,
		hobby: "Jumping",
	}

	printPersonInfo(pers1)
	printPersonInfo(pers2)

}

func printPersonInfo(pers Person) {
	fmt.Println("Name:", pers.name)
	fmt.Println("Age:", pers.age)
	fmt.Println("Hobby:", pers.hobby)
	fmt.Println()
}
```

# Maps

Maps are used to store data values in **key:value pairs**.

Each element in a map is a **key:value pair**.

A map is an **unordered** and **changeable collection** that does not allow duplicates.

The length of a map is the number of its elements. You can find it using the `len()` function.

The default value of a map is `nil`.

Maps hold references to an underlying hash table.

Go has multiple ways for creating maps.

## Create Maps

```
var a = map[KeyType]ValueType{key1:value1, key2:value2,...}
b := map[KeyType]ValueType{key1:value1, key2:value2,...}

var a = make(map[KeyType]ValueType)
b := make(map[KeyType]ValueType)
```

```go
package main

import "fmt"

func main() {
	pers1 := map[string]string{"name": "Muci", "age": "10"}

	var pers2 = map[string]string{"name": "Ocsi", "age": "9"}

	var pers3 = make(map[string]string)
	pers3["name"] = "Tamas"
	pers3["age"] = "25"

	fmt.Printf("pers1:\t%v\n", pers1)
	fmt.Printf("pers2:\t%v\n", pers2)
	fmt.Printf("pers2:\t%v\n", pers3)
}
```

## Add, Update, Remove Elements

```
delete(map_name, key)
```

```go
package main

import "fmt"

func main() {
	pers1 := map[string]string{"name": "Muci", "age": "9"}

	pers1["hobby"] = "Eating"
	pers1["gender"] = "male"
	pers1["age"] = "10"

	fmt.Println(pers1)

	delete(pers1, "gender")

	fmt.Println(pers1)
}
```

## Check For Specific Elements in a Map

```
val, ok :=map_name[key]
```

```go
package main

import "fmt"

func main() {
	pers1 := map[string]string{"name": "Muci", "age": "9"}

	val1, ok1 := pers1["name"]
	val2, ok2 := pers1["gender"]

	// Only checking whether key exists
	_, ok3 := pers1["hobby"]

	fmt.Println(val1, ok1)
	fmt.Println(val2, ok2)
	fmt.Println(ok3)
	// Muci true
	//  false
	// false
}
```

## Maps Are References

Maps are references to hash tables.

If two map variables refer to the same hash table, changing the content of one variable affect the content of the other.

```go
package main

import "fmt"

func main() {
	pers1 := map[string]string{"name": "Muci", "age": "9"}

	pers2 := pers1

	fmt.Println("Before:")
	fmt.Println(pers1)
	fmt.Println(pers2)
	fmt.Println()

	pers2["name"] = "Ocsi"

	fmt.Println("After:")
	fmt.Println(pers1)
	fmt.Println(pers2)
	fmt.Println()
}
```

## Iteration over Maps

```go
package main

import "fmt"

func main() {
	pers1 := map[string]string{"name": "Muci", "age": "9", "hobby": "eating"}

	// No specific order
	for k, v := range pers1 {
		fmt.Printf("%v : %v\n", k, v)
	}

	fmt.Println()

	// Specific order
	var neededKeys []string
	neededKeys = append(neededKeys, "name", "age")

	for _, val := range neededKeys {
		fmt.Printf("%v : %v\n", val, pers1[val])
	}
}
```

## Allowed Key Types

The map key can be of any data type for which the equality operator `==` is defined. These include:

- Booleans
- Numbers
- Strings
- Arrays
- Pointers
- Structs
- Interfaces (as long as the dynamic type supports equality)

Invalid key types are:

- Slices
- Maps
- Functions

These types are invalid because the equality operator `==` is not defined for them.

## Allowed Value Types

The map values can be **any** type.
