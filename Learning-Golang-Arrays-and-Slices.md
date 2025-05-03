
## Arrays

- The size will always remain fixed.
- Syntax
```go
var_name := [no_of_elements]datatype{}
```
- example
```go
grades := [4]int{56,78,89,61}
var students [3]string  // Will be initialised to an empty array.
```

## Slices

- size is variable here.
- Syntax
```go
var_name := []datatype{}
```
- Example
```go
var a []int // Initialised to an empty slice.
```
- Slices point to the actual memory address unlike arrays.