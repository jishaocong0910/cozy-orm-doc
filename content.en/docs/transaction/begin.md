---
title: Beginning a Transaction
weight: 1
---

# Beginning a Transaction

Call `db.Tx(ctx).Do(...)` with a callback containing the database operations you want to run in the same transaction. If `ctx` is `nil`, CozyORM uses `context.Background()`.

| Method | Behavior |
| --- | --- |
| `Must()` | Panics with the error that `Do` would otherwise return. |
| `TxOptions(*sql.TxOptions)` | Sets the options used when starting a new transaction. |
| {{<code>}}Do(func(ctx context.Context) error){{</code>}} | Runs the callback. When this call starts the transaction, a successful callback allows it to commit. An error or panic causes a rollback, and `Do` returns an error. Pass the callback's context to each executor that should participate. See [Transaction propagation](../propagation/). |

When you nest `Tx` calls on the same `orm.DB` handle, pass the `ctx` from the outer `Do` callback to the inner `Tx` call so it joins the same transaction. See [Transaction propagation](../propagation/).

If the inner `Do` method returns an error, return it from the outer callback to roll back the transaction. If the outer callback ignores the error and returns `nil`, the transaction can still commit.

*Example*

```go
// CreateOrder creates an order and records its payment in the same transaction.
func CreateOrder(normalCtx context.Context, order *Order, payment *Payment) error {
	return db.Tx(normalCtx).Do(func(ctx context.Context) error {
		// Pass the callback's context to each executor.
		_, err := db.Insert[Order](ctx).Entities(order).Do()
		if err != nil {
			return err
		}

		// If the insert panics, Do recovers the panic and returns an error.
		db.Insert[Payment](ctx).Must().Entities(payment).Do()

		/* The following examples show two ways an operation can escape this transaction. */

		// A nil context has no transaction.
		// _, err := db.Insert[Order](nil).Entities(order).Do()
		// if err != nil {
		//     return err
		// }

		// The original context does not carry the transaction started by this call.
		// _, err = db.Insert[TradeOrder](normalCtx).Entities(tradeOrder).Do()
		// if err != nil {
		//     return err
		// }
		return nil
	})
}
```
