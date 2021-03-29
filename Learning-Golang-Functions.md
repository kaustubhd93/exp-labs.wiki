# Key points

- Basic syntax 
    ```go
    func foo() {
        // some code here...
    }
    ```
- Parameters : 
    - Comma delimited list of variables and types 
    ```go
    func foo(bar string, baz int)
    ```
- When pointers are passed in, the function can change the value in the caller. This doesn't apply to maps and slices as they already use pointers themselves.
- Use variadic parameters to send list of same types in 
    - Must be last in parameter
    - Received as a slice
    - ```go
      func foo(bar string, barz ...int)
      ```
- In return statements, when pointers are passed, it can return addresses of local variables. It is automatically promoted from local memory(stack) to shared memory(heap).
- Anonymous functions
    - Functions don't have names if they are:
        - immediately invoked
        ```go
        func (){
            // some code here
        }()
        ```
        - Assigned to a variable or passed as an argument to a function 
        ```go
        a := func() {
            // some code here
        }
        a()
        ```
- Methods are functions that execute in a context of a type.