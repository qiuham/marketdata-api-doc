---
exchange: binance
source_url: https://developers.binance.com/en/docs/products/hk-stocks/introduction
api_type: Guide
updated_at: 2026-12-10 18:36:42.014063
---

# Introduction

**HK Stocks Trading** — trade Hong Kong-listed stocks and ETFs with crypto.

The HK Stocks Trading API lets you trade HKEX-listed securities programmatically through the SAPI
endpoint family. All endpoints live under the `/sapi/v1/equity-hk/*` prefix, with no aliases.

## What's Included

| Group             | Endpoints                                                                                                                                      |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Market Data       | Exchange Info, Tokenized Assets, Latest Quote, FX Rate                                                                                         |
| Trade             | Place Order, Order Preview, Max Buy Quantity, Cancel Order, Cancel All Orders, Current Open Orders, Order History, Order Detail, Trade History |
| Tokenized         | Mint, Redeem, Convert Status, Convert History                                                                                                  |
| Account           | Sign Disclaimer (Unsettled balance: see [General Info](./general-info.md#unsettled-balance))                                                   |
| User Data Streams | Listen Key, Order Report                                                                                                                       |
| Market Streams    | Issue Market Stream Token, then market data over WebSocket                                                                                     |

## Before You Start: Hong Kong Stocks Are Not a Reskin of US Stocks

If you have already integrated the US stocks SAPI, the seven differences below will break code
written on US-stock intuition. Read them first.

| Dimension              | US stocks                      | Hong Kong stocks                                                                                                                                                 |
| ---------------------- | ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Market-buy measurement | By amount (`notional`)         | By quantity. There is no `notional` parameter; all four `side` × `orderType` combinations are placed by quantity                                                 |
| Pricing and payment    | USD (USDC 1:1)                 | Orders and fills are in HKD; payment and freezing use USDC; the two are converted by `fxRate`                                                                    |
| Settlement cycle       | T+1                            | T+2                                                                                                                                                              |
| Trading session        | `RTH` / `EXTENDED` / `24H`     | `HK_CTS` / `HK_AUC_CTS` (two values only)                                                                                                                        |
| Minimum trading unit   | `stepSize` (fractional shares) | `lotSize` (shares per board lot); buys must be whole lots                                                                                                        |
| Odd lots               | N/A                            | Buying is forbidden; selling is allowed, but whole lots and odd lots are split into two orders                                                                   |
| Market orders          | Natively supported             | HKEX has no native market order; the broker simulates it with limit-order chasing and cancels after 180 seconds. **Not open yet — placing one returns `670472`** |

`symbol` is always the five-digit zero-padded HKEX numeric ticker (for example `00700`, `03968`).
Internal asset codes are not exposed.

## First Integration: Three Things

1. Call `/account/disclaimer` to sign first — it triggers opening of the Hong Kong stock account on
   the broker side and is a prerequisite for placing orders.
2. Market orders are not open yet. For now use limit orders only (`LIMIT` / `STOP_LOSS_LIMIT` /
   `TAKE_PROFIT_LIMIT`).
3. Call `/order/preview` before placing an order and use `requiredPaymentQuote` to confirm the
   amount that will actually be frozen.

> Do not confuse the two credentials: `listenKey` subscribes to order push, `wss-token` subscribes
> to market data streams. They do not replace each other.

See the [Integration Checklist](./general-info.md#integration-checklist) for the full list of
pitfalls.

---

# 概览

**港股交易** —— 使用加密货币交易港股和 ETF。

港股交易 API 提供了通过 SAPI 渠道交易港交所（HKEX）上市证券的能力，所有接口挂在
`/sapi/v1/equity-hk/*` 前缀下，不提供别名。

## 接口分组

| 分组       | 接口                                                                               |
| ---------- | ---------------------------------------------------------------------------------- |
| 行情接口   | 交易规则与 Symbol 列表、代币化资产列表、最新报价、汇率查询                         |
| 交易接口   | 下单、下单预览、最大可买量、撤单、全部撤单、当前挂单、订单历史、订单详情、成交历史 |
| 代币化接口 | 铸造、赎回、转换状态查询、转换历史                                                 |
| 账户接口   | 签署 Disclaimer（未结算资产见[基本信息](./general-info.md#未结算资产)）            |
| 用户数据流 | Listen Key、订单推送                                                               |
| 行情流     | 签发行情流凭证，随后通过 WebSocket 订阅行情                                        |

## 开始之前：港股不是美股的换皮

如果你已经接过美股 SAPI，下面七条差异会直接让按美股直觉写的代码报错，请先读完再对接。

| 维度         | 美股                       | 港股                                                                                       |
| ------------ | -------------------------- | ------------------------------------------------------------------------------------------ |
| 市价买入计量 | 按金额（`notional`）       | 按数量（`quantity`）。港股无 `notional` 入参，四种 `side` × `orderType` 组合全部按数量下单 |
| 计价与支付   | USD（USDC 1:1）            | 下单与成交记 HKD，支付与冻结用 USDC，两者通过 `fxRate` 换算                                |
| 结算周期     | T+1                        | T+2                                                                                        |
| 交易时段     | `RTH` / `EXTENDED` / `24H` | `HK_CTS` / `HK_AUC_CTS`（仅两值）                                                          |
| 最小交易单位 | `stepSize`（支持分数股）   | `lotSize`（每手股数），买入必须整手                                                        |
| 碎股         | 不适用                     | 买入禁止；卖出放行，但整手与碎股会拆成两单                                                 |
| 市价单       | 原生支持                   | 港交所无原生市价单，由券商以限价追价模拟、180 秒自动撤单。**暂不开放，下单返回 `670472`**  |

Symbol 统一使用 HKEX 五位补零数字 ticker（如 `00700`、`03968`），内部资产码不对外暴露。

## 首次接入三件事

1. 先调 `/account/disclaimer` 签署——它会触发券商侧开立港股账户，是下单的前置条件。
2. 市价单尚未开放，当前只能用限价单（`LIMIT` / `STOP_LOSS_LIMIT` / `TAKE_PROFIT_LIMIT`）。
3. 下单前先调 `/order/preview`，拿 `requiredPaymentQuote` 确认实际冻结额。

> 两个凭证别搞混：`listenKey` 订订单推送，`wss-token` 订行情流，互不替代。

完整的踩坑清单见[对接检查清单](./general-info.md#对接检查清单)。