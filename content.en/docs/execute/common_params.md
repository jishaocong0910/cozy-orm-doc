---
title: Common Options
weight: 2
---

# Common Options

Every executor takes a `ctx context.Context` argument. CozyORM passes it to the [logger](../../log/logger/) and [column policies](../../db_instance/column_policy/) and uses it for [transaction propagation](../../transaction/propagation/). If `ctx` is `nil`, CozyORM uses `context.Background()`.

Pass the context when you create the executor so it can locate the current transaction and access request-scoped values.

Configure the rest of the operation by chaining methods. All executors support the following options.

| Method | Behavior |
| --- | --- |
| `Must()` | Panics with the original error if the operation fails. By default, `Do` returns the error to the caller. |
| `Description(string)` | Adds a description of the operation to its SQL log entry. |
| `SqlLogLevel(orm.LogLevel)` | Overrides the handle's `SqlLogLevel` for this operation. Choose a value from the [`orm.LogLevel_` enum](../../db_instance/config/#enums). Set it to `orm.LogLevel_.UNDEFINED` to suppress routine SQL logging for this call. Errors are still logged. |

*Example*

```go
db.FindOne[User](ctx).Description("look up user by ID").Cond(func(c *orm.Cond) {
	c.Eq("id", 1)
}).Do()
```
