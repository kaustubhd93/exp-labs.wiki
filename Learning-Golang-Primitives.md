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
