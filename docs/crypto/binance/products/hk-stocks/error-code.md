---
exchange: binance
source_url: https://developers.binance.com/en/docs/products/hk-stocks/error-code
api_type: Guide
updated_at: 2026-12-04 18:33:37.358756
---

# Error Code

Errors on HK Stocks Trading endpoints come in two kinds: negative numbers are common SAPI codes, and
`670xxx` are Hong Kong business codes. Pre-check (SAPI) errors take precedence: signature,
timestamp, parameters and format are validated before the request reaches the equity service.

All business errors are returned with HTTP 400 in the standard SAPI envelope — the code is in `code`
and the English message in `msg`. Programs must branch on `code`, not match `msg`: several codes
share the same `msg` (for example _The system is temporarily unavailable. Please try again later._
for `670003` / `670301` / `670404` / `670406` / `670430`).

```javascript
{
  "code": 670418,
  "msg": "Order quantity must be a multiple of the minimum lot size."
}
```

## Common SAPI Error Codes

| code     | msg                                                                   | Trigger                                                                                                                                                                                                                                       |
| -------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `-1102`  | Mandatory parameter 'xxx' was not sent, was empty/null, or malformed. | A parameter is missing or malformed; the quoted text is the parameter name. E.g. a limit order missing `price` / `tradingSession`, a stop order missing `stopPrice`, `price` over 2 significant decimals, or an invalid `side` / `orderType`. |
| `-1106`  | Parameter 'xxx' sent when not required.                               | A parameter was sent that must not be: `price` on `MARKET`, `tradingSession` on non-`LIMIT`, `stopPrice` on non-stop types, `MARKET` with `GTC`.                                                                                              |
| `-1107`  | A parameter's value was beyond range.                                 | More than 100 tickers in one `market/quote` request.                                                                                                                                                                                          |
| `-2013`  | Order does not exist.                                                 | Order Detail: the order does not exist, does not belong to the caller, or `orderId` and `clientOrderId` do not match.                                                                                                                         |
| `-1015`  | Too many requests.                                                    | Rate limit exceeded (see Rate Limits).                                                                                                                                                                                                        |
| `-26004` | Symbol [xxx] is not exists                                            | Ticker is not listed or misspelled.                                                                                                                                                                                                           |
| `-99020` | Not a valid whitelisted user id.                                      | The caller is not on the whitelist (e.g. L2 depth snapshot).                                                                                                                                                                                  |
| `-3044`  | System busy.                                                          | Fetching the preview before placing an order failed, so the freeze amount is unknown. Retry later.                                                                                                                                            |

## Hong Kong Business Error Codes

### Order Parameters and Trading Rules

| code              | msg                                                                    | Trigger                                                           |
| ----------------- | ---------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `670418`          | Order quantity must be a multiple of the minimum lot size.             | Buy quantity is not a whole-lot multiple.                         |
| `670452`          | Limit price must match the HKEX tick size for its price tier.          | Limit price does not match the HKEX tiered tick table.            |
| `670416 / 670417` | Order quantity is below the minimum. / exceeds the maximum.            | Quantity is out of range.                                         |
| `670419 / 670420` | Order amount is below the minimum. / exceeds the maximum.              | Amount is out of range.                                           |
| `670421 / 670422` | Limit price is above / below the allowed range.                        | Limit price is outside the allowed price-limit range.             |
| `670455`          | Order quantity exceeds the maximum lots allowed per order.             | Exceeds the maximum lots per order.                               |
| `670423`          | You have reached the maximum number of open orders.                    | Open-order count has reached the cap.                             |
| `670453`          | clientOrderId is too long. Please use at most 20 characters.           | `clientOrderId` is longer than 20 characters.                     |
| `670449`          | Duplicate clientOrderId. Please use a new clientOrderId and try again. | `clientOrderId` is a duplicate and the original order has failed. |
| `670201`          | This quote asset is not supported.                                     | `quoteAsset` is not allowed (only `USDC` for now).                |

### Market Orders and Trading Sessions

