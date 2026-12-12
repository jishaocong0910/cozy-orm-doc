---
title: Basic Executors
weight: 3
---

# Basic Executors

Use the basic executors to run SQL you write yourself. `Query` handles statements that return rows, and `Mutation` handles statements that report how many rows they affected. Both can [get generated keys](../get_generated_key/#using-the-basic-executors).

## Executors

### Query

Call `db.Query[E](ctx)` to execute a `SELECT` or another statement that returns rows. The type argument `E` must be a struct that CozyORM can map, such as an entity or a [tuple](../../entity/tuple/). The executor calls `sql.Stmt.QueryContext`.

| Method | Behavior |
| --- | --- |
| {{<code>}}BuildSql(func(b *orm.SQLBuilder)){{</code>}} | Supplies the callback that [builds the statement](#sql-builder). |
| `Map(...*E)` | Maps successive rows into existing entities. See [Get Generated Keys](../get_generated_key/#using-the-basic-executors). |
| `Do() ([]*E, error)` | Runs the statement and returns the mapped rows, unless you supplied destinations with `Map`. |

*Example*

```go
users, _ := db.Query[User](nil).BuildSql(func(b *orm.SQLBuilder) {
	b.Text("SELECT id, name, email FROM user WHERE id = 1")
}).Do()
```

### Mutation

Call `db.Mutation(ctx)` to execute an `INSERT`, `UPDATE`, or `DELETE` statement. The executor calls `sql.Stmt.ExecContext`.

| Method | Behavior |
| --- | --- |
| {{<code>}}BuildSql(func(b *orm.SQLBuilder)){{</code>}} | Supplies the callback that [builds the statement](#sql-builder). |
| `MapIdentity[E](...*E)` | Specifies which entities receive generated IDs. See [Get Generated Keys](../get_generated_key/#using-the-basic-executors). |
| `Do() (int64, error)` | Runs the statement and returns the number of rows affected. |

*Example*

```go
affected, _ := db.Mutation(nil).BuildSql(func(b *orm.SQLBuilder) {
	b.Text("UPDATE user SET name = 'Alice' WHERE id = 1")
}).Do()
```

## SQL Builder

Use `orm.SQLBuilder` to assemble SQL and bind arguments as you go. Its methods can be chained.

### Text

`Text` appends a SQL fragment exactly as written. This PostgreSQL example updates only fields whose values are non-`nil`.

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
			b.Text(sep).Text("name = $" + strconv.Itoa(i)).Args(user.Name)
			i++
			sep = ", "
		}
		if user.Email != nil {
			b.Text(sep).Text("email = $" + strconv.Itoa(i)).Args(user.Email)
			i++
			sep = ", "
		}
		if user.Status != nil {
			b.Text(sep).Text("status = $" + strconv.Itoa(i)).Args(user.Status)
			i++
			sep = ", "
		}
		b.Text(" WHERE id = $" + strconv.Itoa(i)).Args(user.Id)
	}).Do()
	// Example SQL
	// UPDATE "user" SET name = $1, email = $2 WHERE id = $3
	//
	// Arguments
	// $1="Alex" $2="alex@example.com" $3=1
}
```

### Quote

`Quote` appends an identifier using the database handle's `IdentifierDelimiter` setting. This example builds on `Text` by using `Quote` for table and column names.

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
		b.Text("UPDATE ").Quote("user").Text(" SET")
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
	// Example SQL
	// UPDATE "user" SET "name" = $1, "email" = $2 WHERE "id" = $3
	//
	// Arguments
	// $1="Alex" $2="alex@example.com" $3=1
}
```

### Arg

`Arg` appends a parameter placeholder and binds its value in the same call. The handle's `ParamPrefix` setting determines the placeholder syntax. This example builds on `Quote` by replacing manually written placeholders and `Args` calls with `Arg`.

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
		DBType: orm.DBType_.PostgreSQL, // Use PostgreSQL's numbered placeholders.
	}.Build()

	user := &User{
		Id:    new(int64(1)),
		Name:  new("Alex"),
		Email: new("alex@example.com"),
	}

	db.Mutation(nil).BuildSql(func(b *orm.SQLBuilder) {
		sep := " "
		b.Text("UPDATE ").Quote("user").Text(" SET")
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
	// Example SQL
	// UPDATE "user" SET "name" = $1, "email" = $2 WHERE "id" = $3
	//
	// Arguments
	// $1="Alex" $2="alex@example.com" $3=1
}
```

### Args

`Args` adds values to the argument list. Use it when the SQL text already contains the placeholders.

*Example*

```go
db.Query[User](nil).BuildSql(func(b *orm.SQLBuilder) {
	b.Text(`SELECT * FROM "user" WHERE id = $1 AND status = $2`)
	b.Args(1, 2)
}).Do()
```

### ForEach

`ForEach` writes a SQL fragment for each element of a slice. You can specify a separator and optional text to write before and after the list.

Call `ForEach(sep, items, handler)` with a callback of type `func(i int, item T)`. It receives the index and value of each element. Use one of the following builder methods to construct `sep`.

| Method | Behavior |
| --- | --- |
| `Sep(separator string)` | Writes the separator between elements. |
| `SepWrap(open, separator, close string)` | Also writes `open` before the list and `close` after it, even for an empty slice. |
| `SepWrapOpt(open, separator, close string)` | Works like `SepWrap` for a nonempty slice and writes nothing for an empty slice. |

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
	// Example SQL
	// SELECT id, name, email FROM "user" WHERE id IN($1, $2, $3)
	//
	// Arguments
	// $1=101 $2=102 $3=103
}
```

### Accept

`Accept` delegates part of the statement to a reusable SQL writer.

Pass a value that implements `orm.SQLWriter`. Its `WriteSQL(*orm.SQLBuilder)` method writes the fragment to the current builder.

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
	// Example SQL
	// SELECT id, name, email FROM user WHERE id = 1
}
```

### Cancel

Call `Cancel` to skip execution and return a `nil` error. Return from the builder callback immediately afterward.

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

Call `Error(err)` to skip execution and have `Do` return the supplied error. Return from the builder callback immediately afterward.

*Example*

```go
func main() {
	// ...

	var ids []int64

	users, err := db.Query[User](nil).BuildSql(func(b *orm.SQLBuilder) {
		if len(ids) == 0 {
			b.Error(errors.New("no IDs supplied"))
			return
		}
		b.Text("SELECT id, name, email FROM user WHERE id IN")
		b.ForEach(b.SepWrap("(", ",", ")"), ids, func(_ int, item int64) {
			b.Arg(item)
		})
	}).Do()
	// users=[]*User{}, err="no IDs supplied"
}
```
