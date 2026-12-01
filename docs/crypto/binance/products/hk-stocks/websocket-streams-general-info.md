---
exchange: binance
source_url: https://developers.binance.com/en/docs/products/hk-stocks/websocket-streams-general-info
api_type: WebSocket
updated_at: 2026-12-01 18:40:23.841777
---

# WebSocket Streams — General Info

Hong Kong stocks real-time data is delivered over WebSocket in two independent parts. Both are
one-way push (server → client).

| Part                | Credential  | Purpose                                                          |
| ------------------- | ----------- | ---------------------------------------------------------------- |
| Order report push   | `listenKey` | Your own order events                                            |
| Market data streams | `wss-token` | Price / quote / kline / depth / market phase / tradability, etc. |

> `listenKey` and `wss-token` are different mechanisms and **cannot replace each other**.

## Base URL

| Environment | Base URL                            |
| ----------- | ----------------------------------- |
| Production  | `wss://nbstream.binance.com/equity` |

## Order Report Push

Create / renew a `listenKey` with `POST /sapi/v1/equity-hk/listenKey` (TTL 1 hour), then subscribe:

```
wss://nbstream.binance.com/equity/ws/{listenKey}@orderReportV3
```

For the event structure and field tables, see the Hong Kong WebSocket order report documentation.
Below are only the points that are easy to get wrong and cannot be seen from the field table.

### 1. The stream name has no `@hk` suffix

`orderReportV3` is one stream shared by all three markets, not Hong Kong-specific. Adding `@hk`
gives a different stream that Hong Kong messages are never pushed to, with no error.

| Market     | `ac` value  |
| ---------- | ----------- |
| US stocks  | `us_equity` |
| US options | `us_option` |
| Hong Kong  | `hk_equity` |

**Always filter by `ac`.** If the same account trades US and Hong Kong stocks, both markets' events
are on this stream with the same field names but different amount denominations (Hong Kong HKD, US
USD); without filtering the numbers get mixed.

### 2. `b` is a bare symbol today and will become an asset code

The protocol defines `b` as an asset code (`EQ_HK_00700`), but Hong Kong is currently in a degraded
state: the asset-code backfill is not implemented and the actual push is the bare symbol (`00700`).
On the day it goes live `b` becomes `EQ_HK_00700`. Both are valid strings and nothing throws — an
implementation that hardcodes "`b` is five digits" will silently break on that day.

Treat `b` as an opaque string. Do not parse its format and do not match it against the `symbol`
returned by REST (REST always uses the ticker). To correlate, use `i` (orderId) or `ci`
(clientOrderId).

### 3. A missing `ol` key equals `null`

`ol` (odd-lot flag) is a Hong Kong-only key and does not appear in US messages at all. Hong Kong
gives `null` when it cannot tell. In both cases show no odd-lot label, rather than showing "whole
lot".

### 4. Push is best-effort, not reliable delivery

A failed push is not retried. Nothing is pushed when:

| Case                               | Description                                         |
| ---------------------------------- | --------------------------------------------------- |
| User has no valid `listenKey`      | No WS connected; silently skipped                   |
| Redelivered terminal event         | A terminal state is pushed once and is not re-sent  |
| State is neither open nor terminal | Nothing changed for the order, so nothing is pushed |

On reconnect or when returning from background, re-fetch the full list from `/order/open-orders`;
increments only update rows already in the list. Always reconcile against REST queries.

### 5. Case and status vocabulary

