- Boolean Type

```go
var variable_name bool = false
var variable_name bool = true
// below variable will be initialised to false by default.
var variable_name bool 
```

- Numeric Types
    - Integers
        - int, int8, int16, int32, int64
        - uint, uint8, uint16, uint32, uint64
        ```go
        n := 42
        var n int = 42
        var n uint16 = 42
        // uint => unsigned integer
        // int => signed integer
        ```
        - Adding an int and int8 is not allowed directly, it has to be typecasted. 
        - The data type for any operation should be the same.
    - Floating point numbers
        ```go
        // Below floating point number is initialised as a float64, by default when no type is mentioned it get initialised as a float64
        a := 4.9
        var b float32 = 4.9
        // Similarly we cannot directly use any operator between different float data types even though they are floats.
        ```
    - Complex numbers
        ```go
        a := 1 + 2i  
        b := 2 + 5.4i  
        fmt.Println(a + b)  
        ```


- Text Types

```go
	s := "Hello world!"
	// s[n] will give the corresponding ascii valie of the character.
	fmt.Printf("%v, %T\n", s[1], s[1])
	// Need to typecast it for displaying the character.
	fmt.Printf("%v,%T\n", string(s[1]), string(s[1]))
	q := "I am Go!"
	// Easy concatenation like Python.
	fmt.Println(s + q)
	// Can be parsed as a byte slice to functions.
	b := []byte(s)
	fmt.Printf("%v,%T\n", b, b)
	// A string is declared in double quotes.
	// A rune is declated in single quotes.
	// rune is an alias for int32 and is equivalent
	// to int32 in all ways. It is used, by convention,
	// to distinguish character values from integer values.
	spc := '1'
	fmt.Printf("%v,%T\n", spc, spc)
```