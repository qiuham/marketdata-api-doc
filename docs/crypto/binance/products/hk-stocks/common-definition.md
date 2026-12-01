---
exchange: binance
source_url: https://developers.binance.com/en/docs/products/hk-stocks/common-definition
api_type: Guide
updated_at: 2026-12-01 18:40:29.409392
---

# Common Definition

This page lists every enum value accepted or returned by HK Stocks Trading endpoints.

**Global rule:** all enum string values are **UPPERCASE** on both request and response.

## side

| Value  | Description |
| ------ | ----------- |
| `BUY`  | Buy side    |
| `SELL` | Sell side   |

## orderType

Used on `/order/place`, `/order/preview`, `/order/max-quantity`, `/order/history` filter (request),
and on every order / trade row (response).

| Value               | Description                                          |
| ------------------- | ---------------------------------------------------- |
| `LIMIT`             | Limit order                                          |
| `STOP_LOSS_LIMIT`   | Stop-loss limit order                                |
| `TAKE_PROFIT_LIMIT` | Take-profit limit order                              |
| `MARKET`            | Market order. **Not open yet** — rejected (`670472`) |

## timeInForce

| Value | Description                                                                             |
| ----- | --------------------------------------------------------------------------------------- |
| `DAY` | Expires if unfilled at the close of the day (default)                                   |
| `GTC` | Good-til-cancelled. Whole-lot limit orders only; odd-lot orders with `GTC` get `670463` |

## tradingSession / session

Used on `/order/place` as `tradingSession` (`LIMIT` only); returned on order rows as `session`.

| Value        | 09:00–09:30 opening auction                                           | From 09:30 continuous trading   |
| ------------ | --------------------------------------------------------------------- | ------------------------------- |
| `HK_AUC_CTS` | Takes part; unfilled quantity rolls into continuous trading (default) | Takes part                      |
| `HK_CTS`     | Does not take part                                                    | Takes part, matching from 09:30 |

The closing auction (CAS) is not an option: unfilled quantity of both values flows into it at 16:00.

## walletType

Used on `/order/place` (`BUY` side only). Defaults to `CARD`. `SELL` orders always settle to `CARD`.

| Value  | Description              |
| ------ | ------------------------ |
| `CARD` | Funding wallet (default) |
| `MAIN` | Spot wallet              |

## orderStatus (filter)

Used on `/order/history` as a comma-separated multi-value filter.

| Value              | Description      |
| ------------------ | ---------------- |
| `FILLED`           | Fully filled     |
| `PARTIALLY_FILLED` | Partially filled |
| `CANCELED`         | Canceled         |
| `EXPIRED`          | Expired          |
| `REJECTED`         | Rejected         |

## status (order / trade response)

