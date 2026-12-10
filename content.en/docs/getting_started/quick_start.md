---
title: Quick Start
weight: 1
---

# Quick Start

The two examples below perform the same CRUD operations with MySQL. Use Go 1.27 or later, create the example table using the SQL in either program, and adjust the connection string for your database.

## Installation

```shell
go get github.com/jishaocong0910/cozy-orm
go get github.com/go-sql-driver/mysql
```

## Using the Basic Executors

```go
package main

import (
	"database/sql"
	"encoding/json"
	"fmt"
	"time"

	_ "github.com/go-sql-driver/mysql"
	orm "github.com/jishaocong0910/cozy-orm"
)

/*
-- Create the example table in MySQL.

CREATE TABLE `user` (
	`id` bigint PRIMARY KEY AUTO_INCREMENT,
	`name` varchar(20),
	`email` varchar(20),
	`phone` varchar(20),
	`avatar_url` varchar(1000),
	`address` varchar(255),
	`status` tinyint,
	`level` tinyint,
	`create_at` datetime(3) DEFAULT CURRENT_TIMESTAMP(3)
);
*/

type User struct {
	Id        *int64 `orm:"pk;auto"`
	Name      *string
	Email     *string
	Phone     *string
	AvatarUrl *string
	Address   *string
	Status    *int8
	Level     *int8
	CreateAt  *time.Time
}

func main() {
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

	// Insert a user.
	u := &User{
		Name:      new("Alice"),
		Email:     new("example@email.com"),
		Phone:     new("123456789"),
		AvatarUrl: new("https://example.com/avatar.jpg"),
		Address:   new("anytown"),
		Status:    new(int8(1)),
		Level:     new(int8(0)),
		CreateAt:  new(time.Now()),
	}
	affected, err := db.Mutation(nil).MapIdentity[User](u).BuildSql(func(b *orm.SQLBuilder) {
		b.Text("INSERT INTO user(name, email, phone, avatar_url, address, status, level, create_at) VALUES(?, ?, ?, ?, ?, ?, ?, ?)")
		b.Args(u.Name, u.Email, u.Phone, u.AvatarUrl, u.Address, u.Status, u.Level, u.CreateAt)
	}).Do()
	if err != nil {
		panic(err)
	}
	fmt.Printf("affected: %d, id: %d\n", affected, *u.Id) // Id now holds the generated key.

	// Retrieve the user by ID.
	u2, err := db.Query[User](nil).BuildSql(func(b *orm.SQLBuilder) {
		b.Text("SELECT * FROM user WHERE id = ?").Args(u.Id)
	}).Do()
	if err != nil {
		panic(err)
	}
	j, _ := json.Marshal(u2)
	fmt.Println(string(j))

	// Update the status and level.
	affected, err = db.Mutation(nil).BuildSql(func(b *orm.SQLBuilder) {
		b.Text("UPDATE user SET status = ?, level = ? WHERE id = ?").Args(2, 1, u.Id)
	}).Do()
	if err != nil {
		panic(err)
	}
	fmt.Println("affected:", affected)

	// Delete the user.
	affected, err = db.Mutation(nil).BuildSql(func(b *orm.SQLBuilder) {
		b.Text("DELETE FROM user WHERE id = ?").Args(u.Id)
	}).Do()
	if err != nil {
		panic(err)
	}
	fmt.Println("affected:", affected)
}
```

## Using the Advanced Executors

```go
package main

import (
	"database/sql"
	"encoding/json"
	"fmt"
	"time"

	_ "github.com/go-sql-driver/mysql"
	orm "github.com/jishaocong0910/cozy-orm"
)

/*
-- Create the example table in MySQL.

CREATE TABLE `user` (
	`id` bigint PRIMARY KEY AUTO_INCREMENT,
	`name` varchar(20),
	`email` varchar(20),
	`phone` varchar(20),
	`avatar_url` varchar(1000),
	`address` varchar(255),
	`status` tinyint,
	`level` tinyint,
	`create_at` datetime(3) DEFAULT CURRENT_TIMESTAMP(3)
);
*/

type User struct {
	Id        *int64 `orm:"pk;auto"`
	Name      *string
	Email     *string
	Phone     *string
	AvatarUrl *string
	Address   *string
	Status    *int8
	Level     *int8
	CreateAt  *time.Time
}

func main() {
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

	// Insert a user.
	u := &User{
		Name:      new("Alice"),
		Email:     new("example@email.com"),
		Phone:     new("123456789"),
		AvatarUrl: new("https://example.com/avatar.jpg"),
		Address:   new("anytown"),
		Status:    new(int8(1)),
		Level:     new(int8(0)),
		CreateAt:  new(time.Now()),
	}
	affected, err := db.Insert[User](nil).Entities(u).Do()
	if err != nil {
		panic(err)
	}
	fmt.Printf("affected: %d, id: %d\n", affected, *u.Id) // Id now holds the generated key.

	// Retrieve the user by ID.
	u2, err := db.FindOne[User](nil).Cond(func(c *orm.Cond) {
		c.Eq("id", u.Id)
	}).Do()
	if err != nil {
		panic(err)
	}
	j, _ := json.Marshal(u2)
	fmt.Println(string(j))

	// Update the status and level.
	u3 := &User{
		Id:     u.Id,
		Status: new(int8(2)),
		Level:  new(int8(1)),
	}
	affected, err = db.Update[User](nil).Entity(u3).Do()
	if err != nil {
		panic(err)
	}
	fmt.Println("affected:", affected)

	// Delete the user.
	affected, err = db.Delete[User](nil).Cond(func(c *orm.Cond) {
		c.Eq("id", u.Id)
	}).Do()
	if err != nil {
		panic(err)
	}
	fmt.Println("affected:", affected)
}
```
