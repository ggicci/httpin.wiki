[github.com/gorilla/mux](https://github.com/gorilla/mux) is

> A powerful HTTP router and URL matcher for building Go web servers

Use a "path" directive to extract path variables from `mux.Vars`:

```go
func init() {
	// Register an executor named "path" to call get key values from `mux.Vars` on your behalf.
	httpin.UseGorillaMux("path", mux.Vars)
}

// Define your input struct.
type GetPostOfUserInput struct {
	Username string `in:"path=username"`
	PostID   int64  `in:"path=pid"`
}
```