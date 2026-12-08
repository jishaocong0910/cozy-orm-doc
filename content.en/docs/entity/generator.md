---
title: Entity generator
weight: 5
---

# Entity generator

The `cozy-orm-gen` package reads your database schema and generates Go entity structs for the tables you choose.

## Installation

```shell
go get github.com/jishaocong0910/cozy-orm-gen
```

## Quick start

```go
package main

import (
	"database/sql"

	orm "github.com/jishaocong0910/cozy-orm"
	gen "github.com/jishaocong0910/cozy-orm-gen"

	_ "github.com/jackc/pgx/v5/stdlib"
)

func main() {
	db, err := sql.Open("pgx", "postgres://postgres:12345678@localhost:5432/postgres?sslmode=disable")
	if err != nil {
		panic(err)
	}

	gen.Config{
		DB:       db,
		DBType:   orm.DBType_.PostgreSQL,
		FilePath: "repo/entity",
		Tables:   []string{"user", "order"},
	}.Gen()
}
```

## Configuration options

Set the following fields on `gen.Config`, then call `Gen`.

| Field | Type | Description |
| --- | --- | --- |
| `DB` | `*sql.DB` | Database connection pool. Required. |
| `DBType` | `orm.DBType` | Select MySQL, PostgreSQL, Oracle, SQL Server, or SQLite from `orm.DBType_`. |
| `FilePath` | `string` | Output directory relative to the current working directory (`os.Getwd()`). Defaults to `entity`. |
| `CoverFile` | `bool` | Overwrite existing files when set to `true`. |
| `OmitNameTag` | `bool` | Omit the [`table` and `column` tags](../tag/) from generated structs. |
| `Tables` | `[]string` | Names of the tables to generate entities for. |
| `IgnoreColumns` | {{<code>}}map[string][]string{{</code>}} | Maps each table name to a list of columns to omit from its struct. |
| `EntityNamePrefix` | `string` | Prefix to add to generated entity type names. |
| `EntityNameSubfix` | `string` | Suffix to add to generated entity type names. |
| `TypeMappings` | `gen.TypeMappings` | Rules for mapping database column types to Go field types. |

## Custom type mappings

The generator provides default Go types for recognized column types. To use a different field type, edit the generated struct or define a rule in `TypeMappings` so that the generator applies it each time.

Create a rule with `gen.NewTypeMapping[T](columnType string)`. The generator uses the first matching rule.

The type argument `T` specifies the Go [field type](../field_type/). Where the field requires a pointer, you can specify the element type and the generator will add the pointer.

Write `columnType` as `data_type` or `data_type(parameter_list)`. Separate parameters with a comma or a space. The wildcard `%` matches any value for one parameter. In the second position, `_` matches a positive integer, such as a numeric scale greater than zero.

*Example*

```go
package main

import (
	"database/sql"

	"github.com/jackc/pgx/v5/pgtype"
	orm "github.com/jishaocong0910/cozy-orm"
	gen "github.com/jishaocong0910/cozy-orm-gen"
	"github.com/shopspring/decimal"

	_ "github.com/jackc/pgx/v5/stdlib"
)

func main() {
	db, err := sql.Open("pgx", "postgres://postgres:12345678@localhost:5432/postgres?sslmode=disable")
	if err != nil {
		panic(err)
	}

	gen.Config{
		DB:     db,
		DBType: orm.DBType_.PostgreSQL,
		Tables: []string{"user", "order"},
		// The first matching rule wins.
		TypeMappings: gen.TypeMappings{
			// Use *int64 for numeric columns with a scale of zero.
			gen.NewTypeMapping[int64]("numeric(%,0)"),
			// Use *decimal.Decimal for numeric columns with a positive scale.
			gen.NewTypeMapping[decimal.Decimal]("numeric(%, _)"),
			// Use the pgx driver's *pgtype.Time for time columns.
			gen.NewTypeMapping[pgtype.Time]("time"),
		},
	}.Gen()
}
```

> [!TIP]
>
> For types with precision and scale, such as `numeric`, `decimal`, and `number`, you can omit a scale of zero. Omit both parameters to match any precision and scale.
>
> - `decimal(10)` matches the same columns as `decimal(10, 0)`.
> - `decimal` matches the same columns as `decimal(%, %)`.
