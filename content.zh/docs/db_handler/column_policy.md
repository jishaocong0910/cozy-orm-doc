---
title: 字段策略
weight: 3
---

# 字段策略

字段策略作用于高级执行器，用于配置数据库列在操作事件中的处理规则。

通过 `orm.NewColumnPolicyConfig(column string)` 创建字段策略配置，再链式调用方法指定参数。`ForTable` 方法指定配置适用的表；未指定时，该配置作为所有表的默认配置。`IgnoreTable` 方法可排除指定的表。

同一列在同一事件下只会使用一个策略配置，匹配到多个时，优先使用指定了 `ForTable` 的配置，仍有多个匹配时，使用最后添加的配置。

## 事件处理

字段策略可配置插入、更新和软删除事件，对应方法 `OnInsert`、`OnUpdate`和`OnDeleteSoftly`。事件提供了如下处理方法：

{{<html>}}
<table>
    <thead>
        <tr>
            <th>事件</th><th>处理方法</th><th>描述</th>
        </tr>
    </thead>
    <tbody> 
        <tr>
            <td rowspan="3">OnInsert/OnUpdate</td><td style="width: 21em;"><code>Value(force bool, batchReuse bool, value func(ctx context.Context) any)</code></td><td>在插入/更新记录时为列生成值。<br/><code>force</code> 指定是否强制使用生成的值，若为 <code>false</code> 则仅在插入/更新的值为 <code>nil</code> 时生成并使用。<br/><code>batchReuse</code> 指定是否在批量插入/更新（高级执行器 <code>Insert</code>/<code>UpdateBatch</code>）时只生成一次并复用，若为 <code>false</code> 则每行都生成一次。<br/><code>value</code> 是生成列值的函数。</td>
        </tr>
        <tr>
            <td><code>Text(force bool, batchReuse bool, text func(ctx context.Context) string)</code></td><td>与 <code>Value</code> 功能相同，区别是生成的值会作为纯文本拼接到 SQL。</td>
        </tr>
        <tr>
            <td><code>Never()</code></td><td>插入/更新记录时跳过该列。</td>
        </tr>
        <tr>
            <td rowspan="2">OnDeleteSoftly</td><td><code>AssignedPkMode[T](normalValue&nbsp;T)</code></td><td rowspan="2">指定软删除模式，见<a href="#软删除模式">软删除模式</a>。</td>
        </tr>
        <tr>
            <td><code>AssignedNullMode[T](normalValue&nbsp;T)</code>
        </tr>
    </tbody>
</table>
{{</html>}}

## 内置策略

字段策略配置中以 `Use` 开头的方法是一些内置的常用策略。

| 方法          | 描述                                                                             |
|---------------|----------------------------------------------------------------------------------|
| UseCreateTime | 适用于创建时间列。插入时若对应的实体字段为 `nil`，则用 `time.Now()` 生成值。更新时跳过该列。 |
| UseUpdateTime | 适用于更新时间列。插入时若对应的实体字段为 `nil`，则用 `time.Now()` 生成值。每次更新时也会生成值。       |
| UseRowVersion | 适用于版本号列。插入时若对应的实体字段为 `nil`，则设为 `1`，更新时递增。               |

## 字段回填

