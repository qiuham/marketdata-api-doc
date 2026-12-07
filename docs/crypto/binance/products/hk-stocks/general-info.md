---
exchange: binance
source_url: https://developers.binance.com/en/docs/products/hk-stocks/general-info
api_type: Guide
updated_at: 2026-12-07 18:33:39.690584
---

# General Info

This module documents the HK Stocks Trading REST API. Base URL, HMAC / Ed25519 signing, timestamps,
`recvWindow`, and the sapi error envelope are identical to other SAPI endpoint families — see the
root [General Info](../common/sapi/general-info.md) for those.

This page lists only what is specific to the HK Stocks Trading module.

## Disclaimer Prerequisite

Before placing orders, the account must sign the Hong Kong disclaimer via
`POST /account/disclaimer`. Signing triggers opening of the Hong Kong stock account on the broker
side. Orders placed before signing are rejected with `670410`.

The Hong Kong and US disclaimers are **not interchangeable**: a user who has signed the US one must
still sign the Hong Kong one separately.

## Rate Limits

| Endpoint                                                                                                  | Limit (per user, per minute) |
| --------------------------------------------------------------------------------------------------------- | ---------------------------- |
| `POST /order/place`                                                                                       | 200                          |
| `POST /tokenized/mint`, `POST /tokenized/redeem`                                                          | 50                           |
| Others (market incl. depth, fx, queries, cancel, cancel-all, preview, max-quantity, listenKey, wss-token) | No separate limit            |

All endpoints share a global cap towards the upstream broker. When it is exceeded, SAPI returns the
standard rate-limit error `-1015` (`TOO_MANY_REQUESTS`); it is not an upstream pass-through error.

## URL Prefix

All endpoints in this module share the prefix:

```
/sapi/v1/equity-hk/
```

## Symbol Format

- `symbol` is the HKEX numeric ticker, **five digits, zero-padded**: `00700`, `03968`.
- Internal asset codes are not exposed. Tokenized assets use their own asset code (e.g. `03968B`).
- Unknown tickers return `-26004` / `SYMBOL_NOT_EXISTS`, depending on the endpoint.

## Quote Asset and Currency

- Orders, fills, and prices are denominated in **HKD**.
- Payment and freezing use **USDC** (`quoteAsset`, currently `USDC` only).
- The two are converted by `fxRate`. See the FX Rate endpoint and `/order/preview`.
- Amount fields are dual-denominated: no suffix = HKD, `*Quote` = USDC.

## Prices and Quantities

- Limit prices have at most 2 significant decimals and must match the HKEX tick table (a tiered
  table that varies with price — do not treat `tickSize` as a single value).
- `quantity` is always in shares and must be an integer. Buys must be an integer multiple of
  `lotSize`.
- There is no `notional` parameter.

## Settlement

Hong Kong stocks settle **T+2**, one day later than US stocks. After a sell fills, the proceeds are
recorded as unsettled and cannot be withdrawn until settlement completes.

## Unsettled Balance

There is **no Hong Kong-specific** unsettled-balance endpoint. Use:

```
GET /sapi/v1/equity/unsettled-balance
```

It returns the US + Hong Kong result merged by asset, because "how much money can I not withdraw
right now" is a wallet-level question, not a market-level one.

- Only non-equity assets (fiat / stablecoins) are returned; `EQ_*` (incl. `EQ_HK_*`) are filtered
  out.
- Returns an empty array `[]`, not `null`, when there is nothing unsettled.
- If the Hong Kong side fails to respond the whole call fails (fail closed) rather than silently
  returning a US-only result.
- The Hong Kong part of a USDC row is released later than the US part because of T+2.

Response example:

```javascript
[
  {
    asset: "USDC",
    unsettledAmount: "4104.83",
    btcValuation: "0.04104830",
  },
];
```

| Field             | Type    | Description                                                 |
| ----------------- | ------- | ----------------------------------------------------------- |
| `asset`           | STRING  | Asset code, e.g. `USDC`                                     |
| `unsettledAmount` | DECIMAL | Unsettled amount of the asset (US + Hong Kong combined)     |
| `btcValuation`    | DECIMAL | BTC valuation of the unsettled amount (8 decimals, HALF_UP) |

## Enum Contract

- All enum string values are **UPPERCASE** on both request and response.
- See [Common Definition](./common-definition.md) for the full enum sets.

## Fees

- Hong Kong statutory fees (stamp duty, trading levy, AFRC levy, trading fee, CCASS settlement fee,
  etc.) have steps — stamp duty is ceiled per order to whole HKD, CCASS has a minimum of 2 HKD per
  trade — and **cannot be derived by multiplying a ratio**.
