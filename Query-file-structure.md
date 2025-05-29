Queries can be stored in the `go-get-tickets/queries/` dir organized by either the table they affect or purpose they serve.

Example file structure:

```
--queries/
  --users/
    --getUserById.sql
  --tickets/
    --getTicketById.sql
```

To use them in a query we can use the embed package. (https://pkg.go.dev/embed)

Using a query file:

```go
package main

//go:embed queries/users/getUserById.sql
var getUserById string

func main() {
    // do something with getUserById 
}
```