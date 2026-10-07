````
# Awilix 注入模式导致 Drizzle db 解析异常

日期：2026-09-25

## 问题背景

在 Seer 项目中，使用：

- Next.js App Router
- Awilix 作为 IoC 容器
- Drizzle ORM + PostgreSQL

在 Repository 中调用：

```ts
const [record] = await this.db
    .select()
    .from(bindingChallenges);
````

出现错误：

```
AwilixResolutionError: Could not resolve 'select'

Resolution path: select
```

---

## 现象

Repository:

```
constructor(private db: Db) {
    console.log("db", db);
    console.log("select", db.select);
    this.db = db;
}
```

调试发现：

- `db` 是 `Proxy(Object)`
- 访问 `db.select` 时触发 Awilix resolution

错误含义：

Awilix 认为：

```
db.select
```

表示：

```
container.resolve("select")
```

而不是：

```
drizzleDb.select()
```

---

## 根本原因

Awilix 默认使用：

```
InjectionMode.PROXY
```

Proxy 模式下，constructor 参数应该接收一个依赖对象：

错误：

```
constructor(private db: Db)
```

正确：

```
constructor({ db }: { db: Db }) {
    this.db = db;
}
```

或者：

```
type Dependencies = {
    db: Db;
};

constructor(private deps: Dependencies) {}
```

---

## 正确依赖链

```
container
    |
    | db: asValue(drizzleInstance)
    ↓
Repository
    |
    ↓
Drizzle Database
    |
    ↓
PostgreSQL
```

---

## 当前修复方案

保留 Awilix PROXY 模式。

数据库注册：

```
export const dbRegistrations = {
    db: asValue(db),
};
```

Repository:

```
export class BindingChallengeRepository {

    constructor(
        private deps: {
            db: Db
        }
    ) {}

    async getChallengeByTokenHash(tokenHash: string) {

        const [record] =
            await this.deps.db
                .select()
                .from(bindingChallenges);

        return record;
    }
}
```

---

## 技术债记录

状态：延后学习

原因：

当前 MVP 阶段只需要：

- Service 可以获得 Repository
- Repository 可以获得 DB
- DB 可以访问数据库

不需要深入研究 IoC 容器设计。

后续学习：

- Awilix InjectionMode.PROXY 原理
- InjectionMode.CLASSIC 区别
- asValue / asClass / asFunction 生命周期
- singleton / scoped 生命周期管理
- TypeScript 类型推导优化

---

## 经验总结

依赖注入框架不是简单的参数传递。

IoC 容器会根据自己的规则解析依赖。

遇到：

```
Could not resolve xxx
```

需要先判断：

1. 是依赖没有注册？
2. 是注入模式错误？
3. 是实际对象被替换成 container proxy？

不要直接怀疑业务代码。

---

## MVP 决策

当前优先级：

1. 修复依赖注入
2. 继续完成钱包绑定流程
3. 完成 Web3 用户流程体验

Awilix 深入学习进入技术债列表。

```

我建议这条技术债保留，因为它以后对你从 **C#/.NET DI → Node.js IoC → NestJS/Spring 风格架构** 的迁移会有帮助。

但现在确实不值得展开。你已经抓到了核心：**知道问题是什么、知道临时正确方案、知道以后在哪里补课。**这就是工程管理中的“可控欠债”。
```