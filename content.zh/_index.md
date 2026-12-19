# CozyORM

轻量级 Go 语言 ORM 框架，链式调用模式，极少的 API，灵活兼容各种数据库。

## 特色

- **链式调用**：依托 Go 1.27 泛型方法的革命性特性，实现流畅的链式调用。
- **轻量 API**：仅查询、变更两个基础执行 API，同时封装了 CRUD 等通用 API。
- **SQL 构建**：支持动态 SQL 构建，兼容各种 SQL 方言与参数占位符。
- **获取生成 Key**：兼容各主流数据库插入记录后获取自动生成 Key 的不同机制。
- **自定义映射**：提供更友好的自定义类型映射功能。
- **事务传播**：基于 Context 实现事务传播，使数据库操作代码得到复用。
- **预定义实体**：用于查询少量字段场景下进行动态映射。
- **代码生成**：提供多种常用数据库的实体代码生成器。

## 已测试驱动

- github.com/go-sql-driver/mysql v1.11.0
- github.com/sijms/go-ora/v2 v2.9.0
- github.com/godror/godror v0.51.5
- github.com/jackc/pgx/v5 v5.13.0
- github.com/lib/pq v1.12.3
- github.com/microsoft/go-mssqldb v1.12.0
- modernc.org/sqlite v1.64.0
- github.com/mattn/go-sqlite3 v1.14.55