---
title: 标签
weight: 3
---

# 标签

`orm` 标签中的选项写成 `<tag>` 或 `<tag>=<value>`。多个选项用 `;` 分隔，例如 `orm:"column=id;pk;auto"`。

| 标签   | 描述                                                                                                                                                                                                                                                                                  |
|--------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| table  | 映射的表名，只能用于实体的第一个字段，该字段须为 `_ struct{}`，标签指定的表名优先于 `orm.Config.TabNameMapper` 的映射规则。                                                                                                                                                           |
| column | 实体字段对应的数据库列名。标签指定的列名优先于 `orm.Config.ColNameMapper` 的映射规则。                                                                                                                                                                                                |
| pk     | 标识为主键。                                                                                                                                                                                                                                                                          |
| auto   | 标识为自动生成的列。{{<html>}}<br/>{{</html>}}若配置了[获取生成 Key 模式](../../execute/get_generated_key)，插入记录后会把该列的值回填到对应的实体字段。使用 `FirstInsertId` 和 `LastInsertId` 模式时，标签值表示数据库列自动递增步长，例如`auto=2`，只写 `auto` 时，步长默认为 `1`。 |
| ignore | 忽略该字段。                                                                                                                                                                                                                                                                          |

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
