# 1. 资本效率到底是什么？

最简单：

> **资本效率 = 同样的资本，能够提供多少“有效流动性”的能力。**

集中流动性的核心就是：

```
同样 $10,000

宽范围
$1 ───────────────────── $10
        ↓
覆盖很大的价格区域

窄范围
        $9 ─────── $10
        ↓
集中服务较小的价格区域
```

窄范围可以让 LP 用较少的实际资本，在指定价格区间提供更深的流动性。

Uniswap 官方也把 concentrated liquidity 描述为：LP 可以把资本集中到自定义价格区间，使交易者在该区域获得更深的流动性，而 LP 可以用相同资本获得更多手续费机会。

---

# 2. 那么“资本效率的数值”是谁决定的？

这里最重要。

假设：

```
Pool：ETH / USDC
Current Price：$2,000

你的 Position：

Capital = $10,000
Range = $1,900 ~ $2,100
```

这里至少有 **4 个关键因素**：

```
                 ┌─ Capital
                 │
                 ├─ Price Range
资本效率 ────────┼─ Current Price
                 │
                 └─ Benchmark
```

### ① Capital

你投入多少钱。

例如：

```
$10,000
```

但要注意：

**资本规模本身不会决定“资本效率倍数”。**

$10,000 和 $100,000 可以拥有类似的资本效率，只是提供的绝对流动性不同。

---

### ② Price Range —— 最核心的一个

例如：

```
Position A

$1,000 ─────────────────── $3,000
```

和：

```
Position B

$1,900 ──── $2,100
```

B 的范围明显更窄。

因此：

> **同样资本被集中到更小的价格范围，资本效率就更高。**

这就是 Concentrated Liquidity 的核心机制。Uniswap V3 白皮书明确将有限价格区间内的流动性定义为 position，并说明 LP 可以通过缩小区间来集中资本。

---

### ③ Current Price

当前价格也非常重要。

例如：

```
Current Price = $2,000

Position A
$1,000 ─────────────── $3,000
          ↑
       在范围内


Position B
$1,900 ─── $2,100
          ↑
       在范围内
```

两者都处于 active 状态。

但如果：

```
Current Price = $3,500
```

那么：

```
Position A
$1,000 ─────────────── $3,000
                         ×
                      出范围

Position B
$1,900 ─── $2,100
             ×
          出范围
```

两个 Position 都不再为当前价格区域提供有效流动性。

Uniswap 官方文档明确说明：价格离开 Position 的上下界后，该 Position 的 liquidity 会变成 inactive，并停止赚取手续费。

所以：

> **Range 决定“我在哪里工作”，Current Price 决定“我现在有没有在工作”。**

---

# 3. 还有一个非常重要的东西：Benchmark

你问“资本效率具体的数值是多少”，这里必须知道：

> **资本效率通常是一个相对概念。**

比如你说：

> “这个 Position 的资本效率是 5 倍。”

那一定要问：

> **“相对于什么？”**

最经典的比较对象就是：

```
集中流动性 Position
        VS
传统 Full Range / Uniswap V2
```

例如 Uniswap 官方曾经给过这样的例子：

```
同样的目标价格区间

V3 concentrated liquidity
需要 $150,000

V2-style liquidity
需要 $785,779
```

那么在这个特定比较条件下，就可以说：

```
785,779 / 150,000 ≈ 5.24
```

也就是：

> **约 5.24× 的资本效率。**

这个数字不是“Uniswap 协议规定资本效率 = 5.24”。

而是：

> **根据具体 Position 的 Range、价格等条件，与某个基准方案进行计算得到的。**

Uniswap 自己的 V3 介绍也直接用这种方式展示 capital efficiency，例如同一价格范围下比较 V3 Position 与 V2 所需资本。

---

# 4. 所以你可以把“资本效率”拆成两层

这个非常适合放进你的 Obsidian。

### 第一层：概念

> **Capital Efficiency：单位资本在目标价格区域提供有效流动性的能力。**

### 第二层：数值

> **Capital Efficiency Ratio：某种流动性配置相对于某个基准配置的资本效率倍数。**

例如：

```
5× Capital Efficiency
```

意思不是：

> “这个 Position 的钱变成了 5 倍。”

而是：

> **在规定的比较条件下，它用 1 份资本实现了约 5 份基准方案的流动性效果。**

---

# 5. 最后回答你问的“哪个 DeFi 实体决定”

可以用你的**实体地图**来理解：

```
Protocol
   │
   └── 定义 AMM 的机制
          │
          ↓
       Pool
          │
          ├── Current Price
          │
          ├── Fee Tier
          │
          └── Liquidity
                  ↑
                  │
               Position
                  │
                  ├── Capital
                  │
                  └── Price Range
```

所以不是：

```
某个实体
   ↓
直接存一个字段
"Capital Efficiency = 5.24"
```

而更像：

```
Protocol 的 AMM 机制
        +
Pool 的当前状态
        +
Position 的资本
        +
Position 的 Price Range
        +
比较基准
        ↓
计算
        ↓
Capital Efficiency
```

**这点非常重要。**

在你现在的业务地图里，我建议你把：

- **Pool** → 提供市场/流动性环境
- **Position** → LP 的具体流动性配置
- **Price Range** → Position 的关键配置
- **Current Price** → Pool 的当前市场状态
- **Capital Efficiency** → 根据这些状态/配置计算出来的指标

这样理解。

而且到这里就够了。**现在不要继续钻 `L = √k`、tick、sqrtPriceX96、虚拟储备等公式。** 那些是实现“资本效率”的底层数学，不是你目前理解 LP 用户需求所必须掌握的。这里开始过度学习了。