https://www.current.finance/?utm_source=chatgpt.com

### 1. 它是什么？

Current Finance 目前把自己定位成：

> **面向链上代币化收益的资本市场基础设施**

它目前 **运行在 Sui 区块链上**。核心产品包括 **Current Lend、Current Multiply、Current Margin**。

简单说：

> **Current Finance 是一个提供链上借贷、杠杆收益和保证金交易等金融能力的 DeFi 协议。**

---

### 2. 最容易理解的是 Current Lend

可以先把它理解成类似：

```
用户 A
  │
  │ 存入 USDC
  ↓
Current Lend
  │
  │ 提供流动性
  ↓
借款用户 B
  │
  │ 支付利息
  ↓
Current Lend
  │
  ↓
用户 A 获得收益
```

所以你之前学到的：

> **Lending yield → 借款人的利息**

在 Current Lend 这里就有了一个具体的现实产品。

Current 强调它采用 ==**isolated markets（隔离市场）**==，也就是不同市场之间进行风险隔离。

---

### 3. ==Current Multiply== 是它比较有特色的东西

这就是你之前 Reddit 帖子说的：

> “They do this for you.”

假设用户想放大某种收益资产的收益。

普通操作可能是：

```
Supply
  ↓
Borrow
  ↓
再次 Supply
  ↓
再次 Borrow
  ↓
……
```

这就是我们前面说的 **looping**。

Current Multiply 把这些操作自动化，通过 **flash loan** 执行 supply/borrow 循环，让用户可以一键建立杠杆收益仓位。

官方目前宣传最高可以做到 **9x yield amplification**。

所以它解决的一个非常具体的问题是：

> **“我知道这种 DeFi 策略怎么赚钱，但是手动执行太复杂，能不能帮我自动完成？”**

这就是非常典型的 Web3 产品需求。
## ==Looping==

**Looping（循环借贷）**是 DeFi 中一种通过“**自己 Supply → 自己 Borrow → 再 Supply → 再 Borrow**”不断扩大仓位，从而形成杠杆的策略。

### 1. 基本过程

假设用户 A 有 **$10,000 USDC**：

```
A 的 $10,000
    ↓
Supply $10,000
    ↓
以 Supply 作为抵押
    ↓
A 自己 Borrow $8,000
    ↓
把借来的 $8,000 再 Supply
    ↓
再次 Borrow
    ↓
再次 Supply
    ↓
……
```

这里需要特别注意：

> **Borrow 不一定是另一个用户借。Looping 中，完全可以是同一个用户 A 自己既 Supply 又 Borrow。**

资金实际上是从公共 Lending Pool 中借出，而不是“自己把钱借给自己”。

不断循环后：

```
自己的本金：$10,000
总 Supply：可能达到 $20,000、$30,000……
总 Borrow：相应增加
```

因此用户用较少的自有资金控制了更大的资产仓位，形成 **Leverage（杠杆）**。

---

### 2. 为什么可能赚钱？

核心是：

> **Supply 收益 > Borrow 成本**

例如：

```
Supply APY = 10%
Borrow APY = 5%
```

如果通过 Looping 把 Supply 仓位放大，那么：

```
Supply 收益
        >
Borrow 利息
```

两者之间的**利差**可能形成净收益。

此外，某些协议还会提供 **Token Incentives（代币激励）**，进一步增加收益。

所以可以简单理解为：

> **Looping 利用 Supply 收益与 Borrow 成本之间的利差，通过杠杆放大收益。**

---

### 3. 但是为什么有风险？

因为 Looping 同时也会**放大风险**。

主要包括：

|风险|说明|
|---|---|
|Borrow 利息|借款需要支付利息，利率可能上涨|
|收益下降|Supply APY 可能下降，导致利差消失|
|清算风险|抵押资产价格下跌，可能触发清算|
|杠杆风险|Loop 越多，杠杆越高，风险通常越大|
|Token 风险|如果收益包含协议代币激励，代币价格下跌会降低实际收益|
|协议风险|Lending Protocol 的智能合约可能存在漏洞|
|脱锚风险|USDC 等资产并非绝对不会出现价格偏离|

因此：

> **Looping 不是“免费放大利润”，而是用借来的资金扩大仓位，同时扩大潜在收益和潜在损失。**

### 一句话记忆

> **Looping = 自己 Supply → 自己 Borrow → 再 Supply → 再 Borrow，通过循环扩大仓位形成杠杆；只有当收益能够覆盖借款成本及其他风险成本时才可能盈利，同时承担更高的清算、利率、资产和协议风险。**

---

### 4. Current Margin

另外还有 **Current Margin**。

它的定位更接近：

> 使用真实抵押品进行杠杆交易。

也就是说：

```
用户抵押资产
      ↓
Current Margin
      ↓
获得杠杆交易能力
      ↓
进行链上交易
```

官方称其通过链上流动性提供 spot margin trading。

你现在暂时不用深入这个模块。

---

## 5. 它和 vfat.io 的区别

这个区别非常值得你记住：

||Current Finance|vfat.io|
|---|---|---|
|产品类型|**DeFi 协议**|**DeFi 工具/聚合平台**|
|核心作用|自己提供金融产品|帮用户发现、比较、管理其他 DeFi 机会|
|Lending|✅|可以聚合/展示|
|杠杆收益|✅|可以帮助用户发现/操作|
|多协议聚合|不是核心定位|✅|
|用户核心问题|“我要做这个金融策略”|“哪里值得做？怎么管理？”|

所以你可以把它们放在两个不同层次：

```
                 DeFi 生态
                    │
        ┌───────────┴───────────┐
        ↓                       ↓
   DeFi Protocol            DeFi Tool
        │                       │
 Current Finance             vfat.io
        │                       │
   提供金融能力             聚合/发现/管理
        │                       │
   Lending / Margin       Yield / Portfolio
   Multiply              / DEX Aggregation
```

---

## 6. 对你现在的市场学习，Current Finance 最值得记什么？

**只记一个业务闭环就够了：**

> **Lending → Borrowing → Looping → Leverage → Yield Amplification**

然后知道：

> **Current Multiply = 把复杂的 supply/borrow looping 自动化。**

这就已经足够让你以后再看到 Reddit 上：

> _“loop your lends and borrows”_  
> _“leveraged yield”_  
> _“yield amplification”_  
> _“correlated assets”_

能够大致读懂别人到底在说什么。

至于 Current 的 Move 合约、flash loan 具体怎么实现、9x 到底怎么计算、清算机制怎么写——**这里开始过度学习了**。

