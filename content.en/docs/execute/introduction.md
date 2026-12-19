---
title: Overview
weight: 1
---

# Executor

Create an executor by calling a method on your `orm.DB` handle. Chain methods to set options, then call `Do` to run the operation.

The **basic executors** run SQL you supply. The **advanced executors** generate SQL for common operations from the entity type and the options you specify.

*Basic Executors*

* `Query` executes a statement that returns rows and maps the results to Go values.
* `Mutation` executes an insert, update, or delete and returns the number of rows affected.

*Advanced Executors*

* `Find` retrieves multiple rows.
* `FindOne` retrieves a single row.
* `Insert` inserts one or more rows.
* `Update` updates matching rows.
* `UpdateBatch` updates multiple rows by primary key, with separate values for each row.
* `Delete` deletes matching rows.
* `DeleteSoftly` marks matching rows as deleted.
* `Count` counts matching rows.