| code     | msg                                                                                             | Trigger                                                                                                                                                                                                                                               |
| -------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `670472` | Market orders are not supported yet. Please place a limit order instead.                        | Market orders are not open yet; use a limit order.                                                                                                                                                                                                    |
| `670454` | Market orders are only accepted during continuous trading hours (09:30-12:00, 13:00-16:00 HKT). | Market orders are only accepted in the two continuous-trading sessions.                                                                                                                                                                               |
| `670460` | The exchange does not accept new orders during this auction phase.                              | New orders are not accepted during this auction phase; retry after the auction ends.                                                                                                                                                                  |
| `670465` | (closing-auction price band)                                                                    | A limit order placed during the closing auction (16:00–16:10) with a price more than 5 percentage points above or below the reference price. This is judged by the market phase at placement time and is unrelated to the `tradingSession` parameter. |

About `670465`: the reference price used by the server is an approximation (the exchange's CAS
reference price is the median of five snapshots between 15:59 and 16:00, while the server only has a
single current price), so near the boundary the two sides may judge differently; the broker's ruling
prevails. When no market price is available, the check degrades to pass and hands the ruling back to
the broker.

### Odd Lots

Odd-lot rules are the easiest to trip over: whole lots and odd lots are two separate markets at the
exchange.

| code     | msg                                                          | Trigger                                                                 |
| -------- | ------------------------------------------------------------ | ----------------------------------------------------------------------- |
| `670458` | Whole lots and odd lots must be sold as two separate orders. | The sell quantity mixes whole lots and odd lots; split into two orders. |
| `670459` | Odd lot orders can only be placed as limit orders.           | Odd-lot orders must be limit orders.                                    |
| `670463` | Odd lot orders only support Day time-in-force.               | An odd-lot sell with `GTC`; use `DAY` explicitly.                       |
| `670473` | Proceeds from this odd-lot sale cannot cover the fees.       | Proceeds of the odd-lot sale cannot cover the fees.                     |

### Stop-Limit Orders

| code     | msg                                                          | Trigger                                             |
| -------- | ------------------------------------------------------------ | --------------------------------------------------- |
| `670474` | Limit price must be greater than or equal to the stop price. | BUY stop: `price` is below `stopPrice`.             |
| `670475` | Limit price must be less than or equal to the stop price.    | SELL stop: `price` is above `stopPrice`.            |
| `670476` | Stop price must be greater than the last price.              | BUY stop: `stopPrice` is not above the last price.  |
| `670477` | Stop price must be less than the last price.                 | SELL stop: `stopPrice` is not below the last price. |

### Account and Eligibility

| code              | msg                                                            | Trigger                                                                   |
| ----------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `670410`          | Please sign the trading disclaimer before placing an order.    | The Hong Kong disclaimer is not signed; call `/account/disclaimer` first. |
| `670479`          | Stock trading is not open to your account yet.                 | The account is not on the order whitelist.                                |
| `670213 / 670215` | Stock trading account not found. / Your account is not active. | The broker account does not exist or is not active.                       |
| `670219`          | Account creation is in progress. Please try again later.       | Account opening is in progress; retry later.                              |
| `670438`          | Your account is not authorized for trading.                    | The account has no trading permission.                                    |
| `670439`          | Your account is currently restricted to sell-only.             | The account is restricted to selling only.                                |
| `670105`          | Account not found.                                             | The funding account does not exist.                                       |

### Funds and Fills

| code              | msg                                                                                | Trigger                                                                                                        |
| ----------------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `670405`          | Insufficient balance. Please deposit and try again.                                | Insufficient balance.                                                                                          |
| `670437`          | Insufficient shares available. Please check your holdings.                         | Insufficient holdings when selling.                                                                            |
| `670457`          | Payment amount is far above the required amount. Please retry.                     | The payment amount is far above what is required, usually because the caller got the order of magnitude wrong. |
| `670424`          | Order amount is too small after fees.                                              | The order amount is too small after fees.                                                                      |
| `670207 / 670428` | This stock is currently unavailable for trading. / Trading is currently suspended. | The symbol is suspended or not tradable.                                                                       |
| `670426 / 670427` | Buy / Sell orders are not allowed for this stock.                                  | This direction is forbidden for the symbol.                                                                    |

