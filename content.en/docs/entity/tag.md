---
title: Struct tags
weight: 3
---

# Struct tags

Use the `orm` struct tag to specify mapping options. Write options as `tag` or `tag=value` and separate multiple options with a semicolon, as in `orm:"column=id;pk;auto"`.

| Option | Description |
| --- | --- |
| `table` | Sets the table name, overriding `TabNameMapper`. Place this tag on a blank field declared as `_ struct{}` at the beginning of the entity struct. |
| `column` | Sets the column name for this field, overriding `ColNameMapper`. |
| `pk` | Marks the field as part of the primary key. |
| `auto` | Marks a database-generated column. When [generated key retrieval](../../execute/get_generated_key/) is configured, an insert can populate the field with the generated value. An optional value, as in `auto=2`, specifies the increment. It defaults to `1` and applies only to `FirstInsertId` and `LastInsertId`. |
| `ignore` | Excludes the field from mapping. |

*Example*

```go
type User struct {
	_        struct{}   `orm:"table=user"`
	Id       *int64     `orm:"column=id;pk;auto"`
	Name     *string    `orm:"column=name"`
	CreateAt *time.Time `orm:"column=create_at"`
	Extra    any        `orm:"ignore"`
}
```
