## 1. Schema 是什么？

在 PostgreSQL 中，**Schema 是数据库内部的一层命名空间（namespace）**。

它用于组织数据库对象，例如：

- Table
- View
- Function
- Sequence
- Type

可以把它简单理解成：

> **Schema 是 Database 里面用来组织和隔离数据库对象的“容器”。**

整个结构可以理解成：

```
PostgreSQL Server
│
├── Database: seer
│   │
│   ├── Schema: public
│   │   ├── Table: users
│   │   ├── Table: telegram_bindings
│   │   └── Table: health_factors
│   │
│   └── Schema: analytics
│       ├── Table: daily_stats
│       └── Table: reports
│
└── Database: another_database
    └── Schema: public
        └── ...
```

所以最重要的层级关系是：

```
Database
    ↓
Schema
    ↓
Table
```

---

# 2. Schema 和 Table 有什么区别？

这是最容易混淆的地方。

### Table 是数据结构

例如：

```
CREATE TABLE users (
    id UUID PRIMARY KEY,
    username TEXT,
    created_at TIMESTAMPTZ
);
```

`users` 是一张真正存储数据的表：

```
users
┌──────────────┬──────────┬─────────────────────┐
│ id           │ username │ created_at          │
├──────────────┼──────────┼─────────────────────┤
│ xxx          │ alice    │ 2026-09-03 10:00:00 │
│ xxx          │ bob      │ 2026-09-03 11:00:00 │
└──────────────┴──────────┴─────────────────────┘
```

### Schema 是组织这些对象的命名空间

例如：

```
public
│
├── users
├── telegram_bindings
└── health_factors
```

这里：

```
public = Schema
users  = Table
```

因此：

```
public.users
```

表示：

> `public` Schema 中的 `users` Table。

---

# 3. 为什么不能只有 Database → Table？

假设一个数据库里面只有 Table：

```
seer
├── users
├── reports
├── logs
├── jobs
├── daily_stats
├── ...
```

当系统越来越复杂，所有对象都堆在一起，会越来越难管理。

Schema 可以把它们分组：

```
seer
│
├── public
│   ├── users
│   ├── telegram_bindings
│   └── health_factors
│
├── analytics
│   ├── daily_stats
│   └── reports
│
└── internal
    ├── jobs
    └── system_logs
```

这样就形成了逻辑上的隔离。

可以类比成：

```
Database = 一个项目
Schema   = 项目里的目录
Table    = 目录里的文件
```

当然，这只是帮助理解的类比。

Schema 不只是“文件夹”，它还具有**命名空间和权限管理**的作用。

---

# 4. Schema 最重要的作用：命名空间

假设有两个 Schema：

```
public
└── users

internal
└── users
```

两个 Schema 都可以有一张叫 `users` 的表。

它们并不冲突，因为完整名称不同：

```
public.users
internal.users
```

例如：

```
CREATE SCHEMA internal;

CREATE TABLE public.users (
    id UUID PRIMARY KEY
);

CREATE TABLE internal.users (
    id UUID PRIMARY KEY
);
```

现在数据库里存在两张不同的表：

```
public.users
internal.users
```

这就是 Schema 的**命名空间**作用。

---

# 5. 什么是 Schema 的“限定名称”？

数据库对象可以使用：

```
schema.object
```

的形式访问。

例如：

```
SELECT *
FROM public.users;
```

这里：

```
public = Schema
users  = Table
```

完整名称就是：

```
public.users
```

如果是：

```
SELECT *
FROM analytics.daily_stats;
```

那么：

```
analytics = Schema
daily_stats = Table
```

---

# 6. 为什么平时可以直接写 users？

你可能会发现 PostgreSQL 中经常写：

```
SELECT *
FROM users;
```

而不是：

```
SELECT *
FROM public.users;
```

这是因为 PostgreSQL 有一个非常重要的概念：

## `search_path`

它定义了 PostgreSQL **去哪些 Schema 中寻找对象**。

例如：

```
SHOW search_path;
```

