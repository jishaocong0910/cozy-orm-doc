---
title: Tuples
weight: 4
---

# Tuples

Use a tuple with the basic `Query` executor when you need only a few columns or computed values such as aggregates. A tuple maps columns by their position in the result set, so you can query them without defining a new entity type.

* `orm.Tuple[T]`
* `orm.Tuple2[T1, T2]`
* `orm.Tuple3[T1, T2, T3]`
* `orm.Tuple4[T1, T2, T3, T4]`
* `orm.Tuple5[T1, T2, T3, T4, T5]`
* `orm.Tuple6[T1, T2, T3, T4, T5, T6]`

The number of type arguments determines how many columns the tuple can hold. Each argument must be a supported [field type](../field_type/). For pointer types, you can also use the corresponding value type.

*Example*

```go
func main() {
	// ...

	emails, _ := db.Query[orm.Tuple2[int64, *string]](nil).BuildSql(func(b *orm.SQLBuilder) {
		b.Text("SELECT id, email FROM user WHERE id IN(1, 2, 3)")
	}).Do()

	for _, t := range emails {
		fmt.Println(t.Field1, t.Field2)
	}

	orders, _ := db.Query[orm.Tuple3[int64, int64, int64]](nil).BuildSql(func(b *orm.SQLBuilder) {
		b.Text("SELECT user_id, COUNT(*), SUM(order_amount) FROM `order` " +
			"WHERE status = 'paid' AND user_id IN(1, 2, 3) GROUP BY user_id")
	}).Do()

	for _, t := range orders {
		fmt.Println(t.Field1, t.Field2, t.Field3)
	}
}
```
