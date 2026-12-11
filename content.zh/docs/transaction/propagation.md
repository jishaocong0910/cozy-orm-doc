---
title: 事务传播
weight: 2
---

# 事务传播

开启事务、执行器执行 SQL 或注册事务钩子时，CozyORM 都会检查 `ctx` 中是否有由同一个 `orm.DB` 开启且尚未结束的事务（`*sql.Tx`）。如果有，开启事务会加入该事务，执行器在事务中执行 SQL，钩子将注册到事务上。

如果没有这样的事务，开启事务会自动创建（`*sql.Tx`），并通设置到 `ctx` 传递该事务，而执行器在事务外执行 SQL，事务钩子会注册失败。

> [!TIP]
> 可以调用 `orm.DB.InTx` 判断 `ctx` 中是否有由当前 `orm.DB` 开启且尚未结束的事务。

*Example*

```go
// 创建订单同时扣减库存，DeductInventory函数将在相同事务中执行。
func CreateOrder(ctx context.Context, order *Order, payment *Payment) error {
	return db.Tx(ctx).Do(func(ctx context.Context) error {
		db.Insert[Order](ctx).Must().Entities(order).Do()
		db.Insert[Payment](ctx).Must().Entities(payment).Do()
		err := DeductInventory(ctx, order)
		if err != nil {
			return err
		}
		return nil
	})
}

// 扣减库存
func DeductInventory(ctx context.Context, order *Order) error {
	return db.Tx(ctx).Do(func(ctx context.Context) error {
		inventory, _ := db.FindOne[Inventory](ctx).Must().Cond(func(c *orm.Cond) {
			c.Eq("sku_id", order.SkuId)
		}).LastClause("FOR UPDATE").Do()

		remainingStock := *inventory.Stock - *order.Quantity
		if remainingStock < 0 {
			return errors.New("not enough stock")
		}

		db.Update[Inventory](ctx).Must().Assignment(func(a *orm.Assignment) {
			a.SetValue("stock", remainingStock)
		}).Cond(func(c *orm.Cond) {
			c.Eq("id", inventory.Id)
		}).Do()

		db.Insert[InventoryLog](ctx).Must().Entities(&InventoryLog{
			InventoryId:    inventory.Id,
			OrderId: order.Id,
			Stock:          order.Quantity,
			StockBefore:    inventory.Stock,
			StockAfter:     new(remainingStock),
			Operation:      new("deduct"),
		}).Do()
		return nil
	})
}
```