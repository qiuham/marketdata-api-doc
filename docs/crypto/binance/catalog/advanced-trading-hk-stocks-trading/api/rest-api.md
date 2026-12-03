---
exchange: binance
source_url: https://developers.binance.com/en/docs/catalog/advanced-trading-hk-stocks-trading/api/rest-api
api_type: REST
updated_at: 2026-12-03 18:57:38.727773
---

# HK Stocks Trading REST API

Schema: https://developers.binance.com/en/docs/catalog/advanced-trading-hk-stocks-trading/api/rest-api/1.0.0/schema.yaml

REST APIs for Binance HK Stocks Trading (HKEX). All endpoints under `/sapi/v1/equity-hk/*`.

Binance 港股交易 REST API（HKEX）。所有接口位于 `/sapi/v1/equity-hk/*`。

版本: 1.0.0

## 服务地址

- `https://api.binance.com`

## 接口列表

- `GET /sapi/v1/equity-hk/market/exchangeInfo` — Exchange Info (MARKET_DATA)
- `GET /sapi/v1/equity-hk/market/tokenized-assets` — Tokenized Assets (MARKET_DATA)
- `GET /sapi/v1/equity-hk/market/quote` — Latest Quote (MARKET_DATA)
- `GET /sapi/v1/equity-hk/fx/rate` — FX Rate (MARKET_DATA)
- `GET /sapi/v1/equity-hk/market/depth` — Depth Snapshot (L2) (MARKET_DATA)
- `POST /sapi/v1/equity-hk/order/place` — Place Order (TRADE)
- `GET /sapi/v1/equity-hk/order/preview` — Order Preview (USER_DATA)
- `GET /sapi/v1/equity-hk/order/max-quantity` — Max Buy Quantity (USER_DATA)
- `POST /sapi/v1/equity-hk/order/cancel` — Cancel Order (TRADE)
- `POST /sapi/v1/equity-hk/order/cancel-all` — Cancel All Orders (TRADE)
- `GET /sapi/v1/equity-hk/order/open-orders` — Current Open Orders (USER_DATA)
- `GET /sapi/v1/equity-hk/order/history` — Order History (USER_DATA)
- `GET /sapi/v1/equity-hk/order/detail` — Order Detail (USER_DATA)
- `GET /sapi/v1/equity-hk/trade/history` — Trade History (USER_DATA)
- `POST /sapi/v1/equity-hk/tokenized/mint` — Mint Tokenized Asset (TRADE)
- `POST /sapi/v1/equity-hk/tokenized/redeem` — Redeem Tokenized Asset (TRADE)
- `GET /sapi/v1/equity-hk/tokenized/convert-status` — Convert Status (USER_DATA)
- `GET /sapi/v1/equity-hk/tokenized/history` — Convert History (USER_DATA)
- `POST /sapi/v1/equity-hk/account/disclaimer` — Sign Disclaimer (USER_DATA)
- `POST /sapi/v1/equity-hk/listenKey` — Create / Renew Listen Key (USER_STREAM)
- `POST /sapi/v1/equity-hk/wss-token` — Issue Market Stream Token (USER_STREAM)

## Exchange Info (MARKET_DATA)（交易规则与 Symbol 列表 (MARKET_DATA)）

`GET /sapi/v1/equity-hk/market/exchangeInfo`

Returns the current trading rules and the list of tradable Hong Kong stock symbols. The response is served from a server-side cache; if the upstream is unavailable, the previous snapshot is returned.

返回当前的交易规则和可交易港股 Symbol 列表。响应由服务端缓存提供，上游不可用时以上一版快照响应。

权重: 1

Operation ID: `exchangeInfo`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| symbol | query | string |  | Filter to a single ticker, e.g. `00700`. Omit to return all listed symbols. An unknown ticker returns `SYMBOL_NOT_EXISTS`.<br>过滤到单只 ticker，如 `00700`。省略时返回全部上架 Symbol。未知 ticker 返回 `SYMBOL_NOT_EXISTS`。<br>例: `00700` |

### 响应 200：Exchange Info / 交易规则与 Symbol 列表响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| timezone | string |  | Always `Asia/Hong_Kong`; no daylight saving time.<br>固定为 `Asia/Hong_Kong`，无夏令时。<br>例: `Asia/Hong_Kong` |
| symbols | object[] |  | Tradable symbols.<br>可交易 Symbol 列表。 |
| symbols[].symbol | string |  | HKEX five-digit zero-padded ticker, e.g. `00700`.<br>HKEX 五位补零 ticker，如 `00700`。<br>例: `00700` |
| symbols[].currency | string |  | Quote currency, always `HKD`. Note that payment and freezing use USDC.<br>计价币种，固定 `HKD`。注意支付与冻结用的是 USDC。<br>例: `HKD` |
| symbols[].securityType | string |  | Security type. Besides common shares, HKEX lists ETFs, warrants and CBBCs, each with different order rules.<br>证券类型。港股除正股外还有 ETF / 窝轮 / 牛熊证，下单规则不同。<br>例: `STOCK` |
| symbols[].tradability | string |  | Allowed directions: `BUY_SELL` / `BUY` / `SELL` / `NONE`.<br>允许的交易方向：`BUY_SELL` / `BUY` / `SELL` / `NONE`。<br>例: `BUY_SELL` |
| symbols[].status | string |  | Trading status.<br>交易状态。<br>例: `TRADING` |
| symbols[].delisted | boolean |  | Whether the symbol has been delisted.<br>是否已下架。<br>例: `False` |
| symbols[].lotSize | string |  | Shares per board lot. Buy quantity must be an integer multiple of it.<br>每手股数。买入数量必须是它的整数倍。<br>例: `100` |
| symbols[].tickSize | string |  | HKEX price-tier tick size, passed through from the upstream as-is. **Not parsed or normalized**: the HKEX tick is a tiered table that varies with price, so treating it as a single value yields prices HKEX will reject.<br>HKEX 价位表档位，按上游原值透传，**不做解析或归一化**。港股的 tick 是随价格分档的阶梯表，按单值理解会算出被 HKEX 拒绝的价格。<br>例: `0.200` |
| symbols[].minQty | string |  | Minimum quantity.<br>最小数量。<br>例: `100` |
| symbols[].maxQty | string |  | Maximum quantity.<br>最大数量。<br>例: `1000000` |
| symbols[].minNotional | string |  | Minimum order notional.<br>订单名义金额下限。<br>例: `1.00` |
| symbols[].maxNotional | string |  | Maximum order notional.<br>订单名义金额上限。<br>例: `10000000.00` |
| symbols[].multiplierUp | string |  | Upper price limit as a multiple of the reference price.<br>价格相对参考价的上限倍数。<br>例: `1.10` |
| symbols[].multiplierDown | string |  | Lower price limit as a multiple of the reference price.<br>价格相对参考价的下限倍数。<br>例: `0.90` |
| symbols[].maxNumOrders | integer |  | Maximum number of open orders a single user may have on this symbol.<br>单用户对该 Symbol 允许的最大未完结订单数。<br>例: `200` |
| symbols[].capabilities | string[] |  | Capability flags supported by this ticker.<br>该 ticker 支持的能力位。 |

## Tokenized Assets (MARKET_DATA)（代币化资产列表 (MARKET_DATA)）

`GET /sapi/v1/equity-hk/market/tokenized-assets`

Returns the Hong Kong tokenized assets that can currently be minted / redeemed.

**Convert availability**: mint / redeem is available only when all three conditions hold:

- `convertEligible == true`
- `convertEnabled == true`
- `multiplierValid != false`

`convertEligible` says whether the asset is eligible; `convertEnabled` says whether conversion is currently switched on. They are split so callers can tell "not supported" from "temporarily paused" and show different messages.

返回当前可铸造 / 赎回的港股代币化资产列表。

**转换可用性判定**：仅当以下三条同时成立时 mint / redeem 才可用：

- `convertEligible == true`
- `convertEnabled == true`
- `multiplierValid != false`

`convertEligible` 表示「是否具备资格」，`convertEnabled` 表示「当前是否开着」。两者拆开是为了让调用方区分不支持与临时暂停，给出不同提示。

权重: 1

Operation ID: `tokenizedAssets`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |

### 响应 200：Tokenized Assets / 代币化资产列表响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| [].assetCode | string |  | Tokenized asset code, e.g. `03968B`.<br>代币化资产代码，如 `03968B`。<br>例: `03968B` |
| [].assetName | string |  | Display name.<br>展示名称。<br>例: `China Merchants Bank Tokenized Stock` |
| [].underlyingEquitySymbol | string |  | Underlying Hong Kong ticker, e.g. `03968`.<br>标的港股 ticker，如 `03968`。<br>例: `03968` |
| [].multiplier | string |  | Conversion multiplier between the underlying and the tokenized asset.<br>标的与代币化资产之间的转换乘数。<br>例: `1` |
| [].multiplierValid | boolean |  | Whether the current multiplier is valid. Missing or `null` is treated as valid.<br>当前乘数是否有效；缺失或 `null` 视为有效。<br>例: `True` |
| [].convertEligible | boolean |  | Whether the asset is eligible for tokenization conversion (static attribute).<br>是否具备代币化转换资格（静态属性）。<br>例: `True` |
| [].convertEnabled | boolean |  | Whether conversion is currently switched on (runtime switch).<br>转换当前是否开启（运行时开关）。<br>例: `True` |

## Latest Quote (MARKET_DATA)（获取最新报价 (MARKET_DATA)）

`GET /sapi/v1/equity-hk/market/quote`

Returns the best bid / best ask for Hong Kong stocks. The response is always an array: a single-ticker request returns an array of length 1. Tickers without a quote are omitted from the result. An unknown ticker is rejected outright rather than silently dropped — otherwise the caller would get an array shorter than requested and could not tell "no quote for this one" from "typo".

返回港股最优买一 / 卖一报价。响应恒为数组，单 ticker 请求返回长度为 1 的数组，不随入参切换返回类型。无报价的 ticker 不出现在结果里。未知 ticker 直接拒绝而非静默丢弃——否则调用方拿到一个短于请求的数组，分不清是「这只没有报价」还是「这只打错了」。

权重: 1

Operation ID: `latestQuote`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| symbol | query | string | 是 | Ticker. Comma-separated for multiple values, up to 100 per request. If any ticker is not listed, the whole request returns `SYMBOL_NOT_EXISTS`.<br>ticker，支持逗号分隔多值，单次最多 100 个。任一 ticker 未上架即整体返回 `SYMBOL_NOT_EXISTS`。<br>例: `00700` |

### 响应 200：Latest Quote / 最新报价响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| [].symbol | string |  | Ticker.<br>ticker。<br>例: `00700` |
| [].bidPrice | string |  | Best bid price (HKD).<br>最优买一价（HKD）。<br>例: `320.40` |
| [].askPrice | string |  | Best ask price (HKD).<br>最优卖一价（HKD）。<br>例: `320.60` |
| [].bidSize | integer |  | Best bid size (shares).<br>最优买一量（股数）。<br>例: `1000` |
| [].askSize | integer |  | Best ask size (shares).<br>最优卖一量（股数）。<br>例: `500` |
| [].quoteTime | integer (int64) |  | Quote time (ms timestamp).<br>报价时间（毫秒时间戳）。<br>例: `1790000000000` |

## FX Rate (MARKET_DATA)（汇率查询 (MARKET_DATA)）

`GET /sapi/v1/equity-hk/fx/rate`

Returns the exchange rate of each quote asset against HKD.

