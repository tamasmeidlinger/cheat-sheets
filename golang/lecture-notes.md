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
