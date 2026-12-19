---
title: 字段类型
weight: 2
---

# 字段类型

实体中用于映射数据库列的字段必须是导出的指针、切片或 map，以便用 `nil` 表示 SQL `null`。CozyORM 会跳过嵌入字段和非导出字段，也不会递归映射嵌套结构体。

## Go 标准类型

支持以下 Go 标准类型及其别名。除 `time.Time` 外，也支持基于这些类型定义的新类型。

| 种类    | 标准类型                                                                                                                                                                      |
|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Pointer | 指针底层类型：`int`、`int8`、`int16`、`int32`、`int64`、`uint`、`uint8`、`uint16`、`uint32`、`uint64`、`float32`、`float64`、`bool`、`string`、`[N]byte`（数组）、`time.Time` |
| Slice   | `[]byte`                                                                                                                                                                      |
| Map     | （只支持自定义类型）                                                                                                                                                          |

*Example*

```go
type MyInt64Ptr *int64

type MyString = string

type User struct {
    Id           MyInt64Ptr
    Name         *MyString
	Email        *string
	PasswordHash []byte
	CreateAt     *time.Time
}
```

## 自定义类型

### Valuer&Scanner

同时实现 Go 内置的 `driver.Valuer` 和 `sql.Scanner` 的类型可以直接用于 CozyORM。例如 `github.com/shopspring/decimal` 库的 `*decimal.Decimal`。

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

CozyORM 还支持通过实现 `orm.Converter[T]` 接口，自定义类型与数据库列的值之间的转换方式。

泛型参数 `T` 是转换过程中的中间类型。它必须是上文支持的 Go 标准类型；为了方便，允许将指针类型写成对应的值类型。`ToArg` 的返回值类型与 `ToField` 的参数类型必须一致。

| 方法         | 描述                                                                                                                                                                                                                                                    |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ToArg() T`  | 将自定义类型的值转换为 SQL 参数值。自定义类型的值为 `nil` 时，不调用此方法，而是直接使用 `nil` 作为参数值。接收者可以是值或指针。                                                                                                                       |
| `ToField(T)` | 查询时，先将数据库列的值转换为 `T`，再调用此方法，将转换结果写入接收者。数据库列的值为 `null` 时，不调用此方法，而是将实体字段设为 `nil`。**该方法必须使用指针接收者**，调用 `ToField` 前，CozyORM 会创建一个指向自定义类型零值的指针，作为方法接收者。 |

> [!WARNING]
>
> 对于底层类型为 `map` 的自定义类型，调用 `ToField` 时，由于map的零值是 `nil`，直接通过 `m[key] = value` 写入键值会触发 panic。

*Example*

```go
import (
  "encoding/json"
  "strings"
)

// 实体
type Product struct {
	Id          *int64
	Name        *string
	Description *Description
    Tags        Tags
	SkuMap      SkuMap
}

// 自定义Struct类型
type Description struct {
	Title  string   `json:"title"`
	Body   string   `json:"body"`
}

// 此方法的接收者可以是值或指针
func (d *Description) ToArg() string {
    // 只有值不为 nil 时才会调用此方法，因此 d 一定不为 nil
	b, _ := json.Marshal(*d)
	return string(b)
}

// 此方法必须使用指针接收者
func (d *Description) ToField(src string) {
    // 数据库列的值不为 null 时才会调用此方法，将转换结果写入接收者
	json.Unmarshal([]byte(src), d)
}

// 自定义切片类型
type Tags []string

func (p Tags) ToArg() string {
    return strings.Join(p, ",")
}

func (p *Tags) ToField(src string) {
    *p = strings.Split(src, ",")
}

// 自定义Map类型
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
