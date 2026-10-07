**LP** 通常指：

> 向流动性池提供资产的人或地址。

例如 Uniswap：

```
Alice
 ↓
ETH + USDC
 ↓
Liquidity Pool
```

Alice 就是 **Liquidity Provider**。

LP 的主要目的通常是：

> 提供流动性 → 帮助别人交易 → 获得交易手续费

所以：

```
LP
 ↓
提供流动性
 ↓
获得 Trading Fees
```

注意：

**LP 是参与者（Participant），不是一种金融机制。**

因此如果你的 `Domain Map` 分类很严格，我甚至会考虑把 `LP` 放到：

```
Entity/
```

或者以后单独建立：

```
Participant/
```

而不是 `Concept/`。