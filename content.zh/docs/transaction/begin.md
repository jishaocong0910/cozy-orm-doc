---
title: 开启事务
weight: 1
---

# 开启事务

`orm.DB.Tx(ctx context.Context)` 返回一个用于管理事务生命周期的变量。调用该变量的 `Do` 方法，即可在事务中执行回调函数。若传给 `Tx` 的 `ctx` 为 `nil`，则使用 `context.Background()`。

| 方法                                                     | 描述                                                                                                                                                                             |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Must()`                                                 | 指示发生错误时 panic，并将原错误作为 panic 值（默认为返回错误）。                                                                                                                |
| `TxOptions(*sql.TxOptions)`                              | 设置事务选项。                                                                                                                                                                   |
| {{<code>}}Do(func(ctx context.Context) error){{</code>}} | 业务处理函数，用于执行事务中的数据库操作，若发生 panic，会recover并返回错误。将业务处理函数的 `ctx` 参数传递给执行器，即可使执行器在事务中执行，详见[事务传播](../propagation)。 |

*Example*

```go
// 创建订单
func CreateOrder(normalCtx context.Context, order *Order, payment *Payment) error {
	return db.Tx(normalCtx).Do(func(ctx context.Context) error {
		// 业务处理函数的ctx参数必须传递给执行器，才能使其在事务中执行。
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