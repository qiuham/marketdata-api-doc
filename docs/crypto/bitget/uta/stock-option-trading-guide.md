---
exchange: bitget
source_url: https://www.bitget.com/docs/uta/stock-option-trading-guide
api_type: Guide
updated_at: 2026-12-31 19:07:39.455080
---

# Stock Options Trading Guide

## Overview

Stock options are available only through a unified trading account (UTA). Buy a call or put to open a long position, then sell contracts you hold to close it. You cannot sell to open a short position. **Use `side=buy` even when buying a put.** The contract symbol determines whether the option is a call or a put.

This guide follows a limit order to buy two AAPL calls. Suppose one contract fills. You cancel the remaining contract, then sell the one you hold. The symbols, prices, and order IDs are illustrative. Use current values from the API for your requests.

| Task | How to proceed |
|---|---|
| Find a contract and check quotes | Use the [options market data endpoints](/docs/catalog/stock-option/market). Start with the underlying `ticker`, then use the full contract `symbol`. |
| Place or cancel orders and query orders, fills, or positions | Use the V3 UTA endpoints with `category=STOCK-OPTION`. |
| Track orders and fills | Subscribe to the private UTA channels `order` and `fill`. Filter events by `category=stock-option` in lowercase. |
| Manage assets and exercise instructions | Use the options endpoints to check isolated account balances, transfer assets, or submit a Do Not Exercise instruction. |

Before calling private endpoints, follow the [Quick Start](/docs/uta/quick-start) to configure your API key and sign requests. Queries require the appropriate read permissions. Placing orders, cancelling orders, and managing exercise instructions require trade read/write permission. Manual transfers require transfer permission. The POST examples below show only the request body.

## 1. Find a tradable contract

