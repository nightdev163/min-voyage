# 1. wagmi 是什么？

一句话：

> **wagmi 是一个用于 React 开发以太坊/EVM 钱包交互的状态管理和工具库。**

它帮你处理：

- 连接钱包
- 获取账户地址
- 获取链信息
- 监听钱包变化
- 发送交易
- 调用合约
- 管理连接状态

它不是钱包。

关系：

```
你的 React 应用
        |
        ↓
      wagmi
        |
        ↓
  钱包连接协议
        |
        ↓
MetaMask / OKX / Rabby
```

---

# 2. 没有 wagmi 时，你需要自己写什么？

比如不用 wagmi：

```
const accounts = await window.ethereum.request({
    method: "eth_requestAccounts"
});

const address = accounts[0];
```

然后你还要自己处理：

- 用户切换账户怎么办？
- 钱包断开怎么办？
- 页面刷新怎么办？
- 多钱包怎么办？
- chain 切换怎么办？

大量状态管理。

---

wagmi 把这些封装了：

你的代码：

```
const { address } = useConnection();
```

背后可能涉及：

```
window.ethereum
        |
        ↓
wallet provider
        |
        ↓
connector
        |
        ↓
wagmi store
        |
        ↓
useConnection()
```

---

# 3. wagmi 里面几个核心概念

你现在主要需要理解这几个。

---

## ① Config（配置）

你的：

```
export const wagmiConfig = createConfig({
    chains: [mainnet],

    connectors:[
        injected()
    ],

    transports:{
        [mainnet.id]:http()
    }
});
```

它定义：

> wagmi 应该支持哪些链，使用哪些钱包连接方式。

类似：

后端：

```
数据库配置
连接池配置
```

前端 Web3：

```
钱包连接配置
链配置
网络配置
```

---

## ② Connector（连接器）

这是你刚才踩坑的地方。

Connector 是：

> wagmi 对某一种钱包连接方式的封装。

例如：

```
MetaMask
    |
    ↓
MetaMask Connector


OKX Wallet
    |
    ↓
OKX Connector
```

它负责：

- 请求账户
- 获取地址
- 监听变化
- 断开

---

你的：

```
injected()
```

容易误解。

它不是：

```
MetaMask
```

而是：

```
浏览器注入的钱包
```

所以可能：

```
injected()

发现:

MetaMask
OKX Wallet
Rabby
```

这就是你日志看到：

```
connectorId com.okex.wallet
connectorName OKX Wallet
```

---

## ③ Provider

Provider 是钱包暴露给网页的接口。

例如：

```
window.ethereum
```

它提供：

```
request()
```

例如：

获取账户：

```
ethereum.request({
 method:"eth_accounts"
})
```

请求连接：

```
ethereum.request({
 method:"eth_requestAccounts"
})
```

---

关系：

```
OKX Wallet
     |
     ↓
Provider
     |
     ↓
Connector
     |
     ↓
wagmi
```

---

## ④ Hooks

wagmi 给 React 提供 hooks。

你现在用：

---

### useConnect()

作用：

> 发起连接

例如：

```
const { mutateAsync } = useConnect();


await mutateAsync({
    connector
});
```

流程：

```
按钮点击

↓

useConnect

↓

connector.connect()

↓

钱包弹窗

↓

得到 address

↓

更新 wagmi 状态
```

---

### useConnection()

作用：

> 查看当前连接状态

例如：

```
const {
 address,
 status,
 connector
}=useConnection();
```

它不会连接。

它只是问：

```
wagmi:

现在连接状态是什么？
```

---

返回：

```
{
 address,
 status,
 connector
}
```

例如：

```
{
 address:"0x294...",
 status:"connected",
 connector:"OKX Wallet"
}
```

---

# 4. wagmi 的状态模型

这是你理解今天问题最关键的部分。

wagmi 内部维护：

```
Connection State
```

类似：

```
{
 status:"disconnected",

 address:null,

 connector:null
}
```

连接过程中：

```
{
 status:"connecting",

 address:"0x294..."
}
```

完成：

```
{
 status:"connected",

 address:"0x294...",

 connector:"OKX Wallet"
}
```

---

所以你的日志：

```
address:0x294
status:connecting
isConnected:false
```

并不矛盾。

因为：

```
address 已经拿到了

但是连接流程还没结束
```

---

# 5. WagmiProvider 是干什么？

你的：

```
<WagmiProvider config={wagmiConfig}>
```

作用：

把 wagmi 状态放入 React 上下文。

类似：

Redux：

```
Provider
   |
   ↓
全局store
```

wagmi：

```
WagmiProvider
   |
   ↓
wagmi store
   |
   ↓
hooks
```

所以：

```
useConnection()
```

必须在：

```
<WagmiProvider>
   ...
</WagmiProvider>
```

里面使用。

---

# 6. 结合你的 Seer

你的钱包绑定流程：

```
用户点击 Connect

        ↓

wagmi

        ↓

connector

        ↓

OKX/MetaMask

        ↓

返回 address

        ↓

Seer 创建 challenge

        ↓

用户签名

        ↓

Backend verify

        ↓

绑定钱包
```

注意：

wagmi 只负责：

```
连接钱包
获取地址
管理状态
```

它不负责：

```
证明用户拥有钱包
```

证明需要：

```
signature
```

---

# 你现在最需要记住的 5 个词

|概念|理解|
|---|---|
|wagmi|React Web3 工具库|
|config|配置支持哪些链和钱包|
|connector|连接钱包的适配器|
|provider|钱包提供给网页的接口|
|hook|React读取/操作wagmi状态的方法|

掌握这几个，你再回头看：

```
useConnect()
useConnection()
useConnectors()
```

就不会觉得神秘了。

你今天遇到的 OKX Wallet 自动连接，本质就是：

**connector → provider → wagmi state → React hook**

这一条链路的问题。你现在补这个基础是必要的。