Hong Kong stocks are priced and executed in HKD but paid for and frozen in USDC, so a conversion rate is needed to compare the underlying price with wallet balances. Previously the only way to get the rate was `/order/preview`, which requires a symbol, quantity and price — exactly what the caller does not have yet at this step.

No business parameters. The returned value is global and identical for all users. **The response is always an array**: only USDC/HKD is available at the moment, but more quote assets (e.g. USDT) will be added — pick the entry by `quoteAsset`, never by array index.

**About `fxRate`**

- Source: snapshot of the daily Binance Convert quote (USDC→HKD, 1 unit).
- No spread is added by us. The value is passed through as-is; order freezing, order preview and settlement debit all use the same value.
- It is **not** a mid-market rate: Convert quotes an executable price whose own spread is already included. Being slightly below the market mid is normal and favorable to the user (cost estimates are conservative). Do not benchmark it against an external USD/HKD index.
- It is **not a locked rate**. The rate table has one row per day: when an order is placed and settled on the same day, settlement uses this value; for cross-day settlement the row of the settlement day is used, and the difference is refunded / charged. HK settles T+2, so cross-day is the norm.

For an amount accurate to the cent, use `requiredPaymentQuote` from `/order/preview`. This endpoint gives the rate only, not fees — HKEX statutory fees have steps (stamp duty ceiled per order to whole HKD, CCASS minimum of 2 HKD per trade) that cannot be derived by multiplying a ratio. Settlement conversion also rounds to 8 decimals by cash-flow direction (receive CEILING / pay FLOOR).

返回各计价资产兑 HKD 的汇率。

港股按 HKD 报价成交，按 USDC 支付与冻结，两者之间必须有换算率，才能把标的价格和钱包余额放在一起看。此前拿汇率的唯一途径是 `/order/preview`，而预览必须先有 symbol、数量和价格，恰好是调用方这一步还没有的东西。

无业务参数，返回的是全局值，对所有用户一致。**响应恒为数组**：目前只有 USDC/HKD 一条，但计价资产是会加的（如 USDT）。请按 `quoteAsset` 取自己要的那条，不要依赖数组下标。

**关于 `fxRate`**

- 来源：Binance Convert 每日询价（USDC→HKD，1 单位报价）的快照。
- 我方没有加点差，原值透传，下单冻结 / 下单预览 / 结算扣款取的是同一个值。
- **不是**中间价：Convert 报的是成交价，它自身的点差已含在这个数里。略低于市场中间价是正常的，方向对用户有利（估出来的成本偏保守）。不要拿它去和外部的 USD/HKD 指数价对标。
- **不是锁定汇率**。汇率表按天一行：当天下单、当天结算时，结算用的就是本值；跨日结算则用结算当天那一行，与下单时的快照不同，差额会退还 / 补收给用户。港股 T+2，跨日是常态。

要精确到分的金额，走 `/order/preview` 的 `requiredPaymentQuote`。本接口只给汇率，不给费率——港股的法定费用有「印花税按笔 ceil 到整港元」「CCASS 每笔最低 2 HKD」这类台阶，乘一个比例是算不出来的。结算侧的换算还会按 8 位小数、按资金流向取整（收 CEILING / 付 FLOOR）。

权重: 1

Operation ID: `fxRate`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| recvWindow | query | integer (int64) |  | The value cannot be greater than `60000`.<br>赋值不能大于 `60000`。<br>例: `5000` |
| timestamp | query | integer (int64) | 是 | Timestamp in milliseconds.<br>时间戳（毫秒）。<br>例: `1790000000000` |

### 响应 200：FX Rate / 汇率查询响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| [].currency | string |  | Fiat currency, always `HKD` for Hong Kong stocks.<br>法币币种，港股恒为 `HKD`。<br>例: `HKD` |
| [].quoteAsset | string |  | Quote asset, i.e. the asset actually frozen / debited. Always `USDC` for now.<br>计价资产，即实际被冻结 / 扣款的币种。目前恒为 `USDC`。<br>例: `USDC` |
| [].fxRate | string |  | How many `currency` per 1 `quoteAsset`, i.e. HKD per 1 USDC.<br>1 quoteAsset 兑多少 currency，即 1 USDC 换多少 HKD。<br>例: `7.72682` |

## Depth Snapshot (L2) (MARKET_DATA)（L2 深度快照 (MARKET_DATA)）

`GET /sapi/v1/equity-hk/market/depth`

Returns the 10-level depth snapshot (top 10 bids and asks) of a single Hong Kong stock. **Open to whitelisted market makers only.**

The endpoint is closed to everyone by default. Access is granted per UID: callers that have not been enabled get `-99020`. Contact Binance to request access.

**Purpose**: the WS stream `{symbol}@depth_10@hk` pushes increments only (a full snapshot is re-sent only when the upstream feed refreshes). Clients call this endpoint first to initialize the local order book, then align subsequent increments using `lastUpdateId`.

**Whitelist rules**