可能得到：

```
"$user", public
```

于是当你执行：

```
SELECT *
FROM users;
```

PostgreSQL 会按照 `search_path` 去寻找 `users`。

如果 `public.users` 存在，就可以直接使用：

```
SELECT *
FROM users;
```

而不必写：

```
SELECT *
FROM public.users;
```

所以：

```
SELECT * FROM users;
```

和：

```
SELECT * FROM public.users;
```

在典型的默认配置下可能指向同一个对象。

---

# 7. 如何创建 Schema？

使用：

```
CREATE SCHEMA analytics;
```

然后：

```
CREATE TABLE analytics.daily_stats (
    id BIGINT,
    stat_date DATE,
    value INTEGER
);
```

现在：

```
seer
│
├── public
│   └── ...
│
└── analytics
    └── daily_stats
```

查询：

```
SELECT *
FROM analytics.daily_stats;
```

---

# 8. 如何查看 Schema？

在 `psql` 中：

```
\dn
```

例如：

```
      List of schemas
   Name    |   Owner
-----------+----------
 public    | postgres
 analytics | seer_app
```

也可以通过 SQL：

```
SELECT schema_name
FROM information_schema.schemata;
```

---

# 9. Schema 还可以控制权限

这是 Schema 比“普通文件夹”更重要的地方。

例如：

```
public
└── users

internal
└── system_logs
```

你可能希望：

```
应用程序
    ↓
可以访问 public
    ↓
不能访问 internal
```

可以通过权限控制实现。

例如：

```
CREATE SCHEMA internal;

REVOKE ALL
ON SCHEMA internal
FROM PUBLIC;
```

然后只给特定角色权限。

这使 Schema 可以成为一种**逻辑隔离边界**。

---

# 10. Schema 和 Database 的区别

这两个概念一定要分清。

### Database

Database 是一个更大的隔离单位。

例如：

```
PostgreSQL
│
├── seer
├── test
└── development
```

不同 Database 之间是相互独立的。

---

### Schema

Schema 在 Database **内部**。

```
PostgreSQL
│
└── seer Database
    │
    ├── public Schema
    ├── analytics Schema
    └── internal Schema
```

因此：

```
Database
    └── Schema
        └── Table
```

是非常重要的层级关系。

---

# 11. Schema 和 SQL Server 的概念

如果你以前主要使用 SQL Server，这个概念其实并不陌生。

SQL Server 中也有：

```
Database
    ↓
Schema
        ↓
Table
```

例如：

```
MyDatabase
├── dbo
│   ├── Users
│   └── Orders
│
└── Reporting
    └── DailyStatistics
```

PostgreSQL：

```
seer
├── public
│   ├── users
│   └── orders
│
└── reporting
    └── daily_statistics
```

所以对你来说，**Schema 并不是 PostgreSQL 特有的陌生思想**。

PostgreSQL 只是把 Schema 这个概念用得比较重要。

---

# 12. PostgreSQL 默认的 `public` Schema

新建 PostgreSQL Database 后，通常会存在：

```
public
```

Schema。

所以你可能直接：

```
CREATE TABLE users (...);
```

实际上创建的是：

```
public.users
```

也就是说：

```
CREATE TABLE users (...);
```

通常可以理解为：

```
CREATE TABLE public.users (...);
```

这也是为什么很多 PostgreSQL 项目刚开始的时候，你根本不需要自己创建 Schema。

---

# 13. Seer 项目应该怎么做？

你现在的 Seer 是一个早期 MVP。

我建议直接：

```
seer Database
│
└── public Schema
    │
    ├── users
    ├── telegram_bindings
    ├── binding_tokens
    └── health_factors
```

例如：