| Step | Request parameters | How to use the response |
|---|---|---|
| [Get expiration dates](/docs/catalog/stock-option/market#get-option-expiration-dates) | `ticker=AAPL` | Choose a date from `data.list` and copy its `expirationDate` timestamp in milliseconds. |
| [Get the option chain](/docs/catalog/stock-option/market#get-option-chain) | `ticker=AAPL` and the `expirationDate` from the previous step | Choose a `strikePrice`. Use `callSymbol` for a call or `putSymbol` for a put. |
| [Get contract details](/docs/catalog/stock-option/market#get-option-contract-details) | Set `symbol` to the selected contract symbol. | Check `multiplier`, `minQty`, and `maxQty`. Look for `buyOpenStatus=enabled` before opening or `sellCloseStatus=enabled` before closing. Nonstandard contracts and contracts with `status=close_only` can only be closed. |
| [Get quotes](/docs/catalog/stock-option/market#get-option-tickers) | Pass up to 20 comma-separated contract symbols in `symbol`. | Check `bidPrice`, `askPrice`, and the snapshot time `ts`. If one side has no quote, its price and quantity are empty strings, not zero. |

For example, at a strike of `250.000`, the chain might return `callSymbol=AAPL-270115C00250000`. `AAPL` identifies the stock, `270115` means January 15, 2027, `C` means call, and `00250000` represents a strike of 250 USD. **Pass the full `callSymbol` or `putSymbol` as `symbol` when placing an order.** Do not use `AAPL`, `optionSymbol`, or an rToken spot pair.

:::warning{title="Check the quote timestamp"}
Unsigned requests return delayed quotes. Real-time quotes require V3 authentication and an API key whose owner is on the rToken allowlist. Authenticated users outside the allowlist still receive delayed quotes. Invalid credentials return an error. Check `ts`, not `requestTime`, to determine the age of a quote.
:::

## 2. Estimate the premium and buy to open

`price` is the option order price, not the strike price. `qty` is a positive whole number of contracts. With a limit price of 12.40 USD and a multiplier of 100, the estimated premium for two contracts is **12.40 × 100 × 2 = 2,480 USD** before fees. Always use the multiplier returned for the contract rather than assuming it is 100.

When you buy to open, the system automatically transfers USDT from your UTA and freezes enough to cover the estimated premium and fees. Unused funds return to the UTA when the order reaches a final state. To convert a USD amount to USDT, multiply it by the order’s `usdToUsdtRate`, the settlement rate recorded at order placement.

Call [Place Option Order](/docs/catalog/stock-option/trade#place-option-order) using `POST /api/v3/trade/place-order`:

```json
{
  "category": "STOCK-OPTION",
  "symbol": "AAPL-270115C00250000",
  "side": "buy",
  "orderType": "limit",
  "qty": "2",
  "price": "12.40",
  "timeInForce": "gtd",
  "clientOid": "opt-buy-001"
}
```

- Opening orders must be `limit` orders. Supply a `price` that is a multiple of the tick size for the applicable price band.
- Options only support `timeInForce=gtd` (good for the day). This is also the default. Any unfilled quantity is cancelled at market close. Do not use the rToken parameter `rTokenTimeInForce`.
- **A successful response means the request was accepted, not that the order filled.** Save the returned `orderId` to check fills and the final order status.

## 3. Confirm fills and cancel the remainder

After logging in to `wss://ws.bitget.com/v3/ws/private`, subscribe to the [order channel](/docs/uta/websocket/private/Order-Channel) and [fill channel](/docs/uta/websocket/private/Fill-Channel):

```json
{
  "op": "subscribe",
  "args": [
    { "instType": "UTA", "topic": "order" },
    { "instType": "UTA", "topic": "fill" }
  ]
}
```

Do not pass `category` in the subscription. Filter the `data` array for `category=stock-option` and match the `orderId`. The `order` channel reports status changes. The `fill` channel sends one update per fill. Neither channel sends existing records on subscription. Use REST to check the current state:

| Question | How to check |
|---|---|
| How many contracts remain unfilled? | Call [Get Open Option Orders](/docs/catalog/stock-option/trade#get-open-option-orders) with `category=STOCK-OPTION`. You cannot filter by `symbol`. Find the order and calculate `qty − cumExecQty`. |
| What price and fees applied to each fill? | Call [Get Option Fills](/docs/catalog/stock-option/trade#get-option-fills) with `category` and `orderId`. Check `execPrice`, `execQty`, `execValue`, and `feeDetail`. |
| The order is no longer open. Was it filled or cancelled? | Check `orderStatus` and `cumExecQty` in [order history](/docs/catalog/stock-option/trade#get-option-order-history). A `symbol` filter returns orders for all contracts on the same underlying stock, so match the `orderId` as well. |

Suppose the order update shows `orderStatus=partially_filled`, `qty=2`, and `cumExecQty=1`. To stop buying, call [Cancel Option Order](/docs/catalog/stock-option/trade#cancel-option-order) using `POST /api/v3/trade/cancel-order`. Replace the example ID with the `orderId` returned when you placed the order:

```json
{
  "category": "STOCK-OPTION",
  "orderId": "1234567890123456789"
}
```

Cancellation affects only the unfilled quantity. Confirm the final state after the cancellation request is accepted. If the order ends with `cancelled` and `cumExecQty=1`, you still hold one contract. Only the remaining contract was cancelled.

## 4. Check your position and sell to close

Call [Get Current Option Positions](/docs/catalog/stock-option/account#get-current-option-positions) with `category=STOCK-OPTION` and the full `symbol`. Options support only `posSide=long`. `total` is the number of contracts held, and `frozen` counts contracts reserved for outstanding closing orders. **The quantity available to close is `available = total − frozen`.**

If `available=1`, call the same order endpoint to sell one contract. This example uses a market order:

```json
{
  "category": "STOCK-OPTION",
  "symbol": "AAPL-270115C00250000",
  "side": "sell",
  "orderType": "market",
  "qty": "1",
  "timeInForce": "gtd",
  "clientOid": "opt-sell-001"
}
```

You can also close with a `limit` order and specify `price`. Market orders can only sell to close. They do not require `price` and are rejected if there is no bid. After execution, proceeds automatically return to the UTA. Verify the sell order’s fills and your remaining position.

## 5. Manage positions held through expiration

If you do not close the position early, **cancellation of a day order does not waive exercise**. At market close on the expiration date, in-the-money options are exercised automatically by default. Assets for delivery are frozen after the close. Out-of-the-money options are not exercised automatically.

To opt out, submit a [Do Not Exercise instruction](/docs/catalog/stock-option/trade#set-do-not-exercise) using `POST /api/v3/option/trade/do-not-exercise` **on the expiration date before market close**. The following request applies only if you still hold this contract on its expiration date:

```json
{
  "symbol": "AAPL-270115C00250000",
  "doNotExercise": "yes"
}
```

- `yes`: Do not exercise any contracts in this position. Partial instructions are not supported. The contracts expire without exercise and no delivery assets are frozen.
- `no`: Revoke the instruction and restore the default rules. This does not force exercise.

Check `dneState` in your current positions to confirm the instruction. Exercise and expiration settlement do not trigger fill events. Check account bills to reconcile asset changes.

## Transfers and reconciliation

| Endpoint | How to use it |
|---|---|
| [Option account assets](/docs/catalog/stock-option/account#get-option-account-assets) | Check `availableQty` and `frozenQty` for each asset in `coinList`. Frozen amounts include assets reserved for orders and exercise. |
| [Transferable amounts](/docs/catalog/stock-option/account#get-transferable-option-assets) | Pass `coin` and the source `accountType` (`uta` or `option`). Check `maxTransferOutAmount` and the precision for each transfer direction. |
| [Manual transfers](/docs/catalog/stock-option/account#transfer-option-account-assets) | `fromAccount` and `toAccount` must differ. USDT supports two decimal places in either direction. Transfer eligible rTokens into the options account in whole units and out with up to eight decimal places. |
| [Option account bills](/docs/catalog/stock-option/account#get-option-account-bills) | `amount` is the signed change and `balance` is the balance after the change. The default range is the last 30 days. You can query the last 90 days, up to 30 days per request. |

:::warning{title="Automatic transfers pause during UTA liquidation"}
Buy orders and sell orders requiring additional funds for fees fail with `45020`. You can still submit sell orders that require no additional funds. The proceeds remain in the isolated options account.
:::

---

# 股票期权交易指南

## 概述

股票期权交易仅支持统一账户（UTA）。您可以买入看涨期权（Call）或看跌期权（Put）开仓，之后卖出已持有的合约平仓。目前不支持卖出开仓。**买入看跌期权也要传 `side=buy`**，看涨或看跌由合约代码决定。

本指南以 AAPL 看涨期权为例：限价买入 2 张，假设成交 1 张，撤销剩余 1 张，再卖出已成交的 1 张。示例中的合约、价格和订单 ID 仅用于演示，实际请求请使用接口返回的最新数据。

| 操作 | 使用方式 |
|---|---|
| 选合约、查报价 | 使用[期权行情接口](/zh-CN/docs/catalog/stock-option/market)。先传正股代码 `ticker`，选定合约后改用完整的 `symbol`。 |
| 下单、撤单、查询委托、成交和持仓 | 复用 V3 统一账户接口，传 `category=STOCK-OPTION`。 |
| 跟踪订单与成交 | 订阅统一账户私有频道 `order` 和 `fill`，筛选 `category=stock-option`。注意大小写。 |
| 管理资产与行权 | 使用期权专属接口查询逐仓账户资产、划转资金或提交放弃行权申请。 |

调用私有接口前，请按[快速开始](/zh-CN/docs/uta/quick-start)配置 API Key 并对请求签名。查询需要相应的只读权限，下单、撤单和放弃行权需要交易读写权限，手动划转需要划转权限。下文的 POST 示例仅展示请求体。

## 1. 从正股找到可交易的合约

| 步骤 | 请求参数 | 如何使用返回值 |
|---|---|---|
| [获取期权到期日](/zh-CN/docs/catalog/stock-option/market#get-option-expiration-dates) | `ticker=AAPL` | 从 `data.list` 选择到期日，复制 `expirationDate` 毫秒时间戳。 |
| [获取期权链](/zh-CN/docs/catalog/stock-option/market#get-option-chain) | `ticker=AAPL` 和上一步的 `expirationDate` | 按 `strikePrice` 选择行权价。看涨取 `callSymbol`，看跌取 `putSymbol`。 |
| [获取合约信息](/zh-CN/docs/catalog/stock-option/market#get-option-contract-details) | `symbol` 传选中的合约代码 | 核对 `multiplier`（合约乘数）、`minQty`、`maxQty`。开仓前确认 `buyOpenStatus=enabled`，平仓前确认 `sellCloseStatus=enabled`。非标期权或 `status=close_only` 的合约只能平仓。 |
| [获取期权报价](/zh-CN/docs/catalog/stock-option/market#get-option-tickers) | `symbol` 可传多个合约代码，用英文逗号分隔，最多 20 个 | 查看买一价 `bidPrice`、卖一价 `askPrice` 和行情时间 `ts`。某一侧无报价时，该侧价格和数量为空字符串，不是零。 |

例如，期权链在行权价 `250.000` 处返回 `callSymbol=AAPL-270115C00250000`。其中 `AAPL` 是正股代码，`270115` 表示 2027 年 1 月 15 日到期，`C` 表示看涨，`00250000` 表示行权价为 250 USD。**下单时直接使用完整的 `callSymbol` 或 `putSymbol`，不要传 `AAPL`、`optionSymbol` 或 rToken 现货交易对。**

:::warning{title="确认报价时间"}
未签名的报价请求返回延时行情。获取实时行情需要通过 V3 鉴权，且 API Key 所属用户在 rToken 白名单内。鉴权通过但不在白名单内仍返回延时行情；鉴权失败则返回错误。请用 `ts` 判断行情时间，不要用 `requestTime` 代替。
:::

## 2. 估算金额并买入开仓

`price` 是期权的委托价，不是行权价。`qty` 是合约张数，必须是正整数。假设限价为 12.40 USD、合约乘数为 100，买入 2 张的预估权利金为 **12.40 × 100 × 2 = 2,480 USD**，不含费用。请使用该合约实际返回的乘数，不要固定按 100 计算。

买入开仓时，系统自动从统一账户划入并冻结预估金额和费用所需的 USDT。订单结束后，未使用的资金自动划回统一账户。订单返回的 `usdToUsdtRate` 是下单时的结算汇率，USD 金额乘以该汇率得到 USDT 金额。

调用[期权下单](/zh-CN/docs/catalog/stock-option/trade#place-option-order) `POST /api/v3/trade/place-order`：

```json
{
  "category": "STOCK-OPTION",
  "symbol": "AAPL-270115C00250000",
  "side": "buy",
  "orderType": "limit",
  "qty": "2",
  "price": "12.40",
  "timeInForce": "gtd",
  "clientOid": "opt-buy-001"
}
```

- 买入开仓只支持 `limit`。限价单必须传 `price`，且价格须为所在价格区间最小价格步长的整数倍。
- 期权只支持 `timeInForce=gtd`（当日有效），省略时默认使用 `gtd`。收盘时未成交的部分自动撤销。不要使用 rToken 的 `rTokenTimeInForce`。
- **下单成功只表示请求已受理。** 保存返回的 `orderId`，用它确认成交数量和最终状态。

## 3. 确认成交，撤销剩余委托

登录 `wss://ws.bitget.com/v3/ws/private` 后，可同时订阅[订单频道](/zh-CN/docs/uta/websocket/private/Order-Channel)和[成交频道](/zh-CN/docs/uta/websocket/private/Fill-Channel)：

```json
{
  "op": "subscribe",
  "args": [
    { "instType": "UTA", "topic": "order" },
    { "instType": "UTA", "topic": "fill" }
  ]
}
```

订阅时不传 `category`。从推送的 `data` 数组中筛选 `category=stock-option`，再按 `orderId` 匹配订单。`order` 推送订单状态变化，`fill` 每笔成交推送一次。首次订阅不推送已有数据，可通过以下 REST 接口核对：

| 要确认的内容 | 查询方法 |
|---|---|
| 还有多少张未成交？ | [当前委托](/zh-CN/docs/catalog/stock-option/trade#get-open-option-orders)传 `category=STOCK-OPTION`，不支持按 `symbol` 筛选。找到对应订单，计算 `qty − cumExecQty`。 |
| 每笔成交的价格和费用是多少？ | [成交明细](/zh-CN/docs/catalog/stock-option/trade#get-option-fills)传 `category` 和 `orderId`，查看 `execPrice`、`execQty`、`execValue` 和 `feeDetail`。 |
| 订单不在当前委托里，是成交还是撤销？ | [历史委托](/zh-CN/docs/catalog/stock-option/trade#get-option-order-history)查看 `orderStatus` 和 `cumExecQty`。传入 `symbol` 会返回同一正股下所有期权合约的订单，请再按 `orderId` 匹配。 |

假设订单推送显示 `orderStatus=partially_filled`、`qty=2`、`cumExecQty=1`。如不想继续买入，调用[期权撤单](/zh-CN/docs/catalog/stock-option/trade#cancel-option-order) `POST /api/v3/trade/cancel-order`，将示例 ID 换成下单返回的 `orderId`：

```json
{
  "category": "STOCK-OPTION",
  "orderId": "1234567890123456789"
}
```

撤单只影响未成交部分。撤单请求受理后仍需确认最终状态。若最终为 `cancelled` 且 `cumExecQty=1`，说明已买入的 1 张仍在持仓中，只有剩余 1 张被撤销。

## 4. 查询持仓并卖出平仓

调用[当前持仓](/zh-CN/docs/catalog/stock-option/account#get-current-option-positions)，传 `category=STOCK-OPTION` 和完整的 `symbol`。期权仅支持 `posSide=long`。`total` 为持仓张数，`frozen` 为平仓挂单冻结张数，**可平张数 `available = total − frozen`**。

若 `available=1`，可再次调用下单接口卖出 1 张。以下为市价平仓示例：

```json
{
  "category": "STOCK-OPTION",
  "symbol": "AAPL-270115C00250000",
  "side": "sell",
  "orderType": "market",
  "qty": "1",
  "timeInForce": "gtd",
  "clientOid": "opt-sell-001"
}
```

平仓也可用 `limit` 并指定 `price`。市价单仅限卖出平仓，不需要传 `price`，无买盘报价时会被拒绝。成交后，卖出所得自动划回统一账户。请核对该笔卖单的成交明细和剩余持仓。

## 5. 持仓到期时如何处理

如果没有提前平仓，**当日委托到期撤销不等于放弃行权**。到期日收盘时，实值期权默认自动行权，收盘后冻结交割资产；虚值期权不会自动行权。

如需放弃行权，请在**合约到期日当天收盘前**调用[放弃行权或撤销放弃行权](/zh-CN/docs/catalog/stock-option/trade#set-do-not-exercise) `POST /api/v3/option/trade/do-not-exercise`。例如，以下请求只能在示例合约的到期日提交，且届时必须仍持有该合约：

```json
{
  "symbol": "AAPL-270115C00250000",
  "doNotExercise": "yes"
}
```

- `yes`：放弃该合约的全部持仓行权，不支持只放弃部分张数。到期后合约作废，不冻结交割资产。
- `no`：撤销放弃行权申请，恢复默认行权规则，并非强制行权。

在当前持仓中查看 `dneState` 确认申请状态。行权和到期结算不会产生成交推送，请通过账单核对资产变化。

## 资产划转与对账

| 接口 | 使用说明 |
|---|---|
| [期权账户资产](/zh-CN/docs/catalog/stock-option/account#get-option-account-assets) | 查看 `coinList` 中各币种的 `availableQty` 和 `frozenQty`。冻结数量包括挂单冻结和行权冻结。 |
| [查询可转出数量](/zh-CN/docs/catalog/stock-option/account#get-transferable-option-assets) | 传 `coin` 和转出账户 `accountType`（`uta` 或 `option`），检查 `maxTransferOutAmount` 及转入、转出精度。 |
| [手动划转](/zh-CN/docs/catalog/stock-option/account#transfer-option-account-assets) | `fromAccount` 和 `toAccount` 必须不同。USDT 双向支持 2 位小数。符合条件的 rToken 转入期权账户须为整数，转出最多 8 位小数。 |
| [期权账单流水](/zh-CN/docs/catalog/stock-option/account#get-option-account-bills) | 用 `amount` 核对带正负号的变动数量，`balance` 为变动后余额。默认查询最近 30 天，可查近 90 天，单次跨度最多 30 天。 |

:::warning{title="统一账户强平期间暂停自动划转"}
买单和需要补划费用的卖单会失败，返回 `45020`。无需补划费用的卖单仍可提交，成交所得留在期权逐仓账户。
:::