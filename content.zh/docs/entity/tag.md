---
title: 标签
weight: 3
---

# 标签

标签格式：`orm:"tag=value"`，多个标签时用 `;` 分隔。

| 标签   | 描述                                                                                                                                                                                                                    |
|--------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| table  | 映射的表名，只能用于实体的第一个字段，该字段须为 `_ struct{}`，标签指定的表名优先于 `orm.Config.TabNameMapper` 的映射结果。                                                                                                          |
| column | 映射的表字段名，标签指定的列名优先于 `orm.Config.ColNameMapper` 的映射结果。                                                                                                                                                         |
| pk     | 主键                                                                                                                                                                                                                    |
| auto   | 自动生成的字段。若配置了[获取生成 Key 模式](../../execute/get_generated_key)，插入记录后将返回带有该标签的字段的值，并回填到实体中。标签值为自动递增步长，默认为 `1`，仅对 `FirstInsertId` 和 `LastInsertId` 模式有效。 |
| ignore | 忽略该字段。                                                                                                                                                                                                            |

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
