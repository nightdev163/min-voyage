```
# 技术债：Next.js Server Component / Client Component 边界理解不足

日期：2026-09-25

状态：已记录，暂不深入

---

## 背景

在开发 Seer 钱包绑定流程时，遇到：

- wagmi hooks 使用问题
- hydration mismatch
- 页面组件拆分问题

过程中发现，对 Next.js App Router 中：

- Server Component
- Client Component

之间的职责边界理解不足。

当前目标：

先完成 MVP 钱包绑定流程，不深入 RSC 原理。

---

# 当前理解

Next.js App Router 中，一个页面通常可以拆成：
```

Server Component  
|  
↓  
Client Component  
|  
↓  
Browser API / User Interaction

```

---

# Server Component 职责

适合：

- 服务端数据获取
- 数据库访问
- 调用后端 Service
- 权限验证
- 业务流程编排

例如 Seer：
```

page.tsx

职责：

1. 获取 Telegram binding token
2. 查询 binding challenge
3. 验证 challenge
4. 准备页面初始数据
5. 传递给 Client Component

````

---

# Client Component 职责

使用：

```tsx
"use client";
````

适合：

- React state
- 用户交互
- 浏览器 API
- 第三方前端 SDK

例如：

```
BindWalletClient.tsx

职责：

1. 保存 walletAddress state

2. 响应 Connect Wallet 点击

3. 调用 wagmi

4. 调用 MetaMask

5. 发起签名
```

---

# 错误理解

## 错误1：

认为：

```
"use client"
=
完全不会 SSR
```

实际：

```
"use client"
=
组件需要 Client Runtime 能力
```

Client Component 仍然可能参与服务端渲染。

因此：

以下状态容易产生问题：

- window
- localStorage
- 浏览器插件
- 钱包连接状态
- 当前用户状态

---

# 错误理解2：

把整个页面变成 Client Component

例如：

```
BindWalletPage

"use client"

- 查询challenge
- 钱包连接
- 签名
- 页面状态

全部混合
```

问题：

1. 服务端能力丢失
2. 数据获取边界模糊
3. 组件测试困难
4. hydration风险增加

---

# 当前推荐结构

```
app/user/telegram/bind/page.tsx

(Server Component)

职责：
- 获取token
- 查询数据库
- 调用service


        ↓


BindWalletPage.tsx

(Server Component)

职责：
- 作为Server到Client桥梁


        ↓


BindWalletClient.tsx

(Client Component)

职责：
- useState
- 钱包交互


        ↓


ConnectWalletButton.tsx

(Client Component)


SignBindButton.tsx

(Client Component)
```

---

# Server → Client 数据传递原则

Server Component 可以传递：

推荐：

- string
- number
- boolean
- plain object

例如：

```
{
    token: string,
    walletAddress: string
}
```

---

注意：

不要直接传递：

- Database connection
- Service实例
- Class对象
- Request对象
- Node API对象

可能导致：

```
Serialization Error
```

---

# 当前 Seer 应用边界

## Server侧：

```
用户绑定流程

Telegram token
        |
        ↓
Challenge查询
        |
        ↓
数据库验证
        |
        ↓
返回页面数据
```

---

## Client侧：

```
用户钱包操作

点击按钮
        |
        ↓
MetaMask
        |
        ↓
获取address
        |
        ↓
签名message
        |
        ↓
提交signature
```

---

# 当前不深入（技术债）

暂缓学习：

## React Server Components 原理

包括：

- RSC Payload
- Flight协议
- Streaming
- Server Action内部机制

## Next.js SSR细节

包括：

- hydration过程
- cache机制
- revalidate策略

## 高级状态管理

包括：

- Zustand
- Redux
- React Query高级模式

原因：

MVP阶段收益低。

---

# 后续学习触发条件

满足以下情况再深入：

- 页面复杂度明显增加
- 多页面共享客户端状态
- 钱包状态同步复杂
- 出现性能问题
- 需要优化SSR

---

# 当前实践规则

1. 默认优先使用 Server Component
2. 只有需要以下能力时才增加 "use client":

- useState
- useEffect
- onClick
- 浏览器API
- 第三方客户端SDK

3. Client Component 尽量小范围包裹
4. 不为了方便直接把整个页面 Client 化

---

# 结论

当前 Seer MVP：

采用：

```
Server负责业务和数据

Client负责交互和浏览器能力
```

即可。

深入 React Server Component 原理属于后续技术债。

---
### Lv1 Server / Client 边界

第一层认知：

> Next.js 默认组件运行在 Server，需要浏览器交互时才切到 Client。

知道：

- 数据库查询 → Server
- 钱包连接 → Client
- 页面数据准备 → Server
- 点击、state、浏览器 API → Client

够了。