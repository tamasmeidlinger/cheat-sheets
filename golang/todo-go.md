# String formattings

## indexed arguments

```go
fmt.Printf("num4: %[1]v\tlength: %[1]v\tcapacity: %[1]v\n", *num4)

fmt.Printf("num4: %[1]v\tlength: %[2]v\tcapacity: %[3]v\n",
    *num4, len(*num4), cap(*num4))
```

## Save formatted string

```go
result := fmt.Sprintf("num4: %v\tlength: %v\tcapacity: %v",
    *num4, len(*num4), cap(*num4))

fmt.Println(result)
```
