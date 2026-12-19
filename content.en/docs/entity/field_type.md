---
title: Field Types
weight: 2
---

# Field Types

Entity fields must be exported pointers, slices, or maps so they can represent SQL `NULL` as `nil`. CozyORM skips embedded fields and unexported fields. It does not recursively map nested structs.

## Standard Go Types

CozyORM supports the following Go types and their aliases. It also supports new types based on any of the listed types except `time.Time`.

| Field kind | Supported types |
| --- | --- |
| Pointer | Pointers to `int`, `int8`, `int16`, `int32`, `int64`, `uint`, `uint8`, `uint16`, `uint32`, `uint64`, `float32`, `float64`, `bool`, `string`, byte arrays (`[N]byte`), and `time.Time`. |
| Slice | `[]byte` |
| Map | Requires a [custom type](#custom-types). |

*Example*

```go
type MyInt64 int64

type MyString = string

type MyStringPtr *string

type User struct {
	Id    *MyInt64
	Name  *MyString
	Email MyStringPtr
}
```

## Custom Types

### Valuer and Scanner

Types that implement both Go standard library interfaces `driver.Valuer` and `sql.Scanner` can be used directly with CozyORM. One example is `*decimal.Decimal` from `github.com/shopspring/decimal`.

*Example*

```go
import (
	"github.com/shopspring/decimal"
)

type Account struct {
	Id      *int64
	UserId  *int64
	Balance *decimal.Decimal
}
```

### Converter

Implement `orm.Converter[T]` to define how CozyORM converts between your Go type and a database value.

The type parameter `T` is the intermediate Go type used for conversion. It must be one of the standard types listed above. Where a pointer is supported, you can also use its element type. The return type of `ToArg` must match the parameter type of `ToField`.

| Method | Behavior |
| --- | --- |
| `ToArg() T` | Converts a Go value to a SQL argument. If the value is `nil`, CozyORM passes `nil` directly and skips the method call. You can use a value or pointer receiver. |
| `ToField(T)` | CozyORM scans a non-`NULL` column into `T`, then calls this method to populate the field. **Use a pointer receiver.** The receiver points to a zero value of your type. For SQL `NULL`, CozyORM sets the field to `nil` and skips the method call. |

> [!WARNING]
>
> A map's zero value is `nil`. If `ToField` assigns individual entries, initialize the map first. Assigning to a `nil` map panics.

*Example*

```go
import (
	"encoding/json"
	"strings"
)

// Product maps to a database row.
type Product struct {
	Id          *int64
	Name        *string
	Description *Description
	Tags        Tags
	SkuMap      SkuMap
}

// Description is a custom struct type stored as JSON.
type Description struct {
	Title string `json:"title"`
	Body  string `json:"body"`
}

// ToArg accepts either a value receiver or a pointer receiver.
func (d *Description) ToArg() string {
	// CozyORM calls ToArg only when d is non-nil.
	b, _ := json.Marshal(*d)
	return string(b)
}

// ToField requires a pointer receiver.
func (d *Description) ToField(src string) {
	// CozyORM calls ToField only for non-NULL values. Decode the value into d.
	json.Unmarshal([]byte(src), d)
}

// Tags is a custom slice type stored as a comma-separated string.
type Tags []string

func (p Tags) ToArg() string {
	return strings.Join(p, ",")
}

func (p *Tags) ToField(src string) {
	*p = strings.Split(src, ",")
}

// SkuMap is a custom map type stored as a JSON object.
type SkuMap map[string]string

func (s SkuMap) ToArg() *string {
	if b, err := json.Marshal(s); err == nil {
		return new(string(b))
	}
	return nil
}

func (s *SkuMap) ToField(src *string) {
	json.Unmarshal([]byte(*src), s)
}
```
