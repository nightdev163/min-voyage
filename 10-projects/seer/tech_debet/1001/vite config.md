# 1. Vite / Vitest 配置

## 1.1 vitest.config.ts ESM 加载兼容

### 当前状态

Vitest 启动时出现：

```
Your Vite config uses features that are unsupported by configLoader: 'native'
```

原因：

当前：

```
vitest.config.ts
```

使用 ESM：

```
import { defineConfig } from "vitest/config";
```

但项目没有完全迁移到 Node ESM 模式。

### 当前处理

暂不处理。

继续使用当前 Vite 默认配置加载方式。

### 未来触发条件

- Vite 大版本升级
- native configLoader 成为默认
- 构建出现兼容问题

### 可能方案

方案 1：

```
package.json

{
  "type": "module"
}
```

方案 2：

修改：

```
vitest.config.ts
```

为：

```
vitest.config.mjs
```

---

# 2. vite-tsconfig-paths

## 当前状态

使用：

```
vite-tsconfig-paths
```

解决：

```
import xxx from "@/xxx"
```

路径解析。

启动提示：

```
Vite now supports tsconfig paths resolution natively
```

### 当前处理

继续使用插件。

原因：

- 已工作
- 不影响业务
- 迁移收益低

### 未来处理

迁移到 Vite 原生：

```
resolve: {
    tsconfigPaths: true
}
```

并删除：

```
vite-tsconfig-paths
```

---

# 3. Next.js HTTP API 测试策略

## 当前状态

Route Handler 测试采用：

```
Vitest
    ↓
直接调用 POST()
    ↓
Route Handler
```

例如：

```
const response = await POST(request);
```

没有启动 Next.js Server。

### 优点

- 快
- 易调试
- 适合 MVP

### 缺点

没有覆盖：

- Next.js routing
- middleware
- HTTP server行为

### 当前决定

MVP 阶段保持。

### 未来触发条件

需要验证：

- 部署环境行为
- middleware
- HTTP header
- reverse proxy

增加：

```
Vitest
 +
Next.js Server
 +
fetch
```

集成测试。

---

# 4. Route Handler 与业务层边界

## 当前原则

保持：

```
Next Request / Request
        |
        ↓
Route Handler
        |
        ↓
Service
        |
        ↓
Repository
```

不要让：

```
Service
```

依赖：

```
NextRequest
Response
Next.js API
```

原因：

保持业务代码可测试。

---

# 5. Wallet / Web3 Provider 理解债

## 当前状态

已理解：

```
Wallet
 |
Account
 |
Connector
 |
Provider
 |
Chain
 |
Address
```

但以下知识仍需整理：

- EVM Account 模型
- Provider API
- Connector 自动重连机制
- 多钱包注入机制
- 非 EVM 钱包差异

### 当前处理

记录学习，不阻塞 MVP。

---

# 6. Wallet Connector 自动重连行为

## 当前问题

刷新页面：

```
status: connecting

connector:
OKX Wallet

↓

status: connected
```

原因：

wagmi 自动恢复连接状态。

### 当前处理

接受 wagmi 默认行为。

### 未来优化

明确：

- 是否允许 autoConnect
- 用户主动断开逻辑
- connector 状态展示

---

# 7. 数据库删除策略

## 当前设计

用户相关数据：

```
users

 ├── telegram_accounts
 └── wallets
```

考虑：

```
ON DELETE CASCADE
```

### 当前决定

MVP 使用级联删除。

原因：

子数据生命周期依赖 User。

### 未来重新评估

如果出现：

- 审计日志
- 历史通知
- 用户行为分析

则考虑：

- soft delete
- 保留历史数据

---

# 8. Drizzle ORM 与特殊 SQL

## 当前状态

普通 CRUD 使用：

```
Drizzle ORM
```

特殊 SQL：

例如：

```
DELETE FROM users
USING telegram_accounts
```

允许：

```
db.execute(sql`...`)
```

### 当前原则

不要为了 ORM 纯度牺牲 SQL 清晰度。

---

# 9. 测试环境初始化组织

## 当前问题

不同业务需要不同测试初始化。

### 当前方案

避免全部放：

```
vitest.config.ts setupFiles
```

改为：

业务测试显式：

```
import "./setup";
```

结构：

```
tests

modules

 user
   setup.ts
   xxx.test.ts

 wallet
   setup.ts
   xxx.test.ts
```

### 优点

避免业务测试污染。

---

# 10. 测试环境 Container 初始化

## 当前状态

生产：

```
container.ts

注册:
infrastructure
modules
```

测试：

需要额外：

- mock
- 测试方法
- 数据清理

### 当前原则

不要修改生产代码满足测试。

测试专用扩展：

例如：

```
prototype augmentation
```

仅存在测试环境。

---

# 11. 当前未解决但接受的问题

## UI 状态管理

当前：

钱包连接：

```
connector
address
chain
status
```

状态较多。

未来整理：

- Wallet state machine
- Connect flow
- Error state

---

# 12. MVP 阶段明确不做

暂不研究：

- 多链统一模型
- 非 EVM 钱包支持
- 完整 Web3 abstraction layer
- 微服务拆分
- 复杂事件总线
- 完整 DDD 分层

触发条件：

真实用户需求出现。

---

# 技术债处理原则

## 现在：

> 能运行、能测试、能交付。

## 未来：

> 用户需求或规模证明需要，再投入。

---

这个版本比较符合你现在 Seer 的阶段：**保留关键认知，不让工程洁癖拖慢 MVP。**你最近追的这些问题（wagmi 状态、Vitest、Drizzle、Next Route Handler）其实很多都属于“建立工程认知资产”，记录下来即可，不需要马上全部优化。