```
CREATE TABLE public.users (
    id UUID PRIMARY KEY,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

```
CREATE TABLE public.telegram_bindings (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    telegram_user_id BIGINT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

你甚至可以直接写：

```
CREATE TABLE users (...);
```

因为默认就是 `public`。

---

# 14. 什么时候才需要多个 Schema？

例如未来 Seer 发展成：

```
seer
│
├── public
│   ├── users
│   ├── telegram_bindings
│   └── health_factors
│
├── analytics
│   ├── daily_health_stats
│   └── reports
│
└── internal
    ├── jobs
    └── system_logs
```

这时候 Schema 就开始有价值了。

例如：

### `public`

核心业务数据：

```
users
telegram_bindings
health_factors
alerts
```

### `analytics`

分析数据：

```
daily_stats
reports
metrics
```

### `internal`

内部系统数据：

```
jobs
job_executions
system_logs
```

这样不同领域的数据可以自然地隔离。

---

# 15. 但是不要为了“生产级”而提前创建一堆 Schema

这是你现在尤其需要注意的。

不要一开始就：

```
public
users
...

auth
users
...

analytics
...

internal
...

audit
...

system
...
```

然后花很多时间研究 Schema 权限、`search_path`、跨 Schema 查询。

对于你的 Seer MVP，这很可能属于**提前设计**。

现在：

```
seer
└── public
    ├── users
    ├── telegram_bindings
    ├── binding_tokens
    └── health_factors
```

完全可以。

等真正出现：

> “我的业务数据、分析数据、内部系统数据需要明显隔离。”

再引入：

```
analytics
internal
```

---

# 16. 一个完整的小例子

假设我们创建一个 Seer 数据库：

```
Database
└── seer
```

创建两个 Schema：

```
CREATE SCHEMA analytics;
CREATE SCHEMA internal;
```

创建业务表：

```
CREATE TABLE public.users (
    id UUID PRIMARY KEY,
    username TEXT NOT NULL
);
```

创建分析表：

```
CREATE TABLE analytics.daily_stats (
    stat_date DATE PRIMARY KEY,
    active_users INTEGER NOT NULL
);
```

创建内部任务表：

```
CREATE TABLE internal.jobs (
    id UUID PRIMARY KEY,
    job_name TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

最终：

```
seer
│
├── public
│   └── users
│
├── analytics
│   └── daily_stats
│
└── internal
    └── jobs
```

查询：

```
SELECT *
FROM public.users;
```

```
SELECT *
FROM analytics.daily_stats;
```

```
SELECT *
FROM internal.jobs;
```

这就是 Schema 最基本、最核心的使用方式。

---

# 17. Schema 需要掌握到什么程度？

对于你目前的 Seer，我建议分成三个层次。

### 🟢 现在必须理解

```
Database
    ↓
Schema
    ↓
Table
```

知道：

- Schema 是命名空间
- Table 是存业务数据的
- 默认 Schema 通常是 `public`
- `public.users` 表示 `public` 下的 `users`
- Schema 可以进行权限隔离

这些就够了。

---

### 🟡 知道存在，以后再学

```
search_path
```

以及：

```
GRANT
REVOKE
```

涉及 Schema 的权限控制。

知道它们是干什么的即可。

---

### 🔴 现在不要深入

暂时不用研究：

- 复杂的 Schema 权限模型
- 多 Schema 多租户架构
- 跨 Schema 权限设计
- `search_path` 的各种安全陷阱
- 大型企业数据库 Schema 架构
- Schema 与 FDW 等高级特性的组合

这些等 Seer 真正遇到需求再学。

---

# 18. 最终建立一个正确的心智模型

你可以把 PostgreSQL 想成：

```
PostgreSQL Server
│
├── Database
│   │
│   ├── Schema
│   │   │
│   │   ├── Table
│   │   ├── View
│   │   ├── Function
│   │   └── ...
│   │
│   └── Schema
│       └── ...
│
└── Database
    └── ...
```

而 Schema 最核心的一句话是：

> **Schema 是 Database 内部用于组织和隔离数据库对象的命名空间；Table 则是其中真正用于存储结构化业务数据的对象。**

对于你的 **Seer**：

```
PostgreSQL
└── seer
    └── public
        ├── users
        ├── telegram_bindings
        ├── binding_tokens
        └── health_factors
```