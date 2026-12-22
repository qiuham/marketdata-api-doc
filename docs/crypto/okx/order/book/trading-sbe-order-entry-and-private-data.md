---
exchange: okx
source_url: https://www.okx.com/docs-v5/en/#order-book-trading-sbe-order-entry-and-private-data
anchor_id: order-book-trading-sbe-order-entry-and-private-data
api_type: API
updated_at: 2026-12-22 18:57:49.370408
---

# Order entry and private data

**Order entry**  
  
The order entry service supports the following operations in production and demo trading:

  * Place order and place multiple orders
  * Amend order and amend multiple orders
  * Cancel order and cancel multiple orders

Batch operations support up to 20 orders. SBE order entry supports `CASH` and `CROSS` trading modes. Clients that require another trading mode should continue to use the JSON WebSocket trading API.

**Private data**

The private data service supports the following channels in production and demo trading:

  * `orders`: Publishes an update when an order is created or its state changes.
  * `fills`: Publishes order-book fill events and is available to VIP4 and above users.

Neither channel publishes an initial snapshot. Subscription requests and responses remain in JSON format, while channel data is encoded in SBE. The `orders` channel supports filtering by `instType`; `instIdCode` is not required. For the `fills` channel, `instIdCode` is also not required.

**Order entry and private data encoding**

  * In batch place/amend/cancel responses, `inTime` and `outTime` are in the root response block and are encoded once per response, in microseconds.
  * In single and batch place-order requests and responses, and in the orders channel, `tag` uses `char16`, a fixed-length 16-byte ASCII character array padded with NUL bytes. An unset or empty tag is encoded as 16 NUL bytes (`0x00`).
  * In the orders channel, decode `fillPx`, `fillSz`, `fillFee`, `accFillSz`, and `avgPx` using `fillPxExponent`, `fillSzExponent`, `fillFeeExponent`, `accFillSzExponent`, and `avgPxExponent`, respectively. Each mantissa has its own exponent.
  * Order and fill prices and sizes remain exact. `avgPx`, `fillFee`, and `fee` are truncated to at most 18 significant digits, which may cause minor differences during reconciliation.

---

# 交易及私有数据

**交易**  
  
SBE 交易服务已在生产环境和模拟交易环境支持以下操作：

  * 下单及批量下单
  * 改单及批量改单
  * 撤单及批量撤单

批量操作最多支持 20 笔订单。SBE 交易支持 `CASH` 和 `CROSS` 交易模式。如需使用其他交易模式，请继续使用 JSON WebSocket 交易 API。

**私有数据**

SBE 私有数据服务已在生产环境和模拟交易环境支持以下频道：

  * `orders`：创建订单或订单状态发生变化时推送更新。
  * `fills`：推送订单簿成交事件，仅面向 VIP4 及以上用户开放。

两个频道首次订阅时均不推送快照。订阅请求及响应仍采用 JSON 格式，频道数据采用 SBE 编码。`orders` 频道支持按 `instType` 过滤，`instIdCode` 非必填；`fills` 频道的 `instIdCode` 也非必填。

**交易及私有数据编码说明**

  * 批量下单、改单、撤单响应中的 `inTime` 和 `outTime` 位于响应根块，每个响应仅编码一次，时间单位为微秒。
  * 单笔及批量下单请求和响应，以及订单频道中的 `tag` 使用 `char16`，即以 NUL 字节补齐的定长 16 字节 ASCII 字符数组。未设置或为空时编码为 16 个 NUL 字节（`0x00`）。
  * 订单频道中的 `fillPx`、`fillSz`、`fillFee`、`accFillSz` 和 `avgPx` 分别使用 `fillPxExponent`、`fillSzExponent`、`fillFeeExponent`、`accFillSzExponent` 和 `avgPxExponent` 解码，每个尾数均有独立的指数。
  * 委托和成交的价格、数量保持精确。`avgPx`、`fillFee` 和 `fee` 截取至最多 18 位有效数字，对账时可能出现截取导致的轻微差异。