- Call `/order/preview` before placing an order; `requiredPaymentQuote` is the amount actually
  frozen.

## Return Format

Business errors are returned with HTTP 400:

```javascript
{
  "code": 670418,
  "msg": "Order quantity must be a multiple of the minimum lot size."
}
```

- `code` is an integer. Hong Kong endpoints return two kinds: negative numbers are common SAPI
  codes; `670xxx` are Hong Kong business codes.
- `msg` is English text intended for end users.
- Several codes may share one `msg` (e.g. _The system is temporarily unavailable. Please try again
  later._ for `670003` / `670301` / `670404` / `670406` / `670430`). Programs must branch on `code`,
  not match `msg`.

## Integration Checklist

When migrating from the US stocks SAPI, check these items one by one to avoid most pitfalls:

1. **Sign the disclaimer first** — `/account/disclaimer` is a prerequisite and triggers broker-side
   account opening; unsigned returns `670410`.
2. **`clientOrderId` is at most 20 characters** — not 36 as for US stocks; too long returns
   `670453`.
3. **Market orders are not open yet** — `MARKET` returns `670472`; use limit orders.
4. **Do not send `notional`** — all Hong Kong orders are placed by `quantity`.
5. **Buy quantity must be a multiple of `lotSize`** — check `/market/exchangeInfo`, or use the value
   returned by `/order/max-quantity` (already rounded).
6. **Do not send `price` on `MARKET`, `tradingSession` on non-`LIMIT`, or `stopPrice` on non-stop
   types** — they error rather than being ignored.
7. **`tradingSession` chooses whether to take part in the pre-opening auction** — `HK_AUC_CTS` is
   the opening auction (09:00–09:30), not the closing one; the closing auction (CAS) is entered
   automatically by both values and is not an option. Only `LIMIT` may send it.
8. **`GTC` is for whole-lot limit orders only** — an odd-lot order with `GTC` is rejected after the
   freeze (`670463`) and funds get stuck; use `DAY` explicitly for odd lots.
9. **Do not swap the two stop-order prices** — `stopPrice` decides when it enters, `price` is the
   limit after entering; violations are `670474`–`670477`.
10. **Call `/order/preview` before placing** — fees have steps and cannot be derived by a ratio.
11. **Amounts are dual-denominated** — no suffix is HKD, `*Quote` is USDC, converted by `fxRate`;
    use `/fx/rate` for a pure rate lookup.
12. **`fxRate` is not a locked rate** — the rate table has one row per day and cross-day settlement
    uses the settlement-day row, with the difference refunded / charged. T+2 makes cross-day the
    norm; do not reconcile the final debit against the placement-time rate.
13. **`tokenize` defaults to `false`** — US stocks default to `true`; mind this when reusing code.
14. **Odd lots have their own rules** — whole lots and odd lots must be separate orders, limit only,
    `DAY` only.
15. **Tokenization supports whole shares only, and the redeem fee is charged on top** — use
    `totalAmount` to confirm the actual debit.
16. **Settlement is T+2** — `settlementDate` is one day later than US, and unsettled funds take
    longer to release.
17. **There is no Hong Kong unsettled-balance endpoint** — use `/sapi/v1/equity/unsettled-balance`,
    which already merges US and Hong Kong; do not look for `/equity-hk/unsettled-balance` (it does
    not exist).
18. **Exchange a `wss-token` before subscribing to market data** — US market data is anonymous, Hong
    Kong is not (HKEX requires login); subscribing directly gets `-1124`.
19. **`wss-token` and `listenKey` are not interchangeable** — the former subscribes to market data
    and is verified via `AUTHENTICATE`; the latter subscribes to orders and is part of the stream
    name, with no verification.
20. **Connect to the base endpoint, then `SUBSCRIBE`** — putting the stream name in the URL path
    (`/equity/ws/{stream}`) is rejected with a 400 at handshake, with a misleading message.
21. **`expiresIn` is remaining seconds, not a timestamp** — treating it as absolute pushes renewal
    decades away and the market stream silently drops.
22. **L2 depth is open to CN entities only** — non-CN subscribing to `@depth_10@hk` gets `-1125`,
    while L1 (quote / price / kline) works as usual; do not read it as an invalid credential.
23. **Filter pushes by `assetClass`** — Hong Kong is `hk_equity`; without filtering, US events mix
    in.
24. **`670301` does not mean the order failed** — retry with the same `clientOrderId`; do not
    replace it with a new ID.
