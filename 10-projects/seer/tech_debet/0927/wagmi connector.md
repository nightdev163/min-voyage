# 一、 wagmi introduce

export const wagmiConfig = createConfig({
	chains: [mainnet],
		connectors: [	
			injected(),		
		],		
		transports: {		
			[mainnet.id]: http(),	
		},
});

injected() 就是浏览器环境中已经注入的所有钱包 connector，对吗？

不完全对，**差一点点**。准确说：

> `injected()` 不是“浏览器环境中已经注入的所有钱包 connector”，而是创建一个 **injected 类型的 connector**，这个 connector 负责连接浏览器中注入的钱包 provider。

关键区别：

- **Provider**：钱包注入到浏览器里的对象
- **Connector**：wagmi 对 Provider 的封装适配器

关系：

```
钱包扩展
(MetaMask / OKX / Rabby)
        |
        ↓
注入 Provider
(EIP-1193 Provider)
        |
        ↓
wagmi connector
(injected())
        |
        ↓
你的 React 应用
```

---

举例：

浏览器里安装：

```
MetaMask
OKX Wallet
Rabby
```

它们可能提供：

```
Provider A  (MetaMask)
Provider B  (OKX)
Provider C  (Rabby)
```

然后：

```
const connector = injected();
```

创建的是：

```
Injected Connector
```

它不是：

```
[
 MetaMask Connector,
 OKX Connector,
 Rabby Connector
]
```

---

在 wagmi v3 中，因为支持多钱包发现（EIP-6963），实际效果会更接近：

```
injected()
       |
       ↓
发现浏览器里的 injected providers
       |
       ↓
生成对应的钱包 connectors
```

所以你的 `useConnectors()` 才可能看到：

```
io.metamask       MetaMask
com.okex.wallet   OKX Wallet
```

---

所以一句话总结：

> `injected()` 是“连接注入式钱包的 connector 创建器”，不是“所有钱包 connector 集合”。

更精确的链路：

```
Wallet
   ↓
Provider (钱包提供)
   ↓
Connector (wagmi创建/封装)
   ↓
useConnectors()
   ↓
UI显示钱包列表
```

你现在把 **Provider 和 Connector 区分开**，后面理解 wagmi v3 会容易很多。你之前看到 `connectorId: com.okex.wallet`，本质就是 wagmi 已经根据 provider 生成了一个对应 OKX 的 connector。

# 二、如果浏览器同时有多个 provider, inject会返回和哪个provider的连接

这个问题问得非常关键，因为它正是你之前遇到 **OKX Wallet 被连接** 的原因。

先给结论：

> **在 wagmi v3 中，`injected()` 不应该理解为“随机选一个 provider”。它会通过钱包发现机制（EIP-6963）发现多个 provider，并为它们创建对应的 connector。最终连接哪个 provider，取决于你选择的 connector。**

---

## 以前（没有 EIP-6963）是什么情况？

早期很多钱包都竞争：

```
window.ethereum
```

比如：

```
MetaMask
    |
    ↓
window.ethereum


OKX Wallet
    |
    ↓
window.ethereum
```

只能有一个：

```
window.ethereum
```

所以会出现：

> 谁最后注入，谁覆盖。

这时候：

```
injected()
```

可能连接到：

```
window.ethereum 当前指向的钱包
```

行为不稳定。

---

## 现在 wagmi v3 的情况

现代钱包支持 EIP-6963：

浏览器启动：

```
网页
 |
 | 请求钱包
 ↓

MetaMask:
  name = MetaMask
  provider = A

OKX:
  name = OKX Wallet
  provider = B

Rabby:
  name = Rabby
  provider = C
```

wagmi 得到：

```
connectors:

[
  {
    id:"io.metamask",
    name:"MetaMask",
    provider:A
  },

  {
    id:"com.okex.wallet",
    name:"OKX Wallet",
    provider:B
  }
]
```

所以：

```
const connectors = useConnectors();
```

拿到的是多个 connector。

---

## 那什么时候决定连接哪个？

这里：

```
await mutateAsync({
    connector: selectedConnector
});
```

决定。

例如：

用户选择：

```
OKX Wallet
```

你的代码：

```
connect({
    connector: okxConnector
})
```

流程：

```
wagmi
 |
 ↓
OKX connector
 |
 ↓
OKX provider
 |
 ↓
OKX Wallet
```

---

## 如果你写：

```
connect({
    connector: injected()
})
```

情况要小心。

因为：

```
injected()
```

是在创建一个新的 injected connector。

如果浏览器有多个钱包，可能不是你想要的那个。

生产应用通常不会让用户“隐式选择”。

而是：

```
const connectors = useConnectors();

用户选择:

MetaMask
    |
    ↓
connect(MetaMask connector)


OKX
    |
    ↓
connect(OKX connector)
```

---

## 回到你的 Seer

你的代码：

```
<select>
{
 connectors.map(connector => (
    <option>
       {connector.name}
    </option>
 ))
}
</select>
```

这个方向其实更符合真实 DApp。

流程：

```
用户打开 Seer

↓

发现:

MetaMask
OKX Wallet

↓

用户选择 OKX

↓

Seer:
connect(okxConnector)

↓

返回 address

↓

签名 challenge

↓

绑定
```

---

所以记住一句：

> Provider 是钱包提供的，Connector 是 wagmi 对 provider 的包装；多个 provider 时，不应该让 `injected()` 帮你猜，而应该让用户选择对应的 connector。

你刚才追的这个问题，正好解释了为什么你的日志里会出现：

```
connectorId com.okex.wallet
connectorName OKX Wallet
```

因为 wagmi 已经发现了多个钱包，并且当前 connection 选择的是 OKX 对应的 connector。