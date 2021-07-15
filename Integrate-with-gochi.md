https://github.com/go-chi/chi

> lightweight, idiomatic and composable router for building Go HTTP services


## Use `With` method to involve the middleware


```go
package main

import (
	"encoding/json"
	"net/http"

	"github.com/ggicci/httpin"
	"github.com/go-chi/chi/v5"
)

type Authorization struct {
	// Decode from multiple sources, the former with higher priority
	Token string `in:"form=access_token;header=x-api-token;required"`
}

type Pagination struct {
	Page int `in:"form=page"`

	// Decode from multiple keys in the same source, the former with higher priority
	PerPage int `in:"form=per_page,page_size"`
}

type ListUsersInput struct {
	Gender   string `in:"form=gender"`
	AgeRange []int  `in:"form=age_range"`
	IsMember bool   `in:"form=is_member"`

	Pagination    // Embedded field works
	Authorization // Embedded field works
}

func ListUsers(rw http.ResponseWriter, r *http.Request) {
	input := r.Context().Value(httpin.Input).(*ListUsersInput)
	json.NewEncoder(rw).Encode(input)
}

func main() {
	r := chi.NewRouter()
	r.With(httpin.NewInput(ListUsersInput{})).Get("/users", ListUsers)

	http.ListenAndServe(":8080", r)
}
```

<details>
<summary>CLICK ME TO SEE CURL TEST OUTPUT</summary>
<p>

```bash
curl -sL http://localhost:8080/users
```

```json
{
    "error": "field required but missing",
    "field": "Token",
    "source": "required",
    "value": null
}
```

```bash
curl -sL -H"x-api-token: abc" http://localhost:8080/users
```

```json
{
    "AgeRange": null,
    "Gender": "",
    "IsMember": false,
    "Page": 0,
    "PerPage": 0,
    "Token": "abc"
}
```

```bash
curl -sL -H"x-api-token: abc" "http://localhost:8080/users?is_member=1&gender=female&page=3&per_page=20&age_range=18&age_range=50"
```

```json
{
    "AgeRange": [
        18,
        50
    ],
    "Gender": "female",
    "IsMember": true,
    "Page": 3,
    "PerPage": 20,
    "Token": "abc"
}
```

```bash
curl -sL -H"x-api-token: abc" "http://localhost:8080/users?is_member=yes&per_page=4&page=30"
```

```json
{
    "error": "strconv.ParseBool: parsing \"yes\": invalid syntax",
    "field": "IsMember",
    "source": "form",
    "value": "yes"
}
```


</p></details>

## Bring `chi.URLParam` to httpin by calling `UseGochiURLParam`

```go
func init() {
	// Register an executor named "gochi" to extract key values from `chi.URLParam`.
	httpin.UseGochiURLParam("gochi", chi.URLParam)
}

type GetArticleOfUserInput struct {
	Author    string `in:"gochi=author"`  // equivalent to chi.URLParam("author")
	ArticleID int64  `in:"gochi=articleID"`
}

func GetArticleOfUser(rw http.ResponseWriter, r *http.Request) {
	var input = r.Context().Value(Input).(*GetArticleOfUserInput)
	// ...
}

func main() {
	r := chi.NewRouter()
	r.With(httpin.NewInput()).Get("/{author}/p/{articleID}", GetArticleOfUser)
	// ...
}
```

