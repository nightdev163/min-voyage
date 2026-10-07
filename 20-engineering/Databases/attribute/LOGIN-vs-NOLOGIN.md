# PostgreSQL `LOGIN` / `NOLOGIN`：从概念到 MVP

## 1. 先建立最核心的概念

PostgreSQL 中有一个非常重要的概念：

> **Role（角色）**

例如：

```
CREATE ROLE seer_dba;
CREATE ROLE seer_app_user;
CREATE ROLE seer_db_owner;
```

它们都是 Role。

Role 可以承担不同职责，其中一个属性就是：

```
LOGIN
NOLOGIN
```

它回答的只有一个问题：

> **这个 Role 能不能直接拿来连接 PostgreSQL？**

---

# 2. `LOGIN` 是什么？

例如：

```
CREATE ROLE seer_app_user
LOGIN
PASSWORD 'xxx';
```

`LOGIN` 表示：

> `seer_app_user` 是一个可以直接登录 PostgreSQL 的 Role。

于是应用可以使用它：

```
Next.js
   │
   │ username = seer_app_user
   │ password = xxx
   ↓
PostgreSQL
```

例如：

```
psql -U seer_app_user -d seer_app
```

如果认证配置允许，并且密码正确，它就可以建立连接。

---

# 3. 但是 LOGIN ≠ 拥有什么权限

这是最重要的区别之一。

假设：

```
CREATE ROLE alice LOGIN PASSWORD 'xxx';
```

这只说明：

```
alice
  ↓
可以尝试登录 PostgreSQL
```

并不意味着：

```
alice
  ↓
可以 SELECT users
可以 INSERT users
可以 DELETE users
可以 DROP TABLE users
```

这些是另外一套机制。

例如：

```
GRANT SELECT ON users TO alice;
```

才意味着：

```
alice
  ↓
可以 SELECT users
```

所以：

```
LOGIN / NOLOGIN
        ↓
   能不能登录

GRANT / ROLE MEMBERSHIP
        ↓
   登录以后能干什么
```

这两个概念一定要分开。

---

# 4. `NOLOGIN` 是什么？

例如：

```
CREATE ROLE seer_db_owner NOLOGIN;
```

意思是：

> 这个 Role 不能直接作为用户登录 PostgreSQL。

你不能把它当成正常应用账号：

```
psql -U seer_db_owner -d seer_app
```

来使用。

那为什么还要创建它？

因为 PostgreSQL 的 Role **不只是“登录账号”**。

Role 还可以作为：

> **权限和所有权的身份载体。**

这就是 `NOLOGIN` 最有价值的地方。

---

# 5. 一个非常直观的类比

把 PostgreSQL 想象成一家公司。

### `LOGIN`

相当于：

> **这个人可以拿工牌进入公司。**

例如：

```
seer_dba
seer_app_user
```

他们可以“进入”。

---

### `NOLOGIN`

相当于：

> **这是一个职位/身份，而不是一个实际拿工牌的人。**

例如：

```
seer_db_owner
```

它可以拥有资源：

```
seer_db_owner
    ↓
拥有数据库对象
```

但是它本身没人拿着它的账号密码登录。

---

# 6. 为什么 Owner 很适合使用 NOLOGIN？

这是你现在 Seer MVP 最值得理解的地方。

假设你这样设计：

```
seer_db_owner
    ↓
数据库 Owner

seer_dba
    ↓
管理员

seer_app_user
    ↓
Next.js
```

三个身份完全不同。

### `seer_db_owner`

```
CREATE ROLE seer_db_owner NOLOGIN;
```

职责：

> **拥有数据库对象。**

它不是给人登录用的。

---

### `seer_dba`

```
CREATE ROLE seer_dba LOGIN PASSWORD 'xxx';
```

职责：

> **数据库管理。**

你本人需要进行数据库管理的时候，用这个身份。

---

### `seer_app_user`

```
CREATE ROLE seer_app_user LOGIN PASSWORD 'xxx';
```

职责：

> **给 Seer 应用使用。**

Next.js 启动以后：

```
Next.js
   ↓
seer_app_user
   ↓
PostgreSQL
```

---

# 7. 三者形成一个很清晰的结构

```
                   PostgreSQL
                       │
              ┌────────┴────────┐
              │                 │
        seer_db_owner       登录身份
          NOLOGIN              │
              │          ┌──────┴──────┐
              │          │             │
              │      seer_dba    seer_app_user
              │       LOGIN          LOGIN
              │
              ↓
        拥有数据库对象
```

这就是为什么你会看到：

```
CREATE ROLE seer_db_owner NOLOGIN;
CREATE ROLE seer_dba LOGIN PASSWORD '...';
CREATE ROLE seer_app_user LOGIN PASSWORD '...';
```

它不是在创建三个“普通用户”。

而是在建立三个**不同职责的数据库身份**。

---

# 8. MVP 中最重要的应用场景

你的 Seer MVP 可以简单分成三个场景。

## 场景 A：Next.js 运行

Next.js 需要访问数据库：

```
Next.js
   ↓
seer_app_user
   ↓
SELECT / INSERT / UPDATE ...
```

因此：

