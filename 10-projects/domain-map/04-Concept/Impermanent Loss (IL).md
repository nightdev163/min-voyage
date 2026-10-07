Impermanent Loss (IL) —— 无常损失

这是 LP 非常核心的**风险概念**。

简单说：

> 当你把两个资产放入流动性池后，因为两种资产价格比例发生变化，你的 LP 头寸价值可能低于“单纯持有这两种资产”的价值。

例如：

```
最初：

1 ETH
+
3000 USDC

ETH = $3000
```

后来：

```
ETH = $6000
```

由于 AMM 会不断调整池中 ETH/USDC 的比例，你的 LP Position 中 ETH 和 USDC 的数量会发生变化。

最终可能出现：

> LP Position 的价值 < 单纯 Hold ETH + USDC 的价值

这个差额就是 **Impermanent Loss**。

但注意：

> IL 不一定意味着最终实际亏损。

因为 LP 同时获得了：

```
Trading Fees
```

手续费收入可能抵消甚至超过 IL。

所以 LP 的实际收益经常需要同时考虑：

```
Trading Fees
        ↓
      收益

Impermanent Loss
        ↓
       风险
```