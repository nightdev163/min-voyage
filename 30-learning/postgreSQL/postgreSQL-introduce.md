# PostgreSQL 初学者进阶大纲：相对其他关系型数据库的特色能力

> 适用对象：已经会使用 `SELECT`、`INSERT`、`UPDATE`、`DELETE`、表、索引和事务的初学者。
>
> 目标：建立 PostgreSQL 的思维方式，而不只是把其他数据库的 SQL 语法迁移过来。这里的“独有”指 PostgreSQL 中特别成熟、常见或具有代表性的能力；部分能力在其他产品中也可能以不同形式出现。

## 一、先建立 PostgreSQL 的对象模型

### 1. 数据库、模式和 `search_path`

- **为什么重要**：PostgreSQL 的一个数据库可包含多个 schema；schema 像数据库内的命名空间，适合隔离业务模块、租户或扩展对象。
- **核心概念**：
  - `public` 是默认 schema，但生产项目通常应明确使用业务 schema。
  - 同名对象会按照 `search_path` 的顺序解析；连接池和安全场景中要特别注意这个行为。
  - 对象使用 `schema.table` 的完全限定名可避免歧义。
- **最小练习**：创建 `app` schema，将一张表放入其中，分别用 `app.users` 和修改后的 `search_path` 查询它。

```sql
CREATE SCHEMA app;
CREATE TABLE app.users (id bigint PRIMARY KEY, name text NOT NULL);
SET search_path TO app, public;
```

### 2. 角色、权限与默认权限

- **为什么重要**：PostgreSQL 使用统一的 role 模型，一个 role 既可以是登录用户，也可以是权限组；这比“用户 + 角色”分离的模型更直接。
- **核心概念**：
  - `LOGIN`、`NOLOGIN`、`INHERIT`、`SET ROLE`。
  - 权限可以授予数据库、schema、表、列、序列、函数等对象。
  - 新表的权限不自动继承已有表，团队项目需要配置 `ALTER DEFAULT PRIVILEGES`。
- **最小练习**：创建一个不可登录的读写角色和一个登录角色，授予 schema 使用权和表权限。

### 3. 系统目录与 `psql` 元命令

- **为什么重要**：PostgreSQL 用系统目录暴露数据库元数据，排查对象、权限、索引和依赖关系时非常实用。
- **核心概念**：
  - 常用视图：`information_schema`、`pg_catalog.pg_tables`、`pg_indexes`、`pg_stat_activity`。
  - `psql` 常用命令：`\l`（数据库）、`\dn`（schema）、`\dt`（表）、`\d+ 表名`（表详情）、`\du`（角色）、`\x`（扩展显示）。
- **最小练习**：不用图形工具，找出某张表的列、索引和访问权限。

## 二、PostgreSQL 丰富的类型系统

PostgreSQL 不只是“把所有复杂字段放进 JSON”。先学习类型的语义、操作符和索引支持，再选择建模方式。

### 4. 数组类型

- **适合场景**：一条记录中数量有限、同类型、通常整体读取的值，例如标签、可选联系人或每周可用日期。
- **核心概念**：
  - 任意基础类型都可声明为数组，如 `text[]`、`uuid[]`、`integer[]`。
  - 常用操作：包含 `@>`、被包含 `<@`、重叠 `&&`、展开 `unnest()`。
  - 数组查询通常与 GIN 索引搭配。
- **警惕**：数组不是替代关联表的万能方案；需要对数组元素单独关联、排序、附加属性或高频更新时，应建子表。
- **最小练习**：为 `text[]` 标签列创建 GIN 索引，比较有无索引时的查询计划。

### 5. `json` 与 `jsonb`

- **为什么重要**：`jsonb` 是 PostgreSQL 最常用的半结构化数据能力之一，支持结构化查询、包含判断和 GIN 索引。
- **核心概念**：
  - `json` 保留输入文本；`jsonb` 以二进制结构存储，更适合查询和索引。业务表通常优先用 `jsonb`。
  - 常用操作：字段提取 `->`、文本提取 `->>`、路径提取 `#>`、包含 `@>`、路径匹配 `@?`。
  - 为常用访问路径建立表达式索引；为包含查询考虑 GIN 索引。
