> [gin](https://github.com/gin-gonic/gin) Gin is a web framework written in Go (Golang). It features a martini-like API with performance that is up to 40 times faster thanks to httprouter. If you need performance and good productivity, you will love Gin.


## A custom [gin middleware](https://pkg.go.dev/github.com/gin-gonic/gin#readme-custom-middleware) for httpin

See the `BindInput` function in the sample code below:


```go
package main

import (
	"context"
	"errors"
	"net/http"

	"github.com/ggicci/httpin"
	"github.com/gin-gonic/gin"
)

// BindInput instances an httpin engine for a input struct as a gin middleware.
func BindInput(inputStruct interface{}) gin.HandlerFunc {
	engine, err := httpin.New(inputStruct)
	if err != nil {
		panic(err)
	}

	return func(c *gin.Context) {
		input, err := engine.Decode(c.Request)
		if err != nil {
			var invalidFieldError *httpin.InvalidFieldError
			if errors.As(err, &invalidFieldError) {
				c.AbortWithStatusJSON(http.StatusBadRequest, invalidFieldError)
				return
			}
			c.AbortWithStatus(http.StatusInternalServerError)
			return
		}

		ctx := context.WithValue(c.Request.Context(), httpin.Input, input)
		c.Request = c.Request.WithContext(ctx)
		c.Next()
	}
}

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

func ListUsers(c *gin.Context) {
	input := c.Request.Context().Value(httpin.Input).(*ListUsersInput)
	c.JSON(http.StatusOK, input)
}

func main() {
	r := gin.New()
	r.GET("/users", BindInput(ListUsersInput{}), ListUsers) // Bind the input struct with your API handler
	r.Run()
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