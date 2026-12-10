---
title: 创建DB连接
weight: 1
---

# 创建DB连接

`orm.DB` 用于连接数据库并提供查询、写入和事务管理等方法。创建 `orm.DB` 时，将已有的 `*sql.DB` 赋给 `orm.Config.RawDB`，再调用 `Build`。

*Example*

```go
// open a DB
rawDB, err := sql.Open("mysql", "root:12345678@tcp(127.0.0.1:3306)/test?charset=utf8mb4&parseTime=True&loc=Local")
if err != nil {
	panic(err)
}

// 创建 orm.DB
db := orm.Config{
	RawDB:  rawDB,
	DBType: orm.DBType_.MySQL,
}.Build()
```