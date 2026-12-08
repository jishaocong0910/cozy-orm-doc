---
title: Creating a database handle
weight: 1
---

# Creating a database handle

An `orm.DB` is the handle you use to query and modify a database. To create one, pass your `*sql.DB` connection pool to `orm.Config` and call `Build`.

*Example*

```go
// Open the database handle.
rawDB, err := sql.Open("mysql", "root:12345678@tcp(127.0.0.1:3306)/test?charset=utf8mb4&parseTime=True&loc=Local")
if err != nil {
	panic(err)
}

// Configure CozyORM for MySQL.
db := orm.Config{
	RawDB:  rawDB,
	DBType: orm.DBType_.MySQL,
}.Build()
```
