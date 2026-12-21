---
api_type: reference
source_type: llms_txt
version: ''
scope: crypto
asset_class: prediction_market
domain: exchanges
provider: polymarket
provider_name: Polymarket
product: api
product_id: polymarket
source_url: 'https://docs.polymarket.com/cn/concepts/order-lifecycle'
updated_at: 2026-12-21
---

# 订单生命周期

> 了解订单从创建到结算的完整流程

Polymarket 上的每笔交易都遵循一个特定的生命周期。订单在链下创建，由运营方撮合，最终通过智能合约在链上结算。这种混合架构兼具中心化撮合的速度和区块链结算的安全性。

![](https://mintcdn.com/polymarket-292d1b1b/FOMte3ewbG-LVy3k/images/core-concepts/order-lifecycle.png?fit=max\&auto=format\&n=FOMte3ewbG-LVy3k\&q=85\&s=4db07008193421bfe359afe44b5f604e)

## 订单运作方式

Polymarket 上所有订单都是**限价单**。限价单指定你愿意支付（或接受）的价格和交易数量。

> [!NOTE]
>
> "市价单"本质上是一种价格设定为可立即与最优挂单成交的限价单。

订单是 **EIP712 签名消息**。下单时，你用私钥签署一个结构化消息。这个签名授权市场的结算路径代你执行交易，同时不托管你的资金。

订单生命周期相同，但签名域、授权目标和结算合约取决于市场使用 CTF 合约还是 Polymarket Protocol V2。准确值请以交易工作流为准。

## 订单类型

| 类型 | 行为 | 适用场景 |
| - | - | - |
| **GTC** | Good Till Cancelled — 挂单直到成交或被取消 | 标准限价单 |
| **GTD** | Good Till Date — 到指定时间自动过期 | 有时效的订单 |
| **FOK** | Fill Or Kill — 全部成交或立即取消 | 要求全额成交 |
| **FAK** | Fill And Kill — 成交可成交的部分，取消剩余 | 接受部分成交 |

### Post-Only 订单

Post-Only 订单只会作为挂单存在。如果 Post-Only 订单会立即成交（穿越价差），则会被拒绝而非执行。这保证你始终是 maker，而非 taker。

**1. 创建与签名**

你的客户端创建一个包含以下内容的订单对象：

* 结果 ID（你要交易的结果）
* 方向（买入或卖出）
* 价格和数量
* 过期时间

你用私钥对订单进行签名，生成 EIP712 签名。

**2. 提交至 CLOB**

签名后的订单被提交到中央限价订单簿（CLOB）运营方。运营方会验证：

* 签名有效性
* 余额是否充足
* 是否设置了必要的授权（allowance）
* 价格是否满足最小价格单位要求

**3. 撮合或挂单**

当买单限价不低于最低卖价，或卖单限价不高于最高买价时，订单可以立即撮合。如果新订单遇到你自己的挂单，交易所会停止撮合并取消新订单的剩余数量，之前的成交仍然有效。

部分加密货币和金融涨跌市场会短暂延迟吃单。进行中的体育比赛也可能设有[以秒为单位的延迟](https://docs.polymarket.com/cn/market-data/market-details.md#市场时间)。延迟时长决定你何时收到撮合结果。

* 不足 1 秒时，下单请求会等待延迟结束并返回撮合结果。
* 达到或超过 1 秒时，交易所先确认已接受订单。通过[实时订单更新](https://docs.polymarket.com/cn/trading/realtime-order-updates.md)跟踪撮合结果。

在等待期间，你无法取消或替换订单。延迟结束后，交易所会重新校验订单。如果市场状态、余额、授权额度或风险检查不通过，订单会被拒绝。

**如果订单不可立即成交**，则挂在订单簿上等待对手方。订单将保持挂单状态直到：

* 其他订单与之匹配
* 你取消订单
* 订单过期（仅限 GTD 订单）

**4. 结算**

订单撮合后，运营方将交易提交到区块链。市场的结算合约会：

* 验证双方签名
* 将结果代币或持仓从卖方转给买方
* 将 pUSD 从买方转给卖方

结算具有**原子性**。整笔交易要么成功，要么完全不执行。

**5. 确认**

交易在 Polygon 上达成最终性。你的持仓余额更新，交易记录出现在你的历史中。

## 订单状态

提交限价单后，可以根据初始状态决定接下来要跟踪什么。

| 状态 | 含义 |
| - | - |
| 已挂单 | 订单正在订单簿上等待成交。 |
| 已成交 | 订单已部分或全部成交。剩余数量仍可能挂在订单簿上。 |
| 延迟撮合 | 交易所已接受订单，将在延迟结束后尝试撮合。 |

## 交易状态

订单撮合后，交易在 Polygon 上另行结算。

| 状态 | 含义 |
| - | - |
| 已撮合 | 订单已成交，交易正在等待结算。 |
| 已确认 | 结算成功，可以获取交易哈希。 |
| 失败 | 结算失败。 |

确认或失败通知可能先于撮合通知到达。请参阅[如何处理交易更新](https://docs.polymarket.com/cn/trading/realtime-order-updates.md#理解交易更新)。

## Maker 与 Taker

| 角色 | 说明 | 触发条件 |
| - | - | - |
| **Maker** | 为订单簿提供流动性 | 你的订单挂单后被其他订单成交 |
| **Taker** | 从订单簿获取流动性 | 你的订单立即与挂单成交 |

价格改善始终有利于 taker。如果你挂买单出价 `$0.55`，与挂卖单价格 `$0.52` 成交，你实际支付 `$0.52`。

## 取消订单

订单成交前可以取消，但处于撮合延迟窗口内的订单除外。

已部分成交的部分无法取消——只能取消未成交的部分。

## 下单前提条件

下单前请确保满足以下条件：

| 要求 | 说明 |
| - | - |
| **余额** | 买入时有足够的 pUSD，卖出时有足够的结果持仓 |
| **授权** | 已授权市场的结算路径转移你的资产 |
| **账户访问权限** | 已完成身份验证的交易账户 |

> [!NOTE]
>
> 每种市场系统的签名域、授权目标、字段和请求，请参阅[完成第一笔交易](https://docs.polymarket.com/cn/trading/quickstart.md)。

> [!NOTE]
>
> 订单数量受你的可用余额限制，需扣除现有挂单占用的金额。
>
> $$
> \text{maxOrderSize} = \text{balance} - \sum(\text{openOrderSize} - \text{filledAmount})
> $$

## 下一步

> [card] [判定](https://docs.polymarket.com/cn/concepts/resolution.md)
>
> 了解市场如何结算以及获胜持仓如何赎回。

> [card] [交易指南](https://docs.polymarket.com/cn/trading/quickstart.md)
>
> 按照分步指南开始下单交易。


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
