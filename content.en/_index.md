# CozyORM

CozyORM is a lightweight ORM for Go. Its chainable API lets you write SQL directly or generate it from Go structs for several SQL dialects.

## Features

- **Method chaining.** Go 1.27 generic methods let you specify an entity type and configure an operation in a single call chain.
- **Small API.** Use `Query` and `Mutation` to execute your own SQL, or use the built-in executors for common CRUD operations.
- **Dynamic SQL.** Build statements with the parameter placeholders and identifier quoting your database expects.
- **Generated keys.** Retrieve database-generated keys after an insert and store them in the corresponding entity fields.
- **Custom type mapping.** Define how your Go types map to database values.
- **Transaction propagation.** Pass a context to reuse the same database code inside and outside a transaction.
- **Tuples.** Map a small set of result columns by position without defining a struct for each query.
- **Code generation.** Generate Go entity types from an existing database schema.

## Tested drivers

- github.com/go-sql-driver/mysql
- github.com/sijms/go-ora/v2
- github.com/godror/godror
- github.com/jackc/pgx/v5
- github.com/lib/pq
- github.com/microsoft/go-mssqldb
- modernc.org/sqlite
- github.com/mattn/go-sqlite3
