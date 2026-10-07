
ops:

start services:
	mac: brew services start postgresql@18

services status:
	mac: brew services list | grep postgresql
	pg_isready

conenct services:
	mac: psql (命令行客户端) postgres(数据库名称)

SQL:
如果你说的是 PostgreSQL 自带的 **`psql` 命令**，这三个都是查看数据库对象的快捷命令：

| 命令    | 功能                          | 说明                     |
| ----- | --------------------------- | ---------------------- |
| `\dt` | 查看表（tables）                 | 默认查看当前 schema 下的表      |
| `\dn` | 查看 schema                   | 列出数据库中的 schema         |
| `\du` | 查看用户/角色（users/roles）        | 列出 PostgreSQL 的角色及权限属性 |
| `\dp` | 查看用户拥有的表权限                  |                        |
| `\l`  | 查看当前 PostgreSQL 实例中存在的**数据库 |                        |

### 1. `\dt` —— 查看表

```
\dt
```

例如：

```
 Schema |    Name    | Type  | Owner
--------+------------+-------+-------
 public | users      | table | postgres
 public | orders     | table | postgres
```

也可以：

```
\dt public.*
```

查看 `public` schema 下所有表。

---

### 2. `\dn` —— 查看 Schema

```
\dn
```

例如：

```
      Name       | Owner
-----------------+--------
 public          | postgres
 auth            | postgres
 business        | postgres
```

可以把 **schema 理解成数据库里面的“命名空间/目录”**。

例如：

```
auth.users
business.orders
```

这里：

```
auth       → schema
users      → table

business   → schema
orders     → table
```

---

### 3. `\du` —— 查看用户/角色

```
\du
```

例如：

```
 Role name | Attributes | Member of
-----------+------------+-----------
 postgres  | Superuser  | {}
 app_user  |            | {}
```

PostgreSQL 中更准确地说是 **Role（角色）**，而不是传统意义上的 User。

创建用户：

```
CREATE USER app_user PASSWORD 'xxx';
```

实际上创建的就是一个具有 `LOGIN` 属性的 role。

---

### 你可以顺便记住这一组

`psql` 里非常常用：

```
\l      查看数据库
\c xxx  切换数据库
\dn     查看 schema
\dt     查看表
\d xxx  查看表/对象结构
\du     查看用户/角色
\dp     查看表权限
\df     查看函数
\dv     查看 view
\di     查看 index
```

所以可以简单记成：

> **`\dn` 看“目录”（schema），`\dt` 看“表”，`\du` 看“用户/角色”。**


question:
	