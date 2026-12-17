# String

String operations provided by the `strings` package.

```go
import "strings"
```

## `strings.TrimSpace()`

`strings.TrimSpace()` - returns a copy of the string with leading and trailing whitespace removed.

```go
str1 := " Hello, World "

trimmed := strings.TrimSpace(str1)

fmt.Printf("%#v\n", trimmed)
// "Hello, World"
```

## `strings.Trim()`

`strings.Trim()` - removes specified characters from the beginning and end of a string.

```go
str1 := "abHello, Worldba"

trimmed := strings.Trim(str1, "ba")

fmt.Printf("%#v\n", trimmed)
// "Hello, World"
```

## `strings.ReplaceAll()`

`strings.ReplaceAll()` - returns a new string with all occurrences of the old substring replaced by the new substring.

```go
str1 := "Hello, hello, everyone, llo"

replaced := strings.ReplaceAll(str1, "hello", "hi")
replaced2 := strings.ReplaceAll(str1, "llo", "hi")

fmt.Printf("%#v\n", replaced)
fmt.Printf("%#v\n", replaced2)
// "Hello, hi, everyone, llo"
// "Hehi, hehi, everyone, hi"
```

## `strings.Split()` / `strings.Fields()`

`strings.Split()` - splits a string into a slice using a specified separator.

`strings.Fields()` - splits on whitespace and handles consecutive whitespace automatically.

```go
dashedName := "example-dashed-name"
whitespaceName := "  example dashed name "

splitDashed := strings.Split(dashedName, "-")
splitWhitespace := strings.Split(whitespaceName, " ")

splitWhitespaceFields := strings.Fields(whitespaceName)

fmt.Printf("splitDashed: %v, len: %v\n", splitDashed, len(splitDashed))
fmt.Printf("splitWhitespace: %v, len: %v\n", splitWhitespace, len(splitWhitespace))
fmt.Printf("splitWhitespaceFields: %v, len: %v\n", splitWhitespaceFields, len(splitWhitespaceFields))

// splitDashed: [example dashed name], len: 3
// splitWhitespace: [  example dashed name ], len: 6
// splitWhitespaceFields: [example dashed name], len: 3
```

## `strings.Join()`

`strings.Join()` - joins a slice of strings into one string using a separator.

```go
mySlice := []string{"example", "dashed", "name"}

joinedSpace := strings.Join(mySlice, " ")
joinedNoSep := strings.Join(mySlice, "")
joinDashed := strings.Join(mySlice, "-")

fmt.Printf("%#v\n", joinedSpace)
fmt.Printf("%#v\n", joinedNoSep)
fmt.Printf("%#v\n", joinDashed)

// "example dashed name"
// "exampledashedname"
// "example-dashed-name"
```

## `strings.HasPrefix()`, `strings.HasSuffix()`

`strings.HasPrefix()` and `strings.HasSuffix()` - return a boolean indicating whether a string starts or ends with the specified substring.

```go
name := "Tamas"

fmt.Println(strings.HasPrefix(name, "t"))  // false
fmt.Println(strings.HasPrefix(name, "T"))  // true
fmt.Println(strings.HasPrefix(name, "To")) // false

fmt.Println(strings.HasSuffix(name, "as")) // true
fmt.Println(strings.HasSuffix(name, "i"))  // false
```

## `strings.Index()`

`strings.Index()` - returns the index of the first occurrence of a substring.

Returns `-1` if the substring is not found.

```go
developer := "Naomi"

result := strings.Index(developer, "N")
fmt.Println(result) // 0

city := "Los Angeles"
fmt.Println(strings.Index(city, "New")) // -1
```

## `strings.Count()`

`strings.Count()` - counts how many times a substring appears in a string.

```go
city := "Los Angeles"

fmt.Println(strings.Count(city, "e")) // 2
```

## `strings.ToUpper()`, `strings.ToLower()`

`strings.ToUpper()` and `strings.ToLower()` - convert a string to uppercase or lowercase.

```go
greeting := "hello World !"

fmt.Println(strings.ToUpper(greeting)) // HELLO WORLD !
fmt.Println(strings.ToLower(greeting)) // hello world !
```

## strings.Map()

`strings.Map()` - applies a function to each rune (Unicode code point) in a string and returns a new string.

```go
func translate(r rune) rune {
	switch r {
	case 't':
		return '1'
	case 'o':
		return '2'
	case 'm':
		return '3'
	case 'i':
		return '4'
	default:
		return r
	}
}

func main() {
	result := strings.Map(translate, "tomika")

	fmt.Println(result) // 1234ka
}
```

# Slices

## `copy()`

`copy()` copies elements from one slice into another slice.

```
copy(destination, source)
```

Insert an element at index `x`:

```go
nums := []int{1, 2, 4, 5, 6}

index := 2
value := 3

// Make room for one element
nums = append(nums, 0)
fmt.Println(nums)
// [1 2 4 5 6 0]

copy(nums[index+1:], nums[index:])
fmt.Println(nums)
// [1 2 4 4 5 6]

nums[index] = value
fmt.Println(nums)
// [1 2 3 4 5 6]
```

## `append()`

`append()` - adds one or more elements to the end of a slice and returns the resulting slice.

```go
numbers := []int{1, 2, 3, 4, 5}

numbers = append(numbers, 6)

fmt.Println(numbers) // [1 2 3 4 5 6]
```

Use the `...` **variadic expansion operator** to expand a slice into individual arguments

```go
numbers := []int{1, 2, 3, 4, 5}
evenNumbers := []int{6, 8, 10}

numbers = append(numbers, evenNumbers...)

fmt.Println(numbers) // [1 2 3 4 5 6 8 10]
```

## slices.Index()

`slices.Index()` - finds the first index where an element can be found in a slice.

```go
programmingLanguages := []string{"Rust", "Java", "Python", "C++"}

fmt.Println(slices.Index(programmingLanguages, "Java"))       // 1
fmt.Println(slices.Index(programmingLanguages, "JavaScript")) // -1
```

## `slices.Delete()`, `slices.DeleteFunc()`

`slices.DeleteFunc()` - removes elements matching a condition

`slices.Delete()` - removes element by index

`slices.Delete()` does not return the removed element.

```go
numbers := []int{1, 2, 3, 4, 5, 5}

numbers = slices.DeleteFunc(numbers, func(n int) bool {
    return n == 5
})

fmt.Println(numbers) // [1 2 3 4]
```

```go
numbers := []int{1, 2, 3, 4, 5, 6, 5}

index := slices.Index(numbers, 5)

if index != -1 {
    numbers = slices.Delete(numbers, index, index+1)
}

fmt.Println(numbers) // [1 2 3 4 6 5]
```

## `slices.Contains()`

`slices.Contains()` - checks whether a slice contains a particular element

```go
programmingLanguages := []string{"Python", "Java", "C++", "Rust"}

fmt.Println(slices.Contains(programmingLanguages, "Rust"))       // true
fmt.Println(slices.Contains(programmingLanguages, "JavaScript")) // false
```

## `slices.Sort()`

`slices.Sort()` - sorts the elements of a slice in ascending order.

**Important**: Sorts the slice in place. It does not return a new sorted slice.

```go
numbers := []int{19, 2, 35, 1, 67, 41}

slices.Sort(numbers)

fmt.Println(numbers) // [1 2 19 35 41 67]
```

## `slices.Reverse()`

`slices.Reverse()` - reverses the order of the elements in a slice.

```go
numbers := []int{6, 5, 4, 3, 2, 1}

slices.Reverse(numbers)

fmt.Println(numbers) // [1 2 3 4 5 6]
```
