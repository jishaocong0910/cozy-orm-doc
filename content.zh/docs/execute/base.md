---
title: 基础执行器
weight: 3
---

# 基础执行器

基础执行器是 CozyORM 的核心功能，它通过自定义 SQL 执行，并且兼容数据库获取生成 Key 的机制。

## 执行器

### Query

`Query` 执行器使用 `orm.DB.Query[E]` 创建，其中泛型 `E` 必须是结构体，支持[预定义实体](../../entity/tuple)，用于执行 SELECT 语句，底层使用方法 `sql.Stmt.QueryContext` 执行。

| 方法                                                   | 描述                                                    |
|--------------------------------------------------------|---------------------------------------------------------|
| {{<code>}}BuildSql(func(b *orm.SQLBuilder)){{</code>}} | 构建 SQL 的回调，详见 [SQL 构建器](#sql-构建器)         |
| `Map(...*E)`                                           | 见[获取生成 Key](../get_generated_key#使用基础执行器)。 |
| `Do() ([]*E, error)`                                   | 执行 SQL 并返回实体。                                   |

*Example*

```go
users, _ := db.Query[User](nil).BuildSql(func(b *orm.SQLBuilder) {
	b.Text("SELECT id, name, email FROM user WHERE id = 1")
}).Do()
```

### Mutation

`Mutation` 执行器使用 `orm.DB.Mutation` 创建，用于执行 INSERT、UPDATE 和 DELETE 语句，底层使用方法 `sql.Stmt.ExecContext` 执行。

| 方法                                                   | 描述                                                    |
|--------------------------------------------------------|---------------------------------------------------------|
| {{<code>}}BuildSql(func(b *orm.SQLBuilder)){{</code>}} | 构建 SQL 的回调，详见 [SQL 构建器](#sql-构建器)         |
| `MapIdentity[E]( ...*E)`                               | 见[获取生成 Key](../get_generated_key#使用基础执行器)。 |
| `Do() (int64, error)`                                  | 执行 SQL 并返回影响行数。                               |

*Example*

```go   
affected, _ := db.Mutation(nil).BuildSql(func(b *orm.SQLBuilder) {
	b.Text("UPDATE user SET name = 'Alice' WHERE id = 1")
}).Do()
```

## SQL 构建器

`orm.SQLBuilder` 用于动态构建 SQL 语句和设置参数，提供了以下方法并支持链式调用：

### Text

按原样追加 SQL 片段。下面以 PostgreSQL 为例，只更新值不为 `nil` 的字段。

*Example*

```go
type User struct {
	Id     *int64
	Name   *string
	Email  *string
	Status *int8
}

func main() {
	// ...

	db := orm.Config{
		RawDB:  rawDB,
		DBType: orm.DBType_.PostgreSQL,
	}.Build()

	user := &User{
		Id:    new(int64(1)),
		Name:  new("Alex"),
		Email: new("alex@example.com"),
	}

	db.Mutation(nil).BuildSql(func(b *orm.SQLBuilder) {
		i := 1
		sep := " "
		b.Text(`UPDATE "user" SET`)
		if user.Name != nil {
			b.Text(sep).Text("name = $"+strconv.Itoa(i)).Args(user.Name)
			i++
			sep = ", "
		}
		if user.Email != nil {
			b.Text(sep).Text("email = $"+strconv.Itoa(i)).Args(user.Email)
			i++
			sep = ", "
		}
		if user.Status != nil {
			b.Text(sep).Text("status = $"+strconv.Itoa(i)).Args(user.Status)
			i++
			sep = ", "
		}
		b.Text(" WHERE id = $"+strconv.Itoa(i)).Args(user.Id)
	}).Do()
	// SQL示意：
	// UPDATE "user" SET name = $1, email = $2 WHERE id = $3
	//
	// 参数：
	// $1="Alex" $2="alex@example.com" $3=1
}
```

### Quote

用于追加表名、列名等标识符，并按 `orm.Config.IdentifierDelimiter` 的配置为它们添加界定符。下面沿用 `Text` 的示例，改用 `Quote` 处理表名和列名。

*Example*

```go
type User struct {
	Id     *int64
	Name   *string
	Email  *string
	Status *int8
}

func main() {
	// ...
	
	db := orm.Config{
		RawDB:  rawDB,
		DBType: orm.DBType_.PostgreSQL, // 自动配置IdentifierDelimiter参数
	}.Build()

	user := &User{
		Id:    new(int64(1)),
		Name:  new("Alex"),
		Email: new("alex@example.com"),
	}

	db.Mutation(nil).BuildSql(func(b *orm.SQLBuilder) {
		i := 1
		sep := " "
		b.Text("Update ").Quote("user").Text(" SET")
		if user.Name != nil {
			b.Text(sep).Quote("name").Text(" = $" + strconv.Itoa(i)).Args(user.Name)
			i++
			sep = ", "
		}
		if user.Email != nil {
			b.Text(sep).Quote("email").Text(" = $" + strconv.Itoa(i)).Args(user.Email)
			i++
			sep = ", "
		}
		if user.Status != nil {
			b.Text(sep).Quote("status").Text(" = $" + strconv.Itoa(i)).Args(user.Status)
			i++
			sep = ", "
		}
		b.Text(" WHERE ").Quote("id").Text(" = $" + strconv.Itoa(i)).Args(user.Id)
	}).Do()
	// SQL示意：
	// Update "user" SET "name" = $1, "email" = $2 WHERE "id" = $3
	//
	// 参数：
	// $1="Alex" $2="alex@example.com" $3=1
}
```

### Arg

添加参数占位符并绑定参数值。占位符的格式由 `orm.Config.ParamPrefix` 决定。下面沿用 `Quote` 的示例，用 `Arg` 代替手写占位符和调用 `Args`。

*Example*

```go
type User struct {
	Id     *int64
	Name   *string
	Email  *string
	Status *int8
}

func main() {
	// ...
	
	db := orm.Config{
		RawDB:  rawDB,
		DBType: orm.DBType_.PostgreSQL, // 自动配置ParamPrefix参数
	}.Build()

	user := &User{
		Id:    new(int64(1)),
		Name:  new("Alex"),
		Email: new("alex@example.com"),
	}

	db.Mutation(nil).BuildSql(func(b *orm.SQLBuilder) {
		sep := " "
		b.Text("Update ").Quote("user").Text(" SET")
		if user.Name != nil {
			b.Text(sep).Quote("name").Text(" = ").Arg(user.Name)
			sep = ", "
		}
		if user.Email != nil {
			b.Text(sep).Quote("email").Text(" = ").Arg(user.Email)
			sep = ", "
		}
		if user.Status != nil {
			b.Text(sep).Quote("status").Text(" = ").Arg(user.Status)
			sep = ", "
		}
		b.Text(" WHERE ").Quote("id").Text(" = ").Arg(user.Id)
	}).Do()
	// SQL示意：
	// Update "user" SET "name" = $1, "email" = $2 WHERE "id" = $3
	//
	// 参数：
	// $1="Alex" $2="alex@example.com" $3=1
}
```

### Args

当 SQL 文本已经写好占位符时，用 `Args` 按顺序传入对应的参数值。

*Example*

```go
db.Query[User](nil).BuildSql(func(b *orm.SQLBuilder) {
	b.Text(`SELECT * FROM "user" WHERE id = $1 AND status = $2`)
	b.Args(1, 2)
}).Do()
```

### ForEach

为切片中的每个元素拼接一个 SQL 片段，可以指定元素之间的分隔符以及整段的前后缀。

方法参数为 `(sep separate, items []T, handler func(i int, item T))`。遍历 `items`，对每个元素调用一次 `handler` 回调。回调的参数 `i` 为当前元素的索引，`item` 为当前元素。`sep` 通过 SQL 构建器的以下方法指定：

| 方法 | 描述 |
| --- | --- |
| `Sep(separator string)` | 在元素之间拼接分隔符。 |
| `SepWrap(open, separator, close string)` | 同时拼接前后缀，切片为空时仍拼接前后缀。 |
| `SepWrapOpt(open, separator, close string)` | 切片非空时与 `SepWrap` 相同，切片为空时不拼接任何内容。 |

*Example*

```go
func main() {
	// ...

	columns := []string{"id", "name", "email"}
	ids := []int64{101, 102, 103}
	var status []int8

	db.Query[User](nil).BuildSql(func(b *orm.SQLBuilder) {
		b.Text("SELECT ")
		b.ForEach(b.Sep(", "), columns, func(_ int, item string) {
			b.Text(item)
		})
		b.Text(` FROM "user" WHERE id IN`)
		b.ForEach(b.SepWrap("(", ", ", ")"), ids, func(_ int, item int64) {
			b.Arg(item)
		})
		b.ForEach(b.SepWrapOpt(" AND status IN(", ", ", " )"), status, func(_ int, item int8) {
			b.Arg(item)
		})
	}).Do()
	// SQL示意：
	// SELECT id, name, email FROM "user" WHERE id IN($1, $2, $3)
	//
	// 参数：
	// $1=101 $2=102 $3=103
}
```

### Accept

将部分 SQL 的拼接交给可复用的 `orm.SQLWriter`。

传入的值须实现 `WriteSQL(*orm.SQLBuilder)` 方法，将 SQL 片段写入当前构建器。

*Example*

```go
type ColumnsWriter struct {
	Columns []string
}

func (c ColumnsWriter) WriteSQL(b *orm.SQLBuilder) {
	b.ForEach(b.Sep(", "), c.Columns, func(_ int, item string) {
		b.Text(item)
	})
}

func main() {
	// ...

	columns := ColumnsWriter{Columns: []string{"id", "name", "email"}}

	db.Query[User](nil).BuildSql(func(b *orm.SQLBuilder) {
		b.Text("SELECT ").Accept(columns).Text(" FROM user WHERE id = 1")
	}).Do()
	// SQL示意：
	// SELECT id, name, email FROM user WHERE id = 1
}
```

### Cancel

取消 SQL 的执行，不会返回错误。调用该方法后应立即 `return`。

*Example*

```go
func main() {
	// ...

	var ids []int64

	users, err := db.Query[User](nil).BuildSql(func(b *orm.SQLBuilder) {
		if len(ids) == 0 {
			b.Cancel()
			return
		}
		b.Text("SELECT id, name, email FROM user WHERE id IN")
		b.ForEach(b.SepWrap("(", ",", ")"), ids, func(_ int, item int64) {
			b.Arg(item)
		})
	}).Do()
	// users=[]*User{}, err=nil
}
```

### Error

取消 SQL 的执行，并返回错误。调用该方法后应立即 `return`。

*Example*

```go
func main() {
	// ...

	var ids []int64

	users, err := db.Query[User](nil).BuildSql(func(b *orm.SQLBuilder) {
		if len(ids) == 0 {
			b.Error(errors.New("ids is empty"))
			return
		}
		b.Text("SELECT id, name, email FROM user WHERE id IN")
		b.ForEach(b.SepWrap("(", ",", ")"), ids, func(_ int, item int64) {
			b.Arg(item)
		})
	}).Do()
	// users=[]*User{}, err="ids is empty"
}
```
