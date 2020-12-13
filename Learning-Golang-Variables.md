# Syntax to declare a variable

There are different ways to declare variables in Golang.

```go
// Declare first, assign value later
var name_of_variable datatype

// Declare and assign value at the same time
var name_of_variable datatype = value

// Direct assignment, data type is inferred.
name_of_variable := value
``` 

# Example 

```go
var i int
i = 1
``` 

```go
var i int = 1
``` 

```go
i := 1
```

# Key points

- In golang, assigning a variable but not using it anywhere throws an error directly. Golang does not allow to keep unused variables in it's code file.