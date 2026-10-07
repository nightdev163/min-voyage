
什么是 Server Component 什么是 Client Component。结合基础概念，用法，代码demo, 给我一份教学.

可以。你现在正好遇到了一个**典型的 Server Component / Client Component 边界问题**，所以这次把它从基础概念讲到你 Seer 当前的实际代码。

---

# 一、先建立最核心的概念

在 Next.js App Router 中，一个 React 组件主要有两种运行环境：

> **Server Component：主要在服务器运行的组件**
> 
> **Client Component：需要在浏览器运行的组件**

最重要的一点：

```
// 默认就是 Server Component
export default function Page() {
    return <div>Hello</div>;
}
```

而：

```
"use client";

export default function Button() {
    return <button>Click</button>;
}
```

就是 Client Component。

### 一个非常简单的理解

可以把它理解成：

```
Next.js
│
├── Server Component
│      ↓
│   服务器执行
│      ↓
│   生成 UI
│
└── Client Component
       ↓
     浏览器执行
       ↓
   处理交互 / 状态 / 浏览器 API
```

但这里有一个容易误解的地方：

**Server Component 不是说“这个组件最终不会出现在浏览器”。**

它生成的 HTML 还是会发送给浏览器。

区别主要在于：

> **组件的 React 逻辑在哪里执行，以及它是否需要客户端 JavaScript 能力。**

---

# 二、为什么 Next.js 要搞这个东西？

传统 React 应用经常是：

```
浏览器
  ↓
下载整个 React 应用
  ↓
JavaScript 执行
  ↓
请求服务器
  ↓
渲染页面
```

Next.js 希望把一部分工作放到服务器：

```
服务器
  ↓
执行 Server Component
  ↓
生成页面
  ↓
发送给浏览器
  ↓
浏览器只负责需要交互的部分
```

例如一个博客文章页面：

```
export default async function ArticlePage() {
    const article = await getArticle();

    return (
        <article>
            <h1>{article.title}</h1>
            <p>{article.content}</p>
        </article>
    );
}
```

这个页面可能根本不需要浏览器执行什么复杂 JavaScript。

那么就没必要把整个组件逻辑发送到浏览器。

---

# 三、Server Component 最典型的用途

Server Component 非常适合：

### 1. 获取数据库数据

```
export default async function UserPage() {
    const users = await db
        .select()
        .from(usersTable);

    return (
        <div>
            {users.map(user => (
                <div key={user.id}>
                    {user.name}
                </div>
            ))}
        </div>
    );
}
```

这里：

```
Page
 ↓
服务器
 ↓
数据库
 ↓
生成 HTML
 ↓
浏览器
```

数据库查询根本不需要暴露给浏览器。

---

### 2. 使用服务器上的环境变量

例如：

```
const secret = process.env.TELEGRAM_BOT_TOKEN;
```

Server Component 可以使用服务器环境变量。

而你不应该把这种东西交给 Client Component：

```
"use client";

const secret = process.env.TELEGRAM_BOT_TOKEN;
```

因为：

> Client Component 最终要进入浏览器运行。

服务器 Secret 自然不能暴露给浏览器。

---

### 3. 访问服务器资源

比如：

```
数据库
Redis
文件系统
服务器环境变量
内部 API
```

这些都是 Server Component 很适合做的事情。

---

# 四、Client Component 是什么？

如果组件需要**浏览器能力或者用户交互**，通常就需要 Client Component。

最典型的是：

```
"use client";

import { useState } from "react";

export default function Counter() {
    const [count, setCount] = useState(0);

    return (
        <button onClick={() => setCount(count + 1)}>
            {count}
        </button>
    );
}
```

为什么？

因为：

```
useState()
```

需要浏览器中的 React 状态机制。

而：

```
onClick
```

需要浏览器监听点击事件。

所以：

```
Server Component
    ❌ useState
    ❌ onClick
    ❌ window
    ❌ localStorage

Client Component
    ✅ useState
    ✅ onClick
    ✅ window
    ✅ localStorage
```

---

# 五、`"use client"` 到底是什么意思？

它不是：

> “这个文件只能在浏览器加载。”

更准确地说：

> **声明这个模块属于 Client Component 边界。**

例如：

```
"use client";

export default function Counter() {
    ...
}
```

那么这个文件就进入 Client Component 模块图。

它 import 的一些组件也会进入客户端模块边界。

所以 `"use client"` 是一个非常重要的边界声明。

---

# 六、一个完整例子

假设我们有：

```
app/
└── users/
    └── page.tsx
```

### page.tsx