```
CREATE ROLE seer_app_user
LOGIN
PASSWORD 'xxx';
```

必须 `LOGIN`。

否则应用无法使用这个 Role 直接建立数据库连接。

---

# 9. 场景 B：你自己管理数据库

比如你需要：

```
CREATE TABLE users (...);
ALTER TABLE users ...;
CREATE INDEX ...;
```

你作为开发者/管理员：

```
你
 ↓
seer_dba
 ↓
PostgreSQL
```

因此：

```
CREATE ROLE seer_dba
LOGIN
PASSWORD 'xxx';
```

也是 `LOGIN`。

---

# 10. 场景 C：数据库 Owner

现在：

```
seer_db_owner
```

只是承担：

> **“谁拥有这些数据库对象？”**

它没有必要成为一个可以登录的账号。

所以：

```
CREATE ROLE seer_db_owner NOLOGIN;
```

非常合适。

你可以把它理解成：

```
seer_db_owner = 身份标签 / 所有权主体

seer_dba = 实际管理账号

seer_app_user = 实际运行账号
```

---

# 11. 为什么不让 `seer_app_user` 直接当 Owner？

这是生产环境非常重要的安全思想。

假设：

```
seer_app_user
       ↓
拥有所有数据库对象
```

那么如果你的 Web 应用存在严重漏洞，攻击者拿到了：

```
seer_app_user
```

这个数据库账号以后，它拥有的权限可能远远超过：

> “运行应用所需要的权限”。

这就违反了：

> **最小权限原则（Least Privilege）**

更合理的是：

```
Owner
  ↓
负责拥有对象

Application User
  ↓
只获得运行应用需要的权限
```

所以：

```
seer_db_owner
NOLOGIN
```

和：

```
seer_app_user
LOGIN
```

形成了一个很好的安全边界。

---

# 12. `NOLOGIN` 并不意味着“没有权限”

这一点特别容易误解。

例如：

```
CREATE ROLE seer_db_owner NOLOGIN;
```

它虽然不能登录，但是完全可以：

```
拥有数据库
拥有表
拥有 schema
拥有其他对象
```

所以：

```
NOLOGIN ≠ 没有权限
```

准确来说：

```
NOLOGIN
=
不能直接使用这个 Role 建立登录连接
```

而不是：

```
NOLOGIN
=
这个 Role 什么都不能干
```

---

# 13. 那么 Role 为什么要允许 NOLOGIN？

因为 PostgreSQL 把：

> **“身份”**

和：

> **“登录能力”**

分开了。

这让 Role 可以承担两种角色：

```
                    Role
                     │
          ┌──────────┴──────────┐
          │                     │
       登录身份              权限/所有权身份
          │                     │
        LOGIN                  NOLOGIN
          │                     │
     seer_dba             seer_db_owner
     app_user
```

而且实际生产系统中，一个 Role 甚至可以同时承担：

```
权限集合
    ↓
被其他 Role 使用
```

这就是 PostgreSQL Role 模型很核心的思想。

---

# 14. 你现在的 Seer MVP 可以怎么做？

我建议你目前就采用这个简单结构：

```
CREATE ROLE seer_db_owner NOLOGIN;

CREATE ROLE seer_dba
LOGIN
PASSWORD '管理密码';

CREATE ROLE seer_app_user
LOGIN
PASSWORD '应用密码';
```

然后：

```
seer_db_owner
    ↓
负责 Owner

seer_dba
    ↓
你平时管理数据库

seer_app_user
    ↓
Next.js 运行
```

再给 `seer_app_user` 授予它真正需要的业务权限：

```
GRANT CONNECT ON DATABASE seer_app
TO seer_app_user;
```

如果使用 `public` schema：

```
GRANT USAGE ON SCHEMA public
TO seer_app_user;
```

然后授予业务表所需的：

```
GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA public
TO seer_app_user;
```

这样就形成：

```
                 Seer PostgreSQL
                       │
          ┌────────────┼────────────┐
          │            │            │
          ↓            ↓            ↓
   seer_db_owner   seer_dba   seer_app_user
      NOLOGIN        LOGIN        LOGIN
          │            │            │
        Owner        管理员       Next.js
                                   │
                              业务 CRUD
```

---

# 15. 最后记住这 4 句话

你以后看到：

```
CREATE ROLE xxx LOGIN;
```

马上想到：

> **这个 Role 可以直接登录 PostgreSQL。**

看到：

```
CREATE ROLE xxx NOLOGIN;
```

想到：

> **这个 Role 不能直接登录，但可以作为权限/Owner 身份。**

看到：

```
GRANT SELECT ...
```

想到：

> **这个 Role 登录以后可以做什么。**

看到：

```
OWNER
```

想到：

> **这个数据库对象归哪个 Role 所有。**

这四个概念已经足够支撑你现在的 **Seer MVP 数据库权限设计**。

**这里暂时可以停。** 不需要现在继续学习 PostgreSQL Role 的所有高级机制；等你真正执行 `seer_db_owner → seer_dba → seer_app_user` 时遇到权限问题，再学 `GRANT role TO role`、`SET ROLE` 等细节，会更划算。