- The check uses the `userId` of the signing API key: for a sub-account API key, the sub-account UID must be configured; configuring only the master account has no effect.
- Callers not on the list get `-99020 Not a valid whitelisted user id.`. The whitelist check runs before symbol validation, so outsiders cannot probe whether a ticker exists.
- **Fail closed**: callers that are not enabled, or any call when the access list cannot be read, are rejected — L2 is licensed exchange data, so the failure direction is "no depth", not "open to all".
- Only the UID is checked; no CN-entity gate is applied (unlike the WebSocket L2 rules, see [WebSocket Streams](https://developers.binance.com/en/docs/products/hk-stocks/websocket-streams-general-info)).

When the upstream has no depth yet (e.g. market closed, no data available), the endpoint does not error: it returns empty `bids` / `asks` and a `null` `lastUpdateId`. Retry later; do not conclude the ticker is untradable.

返回单只港股的十档深度快照（前 10 档买卖盘）。**仅对白名单做市商开放。**

本接口默认对所有人关闭。按 UID 开通：未开通的调用方返回 `-99020`。需要开通请联系 Binance。

**用途**：WS `{symbol}@depth_10@hk` 只推增量（上游行情刷新时才补一次全量），客户端先调本接口拿快照初始化本地盘口，再用 `lastUpdateId` 对齐后续增量。

**白名单规则**

- 按签名 API key 对应的 `userId` 比对：用子账号 API key 调用时须配子账号 UID，只配母账号不生效。
- 不在名单内返回 `-99020 Not a valid whitelisted user id.`。白名单先于 symbol 校验，名单外的调用方无法借此探测 ticker 是否存在。
- **失败即拒绝**：未开通的调用方，或名单读取失败时的所有调用，一律被拒绝——L2 是交易所授权数据，失败方向是拿不到深度，而不是全网放开。
- 只校验 UID，不叠加 CN 实体闸（与 WebSocket 的 L2 规则不同，见 [WebSocket 行情与推送](https://developers.binance.com/zh-CN/docs/products/hk-stocks/websocket-streams-general-info)）。

上游暂无深度（如未开市、暂无数据）时不报错，返回空 `bids` / `asks`、`lastUpdateId` 为 `null`。拿到空盘口请稍后重试，不要据此判断 ticker 不可交易。

权重: 1

Operation ID: `depthSnapshot`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| symbol | query | string | 是 | Ticker, e.g. `00700`. Single symbol only. An unlisted ticker returns `SYMBOL_NOT_EXISTS`.<br>ticker，如 `00700`。只支持单个。未上架返回 `SYMBOL_NOT_EXISTS`。<br>例: `00700` |

### 响应 200：Depth Snapshot / L2 深度快照响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| symbol | string |  | Ticker.<br>ticker。<br>例: `00700` |
| lastUpdateId | integer (int64) |  | Update sequence of the snapshot, used to align with WS increments. `null` when the upstream has no depth yet.<br>快照对应的更新序号，用于与 WS 增量对齐。上游暂无深度时为 `null`。<br>例: `1790000000123` |
| bids | string[][] |  | Bids, each level `[price, quantity]` (both strings; price in HKD, quantity in shares), price high to low, up to 10 levels.<br>买盘，每档 `[price, quantity]`（均为字符串，价格 HKD、数量为股数），价格从高到低，最多 10 档。 |
| asks | string[][] |  | Asks, each level `[price, quantity]`, price low to high, up to 10 levels.<br>卖盘，每档 `[price, quantity]`，价格从低到高，最多 10 档。 |

## Place Order (TRADE)（下单 (TRADE)）

`POST /sapi/v1/equity-hk/order/place`

Place a Hong Kong stock order.

**Market orders (`MARKET`) are not open yet** and are rejected with `670472`; use limit orders. Market-order parameters are kept in this page so integrations need no change when it opens.

| orderType | Description | Status |
| --- | --- | --- |
| `LIMIT` | Limit order | Available |
| `STOP_LOSS_LIMIT` | Stop-loss limit order | Available |
| `TAKE_PROFIT_LIMIT` | Take-profit limit order | Available |
| `MARKET` | Market order | Not open (`670472`) |

**Differences from US stocks**

- There is **no `notional` parameter**. HKEX has no fractional shares, and amount-based ordering is not supported for Hong Kong stocks. Every order is placed by `quantity`.
- `clientOrderId` is capped at **20** characters, not 36.
- Parameters that must not be sent are **rejected, not silently ignored**: `price` / `tradingSession` on `MARKET`, `stopPrice` on non-stop types, `tradingSession` on non-`LIMIT` types. `MARKET` and both stop-limit types are fixed to `HK_CTS`.

**Stop-limit prices**: `stopPrice` decides when the order is sent to the market; `price` is the limit it rests at afterwards. Swapping them gives a completely different order. The following relations are validated:

| Side | Constraint | Violation |
| --- | --- | --- |
| `BUY` | `price` ≥ `stopPrice` | `670474` |
| `SELL` | `price` ≤ `stopPrice` | `670475` |
| `BUY` | `stopPrice` must be above the last price | `670476` |
| `SELL` | `stopPrice` must be below the last price | `670477` |

**Idempotency**: `clientOrderId` is the idempotency key. If the call returns `670301` (broker-side call failed), the order may still be processing — do **not** retry with a new `clientOrderId`; retry with the same one, or query Order Detail by `clientOrderId` for the final state.

**Buy-side freeze**: for `BUY`, the server calls `/order/preview` first to get the authoritative fees and freezes USDC accordingly, so `requiredPaymentQuote` from preview equals the actual frozen amount. The cost is one extra upstream round trip versus selling. A payment amount far above what is required is rejected (`670457`), which usually means the caller got the order of magnitude wrong.

Call `/account/disclaimer` first (otherwise `670410`).

Rate limit: 200 requests / min (UID).

下一笔港股订单。

**市价单（`MARKET`）尚未开放**，传入会被拒绝（`670472`），请用限价单。下面保留市价单的参数说明，是为了开放后不用改接入方式。

| orderType | 说明 | 状态 |
| --- | --- | --- |
| `LIMIT` | 限价单 | 可用 |
| `STOP_LOSS_LIMIT` | 止损限价单 | 可用 |
| `TAKE_PROFIT_LIMIT` | 止盈限价单 | 可用 |
| `MARKET` | 市价单 | 未开放（`670472`） |

**与美股的差异**

- 港股**没有 `notional` 入参**。港交所不支持小数股只能整手买，港股不支持按金额下单。所有订单按 `quantity` 下单。
- `clientOrderId` 上限是 **20** 字符，不是美股的 36。
- 不该传的参数会**报错，不会被静默忽略**：`MARKET` 传 `price` / `tradingSession`、非止损类型传 `stopPrice`、非 `LIMIT` 传 `tradingSession`，都直接拒绝。`MARKET` 与两种止损限价固定为 `HK_CTS`。

**止损限价单的两个价格**：`stopPrice` 决定什么时候把单送进市场，`price` 是送进去之后挂的限价。两者传反会得到一张语义完全不同的单。两者的关系有硬校验：

| 方向 | 约束 | 违反时 |
| --- | --- | --- |
| `BUY` | `price` ≥ `stopPrice` | `670474` |
| `SELL` | `price` ≤ `stopPrice` | `670475` |
| `BUY` | `stopPrice` 须高于最新价 | `670476` |
| `SELL` | `stopPrice` 须低于最新价 | `670477` |

**幂等**：`clientOrderId` 是幂等键。下单返回 `670301`（券商侧调用失败）时不代表订单失败，它可能仍在处理中——**不要**换新的 `clientOrderId` 重下，用同一个 `clientOrderId` 重试，或用「订单详情」按 `clientOrderId` 查最终状态。

**买入冻结额**：买入方向下单时，服务端会先调用 `/order/preview` 取得权威费率并据此冻结 USDC，因此 preview 返回的 `requiredPaymentQuote` 与实际冻结额一致。代价是买入下单比卖出多一次上游往返。支付金额远高于所需时会被拒（`670457`），这通常意味着调用方算错了数量级。

请先调用 `/account/disclaimer` 签署（否则返回 `670410`）。

频率限制：200 次 / 分钟（UID）。

权重: 1

Operation ID: `placeOrder`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| symbol | query | string | 是 | HKEX ticker, five digits zero-padded, e.g. `00700`.<br>HKEX ticker，五位补零，如 `00700`。<br>例: `00700` |
| quoteAsset | query | string |  | Payment asset. Defaults to `USDC` (only `USDC` is supported for now).<br>支付资产，默认 `USDC`（当前仅支持 `USDC`）。<br>例: `USDC` |
| side | query | string | 是 | `BUY` / `SELL`.<br>`BUY` / `SELL`。<br>枚举: `BUY`, `SELL`<br>例: `BUY` |
| orderType | query | string | 是 | `LIMIT` / `STOP_LOSS_LIMIT` / `TAKE_PROFIT_LIMIT`. `MARKET` is not open yet and is rejected with `670472`.<br>`LIMIT` / `STOP_LOSS_LIMIT` / `TAKE_PROFIT_LIMIT`。`MARKET` 暂未开放，会被 `670472` 拒绝。<br>枚举: `LIMIT`, `STOP_LOSS_LIMIT`, `TAKE_PROFIT_LIMIT`, `MARKET`<br>例: `LIMIT` |
| price | query | string |  | Limit price (HKD). **Required** for all three limit types; **forbidden** for `MARKET`. At most 2 significant decimals and must match the HKEX tick table.<br>限价（HKD）。三种限价类型**必填**，`MARKET` **禁传**。最多 2 位有效小数，须符合 HKEX 价位表。<br>例: `320.40` |
| stopPrice | query | string |  | Trigger price (HKD). **Required** only for `STOP_LOSS_LIMIT` / `TAKE_PROFIT_LIMIT`; **forbidden** for other types. Same precision as `price`.<br>触发价（HKD）。仅 `STOP_LOSS_LIMIT` / `TAKE_PROFIT_LIMIT` **必填**，其余类型**禁传**。精度同 `price`。<br>例: `320.00` |
| quantity | query | string | 是 | Quantity in shares. Required for every combination and must be an integer. For `BUY` it must be an integer multiple of `lotSize`.<br>数量（股）。所有组合都必填，须为整数。买入必须是 `lotSize` 的整数倍。<br>例: `100` |
| timeInForce | query | string |  | `DAY` (default) / `GTC`. `GTC` is only for whole-lot limit orders: `MARKET` + `GTC` is rejected, and an odd-lot order with `GTC` is rejected with `670463` — use `DAY` explicitly for odd-lot sells.<br>`DAY`（默认）/ `GTC`。`GTC` 仅限整手限价单：`MARKET` + `GTC` 被拒；碎股单带 `GTC` 返回 `670463`，碎股卖单请显式用 `DAY`。<br>枚举: `DAY`, `GTC`<br>例: `DAY` |
| tradingSession | query | string |  | `HK_AUC_CTS` / `HK_CTS`. Only allowed for `LIMIT`; forbidden for all other types. It expresses whether to take part in the pre-opening auction, not which auction: `HK_AUC_CTS` (default) takes part in the 09:00–09:30 opening auction and unfilled quantity rolls into continuous trading; `HK_CTS` skips it and starts matching at 09:30. The closing auction (CAS) is not an option — unfilled quantity of both values flows into it at 16:00.<br>`HK_AUC_CTS` / `HK_CTS`。仅 `LIMIT` 可传，其余类型禁传。它表达的是「要不要参与开市前竞价」，而不是选哪个竞价：`HK_AUC_CTS`（默认）参与 09:00–09:30 开市竞价，未成交部分自动转为持续交易挂单；`HK_CTS` 不参与，09:30 起才开始撮合。收市竞价（CAS）不是选项，两种取值的未成交部分都会在 16:00 自动流入。<br>枚举: `HK_AUC_CTS`, `HK_CTS`<br>例: `HK_CTS` |
| walletType | query | string |  | Payment wallet for `BUY` orders: `CARD` (default) / `MAIN`. `SELL` orders always settle to `CARD`.<br>`BUY` 方向的付款钱包：`CARD`（默认）/ `MAIN`。`SELL` 始终使用 `CARD` 结算。<br>枚举: `CARD`, `MAIN`<br>例: `CARD` |
| tokenize | query | boolean |  | Whether to mint bStock after the fill. Defaults to `false` for Hong Kong stocks (US stocks default to `true`). Only takes effect for `BUY`.<br>是否在成交后铸造 bStock。港股默认 `false`（美股默认 `true`），仅对 `BUY` 生效。<br>例: `False` |
| clientOrderId | query | string |  | Client order id, at most 20 characters, charset `^[a-zA-Z0-9-_]*$`. It is passed through to the broker as the order reference. Too long returns `670453`. Generated by the server when omitted or empty. It is the idempotency key: resubmitting the same id does not create a second order and returns the current state of the existing one.<br>客户端订单 ID，最多 20 字符，字符集 `^[a-zA-Z0-9-_]*$`。它会原样透传给券商作为订单引用。超长返回 `670453`。省略或传空串时服务端生成。它是幂等键：重复提交同一个 ID 不会产生第二笔订单，返回已存在订单的当前状态。<br>例: `def_385fd4eb34c543f` |
| recvWindow | query | integer (int64) |  | The value cannot be greater than `60000`.<br>赋值不能大于 `60000`。<br>例: `5000` |
| timestamp | query | integer (int64) | 是 | Timestamp in milliseconds.<br>时间戳（毫秒）。<br>例: `1790000000000` |

### 响应 200：Place Order / 下单响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| status | string |  | `S` accepted / `P` processing / `F` failed.<br>`S` 已接受 / `P` 处理中 / `F` 失败。<br>例: `S` |
| orderId | string |  | Equity order id.<br>股票订单 ID。<br>例: `a1b2c3d4-5678-90ab-cdef-1234567890ab` |
| clientOrderId | string |  | Echoes the supplied or server-generated client order id.<br>回显请求中或服务端生成的客户端订单 ID。<br>例: `def_385fd4eb34c543f` |

## Order Preview (USER_DATA)（下单预览 (USER_DATA)）

`GET /sapi/v1/equity-hk/order/preview`

Returns the fee breakdown, the required payment, and (for buys) the tokenization estimate of an order.

Hong Kong statutory fees consist of stamp duty, trading levy, AFRC levy, trading fee, CCASS settlement fee and more. Stamp duty is ceiled per order to whole HKD and CCASS has a minimum of 2 HKD per trade, so callers cannot derive them. **Treat this endpoint as a mandatory step before placing an order, not an optional display feature.**

Parameters and combination rules are the same as Place Order — the preview shows what would happen if the order were really placed. Exceptions: checks that need the tick table, market data or broker contract data are not performed here and only happen at placement: whether `price` / `stopPrice` match the HKEX tick table (`670452`), the closing-auction price band (`670465`), the relation between the stop price and the last price (`670476` / `670477`), and the per-order lot cap (`670455`).

For the exchange rate alone, use `GET /sapi/v1/equity-hk/fx/rate`; no order parameters needed.

返回这笔订单的费用拆分、所需支付金额，以及（买入时）代币化的费用预估。

港股的法定费用由印花税、交易征费、财汇局征费、交易费、CCASS 结算费等多项构成，且印花税按笔 ceil 到整港元、CCASS 有每笔最低 2 HKD 下限，调用方无法自行推算。**对接港股请把这个接口当作下单前的必经步骤，而不是可选的展示功能。**

参数与组合规则和下单一致（同样的必填 / 禁传判定），预览的就是「这笔单真下会怎样」。例外：以下几项需要价位表、行情或券商合约数据，预览不校验，只在下单时判定——`price` / `stopPrice` 是否符合 HKEX 价位表（`670452`）、收市竞价价格带（`670465`）、止损触发价与最新价的关系（`670476` / `670477`）、单笔手数上限（`670455`）。

纯查汇率不必调本接口，用 `GET /sapi/v1/equity-hk/fx/rate`，无需凑订单参数。

权重: 1

Operation ID: `orderPreview`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| symbol | query | string | 是 | HKEX ticker, five digits zero-padded, e.g. `00700`.<br>HKEX ticker，五位补零，如 `00700`。<br>例: `00700` |
| quoteAsset | query | string |  | Payment asset. Defaults to `USDC` (only `USDC` is supported for now).<br>支付资产，默认 `USDC`（当前仅支持 `USDC`）。<br>例: `USDC` |
| side | query | string | 是 | `BUY` / `SELL`.<br>`BUY` / `SELL`。<br>枚举: `BUY`, `SELL`<br>例: `BUY` |
| orderType | query | string | 是 | `LIMIT` / `STOP_LOSS_LIMIT` / `TAKE_PROFIT_LIMIT`. `MARKET` is not open yet and is rejected with `670472`.<br>`LIMIT` / `STOP_LOSS_LIMIT` / `TAKE_PROFIT_LIMIT`。`MARKET` 暂未开放，会被 `670472` 拒绝。<br>枚举: `LIMIT`, `STOP_LOSS_LIMIT`, `TAKE_PROFIT_LIMIT`, `MARKET`<br>例: `LIMIT` |
| price | query | string |  | Limit price (HKD). **Required** for all three limit types; **forbidden** for `MARKET`.<br>限价（HKD）。三种限价类型**必填**，`MARKET` **禁传**。<br>例: `320.40` |
| stopPrice | query | string |  | Trigger price (HKD). **Required** only for `STOP_LOSS_LIMIT` / `TAKE_PROFIT_LIMIT`; **forbidden** for other types. Same precision as `price`.<br>触发价（HKD）。仅 `STOP_LOSS_LIMIT` / `TAKE_PROFIT_LIMIT` **必填**，其余类型**禁传**。精度同 `price`。<br>例: `320.00` |
| quantity | query | string | 是 | Quantity in shares. Required for every combination and must be an integer. For `BUY` it must be an integer multiple of `lotSize`; otherwise `670418` is returned.<br>数量（股）。所有组合都必填，须为整数。买入必须是 `lotSize` 的整数倍，否则返回 `670418`。<br>例: `100` |
| timeInForce | query | string |  | `DAY` (default) / `GTC`. `GTC` is only for whole-lot limit orders: `MARKET` + `GTC` is rejected, and an odd-lot order with `GTC` is rejected with `670463` — use `DAY` explicitly for odd-lot sells.<br>`DAY`（默认）/ `GTC`。`GTC` 仅限整手限价单：`MARKET` + `GTC` 被拒；碎股单带 `GTC` 返回 `670463`，碎股卖单请显式用 `DAY`。<br>枚举: `DAY`, `GTC`<br>例: `DAY` |
| tradingSession | query | string |  | `HK_AUC_CTS` / `HK_CTS`. Only allowed for `LIMIT`; forbidden for all other types. It expresses whether to take part in the pre-opening auction, not which auction: `HK_AUC_CTS` (default) takes part in the 09:00–09:30 opening auction and unfilled quantity rolls into continuous trading; `HK_CTS` skips it and starts matching at 09:30. The closing auction (CAS) is not an option — unfilled quantity of both values flows into it at 16:00.<br>`HK_AUC_CTS` / `HK_CTS`。仅 `LIMIT` 可传，其余类型禁传。它表达的是「要不要参与开市前竞价」，而不是选哪个竞价：`HK_AUC_CTS`（默认）参与 09:00–09:30 开市竞价，未成交部分自动转为持续交易挂单；`HK_CTS` 不参与，09:30 起才开始撮合。收市竞价（CAS）不是选项，两种取值的未成交部分都会在 16:00 自动流入。<br>枚举: `HK_AUC_CTS`, `HK_CTS`<br>例: `HK_CTS` |
| recvWindow | query | integer (int64) |  | The value cannot be greater than `60000`.<br>赋值不能大于 `60000`。<br>例: `5000` |
| timestamp | query | integer (int64) | 是 | Timestamp in milliseconds.<br>时间戳（毫秒）。<br>例: `1790000000000` |

### 响应 200：Order Preview / 下单预览响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| currency | string |  | Always `HKD`.<br>固定 `HKD`。<br>例: `HKD` |
| turnover | string |  | Trade amount before fees.<br>成交金额，未计费用。<br>例: `32040.00` |
| commission | string |  | Total commission. `tradingCommissionFiat` / `platformFeeFiat` / `spreadFiat` are its breakdown.<br>佣金合计。`tradingCommissionFiat` / `platformFeeFiat` / `spreadFiat` 是它的拆分项，便于核对佣金构成。<br>例: `16.02` |
| tradingCommissionFiat | string |  | Trading commission part.<br>其中的交易佣金。<br>例: `9.61` |
| platformFeeFiat | string |  | Platform fee part.<br>其中的平台费。<br>例: `6.41` |
| spreadFiat | string |  | Spread part.<br>其中的点差。<br>例: `0.00` |
| statutoryFee | string |  | Total statutory fees.<br>法定费用合计。<br>例: `41.00` |
| statutoryFeeAuthoritative | boolean |  | Whether the statutory fee is authoritative. `false` means a local estimate — use it as a reference, not the final charge.<br>法定费用是否为权威值。`false` 表示本地估算，应作参考而非最终扣费。<br>例: `True` |
| totalFeeFiat | string |  | Total fees.<br>费用合计。<br>例: `57.02` |
| totalCost | string |  | Total buy cost including fees.<br>买入总成本（含费用）。<br>例: `32097.02` |
| netReceiveFiat | string |  | Net proceeds of a sell after fees.<br>卖出净到账（已扣费用）。<br>例: `None` |
| quoteAsset | string |  | Payment asset, only `USDC` for now.<br>支付资产，当前仅 `USDC`。<br>例: `USDC` |
| commissionQuote | string |  | Total commission (USDC).<br>佣金合计（USDC）。<br>例: `2.05` |
| tradingCommissionQuote | string |  | Trading commission (USDC).<br>交易佣金（USDC）。<br>例: `1.23` |
| platformFeeQuote | string |  | Platform fee (USDC).<br>平台费（USDC）。<br>例: `0.82` |
| spreadQuote | string |  | Spread (USDC).<br>点差（USDC）。<br>例: `0.00` |
| totalFeeQuote | string |  | Total fees (USDC).<br>费用合计（USDC）。<br>例: `7.29` |
| requiredPaymentQuote | string |  | Amount to pay / freeze for this order; same source as the amount actually frozen at placement.<br>本单需要支付 / 冻结的金额，与下单时实际冻结额同源。<br>例: `4104.83` |
| netReceiveQuote | string |  | Net proceeds of a sell (USDC).<br>卖出净到账（USDC）。<br>例: `None` |
| fxRate | string |  | HKD → USDC conversion rate. Same source and value as `GET /fx/rate` within the same day.<br>HKD → USDC 换算汇率。同一天内与 `GET /fx/rate` 同源同值。<br>例: `7.7250` |
| feeItems | object[] |  | Itemized fees, passed through in full without aggregation, so each can be reconciled.<br>费用明细，全量透传不做聚合，便于逐项核对。 |
| feeItems[].type | string |  | Fee type.<br>费用类型。<br>例: `STAMP_DUTY` |
| feeItems[].typeDesc | string |  | Fee type description.<br>费用类型描述。<br>例: `印花税` |
| feeItems[].amount | string |  | Amount.<br>金额。<br>例: `33.00` |
| feeItems[].currency | string |  | Currency.<br>币种。<br>例: `HKD` |
| tokenize | object |  | Tokenization estimate. Meaningful for `BUY` only: tells what would be minted and what fee charged if the order were placed with `tokenize=true`.<br>代币化预估。仅买入方向有意义，用于在下单前告诉调用方「如果带 `tokenize=true`，会铸出多少、扣多少费」。 |
| tokenize.eligible | boolean |  | Whether the fill can auto-mint bStock. All five checks must pass: buy side; the symbol has a bStock; the symbol is currently convertible (tokenization enabled and not under multiplier adjustment); in the asset whitelist; compliance passed. Not a real-time promise — the order record at fill time is authoritative.<br>这一单成交后能否自动铸造 bStock。五道校验全过才是 `true`：买入方向；标的有对应 bStock；标的当前可转（已开启代币化且不在乘数调整中）；在资产白名单内；合规校验通过。不是实时承诺——合规状态会变，最终以成交那一刻的下单记录为准。<br>例: `True` |
| tokenize.tokenizedAsset | string |  | Corresponding bStock asset code; `null` when `eligible=false`. Operator-configured and not guaranteed stable: never derive it from the ticker, always use the value returned here.<br>对应的 bStock 资产代码；`eligible=false` 时为 `null`。由运营配置，命名规则不保证稳定——不要从 ticker 推导，一律使用本字段返回的值。<br>例: `HK00700B` |
| tokenize.feeRate | string |  | Mint fee rate applicable to this user (fee-free whitelist included); `null` when `eligible=false`.<br>本用户适用的 mint 费率（已含免手续费白名单）；`eligible=false` 时为 `null`。<br>例: `0.00100000` |
| tokenize.fee | string |  | bStock shares to be charged = `totalDebited` × `feeRate`, 8 decimals HALF_UP.<br>要扣的 bStock 股数 = `totalDebited` × `feeRate`，8 位小数 HALF_UP。<br>例: `0.10000000` |
| tokenize.totalDebited | string |  | Shares taking part in minting.<br>参与铸造的股数。<br>例: `100.00000000` |
| tokenize.netAmount | string |  | bStock actually received = `totalDebited` − `fee`.<br>用户实收 bStock = `totalDebited` − `fee`。<br>例: `99.90000000` |

## Max Buy Quantity (USER_DATA)（最大可买量 (USER_DATA)）

`GET /sapi/v1/equity-hk/order/max-quantity`

Given an amount of available funds, returns the maximum number of shares that can be bought at the given price. `balance` is supplied explicitly by the caller; the server does not read the wallet. The semantics are "the most I can buy with this money", not "the most I can buy with everything in the wallet". `quantity` is already rounded down to whole lots on the server, so it can be used to place an order without triggering an odd-lot rejection.

给定一笔可用资金，在指定价格上最多能买多少股。`balance` 由调用方显式给出，服务端不读取钱包余额。语义是「拿这笔钱最多能买多少」，而非「把钱包里所有钱都压上能买多少」。`quantity` 已在服务端按每手股数向下取整，可直接用于下单而不会触发碎股拒绝。

权重: 1

Operation ID: `maxBuyQuantity`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| symbol | query | string | 是 | HKEX ticker, five digits zero-padded, e.g. `00700`.<br>HKEX ticker，五位补零，如 `00700`。<br>例: `00700` |
| quoteAsset | query | string |  | Defaults to `USDC`.<br>默认 `USDC`。<br>例: `USDC` |
| orderType | query | string | 是 | `LIMIT` / `STOP_LOSS_LIMIT` / `TAKE_PROFIT_LIMIT`. A market order has no price to compute from; `MARKET` returns `670472`.<br>`LIMIT` / `STOP_LOSS_LIMIT` / `TAKE_PROFIT_LIMIT`。市价单没有价格无从推算，传 `MARKET` 返回 `670472`。<br>枚举: `LIMIT`, `STOP_LOSS_LIMIT`, `TAKE_PROFIT_LIMIT`<br>例: `LIMIT` |
| price | query | string | 是 | Reference price (HKD), at most 2 decimals (same rule as placing an order). Whether it matches the tick table is not checked here.<br>参考价（HKD），最多 2 位小数（与下单同一条规则）。是否符合价位表不在此校验。<br>例: `320.40` |
| balance | query | string | 是 | Funds available for this purchase (denominated in the quote asset), must be ≥ 0. `0` returns `quantity=0`.<br>可用于本次买入的资金（quote asset 计价），须 ≥ 0；传 0 返回 `quantity=0`。<br>例: `10000.00` |
| recvWindow | query | integer (int64) |  | The value cannot be greater than `60000`.<br>赋值不能大于 `60000`。<br>例: `5000` |
| timestamp | query | integer (int64) | 是 | Timestamp in milliseconds.<br>时间戳（毫秒）。<br>例: `1790000000000` |

### 响应 200：Max Buy Quantity / 最大可买量响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| symbol | string |  | Ticker.<br>ticker。<br>例: `00700` |
| quoteAsset | string |  | Payment asset used for the calculation.<br>计算所用的支付资产。<br>例: `USDC` |
| orderType | string |  | Order type used for the calculation.<br>计算所用的订单类型。<br>例: `LIMIT` |
| price | string |  | Reference price used (HKD).<br>计算所用的参考价（HKD）。<br>例: `320.40` |
| balance | string |  | Available funds used.<br>计算所用的可用资金。<br>例: `10000.00` |
| quantity | string |  | Maximum buy quantity (shares), rounded down to whole lots.<br>最大可买数量（股），已按每手股数向下取整。<br>例: `200` |
| lotSize | string |  | Shares per board lot of this ticker.<br>该 ticker 的每手股数。<br>例: `100` |

## Cancel Order (TRADE)（撤单 (TRADE)）

`POST /sapi/v1/equity-hk/order/cancel`

Cancel an order. Cancelling an order that does not exist or does not belong to the caller always returns an order-not-found error, so the existence of other users' orders is not leaked.

撤销一笔订单。撤销不存在或不属于调用方的订单，一律返回订单不存在错误，不泄漏他人订单的存在性。

权重: 1

Operation ID: `cancelOrder`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| orderId | query | string | 是 | Equity order id.<br>股票订单 ID。<br>例: `a1b2c3d4-5678-90ab-cdef-1234567890ab` |
| recvWindow | query | integer (int64) |  | The value cannot be greater than `60000`.<br>赋值不能大于 `60000`。<br>例: `5000` |
| timestamp | query | integer (int64) | 是 | Timestamp in milliseconds.<br>时间戳（毫秒）。<br>例: `1790000000000` |

### 响应 200：Cancel Order / 撤单响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| orderId | string |  | Equity order id.<br>股票订单 ID。<br>例: `a1b2c3d4-5678-90ab-cdef-1234567890ab` |
| status | string |  | Acknowledgement code.<br>请求确认码。<br>例: `S` |

## Cancel All Orders (TRADE)（全部撤单 (TRADE)）

`POST /sapi/v1/equity-hk/order/cancel-all`

Cancel all unfinished Hong Kong stock orders of the caller. Idempotent on the server: returns success when there are no open orders. Orders are cancelled one by one and the result is aggregated, so counts rather than a single boolean are returned — on partial failure the caller needs to know how many orders remain to decide whether to retry.

撤销调用方所有未完结的港股订单。服务端幂等：没有挂单时同样返回成功。订单逐单撤销后汇总，因此返回计数而非单一布尔值——部分失败时调用方需要知道还剩多少单没撤掉才能决定是否重试。

权重: 1

Operation ID: `cancelAllOrders`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| recvWindow | query | integer (int64) |  | The value cannot be greater than `60000`.<br>赋值不能大于 `60000`。<br>例: `5000` |
| timestamp | query | integer (int64) | 是 | Timestamp in milliseconds.<br>时间戳（毫秒）。<br>例: `1790000000000` |

### 响应 200：Cancel All Orders / 全部撤单响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| success | boolean |  | `true` when all open orders were accepted for cancellation. Also `true` when there are none.<br>全部挂单都已被接受撤销时为 `true`。无挂单时同样为 `true`。<br>例: `True` |
| total | integer |  | Total open orders processed.<br>本次处理的挂单总数。<br>例: `3` |
| successCount | integer |  | Orders cancelled successfully.<br>成功撤销数。<br>例: `3` |
| failedCount | integer |  | Orders that failed to cancel.<br>撤销失败数。<br>例: `0` |

## Current Open Orders (USER_DATA)（当前挂单 (USER_DATA)）

`GET /sapi/v1/equity-hk/order/open-orders`

Query all unfinished (open) Hong Kong stock orders of the caller. No business parameters — user identity is derived from the signature.

查询调用方所有未完结的港股订单。无业务参数，用户身份由签名派生。

权重: 1

Operation ID: `currentOpenOrders`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| recvWindow | query | integer (int64) |  | The value cannot be greater than `60000`.<br>赋值不能大于 `60000`。<br>例: `5000` |
| timestamp | query | integer (int64) | 是 | Timestamp in milliseconds.<br>时间戳（毫秒）。<br>例: `1790000000000` |

### 响应 200：Current Open Orders / 当前挂单响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| [].orderId | string |  | Order id.<br>订单 ID。<br>例: `a1b2c3d4-5678-90ab-cdef-1234567890ab` |
| [].clientOrderId | string |  | Client order id.<br>客户端订单 ID。<br>例: `web_2c9c92b74f1e4a7c8f3b9e1a2d3c4b5a` |
| [].symbol | string |  | Ticker.<br>ticker。<br>例: `00700` |
| [].quoteAsset | string |  | Payment asset.<br>支付资产。<br>例: `USDC` |
| [].side | string |  | Side.<br>方向。<br>例: `BUY` |
| [].orderType | string |  | Order type.<br>类型。<br>例: `LIMIT` |
| [].limitPrice | string |  | Limit price (HKD); `null` for market orders.<br>限价（HKD），市价单为 `null`。<br>例: `320.40` |
| [].qty | string |  | Ordered quantity (shares).<br>委托数量（股）。<br>例: `100` |
| [].filledQty | string |  | Cumulative filled quantity.<br>累计成交数量。<br>例: `0` |
| [].filledNotional | string |  | Cumulative filled amount (HKD).<br>累计成交金额（HKD）。<br>例: `0` |
| [].totalCost | string |  | Cumulative wallet spend (USDC, fees included).<br>累计钱包支出（USDC，含手续费）。<br>例: `0` |
| [].filledPercent | string |  | Fill progress percentage (0–100).<br>成交进度百分比（0–100）。<br>例: `0` |
| [].status | string |  | Order status, uppercase: `PENDING_NEW` / `NEW` / `PARTIALLY_FILLED` / `PENDING_CANCEL` / `FILLED` / `CANCELED` / `EXPIRED` / `REJECTED` (lowercase on the WS push, see Order Report Push).<br>订单状态，大写：`PENDING_NEW` / `NEW` / `PARTIALLY_FILLED` / `PENDING_CANCEL` / `FILLED` / `CANCELED` / `EXPIRED` / `REJECTED`（WS 推送为小写，见「订单推送」）。<br>例: `NEW` |
| [].session | string |  | Trading session; `null` for market orders.<br>交易时段，市价单为 `null`。<br>例: `HK_CTS` |
| [].createdAt | integer (int64) |  | Creation time (ms).<br>创建时间（毫秒）。<br>例: `1790000000000` |
| [].updatedAt | integer (int64) |  | Update time (ms).<br>更新时间（毫秒）。<br>例: `1790000000000` |

## Order History (USER_DATA)（订单历史 (USER_DATA)）

`GET /sapi/v1/equity-hk/order/history`

Query order history, paginated.

Amounts are dual-denominated: fields without a suffix are HKD (the currency orders are quoted and filled in); `*Quote` fields are USDC (what is actually debited). Looking at only one denomination will not reconcile.

`startTime` must not be greater than `endTime`, otherwise `-1102` is returned. A window longer than 180 days does not error: the start time is truncated to 180 days before `endTime`.

分页查询订单历史。

金额为双口径：无后缀字段是 HKD（挂单与成交的计价币种），`*Quote` 是实际扣款的 USDC。只看一种口径会对不上账。

`startTime` 不能大于 `endTime`，否则返回 `-1102`。窗口超过 180 天时不报错，起始时间按 `endTime` 往前 180 天截断。

权重: 1

Operation ID: `orderHistory`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| symbol | query | string |  | Ticker filter.<br>ticker 过滤。<br>例: `00700` |
| orderType | query | string |  | Order type filter.<br>订单类型过滤。<br>枚举: `LIMIT`, `STOP_LOSS_LIMIT`, `TAKE_PROFIT_LIMIT`, `MARKET`<br>例: `LIMIT` |
| side | query | string |  | `BUY` / `SELL`.<br>`BUY` / `SELL`。<br>枚举: `BUY`, `SELL`<br>例: `BUY` |
| orderStatus | query | string |  | Comma-separated: `FILLED` / `PARTIALLY_FILLED` / `CANCELED` / `EXPIRED` / `REJECTED`.<br>逗号分隔多值：`FILLED` / `PARTIALLY_FILLED` / `CANCELED` / `EXPIRED` / `REJECTED`。<br>例: `FILLED,CANCELED` |
| startTime | query | integer (int64) | 是 | Start time (ms). Must not be greater than `endTime`, otherwise `-1102`. A window over 180 days is truncated to 180 days before `endTime`.<br>开始时间（毫秒），不能大于 `endTime`，否则返回 `-1102`。窗口超过 180 天时起始时间按 `endTime` 往前 180 天截断。<br>例: `1789000000000` |
| endTime | query | integer (int64) | 是 | End time (ms).<br>结束时间（毫秒）。<br>例: `1790000000000` |
| current | query | integer |  | Page number, default `1`.<br>页码，默认 `1`。<br>例: `1` |
| size | query | integer |  | Page size, default `20`, max `100`.<br>每页大小，默认 `20`，最大 `100`。<br>例: `20` |
| recvWindow | query | integer (int64) |  | The value cannot be greater than `60000`.<br>赋值不能大于 `60000`。<br>例: `5000` |
| timestamp | query | integer (int64) | 是 | Timestamp in milliseconds.<br>时间戳（毫秒）。<br>例: `1790000000000` |

### 响应 200：Order History / 订单历史响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| total | integer |  | Total records.<br>总记录数。<br>例: `2` |
| page | integer |  | Page number.<br>页码。<br>例: `1` |
| size | integer |  | Page size.<br>每页大小。<br>例: `20` |
| rows | object[] |  | Records.<br>记录列表。 |
| rows[].orderId | string |  | Order id.<br>订单 ID。<br>例: `a1b2c3d4-5678-90ab-cdef-1234567890ab` |
| rows[].clientOrderId | string |  | Client order id.<br>客户端订单 ID。<br>例: `sapi_385fd4eb34c543f` |
| rows[].symbol | string |  | Ticker.<br>ticker。<br>例: `00700` |
| rows[].quote | string |  | Payment asset.<br>支付资产。<br>例: `USDC` |
| rows[].side | string |  | Side.<br>方向。<br>例: `BUY` |
| rows[].orderType | string |  | Order type.<br>类型。<br>例: `LIMIT` |
| rows[].price | string |  | Limit price (HKD); `null` for market orders.<br>限价（HKD），市价单为 `null`。<br>例: `320.40` |
| rows[].stopPrice | string |  | Trigger price (HKD). Non-null only for stop-loss / take-profit limit orders.<br>触发价（HKD）。仅止损 / 止盈限价单非空。<br>例: `None` |
| rows[].triggered | boolean |  | Whether a stop order has been triggered: `false` = still waiting for the trigger price, not yet in the market; `true` = triggered and resting at `price`. `null` for non-stop orders.<br>止损单是否已触发：`false` 表示还在等触发价、尚未进入市场；`true` 表示已触发并按 `price` 挂单。非止损单为 `null`。<br>例: `None` |
| rows[].qty | string |  | Ordered quantity.<br>委托数量。<br>例: `100` |
| rows[].filledQty | string |  | Cumulative filled quantity.<br>累计成交数量。<br>例: `100` |
| rows[].totalAmount | string |  | Cumulative filled amount (HKD).<br>累计成交金额（HKD）。<br>例: `32040.00` |
| rows[].totalAmountQuote | string |  | Cumulative wallet spend (USDC, fees included).<br>累计钱包支出（USDC，含手续费）。<br>例: `4104.83` |
| rows[].fee | string |  | Cumulative fees (HKD).<br>累计手续费（HKD）。<br>例: `57.02` |
| rows[].feeQuote | string |  | Cumulative fees (USDC).<br>累计手续费（USDC）。<br>例: `7.29` |
| rows[].session | string |  | Trading session; `null` for non-limit orders.<br>交易时段，非限价单为 `null`。<br>例: `HK_CTS` |
| rows[].status | string |  | Order status, uppercase: `PENDING_NEW` / `NEW` / `PARTIALLY_FILLED` / `PENDING_CANCEL` / `FILLED` / `CANCELED` / `EXPIRED` / `REJECTED` (lowercase on the WS push, see Order Report Push).<br>订单状态，大写：`PENDING_NEW` / `NEW` / `PARTIALLY_FILLED` / `PENDING_CANCEL` / `FILLED` / `CANCELED` / `EXPIRED` / `REJECTED`（WS 推送为小写，见「订单推送」）。<br>例: `FILLED` |
| rows[].isOddLot | boolean |  | Whether this is an odd-lot order.<br>是否为碎股单。<br>例: `False` |
| rows[].tokenize | boolean |  | Whether bStock is minted after the fill.<br>成交后是否铸造 bStock。<br>例: `False` |
| rows[].source | string |  | Order source, e.g. `sapi` / `app`.<br>下单来源，如 `sapi` / `app`。<br>例: `sapi` |
| rows[].cancelable | boolean |  | Whether the order can currently be cancelled.<br>当前是否可撤。<br>例: `False` |
| rows[].createdAt | integer (int64) |  | Creation time (ms).<br>创建时间（毫秒）。<br>例: `1790000000000` |
| rows[].updatedAt | integer (int64) |  | Update time (ms).<br>更新时间（毫秒）。<br>例: `1790000120000` |

## Order Detail (USER_DATA)（订单详情 (USER_DATA)）

`GET /sapi/v1/equity-hk/order/detail`

Query a single order with its executions. Provide at least one of `orderId` and `clientOrderId`; sending neither returns a parameter error (`670217`). When both are provided, `orderId` takes precedence and `clientOrderId` is checked against that order; a mismatch is treated as order-not-found (rather than a parameter conflict, which would turn the endpoint into a tool for probing order ownership). Top-level fields are the same as the rows of Order History, plus those listed below.

查询单笔订单及其成交明细。`orderId` 与 `clientOrderId` 二选一，至少提供一个；两者都不传返回参数错误（`670217`）。两者同时提供时以 `orderId` 为准，并校验 `clientOrderId` 是否与该订单一致，不一致按订单不存在处理（而不是返回参数冲突——后者会让这个接口变成探测他人订单归属的工具）。顶层字段与订单历史的 rows 元素同义，额外包含下列字段。

权重: 1

Operation ID: `orderDetail`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| orderId | query | string |  | Equity order id. At least one of `orderId` / `clientOrderId` is required.<br>股票订单 ID。与 `clientOrderId` 至少提供一个。<br>例: `a1b2c3d4-5678-90ab-cdef-1234567890ab` |
| clientOrderId | query | string |  | Client order id. At least one of `orderId` / `clientOrderId` is required.<br>客户端订单 ID。与 `orderId` 至少提供一个。<br>例: `sapi_385fd4eb34c543f` |
| recvWindow | query | integer (int64) |  | The value cannot be greater than `60000`.<br>赋值不能大于 `60000`。<br>例: `5000` |
| timestamp | query | integer (int64) | 是 | Timestamp in milliseconds.<br>时间戳（毫秒）。<br>例: `1790000000000` |

### 响应 200：Order Detail / 订单详情响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| orderId | string |  | Order id.<br>订单 ID。<br>例: `a1b2c3d4-5678-90ab-cdef-1234567890ab` |
| clientOrderId | string |  | Client order id.<br>客户端订单 ID。<br>例: `sapi_385fd4eb34c543f` |
| symbol | string |  | Ticker.<br>ticker。<br>例: `00700` |
| quote | string |  | Payment asset.<br>支付资产。<br>例: `USDC` |
| side | string |  | Side.<br>方向。<br>例: `BUY` |
| orderType | string |  | Order type.<br>类型。<br>例: `LIMIT` |
| stopPrice | string |  | Trigger price (HKD). Non-null only for stop-loss / take-profit limit orders.<br>触发价（HKD）。仅止损 / 止盈限价单非空。<br>例: `None` |
| triggered | boolean |  | Whether a stop order has been triggered: `false` = still waiting for the trigger price, not yet in the market; `true` = triggered and resting at `price`. `null` for non-stop orders.<br>止损单是否已触发：`false` 表示还在等触发价、尚未进入市场；`true` 表示已触发并按 `price` 挂单。非止损单为 `null`。<br>例: `None` |
| qty | string |  | Ordered quantity.<br>委托数量。<br>例: `100` |
| filledQty | string |  | Cumulative filled quantity.<br>累计成交数量。<br>例: `100` |
| totalAmount | string |  | Cumulative filled amount (HKD).<br>累计成交金额（HKD）。<br>例: `32040.00` |
| totalAmountQuote | string |  | Cumulative wallet spend (USDC, fees included).<br>累计钱包支出（USDC，含手续费）。<br>例: `4104.83` |
| fee | string |  | Cumulative fees (HKD).<br>累计手续费（HKD）。<br>例: `57.02` |
| feeQuote | string |  | Cumulative fees (USDC).<br>累计手续费（USDC）。<br>例: `7.29` |
| session | string |  | Trading session; `null` for non-limit orders.<br>交易时段，非限价单为 `null`。<br>例: `HK_CTS` |
| status | string |  | Order status.<br>订单状态。<br>例: `FILLED` |
| isOddLot | boolean |  | Whether this is an odd-lot order.<br>是否为碎股单。<br>例: `False` |
| tokenize | boolean |  | Whether bStock is minted after the fill.<br>成交后是否铸造 bStock。<br>例: `False` |
| source | string |  | Order source, e.g. `sapi` / `app`.<br>下单来源，如 `sapi` / `app`。<br>例: `sapi` |
| cancelable | boolean |  | Whether the order can currently be cancelled.<br>当前是否可撤。<br>例: `False` |
| createdAt | integer (int64) |  | Creation time (ms).<br>创建时间（毫秒）。<br>例: `1790000000000` |
| updatedAt | integer (int64) |  | Update time (ms).<br>更新时间（毫秒）。<br>例: `1790000120000` |
| symbolName | string |  | Security name.<br>证券名称。<br>例: `TENCENT` |
| limitPrice | string |  | Limit price (HKD); `null` for market orders.<br>限价（HKD），市价单为 `null`。<br>例: `320.40` |
| filledAvgPrice | string |  | Average fill price (HKD).<br>平均成交价（HKD）。<br>例: `320.38` |
| filledPercent | string |  | Fill progress percentage (0–100).<br>成交进度百分比（0–100）。<br>例: `100` |
| timeInForce | string |  | `DAY` / `GTC`.<br>`DAY` / `GTC`。<br>例: `DAY` |
| tradeValue | string |  | Filled amount (HKD) before fees.<br>成交金额（HKD），未扣费。<br>例: `32038.00` |
| commission | string |  | Broker commission (HKD).<br>券商佣金（HKD）。<br>例: `16.02` |
| platformFee | string |  | Platform fee (HKD).<br>平台费（HKD）。<br>例: `0.00` |
| fillFxRate | string |  | HKD → USDC rate used to book the whole order.<br>整单落账使用的 HKD → USDC 汇率。<br>例: `7.8200` |
| filledAt | integer (int64) |  | Fill time (ms).<br>成交时间（毫秒）。<br>例: `1790000115000` |
| canceledAt | integer (int64) |  | Cancel time (ms).<br>撤销时间（毫秒）。<br>例: `None` |
| expiredAt | integer (int64) |  | Expiry time (ms).<br>过期时间（毫秒）。<br>例: `None` |
| settlementDate | integer (int64) |  | T+2 settlement date.<br>T+2 交收日。<br>例: `1790200000000` |
| trades | object[] |  | Per-execution details.<br>逐笔成交明细。 |
| trades[].executionId | string |  | Execution id.<br>成交 ID。<br>例: `exec-20261023-0001` |
| trades[].executionAt | integer (int64) |  | Execution time (ms).<br>成交时间（毫秒）。<br>例: `1790000115000` |
| trades[].price | string |  | Execution price (HKD).<br>成交价（HKD）。<br>例: `320.38` |
| trades[].qty | string |  | Executed quantity.<br>成交数量。<br>例: `100` |
| trades[].fee | string |  | Fee (HKD).<br>手续费（HKD）。<br>例: `57.02` |
| trades[].fillFxRate | string |  | Rate when this execution was booked.<br>该笔成交落账时的汇率。<br>例: `7.8200` |

## Trade History (USER_DATA)（成交历史 (USER_DATA)）

`GET /sapi/v1/equity-hk/trade/history`

Query execution history, paginated. Results filtered by `orderId` are identical to `trades` of that order's `/order/detail`. `startTime` must not be greater than `endTime`, otherwise `-1102`.

分页查询成交历史。按 `orderId` 过滤的结果与该订单 `/order/detail` 的 `trades` 一致。`startTime` 不能大于 `endTime`，否则返回 `-1102`。

权重: 1

Operation ID: `tradeHistory`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| symbol | query | string |  | Ticker filter.<br>ticker 过滤。<br>例: `00700` |
| side | query | string |  | `BUY` / `SELL`.<br>`BUY` / `SELL`。<br>枚举: `BUY`, `SELL`<br>例: `BUY` |
| orderId | query | string |  | Only return executions of this order.<br>仅返回指定订单的成交记录。<br>例: `a1b2c3d4-5678-90ab-cdef-1234567890ab` |
| startTime | query | integer (int64) | 是 | Start time (ms). Must not be greater than `endTime`, otherwise `-1102`.<br>开始时间（毫秒），不能大于 `endTime`，否则返回 `-1102`。<br>例: `1789000000000` |
| endTime | query | integer (int64) | 是 | End time (ms).<br>结束时间（毫秒）。<br>例: `1790000000000` |
| current | query | integer |  | Page number, default `1`.<br>页码，默认 `1`。<br>例: `1` |
| size | query | integer |  | Page size, default `20`, max `100`.<br>每页大小，默认 `20`，最大 `100`。<br>例: `20` |
| recvWindow | query | integer (int64) |  | The value cannot be greater than `60000`.<br>赋值不能大于 `60000`。<br>例: `5000` |
| timestamp | query | integer (int64) | 是 | Timestamp in milliseconds.<br>时间戳（毫秒）。<br>例: `1790000000000` |

### 响应 200：Trade History / 成交历史响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| total | integer |  | Total records.<br>总记录数。<br>例: `2` |
| page | integer |  | Page number.<br>页码。<br>例: `1` |
| size | integer |  | Page size.<br>每页大小。<br>例: `20` |
| rows | object[] |  | Records.<br>记录列表。 |
| rows[].executionId | string |  | Execution id.<br>成交 ID。<br>例: `exec-20261007-0001` |
| rows[].orderId | string |  | Order id.<br>订单 ID。<br>例: `a1b2c3d4-5678-90ab-cdef-1234567890ab` |
| rows[].clientOrderId | string |  | Client order id.<br>客户端订单 ID。<br>例: `web_2c9c92b74f1e4a7c8f3b9e1a2d3c4b5a` |
| rows[].symbol | string |  | Ticker.<br>ticker。<br>例: `00700` |
| rows[].quote | string |  | Payment asset.<br>支付资产。<br>例: `USDC` |
| rows[].side | string |  | Side.<br>方向。<br>例: `BUY` |
| rows[].orderType | string |  | Order type.<br>类型。<br>例: `LIMIT` |
| rows[].price | string |  | Execution price (HKD).<br>成交价（HKD）。<br>例: `320.38` |
| rows[].qty | string |  | Executed quantity.<br>成交数量。<br>例: `100` |
| rows[].fee | string |  | Fee (HKD).<br>手续费（HKD）。<br>例: `57.02` |
| rows[].total | string |  | Executed amount (HKD).<br>成交金额（HKD）。<br>例: `32038.00` |
| rows[].fillFxRate | string |  | HKD → USDC rate when this execution was booked.<br>该笔成交落账时的 HKD → USDC 汇率。<br>例: `7.8200` |
| rows[].executionAt | integer (int64) |  | Execution time (ms).<br>成交时间（毫秒）。<br>例: `1790000115000` |
| rows[].updatedAt | integer (int64) |  | Update time (ms).<br>更新时间（毫秒）。<br>例: `1790000115200` |
| rows[].settlementDate | integer (int64) |  | T+2 settlement date.<br>T+2 交收日。<br>例: `1790200000000` |

## Mint Tokenized Asset (TRADE)（铸造代币化资产 (TRADE)）

`POST /sapi/v1/equity-hk/tokenized/mint`

Converts Hong Kong shares the user holds 1:1 into bStock, credited to the Spot wallet.

Asynchronous: the request returns `status=P`; poll Convert Status for the final result. **Hong Kong stocks support whole shares only** — a quantity with a decimal part is rejected.

Rate limit: 50 requests / min (UID).

把用户持有的港股按 1:1 转成 bStock 并上账现货钱包。

异步：受理返回 `status=P`，最终结果通过转换状态查询轮询。**港股只支持整数股**，数量含小数会被直接拒绝。

频率限制：50 次 / 分钟（UID）。

权重: 1

Operation ID: `mintTokenizedAsset`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| underlyingAsset | query | string | 是 | Underlying Hong Kong ticker, e.g. `03968`.<br>标的港股 ticker，如 `03968`。<br>例: `03968` |
| underlyingAssetAmount | query | string | 是 | Shares to mint. Must be > 0 and an integer.<br>铸造股数，必须 > 0 且为整数。<br>例: `100` |
| clientOrderId | query | string |  | Idempotency key, format `^[a-zA-Z0-9-_]{20,36}$`. Generated by the server when omitted or empty.<br>幂等键，格式 `^[a-zA-Z0-9-_]{20,36}$`；省略或传空串时服务端生成。<br>例: `mint_2c9c92b74f1e4a7c8f3b9e1a2d3c4b5a` |
| recvWindow | query | integer (int64) |  | The value cannot be greater than `60000`.<br>赋值不能大于 `60000`。<br>例: `5000` |
| timestamp | query | integer (int64) | 是 | Timestamp in milliseconds.<br>时间戳（毫秒）。<br>例: `1790000000000` |

### 响应 200：Mint Tokenized Asset / 铸造代币化资产响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| tranId | integer (int64) |  | Internal transaction id, usable for status queries.<br>内部流水号，可用于状态查询。<br>例: `1230000000001` |
| clientOrderId | string |  | Echoes the client transaction id; also usable for status queries.<br>回显的客户端流水号，同样可用于状态查询。<br>例: `mint_2c9c92b74f1e4a7c8f3b9e1a2d3c4b5a` |
| status | string |  | `P` processing / `S` success / `F` failed.<br>`P` 处理中 / `S` 成功 / `F` 失败。<br>例: `P` |
| externalId | string |  | Broker-side idempotency key of the share transfer.<br>券商侧转股的幂等键。<br>例: `binance_0123456789abcdef0123456` |
| fee | string |  | Fee, denominated in the tokenized asset.<br>手续费，以代币化资产计价。<br>例: `0.00000000` |
| netAmount | string |  | Tokenized asset received = minted amount − fee.<br>用户实收代币化资产 = 铸造数量 − 手续费。<br>例: `100.00000000` |
| totalAmount | string |  | Always `null` for MINT.<br>MINT 恒为 `null`。<br>例: `None` |

## Redeem Tokenized Asset (TRADE)（赎回代币化资产 (TRADE)）

`POST /sapi/v1/equity-hk/tokenized/redeem`

Redeems bStock from the Spot wallet back into Hong Kong shares credited to the funding wallet.

Asynchronous: the request returns `status=P`; poll Convert Status for the final result. Whole shares only.

**The fee is charged on top.** `tokenizedAssetAmount` is the number of shares you receive; the Spot wallet is debited `tokenizedAssetAmount + fee`. Example: redeeming 100 shares of `03968B` at a 0.1% rate gives `fee = 0.1`, `totalAmount = 100.1`, and 100 shares arrive. The Spot available balance must be ≥ `tokenizedAssetAmount + fee`, otherwise a balance-insufficient error is returned.

If the broker rejects the transfer or it fails, the debited bStock (fee included) is refunded in full to the Spot wallet and `status=F`.

Rate limit: 50 requests / min (UID).

把现货钱包的 bStock 赎回成港股，到账资金钱包。

异步：受理返回 `status=P`，最终结果通过转换状态查询轮询。只支持整数股。

**赎回的手续费是另收的。** `tokenizedAssetAmount` 即到账股数，现货实扣 = `tokenizedAssetAmount + fee`。例如赎回 100 股 `03968B`、费率 0.1%：`fee = 0.1`，`totalAmount = 100.1`，到账港股 100 股。现货可用余额须 ≥ `tokenizedAssetAmount + fee`，否则返回余额不足。

转股失败会全额退款：券商拒绝或转股失败时，已扣的 bStock（含手续费）全额退回现货钱包，`status=F`。

频率限制：50 次 / 分钟（UID）。

权重: 1

Operation ID: `redeemTokenizedAsset`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| tokenizedAsset | query | string | 是 | Tokenized asset code, e.g. `03968B`.<br>代币化资产代码，如 `03968B`。<br>例: `03968B` |
| tokenizedAssetAmount | query | string | 是 | Redeem quantity (= shares received), excluding the fee. Must be > 0 and an integer.<br>赎回数量（= 到账股数），不含手续费，必须 > 0 且为整数。<br>例: `100` |
| clientOrderId | query | string |  | Idempotency key, same format as mint.<br>幂等键，格式同 mint。<br>例: `rdm_2c9c92b74f1e4a7c8f3b9e1a2d3c4b5a` |
| recvWindow | query | integer (int64) |  | The value cannot be greater than `60000`.<br>赋值不能大于 `60000`。<br>例: `5000` |
| timestamp | query | integer (int64) | 是 | Timestamp in milliseconds.<br>时间戳（毫秒）。<br>例: `1790000000000` |

### 响应 200：Redeem Tokenized Asset / 赎回代币化资产响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| tranId | integer (int64) |  | Internal transaction id.<br>内部流水号。<br>例: `1230000000002` |
| clientOrderId | string |  | Echoes the client transaction id.<br>回显的客户端流水号。<br>例: `rdm_2c9c92b74f1e4a7c8f3b9e1a2d3c4b5a` |
| status | string |  | `P` / `S` / `F`.<br>`P` / `S` / `F`。<br>例: `P` |
| externalId | string |  | Broker-side idempotency key of the share transfer.<br>券商侧转股的幂等键。<br>例: `binance_r_0123456789abcdef01234` |
| fee | string |  | Fee, denominated in the tokenized asset, charged on top.<br>手续费，以代币化资产计价，另收。<br>例: `0.10000000` |
| netAmount | string |  | Always `null` for REDEEM.<br>REDEEM 恒为 `null`。<br>例: `None` |
| totalAmount | string |  | Actual Spot debit = redeem amount + fee.<br>现货钱包实际扣款 = 赎回数量 + 手续费。<br>例: `100.10000000` |

## Convert Status (USER_DATA)（转换状态查询 (USER_DATA)）

`GET /sapi/v1/equity-hk/tokenized/convert-status`

Query the status of a mint / redeem.

Provide exactly one of `clientOrderId` and `tranId`. Sending neither or both returns a parameter error — when both are sent the server cannot tell which one wins, and rejecting is clearer than silently ignoring one.

**Status**

| Status | Meaning | Final |
| --- | --- | --- |
| `P` | Processing (accepted, waiting for broker transfer / ledger booking) | No |
| `S` | Success. MINT: shares transferred out and bStock credited to Spot. REDEEM: bStock debited and shares credited to the funding wallet | Yes |
| `F` | Failed. MINT: funds untouched. REDEEM: nothing debited, or fully refunded (fee included) after a failed transfer | Yes |

`P` can last a long time (e.g. when the broker transfer goes to manual handling). Rely on the final `S` / `F`; do not set a short timeout for `P` and retry — retries are protected by `clientOrderId` idempotency but unnecessary.

查询一笔 mint / redeem 的状态。

`clientOrderId` 与 `tranId` 恰好提供一个。两个 ID 都不传或都传都会返回参数错误——都传时服务端无法判断以哪个为准，直接拒绝比默默忽略其中一个清楚。

**状态说明**

| 状态 | 含义 | 是否终态 |
| --- | --- | --- |
| `P` | 处理中（已受理，等待券商转股 / 账本入账） | 否 |
| `S` | 成功。MINT：港股已转出，bStock 已上账现货；REDEEM：bStock 已扣，港股已到账资金钱包 | 是 |
| `F` | 失败。MINT：资金未动；REDEEM：未扣款，或转股失败后已全额退回（含手续费） | 是 |

`P` 可能持续较久（券商转股进入人工处理时），请以最终 `S` / `F` 为准，不要为 `P` 设置过短的超时并重试——重试受 `clientOrderId` 幂等保护，但没有必要。

权重: 1

Operation ID: `convertStatus`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| clientOrderId | query | string |  | Client transaction id given at initiation. Exactly one of this and `tranId`.<br>发起时的客户端流水号。与 `tranId` 恰好提供一个。<br>例: `mint_2c9c92b74f1e4a7c8f3b9e1a2d3c4b5a` |
| tranId | query | integer (int64) |  | Internal transaction id returned at initiation. Exactly one of this and `clientOrderId`.<br>发起时返回的内部流水号。与 `clientOrderId` 恰好提供一个。<br>例: `1230000000001` |
| convertType | query | string | 是 | `MINT` / `REDEEM`; must match the actual type of the transaction.<br>`MINT` / `REDEEM`，须与流水实际类型一致。<br>枚举: `MINT`, `REDEEM`<br>例: `MINT` |
| recvWindow | query | integer (int64) |  | The value cannot be greater than `60000`.<br>赋值不能大于 `60000`。<br>例: `5000` |
| timestamp | query | integer (int64) | 是 | Timestamp in milliseconds.<br>时间戳（毫秒）。<br>例: `1790000000000` |

### 响应 200：Convert Status / 转换状态查询响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| tranId | integer (int64) |  | Internal transaction id.<br>内部流水号。<br>例: `1230000000001` |
| clientOrderId | string |  | Client transaction id.<br>客户端流水号。<br>例: `mint_2c9c92b74f1e4a7c8f3b9e1a2d3c4b5a` |
| convertType | string |  | `MINT` / `REDEEM`.<br>`MINT` / `REDEEM`。<br>例: `MINT` |
| status | string |  | Overall status: `P` / `S` / `F`.<br>总态：`P` / `S` / `F`。<br>例: `S` |
| underlyingSymbol | string |  | Underlying Hong Kong ticker.<br>标的港股 ticker。<br>例: `03968` |
| tokenizedAsset | string |  | Tokenized asset code.<br>代币化资产代码。<br>例: `03968B` |
| underlyingAssetAmount | string |  | Share quantity: deducted for MINT, received for REDEEM.<br>港股数量：MINT 为扣减量，REDEEM 为到账量。<br>例: `100.00000000` |
| tokenizedAssetAmount | string |  | Tokenized asset quantity, excluding the fee.<br>代币化资产数量，不含手续费。<br>例: `100.00000000` |
| fee | string |  | Fee.<br>手续费。<br>例: `0.00000000` |
| netAmount | string |  | MINT: received = quantity − fee; REDEEM: actual redeemed quantity.<br>MINT：实收 = 数量 − 手续费；REDEEM：实际赎回数量。<br>例: `100.00000000` |
| totalAmount | string |  | REDEEM only: actual Spot debit = redeem amount + fee; `null` for MINT.<br>REDEEM 专有：现货实扣 = 赎回数量 + 手续费；MINT 为 `null`。<br>例: `None` |

## Convert History (USER_DATA)（转换历史 (USER_DATA)）

`GET /sapi/v1/equity-hk/tokenized/history`

Query conversion history, cursor-paginated by `id` in descending order (newest first).

A window longer than 180 days does not error: the start time is truncated to `endTime − 180 days`. The data is synced asynchronously from the transaction ledger and lags real-time status by seconds; use Convert Status for real-time state.

按 `id` 倒序（新 → 旧）游标分页查询转换历史。

时间窗口超过 180 天时不报错，起始时间会被自动截断为 `endTime − 180 天`。本接口的数据由流水异步同步而来，与实时状态存在秒级延迟；需要实时状态请用转换状态查询。

权重: 1

Operation ID: `convertHistory`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| startTime | query | integer (int64) |  | Start time (ms). Defaults to the last 180 days.<br>开始时间（毫秒）。不传默认近 180 天。<br>例: `1789000000000` |
| endTime | query | integer (int64) |  | End time (ms). Defaults to now.<br>结束时间（毫秒）。不传 = 当前时间。<br>例: `1790000000000` |
| fromId | query | integer (int64) |  | `nextLastId` of the previous page; omit for the first page.<br>上一页响应的 `nextLastId`，首页不传。<br>例: `7382910000000000000` |
| limit | query | integer |  | Rows per page, default `20`, max `100`.<br>每页条数，默认 `20`，最大 `100`。<br>例: `20` |
| symbol | query | string |  | Underlying filter. Accepts a ticker (`03968`) or a tokenized asset code (`03968B`).<br>标的过滤。接受 ticker（`03968`）或代币化资产代码（`03968B`）。<br>例: `03968` |
| recvWindow | query | integer (int64) |  | The value cannot be greater than `60000`.<br>赋值不能大于 `60000`。<br>例: `5000` |
| timestamp | query | integer (int64) | 是 | Timestamp in milliseconds.<br>时间戳（毫秒）。<br>例: `1790000000000` |

### 响应 200：Convert History / 转换历史响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| rows | object[] |  | Records, in descending `id` order.<br>记录列表，按 `id` 倒序。 |
| rows[].id | integer (int64) |  | Record id, used as `fromId` for cursor paging.<br>记录 ID，用作游标翻页的 `fromId`。<br>例: `7382910000000000000` |
| rows[].tranId | integer (int64) |  | Internal transaction id.<br>内部流水号。<br>例: `1230000000001` |
| rows[].underlyingSymbol | string |  | Underlying Hong Kong ticker.<br>标的港股 ticker。<br>例: `03968` |
| rows[].underlyingAssetAmount | string |  | Share quantity.<br>港股数量。<br>例: `100.00000000` |
| rows[].tokenizedAsset | string |  | Tokenized asset code.<br>代币化资产代码。<br>例: `03968B` |
| rows[].tokenizedAssetAmount | string |  | Tokenized asset quantity, excluding the fee.<br>代币化资产数量，不含手续费。<br>例: `100.00000000` |
| rows[].fee | string |  | Fee.<br>手续费。<br>例: `0.00000000` |
| rows[].netAmount | string |  | MINT: received = quantity − fee; REDEEM: actual redeemed quantity.<br>MINT：实收 = 数量 − 手续费；REDEEM：实际赎回数量。<br>例: `100.00000000` |
| rows[].externalId | string |  | Broker-side idempotency key of the share transfer.<br>券商侧转股的幂等键。<br>例: `binance_0123456789abcdef0123456` |
| rows[].convertType | string |  | `MINT` / `REDEEM`.<br>`MINT` / `REDEEM`。<br>例: `MINT` |
| rows[].status | string |  | `P` / `S` / `F`.<br>`P` / `S` / `F`。<br>例: `S` |
| rows[].createdAt | integer (int64) |  | Creation time (ms).<br>创建时间（毫秒）。<br>例: `1790000000000` |
| rows[].updatedAt | integer (int64) |  | Update time (ms).<br>更新时间（毫秒）。<br>例: `1790000060000` |
| hasMore | boolean |  | Whether there is a next page.<br>是否还有下一页。<br>例: `True` |
| nextLastId | integer (int64) |  | `fromId` for the next page; `null` when there is none.<br>下一页的 `fromId`；无下一页时为 `null`。<br>例: `7382910000000000000` |

## Sign Disclaimer (USER_DATA)（签署 Disclaimer (USER_DATA)）

`POST /sapi/v1/equity-hk/account/disclaimer`

Sign the Hong Kong stock trading disclaimer.

This is not a formality: **signing triggers the opening of the user's Hong Kong stock account on the broker side, and is a prerequisite for placing orders** (`670410` otherwise). Idempotent: repeated calls just set the flag again and do not open another account.

The Hong Kong and US disclaimers are **not interchangeable**. The Hong Kong terms differ (currency / FX risk, T+2 settlement, and the board-lot / odd-lot sections), and they are tracked separately — a user who has signed the US disclaimer must still sign the Hong Kong one before trading Hong Kong stocks.

No business parameters; user identity is derived from the signature.

签署港股交易 disclaimer。

这不是走形式的「同意条款」：**签署会触发在券商侧为该用户开立港股账户，是下单的前置条件**（否则返回 `670410`）。幂等：重复调用只是再次置为已签署，不会重复开户。

**港股与美股的 disclaimer 不可互替。** 两地条款内容不同（港股多了币种汇率风险、T+2 交收、每手与碎股三段），两者分别记录——已签署美股 disclaimer 的用户仍需单独签署港股的才能交易港股。

无业务参数，用户身份由签名派生。

权重: 1

Operation ID: `signDisclaimer`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| recvWindow | query | integer (int64) |  | The value cannot be greater than `60000`.<br>赋值不能大于 `60000`。<br>例: `5000` |
| timestamp | query | integer (int64) | 是 | Timestamp in milliseconds.<br>时间戳（毫秒）。<br>例: `1790000000000` |

### 响应 200：Sign Disclaimer / 签署 Disclaimer 响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| success | boolean |  | `true` means the disclaimer was signed.<br>`true` 表示签署成功。<br>例: `True` |

## Create / Renew Listen Key (USER_STREAM)（创建 / 续期 Listen Key (USER_STREAM)）

`POST /sapi/v1/equity-hk/listenKey`

Create or renew the user data stream `listenKey`. Creation and renewal share one endpoint: repeated calls within the validity period return the same key and extend it. TTL 1 hour.

**A user has exactly one global `listenKey`, shared by all three markets (US stocks / US options / Hong Kong stocks).** Calling this endpoint returns the same value as the US `POST /sapi/v1/equity/listenKey`; no second key is created. New integrations are advised to use the US path to reduce cognitive load — this endpoint exists so Hong Kong callers need not look across documents.

See [WebSocket Streams](https://developers.binance.com/en/docs/products/hk-stocks/websocket-streams-general-info) for how to subscribe to order reports with it.

创建或续期用户数据流 `listenKey`。创建与续期共用同一端点：有效期内重复调用返回同一个 key 并延长有效期，TTL 1 小时。

**一个用户全局只有一把 `listenKey`，三个市场（美股现货 / 美股期权 / 港股）共用。** 调本端点与调美股的 `POST /sapi/v1/equity/listenKey` 拿到的是同一个值，不会产生两把 key。新接入建议统一走美股路径，少一层认知负担；本端点保留是为了港股调用方不必跨文档查接口。

用它订阅订单推送的方式见 [WebSocket 行情与推送](https://developers.binance.com/zh-CN/docs/products/hk-stocks/websocket-streams-general-info)。

权重: 1

Operation ID: `createRenewListenKey`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| recvWindow | query | integer (int64) |  | The value cannot be greater than `60000`.<br>赋值不能大于 `60000`。<br>例: `5000` |
| timestamp | query | integer (int64) | 是 | Timestamp in milliseconds.<br>时间戳（毫秒）。<br>例: `1790000000000` |

### 响应 200：Create / Renew Listen Key / 创建 / 续期 Listen Key 响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| listenKey | string |  | User data stream session identifier, shared by all three markets.<br>用户数据流会话标识，三个市场共用。<br>例: `pqia91ma19a5s61cv6a81va65sdf19v8a65s1cv1zuz3ee1c5xz2ef6ad7` |

## Issue Market Stream Token (USER_STREAM)（签发行情流凭证 (USER_STREAM)）

`POST /sapi/v1/equity-hk/wss-token`

Issues a short-lived HS256 JWT used to authenticate the connection for Hong Kong market data streams.

HKEX requires real-time Hong Kong quotes to be viewed by logged-in users (market data itself is free). The stream gateway cannot see the caller's session, so it needs a short-lived JWT issued by Binance to attest that the user is logged in. US price / quote streams are anonymous and do not need it.

`expiresIn` is a **remaining duration in seconds**, not an expiry timestamp. Treating it as an absolute time pushes the renewal timer decades into the future, the token expires, and the stream silently drops. Renewing means calling this endpoint again. The token is valid for 1 hour; once an hour is enough — do not fetch a new one per subscription: a connection authenticates once and can then `SUBSCRIBE` to any number of streams.

See [WebSocket Streams](https://developers.binance.com/en/docs/products/hk-stocks/websocket-streams-general-info) for the full connection sequence. `wss-token` and `listenKey` are different mechanisms and cannot replace each other.

签发用于认证港股行情流连接的短时 HS256 JWT。

HKEX 要求实时港股行情必须由已登录用户查看（行情本身免费）。而流网关看不到调用方的会话，所以需要一张由 Binance 签发的短时 JWT 来转述「此人已登录」。美股的 price / quote 等流不需要这个凭证，匿名即可订阅。

`expiresIn` 是**剩余有效秒数**，不是到期时间戳。拿它当绝对时间戳用会把续期定时器推到几十年后，届时 token 早已过期、行情流静默断掉。续期就是重新调用本接口。token 有效期 1 小时，正常接入每小时调一次即可——不要每次订阅都换一张：一条连接认证一次就够，之后可 `SUBSCRIBE` 任意多条流。

完整接入顺序见 [WebSocket 行情与推送](https://developers.binance.com/zh-CN/docs/products/hk-stocks/websocket-streams-general-info)。`wss-token` 与 `listenKey` 是两套机制，不能互相代替。

权重: 1

Operation ID: `issueMarketStreamToken`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| X-MBX-APIKEY | header | string | 是 | An API Key is required to access this endpoint and must be included in the request headers. To create an API Key, refer to: [https://www.binance.com/en/support/faq/detail/360002502072](https://www.binance.com/en/support/faq/detail/360002502072).<br>访问此接口需要 API Key，并且必须在请求头中携带。关于如何创建 API Key，请参考：[https://www.binance.com/cn/support/faq/detail/360002502072](https://www.binance.com/cn/support/faq/detail/360002502072)。<br>例: `API_KEY` |
| recvWindow | query | integer (int64) |  | The value cannot be greater than `60000`.<br>赋值不能大于 `60000`。<br>例: `5000` |
| timestamp | query | integer (int64) | 是 | Timestamp in milliseconds.<br>时间戳（毫秒）。<br>例: `1790000000000` |

### 响应 200：Issue Market Stream Token / 签发行情流凭证响应

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| token | string |  | HS256 JWT; submit to the stream gateway with `AUTHENTICATE`.<br>HS256 JWT，用 `AUTHENTICATE` 提交给流网关。<br>例: `eyJhbGciOiJIUzI1NiJ9.<payload>.<signature>` |
| expiresIn | integer (int64) |  | Remaining validity in seconds (a duration, not an expiry timestamp).<br>剩余有效秒数，不是到期时间戳。<br>例: `3600` |