`S` (side), `o` (orderType) and `s` (status) on the push are all lowercase, and Hong Kong uses the
same vocabulary as US stocks (the broker's raw Hong Kong values are normalized before the push):

|                           | Open states                                                | Terminal states                                           |
| ------------------------- | ---------------------------------------------------------- | --------------------------------------------------------- |
| `hk_equity`               | `pending_new`, `new`, `partially_filled`, `pending_cancel` | `filled`, `canceled`, `rejected`, `expired`               |
| `us_equity` / `us_option` | Same as above, plus US-only values such as `accepted`      | Same as above, plus US-only values such as `done_for_day` |

> **Note:** REST query endpoints (`/order/detail`, `/order/history`, `/order/open-orders`,
> `/trade/history`) return **uppercase** (`BUY` / `LIMIT` / `PARTIALLY_FILLED`), unlike the push. If
> you consume both, compare case-insensitively; do not correlate with plain string equality.

The Hong Kong broker does not report "partially filled" itself: `partially_filled` is derived from
`0 < filled quantity < ordered quantity`. To tell whether anything has filled you can also check
`fq > 0` directly.

`pending_cancel`: a cancel submitted in the first half of the lunch break (12:00–12:30) is held by
the broker until 12:30 before it is sent to the exchange. Meanwhile the order is still on the market
and its status shows as "cancelling". When the cancel succeeds the terminal `canceled` is pushed; if
the cancel is rejected the order returns to its previous status.

## Market Data Streams

Market streams (price / quote / kline / 10-level depth / market phase / auction / tradability, etc.)
are **not pushed by SAPI**; they are pushed directly to the stream gateway. SAPI only issues the
credential needed to subscribe. The full event structure and stream list are in the Hong Kong market
WebSocket documentation.

### Login is required

HKEX requires real-time Hong Kong quotes to be viewed by logged-in users. Market data itself is free
— this is a login requirement, not a paywall. The stream gateway cannot see the caller's session, so
it needs a short-lived JWT, issued by Binance, to attest that the user is logged in.

US price / quote streams do not need this credential and can be subscribed anonymously. The
difference comes from HKEX rules, not a phased rollout.

### Connection sequence

```
1. POST /sapi/v1/equity-hk/wss-token            get a token
2. connect wss://nbstream.binance.com/equity/ws  anonymous connection; handshake returns 101
3. {"method":"AUTHENTICATE","params":["<token>"],"id":1}
4. {"method":"SUBSCRIBE","params":["00700@quote@hk"],"id":2}
```

**Do not** connect to Hong Kong streams with the stream name in the path
(`wss://.../equity/ws/{stream}`) — it is rejected at handshake, and the HTTP 400
`Stream not allowed for tier` is the message of the options path and will mislead you (Hong Kong
credentials have no tier concept). Connect to the base endpoint, then `SUBSCRIBE`.

Supported actions: `SUBSCRIBE`, `UNSUBSCRIBE`, `LIST_SUBSCRIPTIONS`, `SET_PROPERTY`, `GET_PROPERTY`,
`AUTHENTICATE`, `UNAUTHENTICATE`.

The token is valid for 1 hour, so calling `/wss-token` once an hour is enough. Do not fetch a new
one per subscription: one connection authenticates once, after which any number of streams can be
`SUBSCRIBE`d to without re-authenticating. `expiresIn` is remaining seconds, not an expiry
timestamp.

### `listenKey` vs `wss-token`

|                           | `listenKey`                                           | `wss-token`                            |
| ------------------------- | ----------------------------------------------------- | -------------------------------------- |
| What it is                | A subscription address                                | A connection-level login state         |
| Form                      | Random UUID                                           | HS256 JWT                              |
| How it is used            | Put into the stream name: `{listenKey}@orderReportV3` | Submitted with the `AUTHENTICATE` verb |
| How the gateway treats it | Not verified; plain string routing                    | Signature verified                     |
| What it covers            | Order push                                            | Market data subscriptions              |

You never "authenticate" with a `listenKey`; you subscribe to a stream named after it. A `listenKey`
is a bare UUID with no signature or claims, so there is nothing to verify — sending a UUID to
`AUTHENTICATE` returns `-1122`. Order push keeps using `listenKey` and is unaffected by the token.

### Related error codes

| code    | msg                                                          | Meaning                                                                        |
| ------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `-1124` | Login required for one or more Hong Kong market data streams | Subscribed to a Hong Kong stream on an unauthenticated connection              |
| `-1125` | —                                                            | Authenticated but entity is not CN; L2 depth only; the whole batch is rejected |
| `-1122` | Invalid or expired auth token                                | `AUTHENTICATE` token failed verification or expired                            |

### Streams at a glance

| Stream                               | Tier     | CN entity required       |
| ------------------------------------ | -------- | ------------------------ |
| `{symbol}@quote@hk`                  | L1       | No                       |
| `price@hk`                           | L1       | No                       |
| `{symbol}@kline_*@hk`                | L1       | No                       |
| `{symbol}@depth_10@hk`               | L2       | Yes                      |
| `market_phase@hk` / `tradability@hk` | Metadata | No (and no token needed) |

### L2 depth is limited by entity

The 10-level depth `{symbol}@depth_10@hk` is open to **CN-entity** users only. Both channels are
implemented:

| Channel            | Rule                                               | When blocked                                    |
| ------------------ | -------------------------------------------------- | ----------------------------------------------- |
| WSS `@depth_10@hk` | Logged in to Hong Kong and token `country == "CN"` | Not logged in `-1124`; logged in non-CN `-1125` |
| HTTP depth query   | Logged in and entity on the whitelist (default CN) | Returns `available: false`                      |

The gateway also handles renewal downgrade: when a renewed token changes from CN to non-CN, existing
depth pushes are stopped, not only checked on first subscription.

L1 is not affected. `quote` / `price` / `kline` only require login, not a CN entity — a user blocked
by the CN gate can still subscribe to them, so getting `-1125` does not mean the credential is
invalid, only that this one stream is unavailable.

The entity on the SAPI side comes from the account service, looked up server-side by `userId`; no
header is read (for a public API a header is caller-controlled, and reading it would hand the L2
gate to the caller). If the account service cannot be reached it falls back to a non-CN default —
the failure direction is losing L2, not gaining it for free.

### About `{symbol}@depth_10@hk`

The stream carries both full snapshots and incremental updates and is **not throttled** (unlike
`quote`, which has a 200 ms per-symbol minimum interval).

The server does not maintain a full order book — the client is responsible for rebuilding the local
book from a snapshot and applying increments by version continuity. On a version gap, re-fetch the
snapshot (`GET /sapi/v1/equity-hk/market/depth`, whitelist only); do not keep applying increments
across the gap.

---

# WebSocket 行情与推送

港股的实时数据通过 WebSocket 推送，分为两个相互独立的部分，均为单向推送（服务端 → 客户端）。

| 部分     | 凭证        | 用途                                                |
| -------- | ----------- | --------------------------------------------------- |
| 订单推送 | `listenKey` | 你自己的订单事件                                    |
| 行情推送 | `wss-token` | 价格 / 报价 / K 线 / 深度 / 市场阶段 / 可交易状态等 |

> `listenKey` 与 `wss-token` 是两套机制，**不能互相代替**。

## 基础 URL

| 环境 | 基础 URL                            |
| ---- | ----------------------------------- |
| 生产 | `wss://nbstream.binance.com/equity` |

## 订单推送

通过 `POST /sapi/v1/equity-hk/listenKey` 创建 / 续期 `listenKey`（TTL 1 小时），然后订阅：

```
wss://nbstream.binance.com/equity/ws/{listenKey}@orderReportV3
```

事件结构与字段表见港股 WebSocket 订单推送文档。下面只列 SAPI 调用方容易踩、且光看字段表看不出来的几条。

### 1. stream 名没有 `@hk` 后缀

`orderReportV3` 是三个市场共用的一条流，不是港股专属。加了 `@hk`
会变成另一条流，港股消息不会推到那里，而且不会有任何报错。

| 市场     | `ac` 取值   |
| -------- | ----------- |
| 美股现货 | `us_equity` |
| 美股期权 | `us_option` |
| 港股     | `hk_equity` |

**务必按 `ac` 过滤。**
同一账号同时交易美股与港股时两边事件都在这条流上，字段名相同但金额口径不同（港股 HKD、美股 USD），不过滤会把两个市场的数字混在一起算。

### 2. `b` 当前是裸 symbol，将来会变成资产码

`b`
的协议定义是资产码（`EQ_HK_00700`），但港股目前处于降级状态：资产码补齐链路尚未实现，实际推的是裸 symbol（`00700`）。该链路上线当天
`b` 会变成 `EQ_HK_00700`，两者都是合法字符串、不会抛错——写死「`b`
是五位数字」的实现会在那天静默出错。

一律把 `b` 当作不透明字符串，不要解析它的格式，也不要用它去匹配 REST 接口返回的
`symbol`（REST 对外一律是 ticker）。做关联请用 `i`（orderId）或 `ci`（clientOrderId）。

### 3. `ol`（碎股标记）的「键缺失」等同 `null`

`ol` 是港股专有键，美股的消息里根本不出现这个键。港股判不了时给
`null`。两种情况都应不显示碎股标签，而不是显示「整手单」。

### 4. 推送是尽力而为，不是可靠投递

推送失败不会重试。以下三种情况不推送：

| 情况                   | 说明                       |
| ---------------------- | -------------------------- |
| 用户无有效 `listenKey` | 没连 WS，静默跳过          |
| 终态事件重投           | 终态只推一次，不会重复推送 |
| 状态既非 open 也非终态 | 订单没有变化，因此不推     |

断线重连、切前后台恢复时必须重新拉一次 `/order/open-orders`
全量，增量只用于更新列表中已存在的行。对账一律以 REST 查询为准。

### 5. 大小写与状态词表

推送里的
`S`（side）、`o`（orderType）、`s`（status）都是小写，港股与美股是同一套词表（港股券商的原值在推送前已归一化）：

|                           | open 状态                                                  | 终态                                        |
| ------------------------- | ---------------------------------------------------------- | ------------------------------------------- |
| `hk_equity`               | `pending_new`、`new`、`partially_filled`、`pending_cancel` | `filled`、`canceled`、`rejected`、`expired` |
| `us_equity` / `us_option` | 同上，另有 `accepted` 等美股独有值                         | 同上，另有 `done_for_day` 等美股独有值      |

> **注意：**
> REST 查询接口（`/order/detail`、`/order/history`、`/order/open-orders`、`/trade/history`）返回的是**大写**（`BUY`
> / `LIMIT` /
> `PARTIALLY_FILLED`），与推送不同。同时消费两边时请做大小写不敏感比较，不要直接用字符串相等去关联。

港股券商本身不报「部分成交」，`partially_filled` 是按 `0 < 已成交量 < 委托量`
推导出来的；判断是否已有成交也可以直接看 `fq > 0`。

`pending_cancel`：午休前半段（12:00–12:30）提交的撤单会被券商暂存到 12:30 才送交易所，期间订单仍在市场上、状态显示为「取消中」，撤单成功后推终态
`canceled`；撤单被拒则回到原状态。

## 行情推送

行情 stream（价格 / 报价 /
K 线 / 十档深度 / 市场阶段 / 竞价 / 可交易状态等）**不由 SAPI 推送**，直接推到流网关。SAPI 只负责签发订阅所需的凭证。完整的事件结构与 stream 列表见港股行情 WebSocket 文档。

### 行情流需要登录凭证

HKEX 要求实时港股行情必须由已登录用户查看。行情本身免费——这是登录要求，不是付费墙。而流网关看不到调用方的会话，所以需要一张由 Binance 签发的短时 JWT 来转述「此人已登录」。

美股的 price / quote 等流不需要这个凭证，匿名即可订阅。这个差异来自 HKEX 的规定，不是分阶段灰度。

### 完整接入顺序

```
1. POST /sapi/v1/equity-hk/wss-token            拿 token
2. 连 wss://nbstream.binance.com/equity/ws      匿名连接，握手即 101
3. {"method":"AUTHENTICATE","params":["<token>"],"id":1}
4. {"method":"SUBSCRIBE","params":["00700@quote@hk"],"id":2}
```

**不要**用 `wss://.../equity/ws/{stream}`
这种把流名写进路径的形式连港股流——它在握手阶段就被拒，返回的 HTTP 400 `Stream not allowed for tier`
是期权那条链路的文案，会把人带偏（港股凭证没有档位概念）。必须连基础端点再 `SUBSCRIBE`。

支持的全部动作：`SUBSCRIBE`、`UNSUBSCRIBE`、`LIST_SUBSCRIPTIONS`、`SET_PROPERTY`、`GET_PROPERTY`、`AUTHENTICATE`、`UNAUTHENTICATE`。

token 有效期 1 小时，正常接入每小时调一次 `/wss-token`
即可。不要每次订阅都换一张——一条连接认证一次就够，之后 `SUBSCRIBE` 任意多条流都不需要重新
`AUTHENTICATE`。`expiresIn` 是剩余秒数，不是到期时间戳。

### `listenKey` 与 `wss-token` 的区别

|              | `listenKey`                           | `wss-token`             |
| ------------ | ------------------------------------- | ----------------------- |
| 是什么       | 订阅地址                              | 连接级登录态            |
| 形态         | 随机 UUID                             | HS256 JWT               |
| 怎么用       | 拼进流名：`{listenKey}@orderReportV3` | `AUTHENTICATE` 动词提交 |
| 网关怎么处理 | 不验证，纯字符串路由                  | 验签                    |
| 管什么       | 订单推送                              | 行情订阅                |

你从来不用 `listenKey`「认证」，而是订阅一个以它命名的流。`listenKey`
是裸 UUID、不带签名也不带 claim，验签器对它无从验起——实测把 UUID 当 token 发给 `AUTHENTICATE` 返回
`-1122`。订单推送仍然走 `listenKey`，不受本凭证影响。

### 相关错误码

| code    | msg                                                          | 含义                                            |
| ------- | ------------------------------------------------------------ | ----------------------------------------------- |
| `-1124` | Login required for one or more Hong Kong market data streams | 订阅港股流但连接未认证                          |
| `-1125` | —                                                            | 已认证但实体非 CN，仅针对 L2 深度，整批订阅被拒 |
| `-1122` | Invalid or expired auth token                                | `AUTHENTICATE` 的 token 验签失败或已过期        |

### 行情流 stream 一览

| stream                               | 层级   | 需要 CN 实体       |
| ------------------------------------ | ------ | ------------------ |
| `{symbol}@quote@hk`                  | L1     | 否                 |
| `price@hk`                           | L1     | 否                 |
| `{symbol}@kline_*@hk`                | L1     | 否                 |
| `{symbol}@depth_10@hk`               | L2     | 是                 |
| `market_phase@hk` / `tradability@hk` | 元数据 | 否（且无需 token） |

### L2 深度按实体限制

港股十档深度 `{symbol}@depth_10@hk` 只对 **CN 实体**用户开放。两条通道都已实现：

| 通道               | 规则                                     | 被拦表现                            |
| ------------------ | ---------------------------------------- | ----------------------------------- |
| WSS `@depth_10@hk` | 已登录港股 且 token 的 `country == "CN"` | 未登录 `-1124`；已登录非 CN `-1125` |
| HTTP 深度查询      | 已登录 且 entity 在白名单（默认 CN）     | 返回 `available: false`             |

网关还处理了续期降级：续期 token 从 CN 变为非 CN 时会停止已有的 depth 推送，不是只在首次订阅判一次。

L1 不受此限。`quote` / `price` / `kline`
只要求登录，不要求 CN 实体。被 CN 闸拦住的用户仍然可以订阅这些流——所以拿到 `-1125`
不代表凭证无效，只代表这一条流不可用。

SAPI 侧的实体来自账户服务（按 `userId`
服务端查），不读任何 header——对公开 API 来说 header 是调用方可控的，读它等于把 L2 的闸交给调用方。账户服务查不到时落到非 CN 的默认值，失败方向是丢 L2，不是白得 L2。

### 关于十档深度 `{symbol}@depth_10@hk`

该 stream 同时承载完整 snapshot 和增量 update，且**不做节流**（与 `quote`
不同，后者有 200ms 的 per-symbol 最小间隔）。

服务端不维护完整 order
book——客户端负责以 snapshot 重建本地盘口，并按版本连续性应用增量。版本不连续时请重新拉 snapshot（`GET /sapi/v1/equity-hk/market/depth`，仅白名单），不要在缺口上继续应用增量。