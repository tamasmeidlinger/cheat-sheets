# Conversions

## Representation

```go
decimal := 8
binary := 0b1000
hexadecimal := 0x08

fmt.Println(decimal)     // 8
fmt.Println(binary)      // 8
fmt.Println(hexadecimal) // 8
```

```go
decimal := 157

fmt.Printf("%b\n", decimal) // 10011101
fmt.Printf("%d\n", decimal) // 157
fmt.Printf("%x\n", decimal) // 9d
fmt.Printf("%X\n", decimal) // 9D
```

## `strconv`

### `strconv.FormatInt()`

Converts from integer to string.

`FormatInt` takes an `int64` and the base you want to use.

```go
number := 157

binary := strconv.FormatInt(int64(number), 2)
hexa := strconv.FormatInt(int64(number), 16)

fmt.Printf("Type: %T; %v\n", binary, binary)
fmt.Printf("Type: %T; %v\n", hexa, hexa)
// Type: string; 10011101
// Type: string; 9d
```

### `strconv.ParseInt()`

Converts strings into integers.

```
strconv.ParseInt(string, base, bitSize)
```

```go
// Binary
binary, err := strconv.ParseInt("1000", 2, 64)
if err != nil {
    panic(err)
}

// Hexa
hexa, err := strconv.ParseInt("000f", 16, 64)
if err != nil {
    panic(err)
}

// Decimal
decimal, err := strconv.ParseInt("35", 10, 64)
if err != nil {
    panic(err)
}

fmt.Println(binary)  // 8
fmt.Println(hexa)    // 15
fmt.Println(decimal) // 35
```

Using base `0` automatically detects prefixes.

```go
binary, _ := strconv.ParseInt("0b1000", 0, 64)
hexadecimal, _ := strconv.ParseInt("0x08", 0, 64)

fmt.Println(binary)      // 8
fmt.Println(hexadecimal) // 8
```

# Bitwise operators

| Operator | Name | Purpose |
|---|---|---|
| `&` | AND | Both bits must be 1 |
| `\|` | OR | At least one bit must be 1 |
| `^` | XOR | Bits must be different |
| `^` (unary) | NOT | Inverts all bits |
| `&^` | AND NOT | Clears bits using a mask |
| `<<` | Left shift | Moves bits left |
| `>>` | Right shift | Moves bits right |

| Goal | Go operation | Formula |
|---|---|---|
| Check bit | AND | `value & mask` |
| Set bit | OR | `value \| mask` |
| Clear bit | AND NOT | `value &^ mask` |
| Toggle bit | XOR | `value ^ mask` |

| Normal operation | Compound assignment |
|---|---|
| `x = x & mask` | `x &= mask` |
| `x = x \| mask` | `x |= mask` |
| `x = x ^ mask` | `x ^= mask` |
| `x = x &^ mask` | `x &^= mask` |
| `x = x << 2` | `x <<= 2` |
| `x = x >> 2` | `x >>= 2` |

```go
a := 0b0011
b := 0b1001

and := a & b
or := a | b
xor := a ^ b
not := ^a
andNot := a &^ b
leftShiftA := a << 2
rightShiftA := a >> 2

fmt.Printf("AND: %v %04b\n", and, and)
fmt.Printf("OR: %v %04b\n", or, or)
fmt.Printf("xor: %v %04b\n", xor, xor)
fmt.Printf("not: %v %04b\n", not, not)
fmt.Printf("andNot: %v %04b\n", andNot, andNot)
fmt.Printf("left shift a: %v %04b\n", leftShiftA, leftShiftA)
fmt.Printf("right shift a: %v %04b\n", rightShiftA, rightShiftA)

// AND: 1 0001
// OR: 11 1011
// xor: 10 1010
// not: -4 -100
// andNot: 2 0010
// left shift a: 12 1100
// right shift a: 0 0000
```

# Bytes

## `byte`

`byte` is an alias for `uint8`

```go
var b byte = 65

fmt.Println(b) // 65
```

## `byte` Slices

```go
data := []byte{65, 66, 67}

fmt.Println(data) // [65 66 67]
```

These values correspond to ASCII characters:
| Decimal | Hexadecimal | Character |
|-------|---------|--------|
| 65 | 0x41 | A |
| 66 | 0x42 | B |
| 67 | 0x43 | C |

Print bytes as a string:

```go
fmt.Println(string(data)) // ABC
```

### Acessing individual bytes

```go
data := []byte{65, 66, 67}

fmt.Println(data[0]) // 65
fmt.Println(data[1]) // 66
fmt.Println(data[2]) // 67
```

```go
data := []byte{65, 66, 67}

fmt.Println(data[0:2]) // [65 66]
```
