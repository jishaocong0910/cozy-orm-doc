---
title: Overview
weight: 1
---

# Entities

An entity is a Go struct that CozyORM uses to read or write a database row. Its fields map to columns, and a `nil` field represents SQL `NULL`.

*Example*

```go
type User struct {
	Id    *int64
	Name  *string
	Email *string
}
```
