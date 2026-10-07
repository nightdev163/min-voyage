```
# 技术债：Next.js App Router Layout 机制理解不足

日期：2026-09-25

状态：已解决当前问题，延后深入学习

---

## 背景

在 Seer 钱包绑定页面开发过程中，出现：
```

A tree hydrated but some attributes of the server rendered HTML didn't match the client properties.

````

Hydration mismatch 问题。

最初怀疑：

- wagmi
- MetaMask
- Client Component
- useState

最终发现：

问题与钱包业务无关，而是 Next.js Layout 机制理解不足导致。

---

# 问题现象

React hydration diff：

```diff
<html
- lang="en"
- className="geist_xxx"
>
<body
- className="min-h-full flex flex-col"
>
````

说明：

服务端生成的 HTML 与客户端 React 预期 HTML 不一致。

最终发现：

项目实际生效的 Root Layout 包含：

- Next 默认 Geist font
- body class
- html 属性

而之前误以为另一个 layout 文件正在生效。

---

# 根因

## 1. 对 Layout 层级理解不足

Next.js App Router 中：

layout 不是普通组件。

它会根据目录结构自动嵌套。

例如：

```
app
│
├── layout.tsx
│
└── user
    │
    ├── layout.tsx
    │
    └── telegram
        │
        └── bind
            └── page.tsx
```

实际渲染结构：

```
RootLayout

    ↓

UserLayout

    ↓

BindPage
```

---

# Layout 的作用

Layout 用于定义：

- 页面公共结构
- Provider
- 全局样式
- 导航
- 用户区域布局

例如：

## Root Layout

适合：

```
<html>
<body>

全局Provider

</body>
</html>
```

包含：

- 字体
- 全局 CSS
- Theme Provider
- Web3 Provider

---

## Nested Layout

例如：

```
app/user/layout.tsx
```

适合：

用户区域：

```
UserLayout

+----------------+
| User Menu      |
|                |
| Page Content   |
+----------------+
```

不应该重复：

```
<html>
<body>
```

---

# 重要规则

## Root Layout

必须：

```
<html>
<body>
```

例如：

```
export default function RootLayout({
    children
}) {
    return (
        <html lang="en">
            <body>
                {children}
            </body>
        </html>
    );
}
```

---

## Nested Layout

只返回内容：

正确：

```
export default function UserLayout({
    children
}) {
    return (
        <section>
            {children}
        </section>
    );
}
```

错误：

```
export default function UserLayout({
    children
}) {
    return (
        <html>
            <body>
                {children}
            </body>
        </html>
    );
}
```

---

# 与 Hydration 的关系

Layout 生成：

```
<html>
<body>
```

属于 React hydration 的根节点。

如果：

服务器：

```
<html class="geist">
<body class="flex">
```

客户端：

```
<html>
<body>
```

React 会认为：

```
Server HTML
        ≠
Client Render
```

产生：

```
hydration mismatch
```

---

# Layout 与 Provider 的关系

推荐结构：

```
app/layout.tsx

<html>

<body>

    EvmProvider

        |
        ↓

    children

</body>

</html>
```

例如：

```
<html lang="en">
<body>

<EvmProvider>
    {children}
</EvmProvider>

</body>
</html>
```

原因：

Provider：

- React Context
- wagmi
- QueryClient

属于应用运行环境。

应该放在 Root Layout。

---

# 当前 Seer 推荐结构

```
app

├── layout.tsx

│       ├── html
│       ├── body
│       ├── global css
│       └── EvmProvider
│


└── user

    └── telegram

        └── bind

            └── page.tsx
```

---

# 排查 Layout 问题方法

遇到 hydration：

不要先看业务代码。

先看错误 diff。

如果出现：

```
<html>
<body>
```

优先检查：

1. layout 文件
2. 是否存在多个 layout
3. app/ 和 src/app/ 是否混用
4. Provider 是否修改 DOM
5. font / theme 是否导致属性变化

如果出现：

```
<button>
<div>
<p>
```

再检查：

- state
- Client Component
- 数据一致性

---

# 当前不深入（技术债）

暂缓：

## Next.js Layout 高级机制

包括：

- Route Segment
- Parallel Routes
- Intercepting Routes
- Template
- Loading Boundary

## React Server Components内部

包括：

- RSC Payload
- Flight Protocol
- Streaming

原因：

MVP阶段收益较低。

---

# 当前实践规则

1. 项目默认保持一个 Root Layout
2. 新增 Nested Layout 前确认需求
3. Root Layout 管：

- 全局 Provider
- 全局样式
- HTML结构

4. 页面业务不要放 Layout
5. 出现 hydration：

先检查 Layout 层级，再检查业务组件

---

# 结论

当前 Seer：

采用：

```
一个 Root Layout

        +

必要的 Client Provider

        +

页面 Server/Client 清晰分层
```

即可满足 MVP。

深入 Layout 原理属于后续工程能力提升任务

---

### Lv2 Layout

第一层认知：

> Layout 是 Next.js 根据目录自动组合的页面外壳。

知道：

```
app/layout.tsx
    ↓
所有页面共享

app/user/layout.tsx
    ↓
只影响 user 路由
```

知道：

- Root Layout 管 `<html><body>`
- Provider 通常放 Root Layout
- 不要随意增加嵌套 Layout

够了。

---