### Cancel

| code     | msg                                                  | Trigger                                        |
| -------- | ---------------------------------------------------- | ---------------------------------------------- |
| `670444` | Order not found or already filled. Unable to cancel. | The order does not exist or is already filled. |
| `670412` | This order cannot be canceled.                       | The order is in a non-cancelable state.        |
| `670411` | Unable to cancel the order. Please try again later.  | Cancel failed; may be retried.                 |

### System (Retryable)

| code                                | msg                                                                | Trigger                                                                                                                                                                                                               |
| ----------------------------------- | ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `670301`                            | The system is temporarily unavailable. Please try again later.     | Broker-side call failed. When placing an order, the order may still be processing and has not necessarily failed — retry with the same `clientOrderId`, or query Order Detail by `clientOrderId` for the final state. |
| `670430 / 670003 / 670404 / 670406` | Same as above                                                      | System busy, fee-rate lookup failed, etc.; retry later.                                                                                                                                                               |
| `670302`                            | Market price unavailable, please try again later                   | The market price is temporarily unavailable.                                                                                                                                                                          |
| `670464`                            | Order rejected by broker: the order parameters are not acceptable. | Rejected by the broker and retrying will not help; check the parameters.                                                                                                                                              |

### Tokenization (mint / redeem)

| code              | msg                                                     | Trigger                                                                                           |
| ----------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `670710`          | Whole shares only for mint / redeem                     | The quantity has a decimal part.                                                                  |
| `670702`          | Insufficient balance                                    | On mint, not enough shares; on redeem, Spot bStock is below redeem amount plus fee.               |
| `670703 / 670704` | Invalid tokenized asset / does not match the underlying | The asset is not whitelisted or the pair is wrong.                                                |
| `670719`          | Tokenization conversion is not enabled                  | The asset does not have the convert / enable flags on.                                            |
| `670712`          | Transfer failed; bStock refunded in full (fee included) | Redeem failed and was refunded.                                                                   |
| `670430`          | System busy                                             | `status` is still `P`; it recovers automatically in the background. Not a failure — keep polling. |

---

# 错误代码

港股交易接口会返回两类错误码：负数为 SAPI 通用码；`670xxx`
为港股业务码。预检（SAPI）错误优先：签名、时间戳、参数与格式在请求到达股票服务之前就会被校验。

所有业务错误统一返回 HTTP 400，采用标准 SAPI 错误格式——错误码在 `code` 字段，英文文案在 `msg`
字段。程序请按 `code` 判断，不要按 `msg` 匹配：多个 `code` 共用同一句 `msg`（如 _The system is
temporarily unavailable. Please try again later._ 对应 `670003` / `670301` / `670404` / `670406` /
`670430`）。

```javascript
{
  "code": 670418,
  "msg": "Order quantity must be a multiple of the minimum lot size."
}
```

## SAPI 通用错误码

| code     | msg                                                                   | 触发场景                                                                                                                                            |
| -------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `-1102`  | Mandatory parameter 'xxx' was not sent, was empty/null, or malformed. | 参数缺失或格式非法，引号内为具体参数名。例如限价单缺 price / tradingSession、止损单缺 stopPrice、price 超过 2 位有效小数、side / orderType 取值非法 |
| `-1106`  | Parameter 'xxx' sent when not required.                               | 传了不该传的参数：MARKET 传 price、非 LIMIT 传 tradingSession、非止损类型传 stopPrice、MARKET 配 GTC                                                |
| `-1107`  | A parameter's value was beyond range.                                 | market/quote 单次请求的 ticker 数超过 100                                                                                                           |
| `-2013`  | Order does not exist.                                                 | 「订单详情」订单不存在、不属于调用方，或 orderId 与 clientOrderId 交叉不匹配                                                                        |
| `-1015`  | Too many requests.                                                    | 超过限频（见「限频」）                                                                                                                              |
| `-26004` | Symbol [xxx] is not exists                                            | ticker 未上架或拼写错误                                                                                                                             |
| `-99020` | Not a valid whitelisted user id.                                      | 调用方不在白名单内（如 L2 深度快照）                                                                                                                |
| `-3044`  | System busy.                                                          | 下单前取 preview 失败，拿不到冻结额。可稍后重试                                                                                                     |