```
export default async function UsersPage() {
    const users = await getUsers();

    return (
        <div>
            <h1>Users</h1>

            {users.map(user => (
                <UserItem
                    key={user.id}
                    user={user}
                />
            ))}
        </div>
    );
}
```

这里默认：

```
UsersPage = Server Component
```

然后：

```
"use client";

import { useState } from "react";

export function UserItem({ user }) {
    const [selected, setSelected] = useState(false);

    return (
        <div onClick={() => setSelected(!selected)}>
            {user.name}
        </div>
    );
}
```

这里：

```
UserItem = Client Component
```

于是整个结构：

```
Server
┌────────────────────────────┐
│ UsersPage                  │
│                            │
│   ┌────────────────────┐   │
│   │ UserItem           │   │
│   │ Client Component   │   │
│   └────────────────────┘   │
│                            │
└────────────────────────────┘
             │
             ↓
          Browser
```

这就是 Next.js 非常重要的设计：

> **服务器负责数据和页面结构，浏览器只负责需要交互的部分。**

---

# 七、Server Component 可以包含 Client Component

这是你理解 Next.js 时非常重要的一点。

完全可以：

```
// Server Component

import Counter from "./Counter";

export default function Page() {
    return (
        <div>
            <h1>Hello</h1>

            <Counter />
        </div>
    );
}
```

其中：

```
Page
 ↓
Server Component

Counter
 ↓
Client Component
```

这是正常的。

---

# 八、反过来呢？

Client Component 可以 import Client Component：

```
Client
 ↓
Client
 ↓
Client
```

也没问题。

但是你需要特别注意：

> **Server Component 不能直接被 Client Component 当成普通组件 import。**

例如不要简单理解成：

```
"use client";

import ServerComponent from "./ServerComponent";
```

然后认为它仍然会作为服务器组件运行。

Server/Client 边界是 Next.js 架构层面的东西，不只是普通 React import。

---

# 九、Server → Client 之间可以传什么？

这正是你刚才遇到错误的关键。

假设：

```
// Server Component

<ClientComponent
    name="hello"
/>
```

字符串：

```
"hello"
```

没问题。

数字：

```
count={10}
```

通常也没问题。

普通可序列化数据：

```
user={{
    id: 1,
    name: "Tom"
}}
```

也可以。

但是你刚才报错的是类似：

```
{
    ...
    extend: function
}
```

也就是：

```
<ClientComponent
    chain={mainnet}
/>
```

而 `mainnet` 内部包含函数。

这就出问题了。

---

# 十、为什么函数不能直接传？

因为 Server Component 和 Client Component 之间存在一个边界。

可以粗略理解成：

```
服务器

Server Component
      │
      │  序列化
      ↓
   网络边界
      ↓
Client Component
      │
      ↓
浏览器
```

例如：

```
<ClientComponent
    user={{
        id: 1,
        name: "Tom"
    }}
/>
```

服务器可以把它变成类似：

```
{
    "id": 1,
    "name": "Tom"
}
```

但是：

```
<ClientComponent
    fn={() => console.log("hello")}
/>
```

服务器没办法简单地把这个 JavaScript 函数作为普通数据传给浏览器。

所以 Next.js 会报：

```
Functions cannot be passed directly to Client Components
```

---

# 十一、这和你 Seer 的 Wagmi 问题是什么关系？

你现在有：

```
import { WagmiProvider } from "wagmi";
import { wagmiConfig } from "@/lib/wagmi";
```

而：

```
wagmiConfig
```

内部包含：

```
chains
connectors
transports
各种配置
函数
对象
```

所以它不是一个简单 JSON 数据。

尤其你的错误里面已经出现：

```
extend: function
```

这基本就是证据。

---

# 十二、正确的写法

你应该让 Wagmi 配置待在 Client Component 内部。

例如：

```
"use client";

import { WagmiProvider } from "wagmi";
import { wagmiConfig } from "@/lib/wagmi";

type Props = {
    children: React.ReactNode;
};

export default function EvmProvider({ children }: Props) {
    return (
        <WagmiProvider config={wagmiConfig}>
            {children}
        </WagmiProvider>
    );
}
```

注意：

```
"use client";
```

在最顶部。

然后：

```
import EvmProvider from "@/components/evm/EvmProvider";

export default function Page() {
    return (
        <EvmProvider>
            <BindWallet />
        </EvmProvider>
    );
}
```

这里：

```
Page
Server Component
    │
    │ children
    ↓
EvmProvider
Client Component
    │
    ↓
WagmiProvider
    │
    ↓
BindWallet
Client Component
```

而：

```
wagmiConfig
```