25. **The L2 depth snapshot needs whitelisting first** — `/market/depth` is closed by default; the
    caller UID (the sub-account UID for a sub-account key) must be configured by Binance, otherwise
    `-99020`.

---

# 基本信息

本模块介绍港股交易 REST API。基础 URL、HMAC / Ed25519 签名、时间戳、`recvWindow`
以及 sapi 错误格式与其他 SAPI 接口族一致——详见根目录[基本信息](../common/sapi/general-info.md)。

本页仅列出港股交易模块特有的内容。

## 免责声明前置条件

下单前，账户必须通过 `POST /account/disclaimer`
签署港股 disclaimer。签署会触发在券商侧开立港股账户。签署前下单会被拒绝，返回 `670410`。

港股与美股的 disclaimer **不可互替**：已签署美股 disclaimer 的用户仍需单独签署港股的。

## 频率限制

| 接口                                                                                                  | 限频（单用户，每分钟） |
| ----------------------------------------------------------------------------------------------------- | ---------------------- |
| `POST /order/place`                                                                                   | 200                    |
| `POST /tokenized/mint`、`POST /tokenized/redeem`                                                      | 50                     |
| 其他（market（含 depth）、fx、查询、cancel、cancel-all、preview、max-quantity、listenKey、wss-token） | 不单独限制             |

所有接口对上游券商共享全局上限，超频时 sapi 返回标准限流错误码
`-1015`（`TOO_MANY_REQUESTS`），不是上游透传错误。

## URL 前缀

本模块所有接口共用前缀：

```
/sapi/v1/equity-hk/
```

## Symbol 格式

- `symbol` 为 HKEX 数字 ticker，**五位补零**：`00700`、`03968`。
- 内部资产码不对外暴露。代币化资产使用自己的资产代码（如 `03968B`）。
- 未知 ticker 按接口不同返回 `-26004` / `SYMBOL_NOT_EXISTS`。

## 报价资产与币种

- 下单、成交与价格以 **HKD** 计价。
- 支付与冻结使用 **USDC**（`quoteAsset`，目前仅支持 `USDC`）。
- 两者通过 `fxRate` 换算，详见汇率查询接口与 `/order/preview`。
- 金额字段为双口径：无后缀 = HKD，`*Quote` = USDC。

## 价格与数量

- 限价最多 2 位有效小数，且须符合 HKEX 价位表（随价格分档的阶梯表——不要把 `tickSize`
  当作单值理解）。
- `quantity` 恒为股数，且须为整数。买入必须是 `lotSize` 的整数倍。
- 没有 `notional` 参数。

## 结算

港股 **T+2** 结算，比美股多一天。卖出成交后资金先记为未结算，结算完成前不可提现。

## 未结算资产

港股**没有专属**的未结算资产端点，请使用：

```
GET /sapi/v1/equity/unsettled-balance
```

它返回的是美股 + 港股按资产合并后的结果，因为未结算余额回答的是「我有多少钱现在提不出来」——这是钱包层面的问题，不是市场层面的。

- 只返回非 equity 资产（法币 / 稳定币），已过滤掉 `EQ_*`（含 `EQ_HK_*`）。
- 没有未结算资产时返回空数组 `[]`，不是 `null`。
- 港股侧取数失败时整体失败（fail closed），不会静默返回一个只含美股的结果。
- 同一个 USDC 行里，港股那部分因 T+2 解冻得比美股晚。

响应示例：

```javascript
[
  {
    asset: "USDC",
    unsettledAmount: "4104.83",
    btcValuation: "0.04104830",
  },
];
```

| 字段              | 类型    | 说明                                       |
| ----------------- | ------- | ------------------------------------------ |
| `asset`           | STRING  | 资产编码，如 `USDC`                        |
| `unsettledAmount` | DECIMAL | 该资产的未结算金额（美股 + 港股合计）      |
| `btcValuation`    | DECIMAL | 未结算金额的 BTC 估值（8 位小数，HALF_UP） |

## 枚举契约

- 所有枚举字符串在请求与响应中均为**大写**。
- 完整枚举集合见[通用枚举定义](./common-definition.md)。

## 手续费

- 港股法定费用（印花税、交易征费、财汇局征费、交易费、CCASS 结算费等）有台阶——印花税按笔 ceil 到整港元、CCASS 每笔最低 2
  HKD——**乘一个比例是算不出来的**。
- 下单前请调用 `/order/preview`，`requiredPaymentQuote` 就是实际冻结额。

## 返回格式

业务错误统一返回 HTTP 400：

```javascript
{
  "code": 670418,
  "msg": "Order quantity must be a multiple of the minimum lot size."
}
```

