```
# 技术债：React Hydration 机制理解不足

日期：2026-09-25

状态：已记录，当前问题已解决，延后深入

---

## 背景

在 Seer 钱包绑定流程开发中，引入：

- wagmi
- MetaMask
- Client Component

后出现：
```

A tree hydrated but some attributes of the server rendered HTML didn't match the client properties.

```

React hydration mismatch。

初步怀疑：

- wagmi 状态导致
- MetaMask 浏览器插件修改 DOM
- useState 导致服务端和客户端不一致

最终发现：

问题主要来自 Next.js Layout 层级理解不足。

但是这个过程暴露出对 React Hydration 机制理解不足。

---

# 什么是 Hydration

Next.js App Router 默认流程：
```

Server Component

```
    |
    ↓
```

服务器生成 HTML

```
    |
    ↓
```

浏览器接收 HTML

```
    |
    ↓
```

React 在客户端重新运行

```
    |
    ↓
```

Hydration

```
    |
    ↓
```

绑定事件和恢复交互

````

Hydration 的核心要求：

> 服务端生成的初始 HTML，必须和客户端第一次渲染结果一致。

---

# 为什么需要 Hydration

SSR 的优势：

服务器提前生成：

```html
<h1>
Seer Wallet Bind
</h1>

<button>
Connect Wallet
</button>
````

用户可以快速看到页面。

但是：

HTML 本身没有 React 能力。

浏览器还需要：

- button click
- state 更新
- component 生命周期

所以 React 需要重新接管页面。

这个过程叫：

```
Hydration
```

---

# Hydration Error 的本质

服务器：

```
Server Render
```

生成：

```
<button>
Connect Wallet
</button>
```

客户端：

```
Client Render
```

生成：

```
<button>
Connected: 0x123
</button>
```

React发现：

```
Server HTML
        !=
Client Render
```

产生：

```
hydration mismatch
```

---

# 常见触发原因

## 1. 使用随机值

错误：

```
<div>
{
    Math.random()
}
</div>
```

服务器：

```
0.123
```

客户端：

```
0.456
```

结果不同。

---

## 2. 时间相关数据

错误：

```
new Date()
```

服务器时间：

```
10:00
```

客户端：

```
10:01
```

结果不同。

---

## 3. 浏览器环境数据

错误：

```
if(typeof window !== "undefined"){
    ...
}
```

原因：

服务器：

没有 window。

浏览器：

有 window。

两个环境输出不同。

---

## 4. localStorage

例如：

```
const token =
localStorage.getItem("token");
```

服务器：

```
undefined
```

客户端：

```
abc123
```

---

## 5. 钱包状态（Seer相关）

Web3 很容易遇到：

服务器：

```
没有 MetaMask
没有钱包账户
```

客户端：

```
window.ethereum存在

账户已经连接
```

导致：

```
Server:

Connect Wallet


Client:

0x123...
```

---

# Seer 中的典型边界

## Server:

负责：

```
Telegram token

        ↓

Database challenge

        ↓

业务验证
```

这些结果稳定。

---

## Client:

负责：

```
MetaMask

        ↓

wallet connect

        ↓

sign message

        ↓

用户交互
```

这些依赖浏览器。

---

# 当前解决方案

## 1. 缩小 Client Component 范围

不要：

```
整个页面"use client"
```

改成：

```
Server Page

    ↓

Client Component

    ↓

钱包交互
```

---

## 2. Client-only 状态延迟渲染

如果组件依赖浏览器：

可以：

```
const [mounted,setMounted]
    = useState(false);

useEffect(()=>{
    setMounted(true);
},[]);


if(!mounted){
    return null;
}
```

保证：

第一次：

Server

=

Client

---

## 3. 动态关闭 SSR（谨慎）

例如：

```
dynamic(
    ()=>import("./Wallet"),
    {
        ssr:false
    }
)
```

适用于：

完全依赖浏览器的组件。

例如：

- 钱包插件
- 图表
- 浏览器 API

---

# Hydration 排查方法

## 第一步：看错误 diff

例如：

```
<html>
<body>
```

说明：

检查：

- layout
- provider
- font
- theme

---

例如：

```
<button>
<div>
<p>
```

说明：

检查：

- state
- client component
- 数据加载

---

## 第二步：确认运行环境

问自己：

这个数据来自哪里？

```
Server

还是

Browser
```

如果两个环境结果不同：

可能产生 hydration。

---

# 当前不深入（技术债）

暂缓：

## React Hydration 内部机制

包括：

- React reconciliation
- Fiber hydration
- DOM matching algorithm

## Next.js SSR细节

包括：

- RSC Payload
- Streaming SSR
- Partial Hydration

原因：

MVP阶段收益较低。

---

# 当前实践规则

1. 默认让页面保持 Server Component
2. 只有需要交互时增加 Client Component
3. 不在 render 阶段读取：

- window
- localStorage
- Date
- random
- wallet state

4. Web3状态放 Client 边界内
5. Hydration错误先看 diff，不直接猜业务代码

---

# 结论

Hydration 的核心：

```
Server第一次输出

必须等于

Client第一次渲染
```

Seer 当前原则：

```
稳定业务数据 → Server

浏览器交互状态 → Client
```

保持边界清晰即可。

深入 React Hydration 原理属于后续工程能力提升任务。

---
### Lv3 Hydration

第一层认知：

> React 会让服务器生成的 HTML 在浏览器中“接管”，两边第一次结果必须一致。

知道：

危险：

- Date.now()
- Math.random()
- window
- localStorage
- 钱包状态

知道：

看到 hydration error：

先看 diff。

够了。