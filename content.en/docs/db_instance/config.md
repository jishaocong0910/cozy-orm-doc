---
title: Configuration
weight: 2
---

# Configuration

## Configuration options

Set the following fields on `orm.Config` before calling `Build`.

| Field | Type | Description |
| --- | --- | --- |
| `RawDB` | `*sql.DB` | The database connection pool. Required. |
| `Logger` | `orm.Logger` | Receives SQL log messages and diagnostics. See [Logger](../../log/logger/). |
| `SqlLogLevel` | `orm.LogLevel` | Log level for SQL statements. Choose a value from `orm.LogLevel_`. |
| `TabNameMapper` | `*orm.NameMapper` | Maps entity type names to table names. Defaults to lowercase snake case. See [Name mapping](#name-mapping). |
| `ColNameMapper` | `*orm.NameMapper` | Maps struct field names to column names. Defaults to lowercase snake case. See [Name mapping](#name-mapping). |
| `DBType` | `orm.DBType` | Select a database from `orm.DBType_` to configure `ParamPrefix`, `GetGeneratedKeyMode`, `PageMode`, and `IdentifierDelimiter` for its dialect. Supported databases are MySQL, PostgreSQL, Oracle, SQL Server, and SQLite. For Oracle, table names default to uppercase snake case. |
| `ParamPrefix` | `string` | Prefix for parameter placeholders. An empty prefix produces `?`. With a prefix, placeholders are numbered from 1, as in `:1`, `:2` or `$1`, `$2`. |
| `GetGeneratedKeyMode` | `orm.GetGeneratedKeyMode` | Determines how inserts retrieve generated keys. Choose a value from `orm.GetGeneratedKeyMode_`. See [Retrieving generated keys](../../execute/get_generated_key/). |
| `PageMode` | `orm.PageMode` | Selects the pagination syntax. See [Pagination modes](#pagination-modes) for the values of `orm.PageMode_`. |
| `IdentifierDelimiter` | `orm.IdentifierDelimiter` | Selects how the SQL builder quotes identifiers. See [Identifier delimiters](#identifier-delimiters) for the values of `orm.IdentifierDelimiter_`. |
| `ColumnPolicyConfigs` | `orm.ColumnPolicyConfigs` | Defines [column policies](../column_policy/) for the advanced executors. |

## Enums

CozyORM exposes enum values through package variables whose names end in an underscore. Access a value by name, for example `orm.DBType_.MySQL`.

> [!TIP]
>
> For details on the enum implementation, see the [enum project](https://github.com/jishaocong0910/enum).

## Pagination modes

Choose a value from `orm.PageMode_` to control the SQL that `Find` generates for pagination.

| Mode | SQL syntax |
| --- | --- |
| `LimitOffset` | `LIMIT count OFFSET offset` |
| `OffsetFetch` | `OFFSET offset ROWS FETCH NEXT count ROWS ONLY` |

## Identifier delimiters

Choose a value from `orm.IdentifierDelimiter_` to quote table and column names.

| Value | Example |
| --- | --- |
| `Backtick` | `` `user` `` |
| `DoubleQuote` | `"user"` |
| `Bracket` | `[user]` |

## Name mapping

Create a mapper with `orm.NewNameMapper()` and chain the rules you need. The mapper applies them in the order you specify.

| Method | Effect |
| --- | --- |
| `LowerCamelCase` | Converts the name to `lowerCamelCase`. |
| `LowerSnakeCase` | Converts the name to `lower_snake_case`. |
| `LowerFirstLiteral` | Lowercases the first character. |
| `UpperCamelCase` | Converts the name to `UpperCamelCase`. |
| `UpperSnakeCase` | Converts the name to `UPPER_SNAKE_CASE`. |
| `UpperFirstLiteral` | Uppercases the first character. |
| `AddPrefix` | Adds a prefix. |
| `AddSuffix` | Adds a suffix. |
| `SubPrefix` | Removes a prefix if present. |
| `SubSuffix` | Removes a suffix if present. |

*Example*

```go
type UserInfo struct {
	Id        *int64
	UserId    *int64
	AvatarUrl *string
}

func main() {
	// ...

	db := orm.Config{
		RawDB:         rawDB,
		DBType:        orm.DBType_.MySQL,
		TabNameMapper: orm.NewNameMapper().LowerSnakeCase().AddPrefix("tb_"),
	}.Build()

	db.FindOne[UserInfo](nil).Cond(func(c *orm.Cond) {
		c.Eq("id", 1)
	}).Do()
	// Equivalent SQL
	// SELECT id, user_id, avatar_url FROM tb_user_info WHERE id = 1
}
```