## 港股业务错误码

### 订单参数与交易规则

| code              | msg                                                                    | 触发场景                             |
| ----------------- | ---------------------------------------------------------------------- | ------------------------------------ |
| `670418`          | Order quantity must be a multiple of the minimum lot size.             | 买入数量不是整手倍数                 |
| `670452`          | Limit price must match the HKEX tick size for its price tier.          | 限价不符合 HKEX 阶梯价位表           |
| `670416 / 670417` | Order quantity is below the minimum. / exceeds the maximum.            | 数量越界                             |
| `670419 / 670420` | Order amount is below the minimum. / exceeds the maximum.              | 金额越界                             |
| `670421 / 670422` | Limit price is above / below the allowed range.                        | 限价超出涨跌幅限制                   |
| `670455`          | Order quantity exceeds the maximum lots allowed per order.             | 超过单笔最大手数                     |
| `670423`          | You have reached the maximum number of open orders.                    | 未完结订单数达上限                   |
| `670453`          | clientOrderId is too long. Please use at most 20 characters.           | clientOrderId 超过 20 字符           |
| `670449`          | Duplicate clientOrderId. Please use a new clientOrderId and try again. | clientOrderId 重复且原单已失败       |
| `670201`          | This quote asset is not supported.                                     | quoteAsset 不在白名单（当前仅 USDC） |

### 市价单与交易时段

| code     | msg                                                                                             | 触发场景                                                                                                                            |
| -------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `670472` | Market orders are not supported yet. Please place a limit order instead.                        | 市价单尚未开放，请改用限价单                                                                                                        |
| `670454` | Market orders are only accepted during continuous trading hours (09:30-12:00, 13:00-16:00 HKT). | 市价单只在两段连续交易时段被接受                                                                                                    |
| `670460` | The exchange does not accept new orders during this auction phase.                              | 竞价时段不接受新订单，竞价结束后重试                                                                                                |
| `670465` | （收市竞价价格带）                                                                              | 在收市竞价时段（16:00–16:10）下限价单，价格超出参考价上下 5 个百分点。⚠️ 这条按下单时所处的市场阶段判定，与 tradingSession 参数无关 |

关于 670465：服务端用的参考价是近似值（交易所的 CAS 参考价取 15:59–16:00 五次快照的中位数，服务端只有单一现价），边界附近两边可能判得不一样，以券商裁决为准。取不到行情价时会降级放行，把裁决交回券商。

### 碎股

港股的碎股规则是最容易踩的一组，整手与碎股在交易所是两个独立市场。

| code     | msg                                                          | 触发场景                               |
| -------- | ------------------------------------------------------------ | -------------------------------------- |
| `670458` | Whole lots and odd lots must be sold as two separate orders. | 卖出数量同时含整手与碎股，必须拆成两单 |
| `670459` | Odd lot orders can only be placed as limit orders.           | 碎股单只能用限价                       |
| `670463` | Odd lot orders only support Day time-in-force.               | 碎股卖单带 GTC，请显式用 DAY           |
| `670473` | Proceeds from this odd-lot sale cannot cover the fees.       | 碎股卖出收益不足以覆盖费用             |

### 止损限价单

