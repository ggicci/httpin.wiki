[github.com/gorilla/mux](https://github.com/gorilla/mux) is

> A powerful HTTP router and URL matcher for building Go web servers

Use a "path" directive to extract path variables from `mux.Vars`:

```go
func init() {
	// Register an executor named "path" to call get key values from `mux.Vars` on your behalf.
	httpin.UseGorillaMux("path", mux.Vars)
}


type GetPostOfUserInput struct {
	Username string `in:"path=username"` // equivalent to `mux.Vars(r)["username"]`
	PostID   int64  `in:"path=pid"`
}
```