Returned on each order row, covering in-flight and terminal states. Always uppercase on REST; the
order report push uses the same values in lowercase — see
[WebSocket Streams](./websocket-streams-general-info.md#order-report-push).

| Value              | Description                                                          |
| ------------------ | -------------------------------------------------------------------- |
| `PENDING_NEW`      | Submitted, pending acknowledgement                                   |
| `NEW`              | Accepted and working                                                 |
| `PARTIALLY_FILLED` | Partially filled (derived: `0 < filled quantity < ordered quantity`) |
| `PENDING_CANCEL`   | Cancel requested, not yet confirmed                                  |
| `FILLED`           | Fully filled                                                         |
| `CANCELED`         | Canceled                                                             |
| `EXPIRED`          | Expired                                                              |
| `REJECTED`         | Rejected                                                             |

> **Note:** The `status` on the **Place Order** response is an acknowledgement code (`S` accepted /
> `P` processing / `F` failed), and on the **Cancel Order** response it is an acknowledgement code
> too — neither is an order lifecycle status.

## tradability (exchange info)

Returned on `/market/exchangeInfo` → `symbols[].tradability`.

| Value      | Description                          |
| ---------- | ------------------------------------ |
| `BUY_SELL` | Both buying and selling are allowed. |
| `BUY`      | Only buying is allowed.              |
| `SELL`     | Only selling is allowed.             |
| `NONE`     | No trading allowed.                  |

## convertType (tokenized)

| Value    | Description                                             |
| -------- | ------------------------------------------------------- |
| `MINT`   | Mint tokenized asset from an underlying equity holding. |
| `REDEEM` | Redeem tokenized asset back into the underlying equity. |

## status (tokenized convert response)

Separate from the order lifecycle `status`: mint / redeem is an async convert flow with its own
three-state machine.

| Value | Description                             | Final |
| ----- | --------------------------------------- | ----- |
| `P`   | Processing (accepted, async in flight). | No    |
| `S`   | Success.                                | Yes   |
| `F`   | Failed.                                 | Yes   |

## ac (order report push)

Asset class on the shared `orderReportV3` stream. Always filter by it.

| Market     | `ac` value  |
| ---------- | ----------- |
| US stocks  | `us_equity` |
| US options | `us_option` |
| Hong Kong  | `hk_equity` |

---

# 通用枚举定义

本页列出港股交易接口接受或返回的全部枚举值。

**全局规则：** 所有枚举字符串在请求与响应中均为**大写**。

## side

| 值     | 说明 |
| ------ | ---- |
| `BUY`  | 买入 |
| `SELL` | 卖出 |

## orderType

用于 `/order/place`、`/order/preview`、`/order/max-quantity`、`/order/history`
过滤（请求），以及每个订单 / 成交行（响应）。

| 值                  | 说明                                       |
| ------------------- | ------------------------------------------ |
| `LIMIT`             | 限价单                                     |
| `STOP_LOSS_LIMIT`   | 止损限价单                                 |
| `TAKE_PROFIT_LIMIT` | 止盈限价单                                 |
| `MARKET`            | 市价单。**尚未开放**，会被拒绝（`670472`） |

## timeInForce

| 值    | 说明                                                             |
| ----- | ---------------------------------------------------------------- |
| `DAY` | 当日收盘未成交即失效（默认）                                     |
| `GTC` | 挂到成交或主动撤销。仅限整手限价单；碎股单带 `GTC` 返回 `670463` |

## tradingSession / session

用于 `/order/place` 的 `tradingSession`（仅 `LIMIT` 可传）；订单行里以 `session` 返回。

| 值           | 09:00–09:30 开市竞价                         | 09:30 起持续交易         |
| ------------ | -------------------------------------------- | ------------------------ |
| `HK_AUC_CTS` | 参与，未成交部分自动转为持续交易挂单（默认） | 参与                     |
| `HK_CTS`     | 不参与                                       | 参与，09:30 起才开始撮合 |

收市竞价（CAS）不是选项：两种取值的未成交部分都会在 16:00 自动流入。

## walletType

用于 `/order/place`（仅 `BUY` 方向）。默认 `CARD`。`SELL` 始终使用 `CARD` 结算。

| 值     | 说明             |
| ------ | ---------------- |
| `CARD` | 资金钱包（默认） |
| `MAIN` | 现货钱包         |

## orderStatus（过滤）

用于 `/order/history`，逗号分隔多值过滤。

| 值                 | 说明     |
| ------------------ | -------- |
| `FILLED`           | 全部成交 |
| `PARTIALLY_FILLED` | 部分成交 |
| `CANCELED`         | 已撤销   |
| `EXPIRED`          | 已过期   |
| `REJECTED`         | 已拒绝   |

## status（订单 / 成交响应）

在每个订单行返回，涵盖进行中与终态。REST 恒为大写；订单推送使用同一套取值，但为小写，见
[WebSocket 行情与推送](./websocket-streams-general-info.md#订单推送)。

| 值                 | 说明                                          |
| ------------------ | --------------------------------------------- |
| `PENDING_NEW`      | 已提交，待确认                                |
| `NEW`              | 已接受，挂单中                                |
| `PARTIALLY_FILLED` | 部分成交（推导得出：`0 < 已成交量 < 委托量`） |
| `PENDING_CANCEL`   | 撤单中，尚未确认                              |
| `FILLED`           | 全部成交                                      |
| `CANCELED`         | 已撤销                                        |
| `EXPIRED`          | 已过期                                        |
| `REJECTED`         | 已拒绝                                        |

> **注意：** **下单**响应中的 `status` 是请求确认码（`S` 已接受 / `P` 处理中 / `F`
> 失败），**撤单**响应中的 `status` 同样是确认码——都不是订单生命周期状态。

## tradability（交易规则）

在 `/market/exchangeInfo` → `symbols[].tradability` 返回。

| 值         | 说明             |
| ---------- | ---------------- |
| `BUY_SELL` | 允许买入与卖出。 |
| `BUY`      | 仅允许买入。     |
| `SELL`     | 仅允许卖出。     |
| `NONE`     | 不允许交易。     |

## convertType（代币化）

| 值       | 说明                               |
| -------- | ---------------------------------- |
| `MINT`   | 将持有的标的港股铸造为代币化资产。 |
| `REDEEM` | 将代币化资产赎回为标的港股。       |

## status（代币化转换响应）

与订单生命周期的 `status` 是两套：mint / redeem 是异步转换流程，有自己的三态。

| 值  | 说明                         | 是否终态 |
| --- | ---------------------------- | -------- |
| `P` | 处理中（已受理，异步进行中） | 否       |
| `S` | 成功                         | 是       |
| `F` | 失败                         | 是       |

## ac（订单推送）

共用 `orderReportV3` 流上的资产类别。务必按它过滤。

| 市场     | `ac` 取值   |
| -------- | ----------- |
| 美股现货 | `us_equity` |
| 美股期权 | `us_option` |
| 港股     | `hk_equity` |