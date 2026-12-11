---
title: 开启事务
weight: 1
---

# 开启事务

`orm.DB.Tx(ctx context.Context)` 返回一个用于管理事务生命周期的变量。调用该变量的 `Do` 方法，即可在事务中执行回调。若传给 `Tx` 的 `ctx` 为 `nil`，则使用 `context.Background()`。

| 方法                                                     | 描述                                                                                                                                                                             |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Must()`                                                 | 指示发生错误时 panic，并将原错误作为 panic 值（默认为返回错误）。                                                                                                                |
| `TxOptions(*sql.TxOptions)`                              | 设置事务选项。                                                                                                                                                                   |
| {{<code>}}Do(func(ctx context.Context) error){{</code>}} | 执行事务回调。如果回调发生 panic，`Do` 会 recover 并返回错误。将回调收到的 `ctx` 传给执行器，即可使执行器在事务中执行，详见[事务传播](../propagation)。 |

在同一个 `orm.DB` 上嵌套调用 `Tx` 时，把外层 `Do` 回调收到的 `ctx` 传给内层 `Tx`，内层调用就会加入外层事务。详见[事务传播](../propagation/)。

如果内层的 `Do` 返回错误，外层事务的回调应将该错误返回，让整个事务回滚。如果外层回调忽略错误并返回 `nil`，事务仍可能提交。

*Example*

```go
// 创建订单
func CreateOrder(normalCtx context.Context, order *Order, payment *Payment) error {
	return db.Tx(normalCtx).Do(func(ctx context.Context) error {
		// 把回调收到的 ctx 传给执行器，执行器才会在事务中执行。
		_, err := db.Insert[Order](ctx).Entities(order).Do()
		if err != nil {
			return err
		}

		// 触发panic时会recover并通过Do方法返回错误
		db.Insert[Payment](ctx).Must().Entities(payment).Do()

		/* 以下代码，是导致执行器不在事务中执行的错误示范 */

		// 没有传入ctx参数
		// _, err := db.Insert[Order](nil).Entities(order).Do()
		// if err != nil {
		//     return err
		// }

		// 传错ctx参数
		// _, err = db.Insert[TradeOrder](normalCtx).Entities(tradeOrder).Do()
		// if err != nil {
		//     return err
		// }
		return nil
	})
}
```