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
- Normally created as types, but anonymous structs are allowed.
- structs are value types
- No inheritance, but can use composition via embedding
- Tags can be added to struct fields to describe field
```go
// Animal ...
type Animal struct {
	// If we wanted to validate the length of the characters in the name field.
	// we can use tags. It is the meta data we can use for validation.
	// Refer this https://stackoverflow.com/questions/10858787/what-are-the-uses-for-tags-in-go
	Name   string `required_max: "100"`
	Origin string
}

func main() {
	fmt.Println("--------Tags in structs--------")
	stType := reflect.TypeOf(Animal{})
	field, _ := stType.FieldByName("Name")
	fmt.Println(field.Tag)
	// But what do we do with this tag? This will be decided by the vaildation
	// framework or logic we use. This tag value is meaningless to GO itself.
}
```