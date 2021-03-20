# Key points

## defer

- Used to delay execution of a statement until the function exits
- Useful to group "open" and "close" functions together.
    - Be careful in loops
- Run in LIFO (last in first out) order
- Arguments evaluated at the time of defer is executed, not at the time of called function execution.

## panic() and recover()

- panic() can be used in situations where you don't know what will happen at run time and the program cannot recover from it.
- Function stops executing further but all the defer statements used before it will still fire.
- If panic is not handled, program will exit.
- recover() can be used to recover from panics in case your program knows how to. It has to be used with the defer statement because when panic is called the program execution stops but it sill fires defer statements, this is where you can recover from it.


