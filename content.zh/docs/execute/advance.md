---
title: 高级执行器
weight: 4
---

# 高级执行器

高级执行器基于基础执行器实现，封装了常用的单表 CRUD 操作。

所有创建执行器的方法都具有一个泛型 `E`，泛型必须是实体，且不能是[预定义实体](../../entity/tuple)，**泛型不合法时将触发 panic**。

## 执行器

### Find

`Find` 执行器通过 `orm.DB.Find[E]` 创建，用于查询多行记录。如果配置了[软删除模式](../../db_handler/column_policy/#软删除模式)，会自动添加正常（未删除）数据的过滤条件。

| 方法                              | 描述                                                        |
|-----------------------------------|-------------------------------------------------------------|
| `Select(...string)`               | 选择要查询的列，默认查询所有映射列。                        |
| `OnDemand(*orm.Demand)`           | 按需指定要查询的列，详见[按需字段](#按需字段)。             |
| `Cond(func(c *orm.Cond))`         | 条件处理函数，详见[查询条件](#查询条件)。                   |
| `OrderBy(func(o *orm.OrderBy))`   | 排序处理函数，详见[排序](#排序)。                           |
| `Page(offset int, rowCount int) ` | 分页，需配置[分页模式](../../db_handler/config/#分页模式)。 |
| `IncludeDeleted()`                | 包含软删除的数据（启用软删除模式时使用）。                  |
| `LastClause(string)`              | SQL 末尾的子句，例如 `FOR UPDATE`。                         |
| `Do() ([]*E, error)`              | 执行并返回实体。                                            |

*Example*

```go
type User struct {
    Id       *int64
    Name     *string
    Status   *int8
    CreateAt *time.Time
}

func main() {
	rawDB, _ := sql.Open("mysql", "root:12345678@tcp(127.0.0.1:3306)/test?charset=utf8mb4&parseTime=True&loc=Local")

	db := orm.Config{
		RawDB:  rawDB,
		DBType: orm.DBType_.MySQL, //自动配置分页模式
	}.Build()

	users, err := db.Find[User](nil).Select("Id", "Name").
		Cond(func(c *orm.Cond) {
			c.Gt("Id", 10)
		}).
		OrderBy(func(o *orm.OrderBy) {
			o.Asc("Status").Desc("CreateAt")
		}).Page(0, 10).LastClause("FOR UPDATE").Do()
	// SQL示意：
	// SELECT id, name FROM user WHERE id > 10 ORDER BY status ASC, create_at DESC LIMIT 10 FOR UPDATE
}
```

### FindOne

`FindOne` 执行器通过 `orm.DB.FindOne[E]` 创建，它基于 `Find` 执行器，用于查询单行记录。

| 方法                              | 描述                                                 |
|-----------------------------------|------------------------------------------------------|
| `Select(...string)`               | 同 `Find` 执行器。                                   |
| `OnDemand(*orm.Demand)`           | 同 `Find` 执行器。                                   |
| `Cond(func(c *orm.Cond))`         | 同 `Find` 执行器。                                   |
| `OrderBy(func(o *orm.OrderBy))`   | 同 `Find` 执行器。                                   |
| `Page(offset int, rowCount int) ` | 同 `Find` 执行器。                                   |
| `IncludeDeleted()`                | 同 `Find` 执行器。                                   |
| `LastClause(string)`              | 同 `Find` 执行器。                                   |
| `Lenient()`                       | 指示查询到多行记录时返回首个记录（默认为返回错误）。 |
| `Do() (*E, error)`                | 执行并返回实体。                                     |

### Insert

`Insert` 执行器通过 `orm.DB.Insert[E]` 创建，用于插入记录。支持[获取生成 Key](../get_generated_key/)。

| 方法                  | 描述                                                                                                                   |
|-----------------------|------------------------------------------------------------------------------------------------------------------------|
| `Entities(...*E)`     | 插入的实体列表，只会插入非 `nil` 字段。若插入多个实体，则以首个实体的非 `nil` 字段为准。**列表为空时执行器不会执行**。 |
| `Required(...string)` | 指定必定插入的列。对应的实体字段为 `nil` 时插入 `null`。                                                               |
| `Do() (int64, error)` | 执行并返回影响行数。                                                                                                   |

*Example*

```go
type User struct {
	Id     *int64 `orm:"auto"`
	Name   *string
	Email  *string
	Status *int8
}

func main() {
	rawDB, _ := sql.Open("postgres", "postgres://postgres:12345678@localhost:5432/postgres?sslmode=disable")

	db := orm.Config{
		RawDB:       rawDB,
		DBType:      orm.DBType_.PostgreSQL, //自动配置获取生成Key模式
	}.Build()

	user := &User{Name: new("Alex")}
	
	db.Insert[User](nil).Entities(user).Required("Status").Do()
	// SQL示意：
	// INSERT INTO user(name, status) VALUES('Alex', null) RETURNING id
	
	fmt.Println(*user.Id) //打印生成的ID

	/* 插入多个实体以首个实体的非nil字段为准，见以下示例。 */
	
	db.Insert[User](nil).Entities(
		&User{Name: new("John")},
		&User{Name: new("Charlie"), Email: new("charlie@example.com")},
	).Do()
	// SQL示意：
	// INSERT INTO user(name) VALUES ('John'), ('Charlie') RETURNING id

	db.Insert[User](nil).Entities(
		&User{Name: new("Tom"), Email: new("tom@example.com")},
		&User{Name: new("Jack")},
	).Do()
	// SQL示意：
	// INSERT INTO user(name, email) VALUES ('Tom', 'tom@example.com'), ('Jack', null) RETURNING id
}
```

### Update

`Update` 执行器通过 `orm.DB.Update[E]` 创建，用于更新记录。如果配置了[软删除模式](../../db_handler/column_policy/#软删除模式)，会自动添加正常（未删除）数据的过滤条件。

| 方法                                                             | 描述                                                                                                               |
|------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| `Entity(*E)`                                                     | 更新的实体，只会更新非 `nil` 字段。带 `pk` [标签](../../entity/tag)的字段不会被更新，且非 `nil` 时会自动作为条件。 |
| `Required(...string)`                                            | 指定必定更新的列。对应的实体字段为 `nil` 时写入 `null`。                                                                  |
| `OnDemand(*orm.Demand)`                                          | 按需指定要更新的列，详见[按需字段](#按需字段)。                                                                  |
| {{<code>}}Assignment(handler func(a *orm.Assignment)){{</code>}} | 字段赋值处理函数，详见[字段赋值](#字段赋值)。                                                                      |
| {{<code>}}Cond(func(c *orm.Cond)){{</code>}}                     | 条件处理函数，详见[查询条件](#查询条件)。                                                                          |
| `IncludeDeleted()`                                               | 包含软删除的数据（启用软删除模式时使用）。                                                                         |
| `SkipSafety()`                                                   | 指示跳过防止全表操作的安全检查。                                                                                   |
| `Do() (int64, error)`                                            | 执行并返回影响行数。                                                                                               |

*Example*

```go
type User struct {
	Id       *int64 `orm:"pk"`
	Name     *string
	Email    *string
	Status   *int8
	UpdateAt *time.Time
}

func main() {
	rawDB, _ := sql.Open("mysql", "root:12345678@tcp(127.0.0.1:3306)/test?charset=utf8mb4&parseTime=True&loc=Local")

	db := orm.Config{
		RawDB:  rawDB,
		DBType: orm.DBType_.MySQL,
	}.Build()

	user := &User{Id: new(int64(1)), Name: new("Alex"), Email: new("alex@example.com")}

	affected, _ := db.Update[User](nil).Entity(user).Required("Status").Assignment(func(a *orm.Assignment) {
		a.SetExpr("UpdateAt", func(e *orm.Expr) {
			e.Text("now()")
		})
	}).Cond(func(c *orm.Cond) {
		c.Eq("Status", 1)
	}).Do()
	// SQL示意：
	// UPDATE user SET name = 'Alex', email = 'alex@example.com', status = null, update_at = now() WHERE id = 1 AND status = 1
}
```

> [!TIP]
>
> 参数及[字段策略](../../db_handler/column_policy/#字段策略)都会影响列的更新，详见[字段更新优先级](#字段更新优先级)。

### UpdateBatch

`UpdateBatch` 执行器通过 `orm.DB.UpdateBatch[E]` 创建，用于批量按行更新记录。它要求实体 `E` 必须有且仅有一个带 `pk` [标签](../../entity/tag)的字段，更新的实体中该字段不能为 `nil`。如果配置了[软删除模式](../../db_handler/column_policy/#软删除模式)，会自动添加正常（未删除）数据的过滤条件。

| 方法                                                             | 描述                                                                                                                                                                                                       |
|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Entities(... *E)`                                               | 更新的实体列表，只会更新非 `nil` 字段，若更新多个实体，则以首个实体的非 `nil` 字段为准。带 `pk` [标签](../../entity/tag)的不会被更新，会自动作为更新条件，且必须不为 `nil`。**列表为空时执行器不会执行**。 |
| `Required(...string)`                                            | 指定必定更新的列。对应的实体字段为 `nil` 时写入 `null`。                                                                                                                                                   |
| `OnDemand(*orm.Demand)`                                          | 按需指定要更新的列，详见[按需字段](#按需字段)。                                                                                                                                                            |
| {{<code>}}Assignment(handler func(a *orm.Assignment)){{</code>}} | 字段赋值处理函数，详见[字段赋值](#字段赋值)。实体为空时即使设置了字段赋值也不会执行。                                                                                                                      |
| {{<code>}}Cond(func(c *orm.Cond)){{</code>}}                     | 条件处理函数，详见[查询条件](#查询条件)。                                                                                                                                                                  |
| `IncludeDeleted()`                                               | 包含软删除的数据（启用软删除模式时使用）。                                                                                                                                                                 |
| `Do() (int64, error)`                                            | 执行并返回影响行数。                                                                                                                                                                                       |

*Example*

```go
type User struct {
	Id        *int64 `orm:"pk"`
	Name      *string
	Email     *string
	AvatarUrl *string
	Status    *int8
	UpdateAt  *time.Time
}

func main() {
	rawDB, _ := sql.Open("mysql", "root:12345678@tcp(127.0.0.1:3306)/test?charset=utf8mb4&parseTime=True&loc=Local")

	db := orm.Config{
		RawDB:  rawDB,
		DBType: orm.DBType_.MySQL,
	}.Build()

	users := []*User{
		{
			Id: new(int64(1)), Name: new("Alex"),
			Email: new("alex@example.com"),
		},
		{
			Id: new(int64(2)), Name: new("John"),
			Email: new("john@example.com"),
		},
		{
			Id: new(int64(3)), Name: new("Charlie"),
			AvatarUrl: new("https://example.com/avatar.jpg"), //不会被更新
		},
	}

    affected, _ := db.UpdateBatch[User](nil).Entities(users...).Assignment(func(a *orm.Assignment) {
		a.SetExpr("UpdateAt", func(e *orm.Expr) {
			e.Text("now()")
		})
	}).Required("Status").Cond(func(c *orm.Cond) {
		c.Eq("Status", 1)
	}).Do()
	// SQL示意：
	// UPDATE
	//    user SET
	//    name = CASE id
	//        WHEN 1 THEN 'Alex'
	//        WHEN 2 THEN 'John'
	//        WHEN 3 THEN 'Charlie'
	//    END,
	//    email = CASE id
	//        WHEN 1 THEN 'alex@example.com'
	//        WHEN 2 THEN 'john@example.com'
	//        WHEN 3 THEN null
	//    END,
	//    status = null,
	//    update_at = now()
	// WHERE id IN(1, 2, 3)
	//   AND status = 1
}
```

> [!TIP]
>
> 参数及[字段策略](../../db_handler/column_policy/#字段策略)都会影响列的更新，详见[字段更新优先级](#字段更新优先级)。

### Delete

`Delete` 执行器通过 `orm.DB.Delete[E]` 创建，用于物理删除记录。

| 方法                                      | 描述                                                          |
|-------------------------------------------|---------------------------------------------------------------|
| `Cond(func(c *orm.Cond))`                 | 条件处理函数，详见[查询条件](#查询条件)。                     |
| `SkipSafety()`                            | 指示跳过防止全表操作的安全检查。                              |
| `Do() (int64, error)`                     | 执行并返回影响行数。                                          |

*Example*

```go
affected, _ := db.Delete[User](nil).Cond(func(c *orm.Cond) {
	c.Eq("id", 1)
}).Do()
// SQL示意：
// DELETE FROM user WHERE id = 1
```

### DeleteSoftly

`DeleteSoftly` 执行器通过 `orm.DB.DeleteSoftly[E]` 创建，用于软删除记录。必须配置[软删除模式](../../db_handler/column_policy/#软删除模式)才可使用。


| 方法                                          | 描述                                                |
|-----------------------------------------------|-----------------------------------------------------|
| `Assignment(handler func(a *orm.Assignment))` | 软删除时为其他列赋值，详见[字段赋值](#字段赋值)。 |
| `Cond(func(c *orm.Cond))`                     | 条件处理函数，详见[查询条件](#查询条件)。           |
| `SkipSafety()`                                | 指示跳过防止全表操作的安全检查。                    |
| `Do() (int64, error)`                         | 执行并返回影响行数。                                |

*Example*

```go
type User struct {
	Id      *int64 `orm:"pk"`
	Name    *string
	Deleted *int64
}

func main() {
	rawDB, _ := sql.Open("mysql", "root:12345678@tcp(127.0.0.1:3306)/test?charset=utf8mb4&parseTime=True&loc=Local")

	db := orm.Config{
		RawDB:       rawDB,
		DBType:      orm.DBType_.MySQL,
		ColumnPolicyConfigs: orm.ColumnPolicyConfigs{
			orm.NewColumnPolicyConfig("deleted").OnDeleteSoftly().AssignedPkMode(0),
		},
	}.Build()

	db.DeleteSoftly[User](nil).Cond(func(c *orm.Cond) {
		c.Eq("Id", 1)
	}).Do()
	// SQL示意：
	// UPDATE user SET deleted = id WHERE id = 1 AND deleted = 0
}
```

### Count

`Count` 执行器通过 `orm.DB.Count[E]` 创建，用于查询记录总数。

| 方法                      | 描述                                       |
|---------------------------|--------------------------------------------|
| `Cond(func(c *orm.Cond))` | 条件处理函数，详见[查询条件](#查询条件)。  |
| `IncludeDeleted()`        | 包含软删除的数据（启用软删除模式时使用）。 |
| `Do() (int64, error)`     | 执行并返回记录总数。                       |

*Example*

```go
num, _ = db.Count[User](nil).Cond(func(c *orm.Cond) {
	c.Eq("Status", 1)
}).Do()
```

## 排序

`orm.OrderBy` 用于指定查询语句的排序列表。

| 方法                  | 描述                                                          |
|-----------------------|---------------------------------------------------------------|
| `Asc(column string)`  | 正序                                                          |
| `Desc(column string)` | 倒序                                                          |
| `Error(err error)`    | 设置错误，执行器将不会执行并返回该错误。调用后应立即 return。 |

*Example*

```go
products, err := db.Find[Product](nil).Select("Id", "Title", "Description").Cond(func(c *orm.Cond) {
	c.Eq("user_id", userId)
}).OrderBy(func(o *orm.OrderBy) {
	switch sortType {
	case 1:
		o.Asc("Title")
	case 2:
		o.Desc("UpdateAt")
	default:
		o.Error(errors.New("unknown sort type"))
		return
	}
	o.Asc("Id")
}).Page((3-1)*10, 10).Do()
// SQL示意（sortType = 2 时）：
// SELECT id, title, description FROM product WHERE user_id = ? ORDER BY update_at DESC, id Asc LIMIT 10 OFFSET 20
//
// 当sortType=0时
// products=[]*Product{}, err="unknown sort type"
```

## 字段赋值

`orm.Assignment` 用于设置指定列的值，即 UPDATE 语句的赋值列表。

| 方法                                                               | 描述                                                          |
|--------------------------------------------------------------------|---------------------------------------------------------------|
| `SetValue(column string, value any)`                               | 设置值。                                                      |
| {{<code>}}SetExpr(column string, handler func(e *Expr)){{</code>}} | 用 SQL 表达式和参数为列赋值。                           |
| `Error(err error)`                                                 | 设置错误，执行器将不会执行并返回该错误。调用后应立即 return。 |

*Example*

```go
affected, err := db.Update[Account](nil).Assignment(func(a *orm.Assignment) {
	a.SetValue("UpdateAt", time.Now())
	if amount <= 0 {
		a.Error(errors.New("amount must be positive"))
		return
	}
	a.SetExpr("Balance", func(e *orm.Expr) {
		e.Text("balance +").Arg(amount)
	})
}).Cond(func(c *orm.Cond) {
	c.Eq("UserId", userId)
}).Do()
// SQL示意（amount > 0 时）：
// UPDATE account SET balance = balance + ?, update_at = ? WHERE user_id = ?
//
// 当amount=0：
// affected=0, err="amount must be positive"
```

## 字段更新优先级

`Update` 和 `UpdateBatch` 执行器遵循以下规则。

更新时会跳过带 `pk` 标签的实体字段对应的列，以及命中字段策略 `OnUpdate().Never()` 的列。其余列按以下规则选取：

* `OnDemand` 匹配到的列。
* 无 `OnDemand` 参数时，取更新的实体中非 `nil` 字段对应的列；`UpdateBatch` 以首个实体为准。
* `Assignment`、`Required` 指定的列，以及[字段策略](../../db_handler/column_policy/#字段策略)命中的列。

各列的赋值优先级如下：

1. 强制的字段策略生成的值。
2. `Assignment` 参数设置的值。
3. 非 `nil` 的实体字段值。
4. 非强制的字段策略生成的值。

## 按需字段

高级执行器可以通过结构体来确定要查询或更新的列。

执行器的 `OnDemand` 参数用于设置字段需求，字段需求通过 `orm.DemandFor[D]()` 创建，其中 `D` 必须是结构体。`D` 与 `E` 名称相同的字段将被作为需求字段。

*Example 查询按需字段示例*

假设有个 Http 接口用于查询简单的用户信息，可根据接口的响应体来确定要查询的列。

```go
// user表实体
type User struct {
	_         struct{}   `orm:"table=user"`
	Id        *int64     `orm:"column=id;pk"`
	Name      *string    `orm:"column=name"`
    AvatarUrl *string    `orm:"column=avatar_url"`
	Email     *string    `orm:"column=email"`
	Status    *int8      `orm:"column=status"`
	CreateAt  *time.Time `orm:"column=create_at"`
	UpdateAt  *time.Time `orm:"column=update_at"`
}

// 接口响应体
type UserBasicResp struct {
	Id        *int64  `json:"id"`
    Name      *string `json:"name"`
    AvatarUrl *string `json:"avatarUrl"`
}

func main() {
	http.HandleFunc("GET /user/basic", func(writer http.ResponseWriter, request *http.Request) {
        id := request.URL.Query().Get("id")
		
		// ...

		// 按需指定查询的列，若不指定则会查询所有列。
		user, _ := db.FindOne[User](nil).
			//Select("id", "name", "avatar_url"). //硬编码方式
			OnDemand(orm.DemandFor[UserBasicResp]()).
			Cond(func(c *orm.Cond) {
				c.Eq("Id", id)
			}).Do()
		// SQL示意：
		// SELECT id, name, avatar_url FROM user WHERE id = ?

        resp := UserBasicResp{
			Id:        user.Id,
			Name:      user.Name,
			AvatarUrl: user.AvatarUrl,
		}

		writer.Header().Set("Content-Type", "application/json")
		json.NewEncoder(writer).Encode(resp)
	})
	
	http.ListenAndServe(":8080", nil)
}
```

*Example 更新按需字段示例*

假设有个 Http 接口用于更新用户信息，可根据接口请求体来确定要更新的列。

```go
// user表实体
type User struct {
	_         struct{}   `orm:"table=user"`
	Id        *int64     `orm:"column=id;pk"`
	Name      *string    `orm:"column=name"`
	AvatarUrl *string    `orm:"column=avatar_url"`
	Email     *string    `orm:"column=email"`
	Status    *int8      `orm:"column=status"`
	CreateAt  *time.Time `orm:"column=create_at"`
	UpdateAt  *time.Time `orm:"column=update_at"`
}

// 接口请求体
type UserUpdateReq struct {
	Id        *int64  `json:"id"`
	Name      *string `json:"name"`
	AvatarUrl *string `json:"avatarUrl"`
	Email     *string `json:"email"`
}

func main() {
	http.HandleFunc("POST /user/update", func(writer http.ResponseWriter, request *http.Request) {
		var req UserUpdateReq
		json.NewDecoder(request.Body).Decode(&req)

		// ...

		// 按需指定要更新的列，值为 nil 的实体字段将更新为 null。
		db.Update[User](nil).Must().
			Entity(&User{
				Id:        req.Id,
				Name:      req.Name,
				AvatarUrl: req.AvatarUrl,
				Email:     req.Email,
			}).
			//Required("name", "avatar_url", "email"). //硬编码方式
			OnDemand(orm.DemandFor[UserUpdateReq]()).Do()
		    // SQL示意（req 中只有 Name 和 AvatarUrl 不为 nil 时）：
		    // UPDATE user SET name = ?, avatar_url = ?, email = null WHERE id = ?
	})
	http.ListenAndServe(":8080", nil)
}
```

## 查询条件

`orm.Cond` 提供了各种方法用于拼接条件，支持链式调用。

| 方法                                         | 条件操作符/表达式/描述                              |
|----------------------------------------------|-----------------------------------------------------|
| `Eq(column string, arg any)`                 | `=`                                                 |
| `Ne(column string, arg any)`                 | `<>`                                                |
| `Gt(column string, arg any)`                 | `>`                                                 |
| `Lt(column string, arg any)`                 | `<`                                                 |
| `Ge(column string, arg any)`                 | `>=`                                                |
| `Le(column string, arg any)`                 | `<=`                                                |
| `Like(column string, str string)`            | `LIKE '%...%'`                                      |
| `LikeLeft(column string, str string)`        | `LIKE '...%'`                                       |
| `LikeRight(column string, str string)`       | `LIKE '%...'`                                       |
| `LikePattern(column string, pattern string)` | `LIKE '...'`                                        |
| `In[T any](column string, args []T)`         | `IN(...)`                                           |
| `Between(column string, min, max any)`       | `BETWEEN ... AND ...`                               |
| `IsNull(column string)`                      | `IS NULL`                                           |
| `IsNotNull(column string)`                   | `IS NOT NULL`                                       |
| `Not()`                                      | 下个条件增加 `NOT` 修饰。                           |
| `Or()`                                       | 下个条件使用 `OR` 连接。                            |
| `Group(func(c *orm.Cond))`                     | 构建条件组的回调。             |
| `Expr(func(c *orm.CondExpr))`                | 构建条件表达式的回调。 |

*Example*

```go
// 查找订单
func FindOrders(ctx context.Context, userId int64, merchantId int64, orderNo *string, status *int8, startAt *time.Time, endAt *time.Time, page int, pageSize int) ([]*Order, error) {
	return db.Find[Order](ctx).Cond(func(c *orm.Cond) {
		c.Eq("UserId", userId).Eq("MerchantId", merchantId)
		if orderNo != nil {
			c.Eq("OrderNo", orderNo)
		}
		if status != nil {
			c.Eq("Status", status)
		}
		if startAt != nil {
			if endAt != nil {
				c.Between("CreateAt", startAt, endAt)
			} else {
				c.Ge("CreateAt", startAt)
			}
		} else if endAt != nil {
			c.Le("CreateAt", endAt)
		}
	}).OrderBy(func(o *orm.OrderBy) {
		o.Asc("Id")
	}).Page((page-1)*pageSize, pageSize).Do()
	// SQL示意（orderNo、startAt、endAt 都不为 nil 时）：
	// SELECT id, order_no, user_id, merchant_id, amount, status, create_at
	// FROM order
	// WHERE user_id = $1
	//   AND merchant_id = $2
	//   AND order_no = $3
	//   AND create_at BETWEEN $4 AND $5
	// ORDER BY id ASC
	// LIMIT 10 OFFSET 20
}
```

### 条件组

`Group` 方法将回调中的条件作为一组加入外层条件，自动添加括号。

*Example*

```go
// 获取用户单个订单
func GetOrder(ctx context.Context, userId int64, merchantId int64, orderNo string) ([]*Order, error) {
	return db.Find[Order](ctx).Select("Id", "OrderNo", "UserId", "MerchantId", "Amount", "Status", "CreateAt").
		Cond(func(c *orm.Cond) {
			c.Eq("UserId", userId).Eq("MerchantId", merchantId).Group(func(c *orm.Cond) {
				c.Eq("OrderNo", orderNo).Or().Eq("TradeNo", orderNo)
			})
		}).Do()
	// SQL示意：
	// SELECT id, order_no, user_id, merchant_id, amount, status, create_at
	// FROM order
	// WHERE user_id = $1
	//   AND merchant_id = $2
	//   AND (order_no = $3 OR trade_no = $4)
}
```

### 条件表达式

`Expr` 方法用于拼接 SQL 表达式和参数。整个表达式视为一个条件，自动添加括号。

*Example*

```go
// 根据日期查找订单
func FindOrdersByDate(ctx context.Context, userId int64, merchantId int64, date time.Time) ([]*Order, error) {
	return db.Find[Order](ctx).Select("Id", "OrderNo", "UserId", "MerchantId", "Amount", "Status", "CreateAt").
		Cond(func(c *orm.Cond) {
			c.Eq("UserId", userId).Eq("MerchantId", merchantId).Expr(func(c *orm.CondExpr) {
				c.Text("create_at = DATE(").Arg(date).Text(")")
			})
		}).OrderBy(func(o *orm.OrderBy) {
		o.Asc("Id")
	}).Do()
	// SQL示意：
	// SELECT id, order_no, user_id, merchant_id, amount, status, create_at
	// FROM order
	// WHERE user_id = $1
    //   AND merchant_id = $2
	//   AND (create_at = DATE($3))
	// ORDER BY id ASC
}
```

## 字段别名

在高级执行器中指定数据库列时，可以传入列名，也可以用实体字段名或其首字母小写的形式作为别名。

*Example*

```go
type User struct {
	Id        *int64     `orm:"column=id"`
	Name      *string    `orm:"column=name"`
	AvatarUrl *string    `orm:"column=avatar_url"`
	CreateAt  *time.Time `orm:"column=create_at"`
}

func main() {
    // ...
	
	// name别名：Name、name
	// avatar_url别名：AvatarUrl、avatarUrl
	// create_at别名：CreateAt、createAt
	db.Find[User](nil).Select("Name", "avatarUrl", "create_at").Cond(func(c *orm.Cond) {
		c.Eq("id", 1)
	}).Do()
	// SQL示意：
	// SELECT name, avatar_url, create_at FROM user WHERE id = 1
}
```