
```
                              用户 DeFi 需求
                                     │
              ┌──────────────────────┼─────────────────────———————─┐
              │                      │                             │
         收益（用户视角）              风险                          决策
              │                      │                             │
      ┌───────┼────────┐      ┌──────┼──────────┐             ┌────┼──────────────────┐
      │       │        │      │      │          │             │    │                  │
     APY     Fee   Incentive  Price  Liquidity Protocol  Capital Allocation  Protocol Selection
      │       │        │      │      │          │                  │
      └───────┴────────┘      │      │          │            ┌─────┼──────┬─────────┐
              │               │      │          │            │     │      │         │
            Yield             │      │          │         Amount  Allocation  Diversification
              │                │      │          │                Ratio
      ┌───────┼────────┐       │      │          │
      │       │        │       │      │          │
   Lending    LP     Farming   │      │          │
      │       │        │       │      │          │
    Borrow  Position Rewards   │      │          │
      │       │        │       │      │          │
 Health   IL / Range Incentive │      │          │
 Factor                        │      │          │
      │                        │      │          │
 Liquidation                   │      │          │
      │                        │      │          │
      └──────────┐             │      │          │
                 │             │      │          │
             Monitoring        │      │          │
                 │             │      │          │
            Alert / Action     │      │          │
                 │             │      │          │
                 └─────────────┼──────┼──────────┘
                               │      │
                               │      │
                            Entry   Hold
                               │      │
                               └──┬───┘
                                  │
                                Exit
                                  │
                            Rebalancing


                    决策中的其他选择
                           │
             ┌─────────────┼─────────────┐
             │             │             │
        Chain Selection  Strategy Selection
```

不过最后这部分我建议你在正式版里把它们直接放到“决策”下面，与 `Capital Allocation` 平级：

**关键点是：不要用“节点跨列”表达关系。**

**关键点是：不要用“节点跨列”表达关系。**


#### 1、上方第一层文字“收益”是指(用户视角), 具体是return还是yield要取决于用户的上下文表达

#### 2、yield 3种收益机制

三条线实际上是在按 **“收益是怎么产生的”以及“用户在操作什么资产”** 来划分：

| 线                     | 核心对象  | 收益来源    | 典型风险           |
| --------------------- | ----- | ------- | -------------- |
| **Lending / Borrow**  | 借贷关系  | 借款人支付利息 | 清算、利率、抵押率      |
| **LP / Position**     | 流动性头寸 | 交易手续费   | IL、价格区间、再平衡    |
| **Farming / Rewards** | 激励机制  | 协议发放奖励  | 奖励波动、代币价格、激励结束 |

### 为什么 Lending 和 LP 要分开？

因为它们的**经济机制完全不同**。

例如：

**Lending**

> 我把 USDC 存进借贷池 → 别人借走 → 我获得利息。

核心问题是：

> 利率多少？抵押够不够？会不会清算？

所以你看到：

`Lending → Borrow → Health Factor → Liquidation`

这几个词天然是一条业务链。

---

**LP**

> 我把 ETH + USDC 放进池子 → 别人交易 → 我获得手续费。

这里用户管理的是一个 **Position（流动性头寸）**。

于是自然出现：

`LP → Position → IL / Range`

特别是 Uniswap V3 这种集中流动性：

> 价格跑出 Range → Position 不再有效提供流动性 → 需要管理/调整。

所以它和 Lending 的问题完全不同。

---

### Farming 为什么又单独一条？

因为 **Farming 更像“奖励层”**。

例如：

> 你先提供 LP  
> ↓  
> 协议为了鼓励你提供流动性  
> ↓  
> 再给你额外发奖励 Token

于是：

```
LP
 ↓
产生交易手续费
 ↓
本身已经有收益

+ Farming
 ↓
额外 Incentive
 ↓
获得 Rewards
```

所以 **Farming 并不一定是和 LP 平行的底层金融机制**。

它甚至可以叠加在 Lending、LP 等东西上。

---

### 所以你的地图里，最好理解成三种“收益机制”

```
Yield
│
├── Lending / Borrow
│   ├── Health Factor
│   └── Liquidation
│
├── LP / Position
│   └── IL / Range
│
└── Farming / Rewards
    └── Incentive
```

但要注意一个非常重要的地方：

**这不是唯一正确的分类。**

例如 `Farming` 完全可以被理解成：

> “激励层”

而不是和 Lending / LP 同一级的业务机制。

所以你现在做的是**需求地图**，不是在建立一套严格的 DeFi 本体论。

你的目的只是：

> **以后看到一个 Reddit 帖子，能迅速知道它属于哪一块。**

如果这个分类已经能做到这一点，就够了。

甚至你现在不需要继续研究“DeFi 到底应该怎么科学分类”。

**这里开始过度学习了。** 😄

你目前这三条线已经足够作为第一版地图。

 