`OnInsert().Value()` 会尝试将生成的值回填到对应的实体字段，[获取生成 Key 模式](../../execute/get_generated_key/#模式)会跳过该字段。

返回值为 `nil` 时忽略回填。返回值与字段类型相同时直接回填，`*T` 类型的字段也接受 `T` 类型的值。有符号整数和无符号整数只能在各自类别内转换，且返回值必须在目标类型的取值范围内。`float32` 可转换为 `float64`。字段回填不影响插入 SQL 的构建。

| 字段类型     | 返回值类型  | 回填结果 |
|--------------|-------------|----------|
| `*string`    | `*string`   | 成功     |
| `*string`    | `string`    | 成功     |
| `*int64`     | `*int32`    | 成功     |
| `*int64`     | `int`       | 成功     |
| `*time.Time` | `time.Time` | 成功     |
| `*float64`   | `float32`   | 成功     |
| `*int32`     | `int64`     | 不溢出时成功 |
| `*uint64`    | `int32`     | 失败     |
| `*float32`   | `float64`   | 失败     |

*Example 字段策略使用示例*

```go
func main() {
	// ...

	db := orm.Config{
		RawDB:       rawDB,
		ColumnPolicyConfigs: orm.ColumnPolicyConfigs{
			// 所有表的 id 列使用自定义 ID 生成器赋值，并且禁止更新。
			orm.NewColumnPolicyConfig("id").
				OnInsert().Value(true, false, func(ctx context.Context) any {
				return myIdGenerator.gen()
			}).OnUpdate().Never(),

			// 向 user 表插入记录时，若 name 列对应的实体字段为 nil，则随机生成该列的值。
			orm.NewColumnPolicyConfig("name").ForTable("user").
				OnInsert().Value(false, false, func(ctx context.Context) any {
				return fmt.Sprintf("user_%09d", rand.Intn(1000000000))
			}),

			// 向 user 表插入记录时，device_id 列的值从 ctx 获取。
			orm.NewColumnPolicyConfig("device_id").ForTable("user").
				OnInsert().Value(true, true, func(ctx context.Context) any {
				if region, ok := ctx.Value("DEVICE_ID").(string); ok {
					return region
				}
				return nil
			}),

			// 使用内置的RowVersion策略
			orm.NewColumnPolicyConfig("version").UseRowVersion(),
		},
	}.Build()

	ctx := context.WithValue(context.Background(), "DEVICE_ID", "8c74fe407249")

	u := &User{Email: new("john@example.com")}
	db.Insert[User](ctx).Entities(u).Do()
	// SQL示意：
	// INSERT INTO user(id, name, email, device_id, version) VALUES(2133537979954626560, 'user_320598860', 'john@example.com', '8c74fe407249', 1)

	fmt.Println(*u.Id)       // 2133537979954626560
	fmt.Println(*u.Name)     // user_320598860
	fmt.Println(*u.DeviceId) // 8c74fe407249
	fmt.Println(*u.Version)  // 1

	u = &User{Id: u.Id, Email: new("alex@example.com")}
	db.Update[User](nil).Entity(u).Do()
	// SQL示意：
	// UPDATE user SET email = 'alex@example.com', version = version + 1
}
```

## 软删除模式

软删除模式用于启用高级执行器 `DeleteSoftly`。

软删除的设计兼容表的唯一约束——使唯一约束在删除记录后失效，实现方案是：在表中增加删除标记列，并将它纳入联合唯一索引。

{{<code>}}orm.NewColumnPolicyConfig(column string){{</code>}} 的 `column` 参数为删除标记列名，`OnDeleteSoftly` 的事件方法 `AssignedPkMode(normalValue)` 和 `AssignedNullMode(normalValue)` 用于指定模式，其中 `normalValue` 参数指定了正常（未删除）数据的查询条件。

### AssignedPkMode

该模式删除记录时会将删除标记列的值设为主键值。要求表必须有且仅有一个主键列，实体对应字段必须带 `pk` [标签](../../entity/tag)，且删除标记列与主键列的类型相同。所有数据库都可使用该模式。

*Example*

```mysql
CREATE TABLE user (
	id BIGINT PRIMARY KEY,
	name VARCHAR(20) NOT NULL,
	deleted BIGINT NOT NULL DEFAULT 0,
	UNIQUE (name, deleted)
);
```

```go
type User struct {
	Id      *int64 `orm:"pk"`
	Name    *string
	Deleted *int64
}

func main() {
	// ...

	db := orm.Config{
		RawDB:  rawDB,
		DBType: orm.DBType_.MySQL,
		ColumnPolicyConfigs: orm.ColumnPolicyConfigs{
			orm.NewColumnPolicyConfig("deleted").OnDeleteSoftly().AssignedPkMode(0),
		},
	}.Build()

	db.FindOne[User](nil).Cond(func(c *orm.Cond) {
		c.Eq("id", 1)
	}).Do()
	// SQL示意：
	// SELECT id, name, deleted FROM user WHERE id = 1 AND deleted = 0

	db.DeleteSoftly[User](nil).Cond(func(c *orm.Cond) {
		c.Eq("id", 1)
	}).Do()
	// SQL示意：
	// UPDATE user SET deleted = id WHERE id = 1 AND deleted = 0
}
```

### AssignedNullMode

该模式删除记录时会将删除标记列的值设为 `null`。要求唯一索引允许含有 `null` 的重复键值，因此仅适用于部分数据库，如 MySQL、PostgreSQL 和 SQLite。而 Oracle 和 SQL Server 的唯一索引非此特性，因此不能使用该模式。可通过下面的 SQL 测试。

```sql
-- 测试是否可用AssignedNullMode

CREATE TABLE tab (
	col1 VARCHAR(10),
	col2 VARCHAR(10),
	UNIQUE (col1, col2)
);

insert into tab values('a', null);
insert into tab values('a', null); -- 此语句必须成功才能使用AssignedNullMode
```

*Example*

```mysql
CREATE TABLE user (
	id BIGINT PRIMARY KEY,
	name VARCHAR(20) NOT NULL,
	deleted TINYINT(1) DEFAULT 0,
	UNIQUE (name, deleted)
);
```

```go
type User struct {
	Id      *int64
	Name    *string
	Deleted *bool
}

func main() {
	// ...

	db := orm.Config{
		RawDB:  rawDB,
		DBType: orm.DBType_.MySQL,
		ColumnPolicyConfigs: orm.ColumnPolicyConfigs{
			orm.NewColumnPolicyConfig("deleted").OnDeleteSoftly().AssignedNullMode(0),
		},
	}.Build()

	db.FindOne[User](nil).Cond(func(c *orm.Cond) {
		c.Eq("id", 1)
	}).Do()
	// SQL示意：
	// SELECT id, name, deleted FROM user WHERE id = 1 AND deleted = 0

	db.DeleteSoftly[User](nil).Cond(func(c *orm.Cond) {
		c.Eq("id", 1)
	}).Do()
	// SQL示意：
	// UPDATE user SET deleted = null WHERE id = 1 AND deleted = 0
}
```
