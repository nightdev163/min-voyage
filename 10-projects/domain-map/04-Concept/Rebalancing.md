**Rebalancing = 调整流动性头寸，使其重新符合某种目标。**

例如：

```
原 Position

ETH/USDC
$2500 ───── $3500
```

ETH 大涨：

```
ETH = $4000
```

Position 已经：

```
Out of Range
```

LP 可以：

```
撤出旧 Position
        ↓
重新设置 Price Range
        ↓
建立新 Position
```

这就是一种 **Rebalancing**。

当然，再平衡不一定只是调整价格区间，也可以涉及：

- 调整资产比例
- 调整流动性规模
- 移动 Price Range
- 更换 Pool
- 重新配置资本

因此它实际上更接近一个**管理行为 / 策略动作**。

---

# 把这几个东西串起来

你现在研究的这一条业务线，可以画成：

```
                 Liquidity Provision
                         │
                         ↓
               Liquidity Provider
                       (LP)
                         │
                         ↓
                 Liquidity Position
                         │
             ┌───────────┼───────────┐
             ↓           ↓           ↓
        Price Range   Trading Fees    IL
             │           │           │
             │           ↓           │
             │        收益来源         │
             │                       风险
             ↓                         ↓
       Out of Range              Impermanent Loss
             │
             ↓
        Rebalancing
```

这里有一个对你 **Domain Map** 很有价值的发现：

### 它们不是同一种东西

```
LP
→ Participant / Entity

Liquidity Position
→ Position / State

Trading Fees
→ Revenue / Incentive

Price Range
→ Parameter / Mechanism

Impermanent Loss
→ Risk

Rebalancing
→ Action / Strategy
```

所以如果你现在只是为了建立 `Concept/`，**可以先全部作为 Concept 笔记建立起来**；但在你的业务地图逐渐成熟以后，最好不要认为它们都是同一种“业务概念”。

尤其是：

> **LP、Position、IL、Price Range、Rebalancing**

这几个之间存在非常强的结构关系：

```
LP
 ↓ owns/manages
Position
 ↓ has
Price Range
 ↓ affects
Fee / IL
 ↓ may trigger
Rebalancing
```

这比把它们简单并列成：

```
LP
Position
IL
Range
Rebalancing
```

更接近真实的 DeFi 业务结构。