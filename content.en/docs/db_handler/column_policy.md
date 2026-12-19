---
title: Column Policies
weight: 3
---

# Column Policies

Column policies let advanced executors apply the same rule whenever they insert, update, or soft-delete a row. For example, a policy can set a creation timestamp on insert and prevent later updates to that column.

Create a policy with `orm.NewColumnPolicyConfig(column string)` and chain methods to configure it. By default it applies to every table with that column. Use `ForTable` to limit it to specific tables or `IgnoreTable` to exclude tables.

Only one policy applies to a given column and event. A table-specific policy takes precedence over a default policy. If several policies have the same precedence, the last one added wins.

## Event Handlers

Use `OnInsert`, `OnUpdate`, or `OnDeleteSoftly` to choose the event, then configure its behavior with one of the following methods.

{{<html>}}
<table>
    <thead>
        <tr>
            <th>Event</th><th>Method</th><th>Behavior</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan="3">OnInsert / OnUpdate</td><td style="width: 21em;"><code>Value(force bool, batchReuse bool, value func(ctx context.Context) any)</code></td><td>Generates a column value on insert or update.<br/>Set <code>force</code> to override an explicit value. Otherwise, the callback runs only when the entity field is <code>nil</code>.<br/>For <code>Insert</code> and <code>UpdateBatch</code>, set <code>batchReuse</code> to generate the value once per batch. With reuse disabled, the callback runs for each row that needs a value.<br/><code>value</code> is the callback that generates the value.</td>
        </tr>
        <tr>
            <td><code>Text(force bool, batchReuse bool, text func(ctx context.Context) string)</code></td><td>Uses the same rules as <code>Value</code>, but inserts the callback's result directly into the statement as a SQL expression.</td>
        </tr>
        <tr>
            <td><code>Never()</code></td><td>Omits the column from the insert or update, even if the caller supplies a value.</td>
        </tr>
        <tr>
            <td rowspan="2">OnDeleteSoftly</td><td><code>AssignedPkMode[T](normalValue&nbsp;T)</code></td><td rowspan="2">Selects a <a href="#soft-delete-modes">soft delete mode</a>.</td>
        </tr>
        <tr>
            <td><code>AssignedNullMode[T](normalValue&nbsp;T)</code></td>
        </tr>
    </tbody>
</table>
{{</html>}}

## Built-in Policies

The following methods configure common column policies.

| Method | Behavior |
| --- | --- |
| `UseCreateTime` | Sets the creation timestamp to `time.Now()` on insert if the field is `nil`. Omits the column from updates. |
| `UseUpdateTime` | Sets the timestamp to `time.Now()` on every update and on insert if the field is `nil`. |
| `UseRowVersion` | Initializes a `nil` version field to `1` on insert and increments the stored version on each update. |

## Populating Entity Fields

