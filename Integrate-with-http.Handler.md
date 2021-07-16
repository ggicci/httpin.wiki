[http.Handler](https://pkg.go.dev/net/http#Handler) comes from the Go native package [net/http](https://pkg.go.dev/net/http), represents a handler responds to an HTTP request.

## Use `httpin.NewInput` to create a middleware

We recommend using [justinas/alice](https://github.com/justinas/alice) to chain your middlewares.

```go
// Bind input vs. handler.
func init() {
	http.Handle("/users", alice.New(
		httpin.NewInput(ListUsersInput{}),
	).ThenFunc(ListUsers))
}

// Get your input instance with only ONE LINE of code.
func ListUsers(rw http.ResponseWriter, r *http.Request) {
	input := r.Context().Value(httpin.Input).(*ListUsersInput)

	// Do sth.
}
```