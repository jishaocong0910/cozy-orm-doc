# CozyORM

CozyORM is a lightweight ORM for Go. Its chainable API lets you write SQL directly or generate it from Go structs for several SQL dialects.

## Features

- **Method chaining.** Go 1.27 generic methods let you specify an entity type and configure an operation in a single call chain.
- **Small API.** Use `Query` and `Mutation` to execute your own SQL, or use the built-in executors for common CRUD operations.
- **Dynamic SQL.** Build statements with the parameter placeholders and identifier quoting your database expects.
- **Generated keys.** Get database-generated keys after an insert and store them in the corresponding entity fields.
- **Custom type mapping.** Define how your Go types map to database values.
- **Transaction propagation.** Pass a context to reuse the same database code inside and outside a transaction.
- **Tuples.** Map a small set of result columns by position without defining a struct for each query.
- **Code generation.** Generate Go entity types from an existing database schema.

## Tested Drivers

- github.com/go-sql-driver/mysql v1.11.0
- github.com/sijms/go-ora/v2 v2.9.0
- github.com/godror/godror v0.51.5
- github.com/jackc/pgx/v5 v5.13.0
- github.com/lib/pq v1.12.3
- github.com/microsoft/go-mssqldb v1.12.0
- modernc.org/sqlite v1.64.0
- github.com/mattn/go-sqlite3 v1.14.55
