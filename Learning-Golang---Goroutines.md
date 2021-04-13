# Summary

- Use `go` keyword in front of functional call for creating a goroutine.
- When using anonymous functions, pass data as local variables.
- Use `sync.WaitGroup` to wait for groups of goroutines to complete.
- Use `sync.Mutex` and `sync.RWMutex` to protect data access.
- By default, Go will use CPU threads equal to available cores.
- This can be changed using GOMAXPROCS. This will increase performance but too many threads can actually slow down your application.
- For GOMAXPROCS start with 1 and then increment accordingly by performing load testing. This will get you the no of MAXPROCS.

# Best Practices

- Don't create goroutines in libraries. Let the consumer control the concurrency.
- Check race conditions in goroutines before the build process. 
```
go run -race src/file.go
```