从始至终都在 Client Component 模块内部使用。

**没有跨 Server → Client 边界传递。**

---

# 十三、你的钱包按钮为什么必须是 Client Component？

比如你现在：

```
"use client";

import { injected, useConnect } from "wagmi";

export default function ConnectWallet() {
    const { mutateAsync } = useConnect();

    async function handleConnect() {
        await mutateAsync({
            connector: injected(),
        });
    }

    return (
        <button onClick={handleConnect}>
            Connect Wallet
        </button>
    );
}
```

它必须是 Client Component。

因为它依赖：

```
useConnect()
     ↓
React Hook

onClick
     ↓
浏览器事件

injected()
     ↓
浏览器钱包
```

这些都是客户端行为。

---

# 十四、所以你的 Bind 页面应该怎么划分？

你现在的：

```
/user/telegram/bind
```

我建议非常简单：

```
app/
└── user/
    └── telegram/
        └── bind/
            ├── page.tsx
            └── BindWallet.tsx
```

### page.tsx

```
import BindWallet from "./BindWallet";

export default function Page() {
    return (
        <div>
            <h1>Bind Wallet</h1>

            <BindWallet />
        </div>
    );
}
```

它是：

```
Server Component
```

然后：

### BindWallet.tsx

```
"use client";

import { injected, useConnect } from "wagmi";

export default function BindWallet() {
    const { mutateAsync: connect } = useConnect();

    async function handleConnect() {
        await connect({
            connector: injected(),
        });
    }

    return (
        <button onClick={handleConnect}>
            Connect Wallet
        </button>
    );
}
```

它是：

```
Client Component
```

这样职责非常清楚。

---

# 十五、什么时候应该用 Server，什么时候 Client？

可以记一个非常实用的判断表：

|需求|Server|Client|
|---|---|---|
|查询数据库|✅|❌|
|使用服务器 Secret|✅|❌|
|获取环境变量 Secret|✅|❌|
|服务端计算|✅|❌|
|页面静态内容|✅||
|`useState`|❌|✅|
|`useEffect`|❌|✅|
|`onClick`|❌|✅|
|`window`|❌|✅|
|`localStorage`|❌|✅|
|钱包连接|❌|✅|
|MetaMask / injected wallet|❌|✅|
|Wagmi hooks|❌|✅|

---

# 十六、一个很重要的思想：不要为了 Client 而 Client

例如：

```
"use client";

export default function UserPage() {
    return <h1>Tom</h1>;
}
```

如果没有：

```
useState
useEffect
onClick
浏览器 API
Wagmi
其他客户端交互
```

那么没有必要加：

```
"use client";
```

因为你把一个本来可以在服务器完成的组件推到了客户端。

所以一般来说：

> **默认 Server，需要交互的局部区域才变成 Client。**

---

# 十七、你可以把它理解成“服务器代码 + 浏览器代码”

对你这个后端开发者来说，我觉得这个类比比较容易理解：

```
Server Component
≈
服务器端 UI / BFF 层

Client Component
≈
浏览器端交互代码
```

比如：

```
Server Component
    │
    ├── 查 DB
    ├── 查内部 API
    ├── 处理服务器数据
    │
    ↓
    HTML / React Server Payload
    │
    ↓
Client Component
    │
    ├── 点击
    ├── 状态
    ├── 钱包
    ├── 浏览器 API
    └── 用户交互
```

---

# 十八、最后把你这次报错串起来

你刚才的错误：

```
Functions cannot be passed directly to Client Components
```

不要把它理解成：

> “Next.js 不允许函数。”

真正应该理解成：

> **Server Component 正在把一个包含不可序列化内容（例如 function）的对象，传给 Client Component。**

而你这里很可能就是：

```
Server Page
   │
   │ wagmiConfig / chain
   │
   ↓
Client Component
   │
   ↓
Next.js发现里面有 function
   │
   ↓
报错
```

正确方向是：

```
Server Page
   │
   │ 不传 wagmiConfig
   ↓
EvmProvider（Client）
   │
   │ 内部 import wagmiConfig
   ↓
WagmiProvider
   ↓
Wallet UI
```

**你现在真正需要掌握的就三个原则：**

1. **默认组件是 Server Component。**
2. **需要浏览器交互、Hook、钱包等能力时使用 Client Component。**
3. **Server → Client 传递的数据必须是 Next.js 能处理的可序列化数据；像 Wagmi config、chain 对象这种带函数的对象不要跨这个边界传。**

对你目前的 Seer 来说，理解到这里已经足够解决绝大多数 Server/Client 边界问题了。