- **建模原则**：稳定、需要约束或关联的字段仍应使用普通列；将变化快、可选且整体读取的附加属性放入 `jsonb`。
- **最小练习**：存储商品扩展属性，为 `attributes ->> 'brand'` 建表达式索引，并使用 `EXPLAIN (ANALYZE, BUFFERS)` 验证。

```sql
CREATE TABLE products (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name text NOT NULL,
  attributes jsonb NOT NULL DEFAULT '{}'::jsonb
);

CREATE INDEX products_brand_idx ON products ((attributes ->> 'brand'));
```

### 6. 范围类型与多范围类型

- **适合场景**：时间段、价格区间、库存区间、预约时段等带上下界的数据。
- **核心概念**：
  - 常用类型：`int4range`、`int8range`、`numrange`、`tsrange`、`tstzrange`、`daterange`。
  - 范围边界用 `[)`、`[]`、`()`、`(]` 表示；要明确是否包含端点。
  - 常用操作：包含 `@>`、重叠 `&&`、相邻 `-|-`。
  - 多范围类型可以表达多个不连续区间。
- **最小练习**：为会议室预约表创建 `tstzrange` 列，并阻止同一会议室的预约时间重叠。

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE room_bookings (
  room_id bigint NOT NULL,
  period tstzrange NOT NULL,
  EXCLUDE USING gist (room_id WITH =, period WITH &&)
);
```

### 7. 网络、UUID、枚举、领域和复合类型

- **网络类型**：`inet`、`cidr`、`macaddr`，可按 IP 地址和网段做语义化查询。
- **UUID**：适合分布式 ID；较新的 PostgreSQL 可用内置 `gen_random_uuid()` 生成，旧版本需确认可用的扩展或函数。不要误以为 UUID 列天然有序或没有索引成本。
- **枚举 `ENUM`**：适合值集合稳定的状态；若状态频繁调整，查找表或 `text + CHECK` 往往更易演进。
- **领域 `DOMAIN`**：为基础类型加上可复用约束，如非负金额、合法邮箱格式。
- **复合类型**：可表达一组结构化字段；初学阶段先理解即可，业务建模通常优先选择普通表或 `jsonb`。
- **最小练习**：使用 `inet` 查询某个网段中的访问记录，并用 `CHECK` 或 domain 约束非法值。

## 三、并发：理解 MVCC、快照与维护

### 8. MVCC（多版本并发控制）

- **为什么重要**：这是 PostgreSQL 使用体验中最关键的底层概念。更新一行时，通常会产生新版本；读取在自己的快照中看到一致的数据。
- **你需要理解的结果**：
  - 普通读取通常不会阻塞写入，普通写入通常也不会阻塞读取。
  - 删除或更新后的旧行版本不会立刻从文件中清除，会形成“死元组”（dead tuples）。
  - 长事务会阻碍旧版本回收，导致表膨胀、事务 ID 风险和复制延迟。
- **最小练习**：开两个会话：一个长时间保持事务不提交，另一个反复更新同一批行；观察 `pg_stat_activity` 和表维护行为。

### 9. `VACUUM`、autovacuum 与 `ANALYZE`

- **为什么重要**：在 PostgreSQL 中，常规维护不是可选项。autovacuum 默认开启并应保持开启；它回收可重用空间、更新统计信息并帮助避免事务 ID 回绕问题。
- **核心概念**：
  - `VACUUM` 回收死元组供表复用；普通 `VACUUM` 一般不把磁盘空间立即还给操作系统。
  - `VACUUM FULL` 会重写表并持有强锁，只在确认需要且安排好维护窗口时使用。
  - `ANALYZE` 收集统计信息，影响优化器的行数估算与执行计划。
  - 高频更新表可能需要针对表或列调整 autovacuum 阈值和统计目标。
- **最小练习**：大量更新一张表后运行 `ANALYZE`，对比更新前后的 `EXPLAIN` 行数估算。

### 10. 事务隔离、锁与咨询锁

- **核心概念**：
  - 默认隔离级别为 `READ COMMITTED`；还应了解 `REPEATABLE READ` 和 PostgreSQL 的可串行化快照隔离。
  - 排查阻塞时查看 `pg_stat_activity`、`pg_locks`，而不是直接重启数据库。
  - `SELECT ... FOR UPDATE` 锁住将被修改的行；用清晰的访问顺序降低死锁概率。
  - 咨询锁（advisory lock）以应用定义的键协调任务，例如确保同一租户只有一个结算任务执行。
- **最小练习**：实现一个库存扣减事务，分别测试并发扣减、行锁和死锁场景。

## 四、索引与查询能力

### 11. 不止 B-tree：选择正确的索引访问方法

- **B-tree**：默认选择，适合等值、范围、排序和前缀匹配等常规条件。
- **GIN**：适合一个值中包含多个可检索元素的场景，如 `jsonb`、数组、全文检索；写入成本通常较高。
- **GiST**：适合范围、几何、相似度等“可重叠/可距离计算”的数据，也可用于排他约束。
- **BRIN**：体积极小，适合物理存储顺序与查询列高度相关的大表，例如按时间持续写入的事件表。
- **Hash 与 SP-GiST**：了解适用面即可，遇到明确的数据分布和操作符需求时再深入。
- **最小练习**：为时间序列数据分别创建 B-tree 与 BRIN，比较大小和按时间范围查询的计划。

### 12. 表达式、部分、覆盖与并发索引

- **表达式索引**：对 `lower(email)`、`(data ->> 'status')` 等表达式建索引，查询表达式须匹配。
- **部分索引**：只索引满足条件的少数行，例如 `WHERE deleted_at IS NULL` 或待处理订单；节省空间且更聚焦。
- **覆盖索引**：`INCLUDE` 加入只用于返回的列，可能支持 index-only scan，但不参与索引排序和唯一性。
- **并发建索引**：生产库大表可用 `CREATE INDEX CONCURRENTLY` 降低对写入的影响；它不能在事务块中执行，且需监控失败留下的无效索引。
- **最小练习**：为活跃用户查询设计部分覆盖索引，用 `EXPLAIN (ANALYZE, BUFFERS)` 检验实际收益。

### 13. `EXPLAIN (ANALYZE, BUFFERS)`：性能分析的起点

- **必须掌握的读法**：
  - 估算行数与实际行数是否差异很大。
  - 扫描方式（Seq Scan、Index Scan、Bitmap Heap Scan）。
  - 连接方式（Nested Loop、Hash Join、Merge Join）。
  - `BUFFERS` 中的共享缓冲命中与读取情况。
- **安全习惯**：`EXPLAIN ANALYZE` 会真正执行 SQL。对写操作先在事务中运行并回滚，或使用可控的测试环境。
- **优化顺序**：先确认索引、谓词写法、统计信息和数据分布，再考虑改参数；不要因为一次 Seq Scan 就盲目加索引。
- **最小练习**：挑选一个慢查询，记录计划、创建或修改一个索引、再次记录计划并比较。

## 五、SQL 表达力与数据完整性

### 14. `RETURNING`、`UPSERT` 和数据修改 CTE

- **`RETURNING`**：`INSERT`、`UPDATE`、`DELETE` 可直接返回受影响行，避免额外查询；不同 PostgreSQL 版本对其他语句的支持范围可能不同。
- **`INSERT ... ON CONFLICT`**：PostgreSQL 的 UPSERT 语法，支持 `DO NOTHING` 和 `DO UPDATE`，并可引用 `EXCLUDED` 中的候选新行。
- **数据修改 CTE**：可在一个语句中组织多步数据变更；应先保证可读性，复杂流程仍可使用清晰的事务代码。
- **最小练习**：按唯一邮箱插入用户，冲突时更新昵称并通过 `RETURNING` 返回最终记录。

```sql
INSERT INTO app.users (id, name)
VALUES (1, 'Ada')
ON CONFLICT (id) DO UPDATE
SET name = EXCLUDED.name
RETURNING id, name;
```

### 15. 窗口函数、递归 CTE 与 `LATERAL`

- **窗口函数**：使用 `row_number()`、`rank()`、`lag()`、`lead()` 和窗口聚合解决分组排名、环比、留存等问题，避免在应用层循环查询。
- **递归 CTE**：使用 `WITH RECURSIVE` 查询树、组织关系、路径和层级数据；需要设置合理深度与防环策略。
- **`LATERAL`**：右侧子查询可引用左侧行，适合“每个用户取最新一笔订单”等按行关联的派生查询。
- **最小练习**：写出“每个客户最近两笔订单”和“员工组织树”两个查询。

### 16. 约束、排他约束和延迟约束

- **常规约束**：`PRIMARY KEY`、`FOREIGN KEY`、`UNIQUE`、`CHECK`、`NOT NULL` 是数据完整性的首选防线。
- **排他约束**：用 `EXCLUDE` 加操作符定义“不能冲突”的业务规则，预约时间不可重叠是典型例子。
- **可延迟约束**：`DEFERRABLE INITIALLY DEFERRED` 将检查推迟到事务提交时，适合互相引用或批量换位等场景；不要默认使用，先确保逻辑可理解。
- **最小练习**：为预约表添加排他约束，验证重叠预约失败、相邻预约成功。

## 六、全文、地理与扩展生态

### 17. 内置全文检索

- **为什么重要**：对中等规模的站内搜索，PostgreSQL 的 `tsvector`、`tsquery`、词典和 GIN 索引常可满足需求，无需一开始引入专用搜索服务。
- **核心概念**：
  - `to_tsvector()` 将文本转换为词位向量，`plainto_tsquery()` 或 `websearch_to_tsquery()` 构造查询。
  - 使用 `@@` 匹配，用 `ts_rank()` 排序。
  - 多语言搜索需要选择正确的文本搜索配置；中文通常需要额外分词扩展或外部搜索方案。
- **最小练习**：为文章标题和正文构造加权检索向量，创建 GIN 索引并实现关键词排序。

### 18. 扩展：数据库能力的插件机制

- **为什么重要**：扩展是 PostgreSQL 生态的核心。扩展会在数据库中创建函数、类型、操作符或访问方法，因此安装前要评估来源、版本和权限。
- **优先认识**：
  - `pgcrypto`：加密、散列和随机数据等函数；密码与密钥的安全边界需要单独评估。
  - `uuid-ossp`：一组 UUID 生成函数；新项目通常优先确认内置函数是否满足需要。
  - `citext`：大小写不敏感文本类型。
  - `pg_trgm`：模糊匹配和相似度搜索。
  - `btree_gist`：让 B-tree 可比较类型用于 GiST，常与排他约束配合。
  - PostGIS：地理空间数据和查询的事实标准扩展，需单独系统学习。
- **最小练习**：安装 `pg_trgm`，为用户名创建 trigram GIN 索引，实现拼写相近搜索。

## 七、安全、隔离与大规模数据

### 19. 行级安全（RLS）

- **适合场景**：多租户系统中，不同用户或租户只能看到自己的行。
- **核心概念**：
  - `ENABLE ROW LEVEL SECURITY` 后，用 `CREATE POLICY` 定义 `USING`（可见/可操作的旧行）和 `WITH CHECK`（可写入的新行）规则。
  - 表所有者和具有 `BYPASSRLS` 的角色可绕过策略；要在测试中使用接近真实权限的角色验证。
  - 应用把当前租户信息安全地传递给数据库会话，策略本身不能替代认证与参数化查询。
- **最小练习**：为带 `tenant_id` 的表建立查询和写入策略，用两个租户角色验证隔离。

### 20. 声明式分区与表继承

- **声明式分区**：用 `PARTITION BY RANGE`、`LIST`、`HASH` 拆分大表，适合时间序列、归档和按租户分布等明确的访问模式。
- **关键认知**：分区不是自动加速开关。分区键、查询条件、索引、分区数量和维护流程必须一起设计，才能触发分区裁剪并获得收益。
- **表继承**：是 PostgreSQL 历史悠久且更灵活的特性；新业务的分区优先使用声明式分区，只有需要其独特继承语义时再深入。
- **最小练习**：按月创建事件分区，查询单月数据时确认计划只访问对应分区。

### 21. 物化视图、外部数据封装与逻辑复制

- **物化视图**：将查询结果持久化，适合读多写少的聚合报表；用 `REFRESH MATERIALIZED VIEW` 更新，理解并发刷新需要唯一索引等条件。
- **外部数据封装（FDW）**：以表的形式访问外部数据源，例如其他 PostgreSQL、文件或服务；要评估网络、下推能力和事务边界。
- **逻辑复制**：按发布/订阅复制指定表的变更，适合数据分发、迁移和部分读库；它不是完整高可用方案，序列、DDL 和冲突处理都需单独设计。
- **最小练习**：创建一个物化视图和唯一索引，执行一次刷新并观察结果变化。

## 八、建议学习顺序（8 个阶段）

| 阶段 | 重点 | 达成标准 |
| --- | --- | --- |
| 1 | `psql`、schema、role、基本 DDL | 能独立创建数据库结构和最小权限 |
| 2 | 常规类型、约束、`IDENTITY`、`RETURNING`、`ON CONFLICT` | 能写出可靠的单表读写 |
| 3 | `jsonb`、数组、范围类型 | 能根据查询和约束选择建模方式 |
| 4 | MVCC、事务、锁、autovacuum | 能解释长事务和死元组的影响 |
| 5 | B-tree、GIN、GiST、BRIN、`EXPLAIN` | 能用计划验证而非猜测索引效果 |
| 6 | 窗口函数、递归 CTE、`LATERAL` | 能把常见报表和层级查询留在 SQL 中完成 |
| 7 | 全文检索、常用扩展、RLS | 能为搜索和多租户选择合适方案 |
| 8 | 分区、物化视图、复制 | 能判断何时需要规模化特性，以及何时不需要 |

## 九、入门时最容易踩的坑

1. 把 PostgreSQL 当成 MySQL 的替代品，只使用最基础的 `varchar`、B-tree 和普通 SQL。
2. 所有动态字段都塞进 `jsonb`，导致无法约束、难以关联且索引失控。
3. 认为 `UPDATE` 原地修改数据，忽略 MVCC 带来的死元组和 autovacuum。
4. 禁用或忽略 autovacuum，等性能和磁盘问题出现后才处理。
5. 不看 `EXPLAIN ANALYZE`，仅凭“加了索引”判断性能优化成功。
6. 盲目分区：表不够大、查询没有分区键条件，反而增加维护复杂度。
7. 使用超级用户连接应用，或只在应用层做多租户过滤而没有数据库层隔离。
8. 在生产环境直接运行未知成本的 `EXPLAIN ANALYZE`、`VACUUM FULL` 或大范围 DDL。

## 十、一个可持续练习项目

用“多租户预约平台”贯穿学习：租户、用户、会议室、预约、文章帮助中心和操作日志。

- 使用 schema 和 role 管理对象与权限。
- 用 `tstzrange + EXCLUDE` 防止会议室时间冲突。
- 用 `jsonb` 保存可选配置，用表达式索引优化常用筛选。
- 用 RLS 实现租户隔离。
- 用 GIN 做标签或全文搜索。
- 用 `EXPLAIN (ANALYZE, BUFFERS)` 优化预约列表。
- 用按月分区存放操作日志，并观察 autovacuum 与统计信息。

完成这个项目后，再按实际工作需要深入 PostgreSQL 官方文档中的并发控制、索引、性能、备份恢复、高可用和扩展开发章节。

## 官方资料入口

- [PostgreSQL Tutorial](https://www.postgresql.org/docs/current/tutorial.html)：完成基础 SQL 后，继续阅读数据定义、并发控制和性能章节。
- [Data Types](https://www.postgresql.org/docs/current/datatype.html)：数组、JSON、范围、网络等类型的权威说明。
- [Concurrency Control](https://www.postgresql.org/docs/current/mvcc.html)：理解 MVCC、隔离级别和锁。
- [Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html)：理解 autovacuum、`VACUUM` 与 `ANALYZE`。
- [Indexes](https://www.postgresql.org/docs/current/indexes.html)：索引类型、表达式索引、部分索引和并发建索引。
- [Extensions](https://www.postgresql.org/docs/current/extend-extensions.html)：扩展的安装和管理方式。
