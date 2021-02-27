# Maps

- Syntax
```go
var_name := map[key_datatype]value_datatype{
                key1: val1,
                key2: val2,
}
```
- example
```go
statePopulations := map[string]int{
                    "Maharashtra" : 999999,
                    "Goa": 3333,
                    "Gujarat": 4232435,
}

```

# Structs

- Structs can be a collection type that can contain key value pairs of different data type unlike arrays, slices and maps.
- They are analogous to dictionaries in Python.
- Syntax
```go
type struct_name struct {
    key1_name key1_datatype
    key2_name key2_datatype
    ...
}
```
- example 
```go
type Doctor struct {
    number int
    actorName string
    companions []string
    episodes []string
}
```