- `code` 为整数。港股接口会返回两类码：负数为 SAPI 通用码；`670xxx` 为港股业务码。
- `msg` 为英文文案，面向终端用户展示。
- 多个 `code` 可能共用同一句 `msg`（如 _The system is temporarily unavailable. Please try again
  later._ 对应 `670003` / `670301` / `670404` / `670406` / `670430` 等）。程序请按 `code`
  判断，不要按 `msg` 匹配。

## 对接检查清单

从美股 SAPI 迁移过来时，按这个清单逐条核对可以避开大部分坑：

1. **先签 disclaimer** —— `/account/disclaimer` 是下单前置条件，它会触发券商侧开户，未签返回
   `670410`。
2. **`clientOrderId` 最多 20 字符** —— 不是美股的 36，超长返回 `670453`。
3. **市价单暂未开放** —— 传 `MARKET` 返回 `670472`，请用限价单。
4. **不要传 `notional`** —— 港股所有订单按 `quantity`。
5. **买入数量必须是 `lotSize` 整数倍** —— 先查 `/market/exchangeInfo`，或直接用
   `/order/max-quantity` 的返回值（已帮你取整）。
6. **`MARKET` 不要传 `price`，非 `LIMIT` 不要传 `tradingSession`，非止损类型不要传 `stopPrice`**
   —— 会报错而非被忽略。
7. **`tradingSession` 选的是「要不要参与开市前竞价」** —— `HK_AUC_CTS`
   是开市竞价（09:00–09:30）不是收市竞价；收市竞价（CAS）两种取值都会自动流入，不是选项。且仅
   `LIMIT` 可传。
8. **`GTC` 仅限整手限价单** —— 碎股单带 `GTC` 会在冻结之后被拒（`670463`），资金卡住；碎股请显式用
   `DAY`。
9. **止损单的两个价格别传反** —— `stopPrice` 决定何时入场，`price` 是入场后的限价，关系违反见
   `670474`–`670477`。
10. **下单前先调 `/order/preview`**
    —— 港股法定费用有台阶，乘一个费率比例是算不出来的；`requiredPaymentQuote` 就是实际冻结额。
11. **金额分 HKD / USDC 两套口径** —— 无后缀是 HKD，`*Quote` 是 USDC，用 `fxRate` 换算；`quoteAsset`
    当前仅支持 USDC。纯查汇率用 `/fx/rate`，不必凑订单参数。
12. **`fxRate` 不是锁定汇率**
    —— 汇率表按天一行，跨日结算用结算当天那一行，差额退还 / 补收。港股 T+2，跨日是常态，不要按下单时的汇率去核对最终扣款。
13. **`tokenize` 默认 `false`** —— 美股默认 `true`，跨市场复用代码时注意。
14. **碎股有独立规则** —— 整手与碎股必须拆两单、只能限价、只支持 `DAY`。
15. **代币化只支持整数股，且 redeem 手续费另收** —— 用 `totalAmount` 确认实扣金额。
16. **结算是 T+2** —— `settlementDate` 比美股晚一天，未结算资金的解冻窗口也更长。
17. **未结算资产没有港股专属端点** —— 走
    `/sapi/v1/equity/unsettled-balance`，它已经把美股和港股按资产合并了，不要去找
    `/equity-hk/unsettled-balance`（不存在）。
18. **订阅行情要先换 `wss-token`** —— 美股行情匿名可订，港股不行（HKEX 要求登录），直接 `SUBSCRIBE`
    会收到 `-1124`。
19. **`wss-token` 与 `listenKey` 不能互换** —— 前者订行情、经 `AUTHENTICATE`
    验签，后者订订单、是流名的一部分不做校验。
20. **连基础端点再 `SUBSCRIBE`**
    —— 把流名写进 URL 路径（`/equity/ws/{stream}`）会在握手就被 400 拒掉，且报错文案误导。
21. **`expiresIn` 是剩余秒数不是时间戳** —— 当成绝对时间会把续期推到几十年后，行情流到点静默断掉。
22. **L2 深度只对 CN 实体开放** —— 非 CN 订 `@depth_10@hk` 返回 `-1125`，但 L1（quote / price /
    kline）照常可用，别把它当成凭证失效。
23. **推送按 `assetClass` 过滤** —— 港股为 `hk_equity`，不过滤会把美股事件混进来。
24. **`670301` 不等于下单失败** —— 用同一个 `clientOrderId` 重试，不要换新 ID 重下。
25. **L2 深度快照需先开白名单** —— `/market/depth`
    默认关闭，需由 Binance 配置调用方 UID（子账号 key 配子账号 UID），未配置返回 `-99020`。