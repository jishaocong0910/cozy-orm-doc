---
title: 公共参数
weight: 2
---

# 公共参数

所有执行器都具有一个参数 `ctx`，类型为 `context.Context`，它会透传到[日志记录器](../../log/logger)、[字段策略](../../db_handler/column_policy)，用于[事务传播](../../transaction/propagation)。传入 `nil` 时，CozyORM 使用 `context.Background()`。

`ctx` 是执行器关联事务、传递上下文的关键，因此设计为在创建执行器时传入。

除了 `ctx` 之外，其他参数都是通过链式调用方法进行设置。所有执行器都提供以下方法。

| 方法                        | 描述                                                                                                                                                                                                                             |
|-----------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Must()`                    | 调用 `Must()` 后，`Do` 执行出错时会以原错误触发 panic。未调用 `Must()` 时，`Do` 返回错误。                                                                                                                                    |
| `Description(string)`       | 用于描述 SQL 业务，打印在 SQL 日志里。                                                                                                                                                                                           |
| `SqlLogLevel(orm.LogLevel)` | 指定 SQL 日志的级别。通过[枚举](../../db_handler/config/#枚举) `orm.LogLevel_` 选择。此设置仅对本次执行生效，优先于 `orm.Config.SqlLogLevel`。指定为 `orm.LogLevel_.UNDEFINED` 可关闭本次执行的正常 SQL 日志，错误日志仍会打印。 |

*Example*

```go
db.FindOne[User](ctx).Description("describe the SQL").Cond(func(c *orm.Cond) {
	c.Eq("id", 1)
}).Do()
```