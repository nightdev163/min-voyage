# Liquidity Position —— 流动性头寸

**Liquidity Position = 流动性头寸**

指的是：

> 一个 LP 在某个流动性池中具体拥有的那份流动性。

例如：

```
Alice
 ↓
ETH/USDC Pool
 ↓
Position #123(头寸编号)
 ↓
提供 10 ETH + 30,000 USDC
```

这个 `Position` 就是 Alice 在这个池里的**具体头寸**。

Position 通常包含(下面的概念)：

```
Pool
Amount of assets
Price range
Current price
Fees earned
Position value
```
### Position 中的这些概念

| 英文概念                 | 中文          | 是什么意思                            | 举例                  |
| -------------------- | ----------- | -------------------------------- | ------------------- |
| **Pool**             | 流动性池        | 这份流动性被放在哪个池子里                    | ETH/USDC            |
| **Amount of Assets** | 资产数量 / 资产构成 | 这份 Position 当前包含多少种资产、各多少        | 5 ETH + 15,000 USDC |
| **Price Range**      | 价格区间        | LP 愿意提供流动性的价格范围，主要是集中流动性模型中的概念   | ETH $2,500～$3,500   |
| **Current Price**    | 当前价格        | 现在市场上的资产价格                       | ETH = $3,000        |
| **Fees Earned**      | 已赚取手续费      | 这份 Position 因为提供流动性而获得的交易手续费     | $120                |
| **Position Value**   | 头寸价值        | 把 Position 中的资产按当前价格换算成统一货币后的总价值 | $30,000             |
尤其在 Uniswap V3 这类集中流动性模型里，Position 是非常重要的概念。