`OnInsert().Value()` tries to write the generated value to the corresponding entity field. All [key retrieval modes](../../execute/get_generated_key/#retrieval-modes) skip that field.

If the callback returns `nil`, CozyORM skips populating the field. A field accepts values of its own type, and a `*T` field also accepts values of type `T`. For integer conversions, the source and target types must both be signed or both be unsigned, and the value must fit in the target type. CozyORM can also convert `float32` to `float64`. Populating the field does not affect how CozyORM builds the `INSERT` statement.

| Field type   | Type of returned value | Can be populated |
|--------------|------------------------|------------------|
| `*string`    | `*string`              | Yes              |
| `*string`    | `string`               | Yes              |
| `*int64`     | `*int32`               | Yes              |
| `*int64`     | `int`                  | Yes              |
| `*time.Time` | `time.Time`            | Yes              |
| `*float64`   | `float32`              | Yes              |
| `*int32`     | `int64`                | Yes, if in range |
| `*uint64`    | `int32`                | No               |
| `*float32`   | `float64`              | No               |

*Example (Using Column Policies)*

```go
func main() {
	// ...

	db := orm.Config{
		RawDB:       rawDB,
		ColumnPolicyConfigs: orm.ColumnPolicyConfigs{
			// Generate IDs for all tables and prevent later changes to the ID column.
			orm.NewColumnPolicyConfig("id").
				OnInsert().Value(true, false, func(ctx context.Context) any {
				return myIdGenerator.gen()
			}).OnUpdate().Never(),

			// Generate a random name when inserting a user whose Name field is nil.
			orm.NewColumnPolicyConfig("name").ForTable("user").
				OnInsert().Value(false, false, func(ctx context.Context) any {
				return fmt.Sprintf("user_%09d", rand.Intn(1000000000))
			}),

			// Set the device_id column from the context when inserting a user.
			orm.NewColumnPolicyConfig("device_id").ForTable("user").
				OnInsert().Value(true, true, func(ctx context.Context) any {
				if region, ok := ctx.Value("DEVICE_ID").(string); ok {
					return region
				}
				return nil
			}),

			// Use the built-in RowVersion policy.
			orm.NewColumnPolicyConfig("version").UseRowVersion(),
		},
	}.Build()

	ctx := context.WithValue(context.Background(), "DEVICE_ID", "8c74fe407249")

	u := &User{Email: new("john@example.com")}
	db.Insert[User](ctx).Entities(u).Do()
	// Example SQL
	// INSERT INTO user(id, name, email, device_id, version) VALUES(2133537979954626560, 'user_320598860', 'john@example.com', '8c74fe407249', 1)

	fmt.Println(*u.Id)       // 2133537979954626560
	fmt.Println(*u.Name)     // user_320598860
	fmt.Println(*u.DeviceId) // 8c74fe407249
	fmt.Println(*u.Version)  // 1

	u = &User{Id: u.Id, Email: new("alex@example.com")}
	db.Update[User](nil).Entity(u).Do()
	// Example SQL
	// UPDATE user SET email = 'alex@example.com', version = version + 1
}
```


## Soft Delete Modes

Configure a soft delete mode to use the `DeleteSoftly` executor.

To let an active row reuse a unique value after a soft delete, add a deletion marker column and include it in the unique index. For example, a unique index on `(name, deleted)` allows only one active row per name. Deleting a row changes its marker and makes its name available again.

Pass the marker column to {{<code>}}orm.NewColumnPolicyConfig(column string){{</code>}}. Then call `OnDeleteSoftly` and choose `AssignedPkMode(normalValue)` or `AssignedNullMode(normalValue)`. Both use `normalValue` to identify active rows.

### AssignedPkMode

A soft delete sets the marker to the row's primary key. The table must have a single-column primary key, the corresponding entity field must have the [`pk` tag](../../entity/tag/), and the marker must have the same type as the key. This mode works with all supported databases.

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
	// Example SQL
	// SELECT id, name, deleted FROM user WHERE id = 1 AND deleted = 0

	db.DeleteSoftly[User](nil).Cond(func(c *orm.Cond) {
		c.Eq("id", 1)
	}).Do()
	// Example SQL
	// UPDATE user SET deleted = id WHERE id = 1 AND deleted = 0
}
```

### AssignedNullMode

A soft delete sets the marker to `NULL`. This mode requires a unique index that accepts multiple rows with the same key when the marker is `NULL`. The index shown here behaves this way in MySQL, PostgreSQL, and SQLite. Oracle and SQL Server handle this composite key differently. To check your database, run the following statements.

```sql
-- Check whether the unique index supports AssignedNullMode.

CREATE TABLE tab (
	col1 VARCHAR(10),
	col2 VARCHAR(10),
	UNIQUE (col1, col2)
);

insert into tab values('a', null);
insert into tab values('a', null); -- Both inserts must succeed.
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
	// Example SQL
	// SELECT id, name, deleted FROM user WHERE id = 1 AND deleted = 0

	db.DeleteSoftly[User](nil).Cond(func(c *orm.Cond) {
		c.Eq("id", 1)
	}).Do()
	// Example SQL
	// UPDATE user SET deleted = NULL WHERE id = 1 AND deleted = 0
}
```
