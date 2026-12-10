---
title: Transaction Propagation
weight: 2
---

# Transaction Propagation

Executors, transaction hooks, and nested `db.Tx(ctx).Do(...)` calls look in `ctx` for an active transaction (`*sql.Tx`) created by the same `orm.DB` handle. If they find one, they participate in that transaction.

Without a matching transaction, an executor runs outside the transaction, `db.TxHook(ctx)` cannot register a hook, and `db.Tx(ctx).Do(...)` starts a new transaction and passes it to the callback through its context.

> [!TIP]
> Call `db.InTx(ctx)` to check whether the context carries an active transaction for this database handle.

*Example*

```go
// Create the order and deduct inventory in the same transaction.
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

// DeductInventory joins the caller's transaction or starts one of its own.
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
			InventoryId: inventory.Id,
			OrderId:     order.Id,
			Stock:       order.Quantity,
			StockBefore: inventory.Stock,
			StockAfter:  new(remainingStock),
			Operation:   new("deduct"),
		}).Do()
		return nil
	})
}
```
