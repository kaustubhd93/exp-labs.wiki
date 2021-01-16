
## Naming convention
- Do not use all caps.
- use lowercase camelCase
- uppercase CamelCase, can be exportable. It will be visible to other packages.
```go
// Only visible to the local file
const localFileConstant string = "Constant Value with limited scope"

// Exportable constant
const GlobalConstant string = "Everyone can use this"
```

> source : https://stackoverflow.com/questions/22688906/go-naming-conventions-for-const

## Typed constants
```go
func main() {
        const a int = 45
	var b int16 = 78
        // below line gives an error saying, operation on mismatched types.
        fmt.Printf("%v, %T\n", a+b, a+b)
}
```

## Untyped constants
```go
func main() {
	const a = 45
	var b int16 = 78
        // Below line does not give an error.
	// What the compiler does is, it uses a as a constant and does not consider
	// it's type because it sees 45 + b and not a+b.
	// It just adds and the final result is the data type of b
        fmt.Printf("%v, %T\n", a+b, a+b)
	fmt.Printf("%v, %T\n", a, a)
}
```

## Enumerated constants 
```go
const (
	a = iota
	b
	c
)

const (
	d = iota
	e
)

func main() {
	fmt.Println(a)
	fmt.Println(b)
	fmt.Println(c)
	fmt.Println(d)
	fmt.Println(e)

}
```

## Enumeration expressions
> Will come back to this

## Summary

- Constants can be immutable but can be shadowed locally.
- Can be replaced by the compiler at compile time, the value must be calculable at compile time.
- Named like variables: 
    - PascalCase for exported constants 
    - camelCase for internal constants
- Typed constants work like immutable variables. Untyped constants work like literals, can interpolate with similar types.