| code     | msg                                                          | 触发场景                          |
| -------- | ------------------------------------------------------------ | --------------------------------- |
| `670474` | Limit price must be greater than or equal to the stop price. | BUY 止损：price 低于 stopPrice    |
| `670475` | Limit price must be less than or equal to the stop price.    | SELL 止损：price 高于 stopPrice   |
| `670476` | Stop price must be greater than the last price.              | BUY 止损：stopPrice 不高于最新价  |
| `670477` | Stop price must be less than the last price.                 | SELL 止损：stopPrice 不低于最新价 |

### 账户与资格

| code              | msg                                                            | 触发场景                                        |
| ----------------- | -------------------------------------------------------------- | ----------------------------------------------- |
| `670410`          | Please sign the trading disclaimer before placing an order.    | 未签署港股 disclaimer，先调 /account/disclaimer |
| `670479`          | Stock trading is not open to your account yet.                 | 账户不在下单白名单内                            |
| `670213 / 670215` | Stock trading account not found. / Your account is not active. | 券商账户不存在或未激活                          |
| `670219`          | Account creation is in progress. Please try again later.       | 开户处理中，稍后重试                            |
| `670438`          | Your account is not authorized for trading.                    | 账户无交易权限                                  |
| `670439`          | Your account is currently restricted to sell-only.             | 账户被限制为只可卖出                            |
| `670105`          | Account not found.                                             | 资金账户不存在                                  |

### 资金与成交

| code              | msg                                                                                | 触发场景                                   |
| ----------------- | ---------------------------------------------------------------------------------- | ------------------------------------------ |
| `670405`          | Insufficient balance. Please deposit and try again.                                | 余额不足                                   |
| `670437`          | Insufficient shares available. Please check your holdings.                         | 卖出时持仓不足                             |
| `670457`          | Payment amount is far above the required amount. Please retry.                     | 支付金额远高于所需，通常是调用方算错数量级 |
| `670424`          | Order amount is too small after fees.                                              | 扣费后订单金额过小                         |
| `670207 / 670428` | This stock is currently unavailable for trading. / Trading is currently suspended. | 标的停牌或不可交易                         |
| `670426 / 670427` | Buy / Sell orders are not allowed for this stock.                                  | 该标的单向禁止                             |

### 撤单

| code     | msg                                                  | 触发场景           |
| -------- | ---------------------------------------------------- | ------------------ |
| `670444` | Order not found or already filled. Unable to cancel. | 订单不存在或已成交 |
| `670412` | This order cannot be canceled.                       | 订单处于不可撤状态 |
| `670411` | Unable to cancel the order. Please try again later.  | 撤单失败，可重试   |

### 系统类（可重试）

| code                                | msg                                                                | 触发场景                                                                                                                             |
| ----------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `670301`                            | The system is temporarily unavailable. Please try again later.     | 券商侧调用失败。下单场景下订单可能仍在处理中，不代表失败 —— 用同一个 clientOrderId 重试，或用「订单详情」按 clientOrderId 查最终状态 |
| `670430 / 670003 / 670404 / 670406` | 同上                                                               | 系统繁忙、取费率失败等，可稍后重试                                                                                                   |
| `670302`                            | Market price unavailable, please try again later                   | 暂时取不到市价                                                                                                                       |
| `670464`                            | Order rejected by broker: the order parameters are not acceptable. | 券商拒绝且重试无用，需检查参数                                                                                                       |

### 代币化（mint / redeem）

| code              | msg                                     | 触发场景                                                   |
| ----------------- | --------------------------------------- | ---------------------------------------------------------- |
| `670710`          | 港股只支持整数股 mint / redeem          | 数量含小数                                                 |
| `670702`          | 余额不足                                | mint 时港股不足；redeem 时现货 bStock 小于赎回数量加手续费 |
| `670703 / 670704` | 代币化资产无效 / 与标的不匹配           | 资产不在白名单或配对错误                                   |
| `670719`          | 代币化转换功能未开启                    | 资产未开启 convert / enable 标记                           |
| `670712`          | 转股失败，已全额退回 bStock（含手续费） | redeem 失败已退款                                          |
| `670430`          | 系统繁忙                                | status 仍为 P，后台自动恢复，不是失败，继续轮询            |