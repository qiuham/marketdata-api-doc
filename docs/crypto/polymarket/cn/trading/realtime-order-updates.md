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
source_url: 'https://docs.polymarket.com/cn/trading/realtime-order-updates'
updated_at: 2026-12-20
---

# 实时订单更新

> 实时响应经过身份验证的订单和交易活动。

使用实时订单更新，无需轮询即可保持交易账户视图最新。用户流会报告账户订单
的变化，以及这些订单撮合后产生的交易。有关公开订单簿和市场更新，请参阅
[实时数据](https://docs.polymarket.com/cn/market-data/realtime-data.md)。

> [!NOTE]
>
> 订阅前，请对要监控其活动的账户进行身份验证。请参阅
> [钱包与身份验证](https://docs.polymarket.com/cn/trading/wallets-auth.md)。

## 用户流

可以跟踪账户的全部订单和交易，也可以只关注选定的市场。

> [tab] TypeScript
>
> 给定一个 `SecureClient`，订阅 `user` 主题：
>
> ```ts theme={null}
> const stream = await client.subscribe([{ topic: "user" }]);
>
> for await (const event of stream) {
>   switch (event.type) {
>     case "order":
>       // event: UserOrderEvent
>       break;
>     case "trade":
>       // event: UserTradeEvent
>       break;
>   }
> }
> ```
>
> > [accordion] 用户事件
> >
> > #### 订单更新
> >
> > ```ts UserOrderEvent Type theme={null}
> > type UserOrderEvent = {
> >   topic: "user";
> >   type: "order";
> >   payload: {
> >     id: string;
> >     owner: string;
> >     conditionId: ConditionId;
> >     assetId: ClobAssetId;
> >     side: OrderSide;
> >     orderOwner?: string | null;
> >     originalSize: DecimalString;
> >     sizeMatched: DecimalString;
> >     price: DecimalString;
> >     associateTrades?: string[] | null;
> >     outcome?: string | null;
> >     orderEventType: "PLACEMENT" | "UPDATE" | "CANCELLATION";
> >     createdAt?: IsoDateTimeString | null;
> >     expiresAt?: IsoDateTimeString | null;
> >     orderType?: "GTC" | "FOK" | "GTD" | "FAK" | null;
> >     status?: "LIVE" | "MATCHED" | "DELAYED" | "UNMATCHED" | "CANCELED" | null;
> >     makerAddress?: string | null;
> >     timestamp: EpochMilliseconds;
> >   };
> > };
> > ```
> >
> > ```json UserOrderEvent Example theme={null}
> > {
> >   "topic": "user",
> >   "type": "order",
> >   "payload": {
> >     "id": "<order_id>",
> >     "owner": "<clob_api_key>",
> >     "conditionId": "<condition_id>",
> >     "assetId": "<asset_id>",
> >     "side": "BUY",
> >     "originalSize": "10",
> >     "sizeMatched": "0",
> >     "price": "0.52",
> >     "outcome": "Yes",
> >     "orderEventType": "PLACEMENT",
> >     "status": "LIVE",
> >     "timestamp": 1782753357257
> >   }
> > }
> > ```
> >
> > 对于刚提交的订单，请结合 `orderEventType` 和 `status` 判断结果：
> >
> > * `PLACEMENT` 与 `MATCHED`：订单一进入市场就全部成交。
> > * `CANCELLATION` 与 `MATCHED`：订单部分成交，剩余数量已取消。这可能是你收到的唯一一条订单事件。
> > * `CANCELLATION` 与 `CANCELED`：新订单被取消，没有成交。
> >
> > #### 交易更新
> >
> > ```ts UserTradeEvent Type theme={null}
> > type TradeMakerOrder = {
> >   orderId: string;
> >   owner: string;
> >   makerAddress?: string | null;
> >   matchedAmount: DecimalString;
> >   price: DecimalString;
> >   feeRateBps?: DecimalString | null; // 已弃用，不代表实际收取的费用
> >   assetId: ClobAssetId;
> >   outcome?: string | null;
> >   outcomeIndex?: number | null;
> >   side: OrderSide;
> > };
> >
> > type UserTradeEvent = {
> >   topic: "user";
> >   type: "trade";
> >   payload: {
> >     id: string;
> >     takerOrderId: string;
> >     conditionId: ConditionId;
> >     assetId: ClobAssetId;
> >     side: OrderSide;
> >     size: DecimalString;
> >     feeRateBps?: DecimalString | null; // 已弃用，不代表实际收取的费用
> >     price: DecimalString;
> >     status:
> >       | "TRADE_STATUS_MATCHED"
> >       | "TRADE_STATUS_MATCHED_NOT_BROADCASTED"
> >       | "TRADE_STATUS_MINED"
> >       | "TRADE_STATUS_CONFIRMED"
> >       | "TRADE_STATUS_RETRYING"
> >       | "TRADE_STATUS_FAILED";
> >     matchedAt?: IsoDateTimeString | null;
> >     updatedAt?: IsoDateTimeString | null;
> >     outcome?: string | null;
> >     owner: string;
> >     tradeOwner?: string | null;
> >     makerAddress?: string | null;
> >     transactionHash?: string | null;
> >     bucketIndex?: number | null;
> >     makerOrders?: TradeMakerOrder[] | null;
> >     traderSide?: "TAKER" | "MAKER" | null;
> >     timestamp: EpochMilliseconds;
> >   };
> > };
> > ```
> >
> > ```json UserTradeEvent Example theme={null}
> > {
> >   "topic": "user",
> >   "type": "trade",
> >   "payload": {
> >     "id": "<trade_id>",
> >     "takerOrderId": "<order_id>",
> >     "conditionId": "<condition_id>",
> >     "assetId": "<asset_id>",
> >     "side": "BUY",
> >     "size": "10",
> >     "price": "0.52",
> >     "status": "TRADE_STATUS_MATCHED",
> >     "owner": "<clob_api_key>",
> >     "traderSide": "TAKER",
> >     "timestamp": 1782753357257
> >   }
> > }
> > ```
> >
> > 对于新交易，`TRADE_STATUS_MATCHED` 表示已撮合，`TRADE_STATUS_CONFIRMED` 和 `TRADE_STATUS_FAILED` 表示结算结果。确认后，从 `event.payload.transactionHash` 读取交易哈希。
>
> 使用订单更新中的 `sizeMatched` 跟踪累计成交量。对于单笔成交，按
> `takerOrderId` 或 `makerOrders[].orderId` 将交易更新关联到订单。
> `associateTrades` 可能缺失或为空，不能据此判断订单是否成交。
>
> 如需仅接收选定市场的更新，请在 `markets` 中传入其条件 ID：
>
> ```ts theme={null}
> const stream = await client.subscribe([
>   {
>     topic: "user",
>     markets: ["<condition_id>"],
>   },
> ]);
> ```

> [tab] Python
>
> 给定一个 `AsyncSecureClient`，使用 `UserSpec` 进行订阅。同步
> `SecureClient` 不支持实时订阅。
>
> ```python theme={null}
> from polymarket.streams import UserSpec
>
>
> async with await client.subscribe(UserSpec()) as stream:
>     async for event in stream:
>         if event.type == "order":
>             ...  # event: UserOrderEvent
>         elif event.type == "trade":
>             ...  # event: UserTradeEvent
> ```
>
> > [accordion] 用户事件
> >
> > #### 订单更新
> >
> > ```python UserOrderEvent Type theme={null}
> > class UserOrderPayload:
> >     id: str
> >     owner: str
> >     condition_id: ConditionId
> >     asset_id: ClobAssetId
> >     side: Literal["BUY", "SELL"]
> >     order_owner: str | None
> >     original_size: Decimal
> >     size_matched: Decimal
> >     price: Decimal
> >     associate_trades: tuple[str, ...] | None
> >     outcome: str | None
> >     order_event_type: Literal["PLACEMENT", "UPDATE", "CANCELLATION"]
> >     created_at: datetime | None
> >     expires_at: datetime | None
> >     order_type: Literal["GTC", "FOK", "IOC", "GTD", "FAK"] | None
> >     status: Literal["LIVE", "MATCHED", "DELAYED", "UNMATCHED", "CANCELED"] | None
> >     maker_address: str | None
> >     timestamp: datetime | None
> >
> > class UserOrderEvent:
> >     topic: Literal["user"]
> >     type: Literal["order"]
> >     payload: UserOrderPayload
> > ```
> >
> > ```json UserOrderEvent Example theme={null}
> > {
> >   "topic": "user",
> >   "type": "order",
> >   "payload": {
> >     "id": "<order_id>",
> >     "owner": "<clob_api_key>",
> >     "condition_id": "<condition_id>",
> >     "asset_id": "<asset_id>",
> >     "side": "BUY",
> >     "original_size": "10",
> >     "size_matched": "0",
> >     "price": "0.52",
> >     "outcome": "Yes",
> >     "order_event_type": "PLACEMENT",
> >     "status": "LIVE",
> >     "timestamp": "2026-06-29T17:15:57.257000Z"
> >   }
> > }
> > ```
> >
> > 对于刚提交的订单，请结合 `order_event_type` 和 `status` 判断结果：
> >
> > * `PLACEMENT` 与 `MATCHED`：订单一进入市场就全部成交。
> > * `CANCELLATION` 与 `MATCHED`：订单部分成交，剩余数量已取消。这可能是你收到的唯一一条订单事件。
> > * `CANCELLATION` 与 `CANCELED`：新订单被取消，没有成交。
> >
> > #### 交易更新
> >
> > ```python UserTradeEvent Type theme={null}
> > class UserTradeMakerOrder:
> >     order_id: str
> >     owner: str
> >     maker_address: str | None
> >     matched_amount: Decimal
> >     price: Decimal
> >     fee_rate_bps: Decimal | None  # 已弃用，不代表实际收取的费用
> >     asset_id: ClobAssetId
> >     outcome: str | None
> >     outcome_index: int | None
> >     side: Literal["BUY", "SELL"]
> >
> > class UserTradePayload:
> >     id: str
> >     taker_order_id: str
> >     condition_id: ConditionId
> >     asset_id: ClobAssetId
> >     side: Literal["BUY", "SELL"]
> >     size: Decimal
> >     fee_rate_bps: Decimal | None  # 已弃用，不代表实际收取的费用
> >     price: Decimal
> >     status: Literal[
> >         "MATCHED",
> >         "MATCHED_NOT_BROADCASTED",
> >         "MINED",
> >         "CONFIRMED",
> >         "RETRYING",
> >         "FAILED",
> >     ]
> >     matched_at: datetime | None
> >     updated_at: datetime | None
> >     outcome: str | None
> >     owner: str
> >     trade_owner: str | None
> >     maker_address: str | None
> >     transaction_hash: str | None
> >     bucket_index: int | None
> >     maker_orders: tuple[UserTradeMakerOrder, ...] | None
> >     trader_side: Literal["TAKER", "MAKER"] | None
> >     timestamp: datetime | None
> >
> > class UserTradeEvent:
> >     topic: Literal["user"]
> >     type: Literal["trade"]
> >     payload: UserTradePayload
> > ```
> >
> > ```json UserTradeEvent Example theme={null}
> > {
> >   "topic": "user",
> >   "type": "trade",
> >   "payload": {
> >     "id": "<trade_id>",
> >     "taker_order_id": "<order_id>",
> >     "condition_id": "<condition_id>",
> >     "asset_id": "<asset_id>",
> >     "side": "BUY",
> >     "size": "10",
> >     "price": "0.52",
> >     "status": "MATCHED",
> >     "owner": "<clob_api_key>",
> >     "trader_side": "TAKER",
> >     "timestamp": "2026-06-29T17:15:57.257000Z"
> >   }
> > }
> > ```
> >
> > 对于新交易，`MATCHED` 表示已撮合，`CONFIRMED` 和 `FAILED` 表示结算结果。确认后，从 `event.payload.transaction_hash` 读取交易哈希。
>
> 使用订单更新中的 `size_matched` 跟踪累计成交量。对于单笔成交，按
> `taker_order_id` 或 `maker_orders[].order_id` 将交易更新关联到订单。
> `associate_trades` 可能缺失或为空，不能据此判断订单是否成交。
>
> 如需仅接收选定市场的更新，请将其条件 ID 传给 `UserSpec`：
>
> ```python theme={null}
> async with await client.subscribe(
>     UserSpec(markets=["<condition_id>"]),
> ) as stream:
>     async for event in stream:
>         ...
> ```

> [tab] API
>
> 连接经过身份验证的用户 WebSocket：
>
> ```text theme={null}
> wss://ws-subscriptions-clob.polymarket.com/ws/user
> ```
>
> > [!NOTE]
> >
> > 用户 WebSocket 使用应用层心跳。每 10 秒发送文本帧 `PING`；服务器会回复
> > `PONG`。
>
> 连接后立即发送 `user` 订阅帧，并使用通过 [API 身份验证](https://docs.polymarket.com/cn/getting-started/api.md#身份验证)创建的凭据。服务器可能会关闭尚未订阅的连接。
>
> ```json theme={null}
> {
>   "auth": {
>     "apiKey": "<clob_api_key>",
>     "secret": "<clob_api_secret>",
>     "passphrase": "<clob_api_passphrase>"
>   },
>   "type": "user"
> }
> ```
>
> > [!WARNING]
> >
> > 将 CLOB API 凭据保存在服务器环境中。切勿在客户端代码中暴露它们。
>
> 在线上传输时，`event_type` 用于区分订单事件和交易事件。对于订单事件，
> `type` 表示订单是已下达、已更新还是已取消。
>
> > [accordion] 用户事件
> >
> > #### 订单更新
> >
> > ```json theme={null}
> > {
> >   "event_type": "order",
> >   "id": "<order_id>",
> >   "owner": "<clob_api_key>",
> >   "market": "<condition_id>",
> >   "asset_id": "<asset_id>",
> >   "side": "BUY",
> >   "order_owner": "<clob_api_key>",
> >   "original_size": "10",
> >   "size_matched": "0",
> >   "price": "0.52",
> >   "associate_trades": null,
> >   "outcome": "Yes",
> >   "type": "PLACEMENT",
> >   "created_at": "1782753357",
> >   "expiration": "0",
> >   "order_type": "GTC",
> >   "status": "LIVE",
> >   "maker_address": "<maker_address>",
> >   "timestamp": "1782753357257"
> > }
> > ```
> >
> > 对于刚提交的订单，请结合 `type` 和 `status` 判断结果：
> >
> > * `PLACEMENT` 与 `MATCHED`：订单一进入市场就全部成交。
> > * `CANCELLATION` 与 `MATCHED`：订单部分成交，剩余数量已取消。这可能是你收到的唯一一条订单事件。
> > * `CANCELLATION` 与 `CANCELED`：新订单被取消，没有成交。
> >
> > #### 交易更新
> >
> > ```json theme={null}
> > {
> >   "event_type": "trade",
> >   "type": "TRADE",
> >   "id": "<trade_id>",
> >   "taker_order_id": "<order_id>",
> >   "market": "<condition_id>",
> >   "asset_id": "<asset_id>",
> >   "side": "BUY",
> >   "size": "10",
> >   "fee_rate_bps": "0",
> >   "price": "0.52",
> >   "status": "MATCHED",
> >   "match_time": "1782753357",
> >   "last_update": "1782753357",
> >   "outcome": "Yes",
> >   "owner": "<clob_api_key>",
> >   "trade_owner": "<clob_api_key>",
> >   "maker_address": "<maker_address>",
> >   "transaction_hash": "",
> >   "bucket_index": 0,
> >   "maker_orders": [
> >     {
> >       "order_id": "<maker_order_id>",
> >       "owner": "<maker_clob_api_key>",
> >       "maker_address": "<maker_address>",
> >       "matched_amount": "10",
> >       "price": "0.52",
> >       "fee_rate_bps": "0",
> >       "asset_id": "<asset_id>",
> >       "outcome": "Yes",
> >       "outcome_index": 0,
> >       "side": "SELL"
> >     }
> >   ],
> >   "trader_side": "TAKER",
> >   "timestamp": "1782753357257"
> > }
> > ```
> >
> > 状态为 `MATCHED` 时，`transaction_hash` 为空字符串。交易哈希随 `CONFIRMED` 更新送达。
>
> 使用订单事件中的 `size_matched` 跟踪累计成交量。对于单笔成交，按
> `taker_order_id` 或 `maker_orders[].order_id` 将交易事件关联到订单。
> `associate_trades` 可能缺失、为 `null` 或为空，不能据此判断订单是否成交。
>
> 如需仅接收选定市场的更新，请在初始订阅帧中包含其条件 ID：
>
> ```json theme={null}
> {
>   "auth": {
>     "apiKey": "<clob_api_key>",
>     "secret": "<clob_api_secret>",
>     "passphrase": "<clob_api_passphrase>"
>   },
>   "markets": ["<condition_id>"],
>   "type": "user"
> }
> ```
>
> 你可以在不重新连接的情况下添加或移除市场筛选条件：
>
> ```json Subscribe theme={null}
> {
>   "operation": "subscribe",
>   "markets": ["<condition_id>"]
> }
> ```
>
> ```json Unsubscribe theme={null}
> {
>   "operation": "unsubscribe",
>   "markets": ["<condition_id>"]
> }
> ```
>
> 如果短时间内收到大量事件，处理速度跟不上时连接可能会断开。重连并重新发送订阅后，请[核对断线期间的账户变动](#重新连接后恢复)。

## 理解订单更新

订单更新会告诉你订单何时挂单、成交或被取消。如果订单进入撮合延迟窗口，延迟结束后可通过更新判断实际成交量和仍在挂单的数量。

| 更新 | 含义 |
| - | - |
| 下单 | 交易所已接受订单。如果订单一进入市场就全部成交，下单通知也是该订单的最后一次更新。 |
| 成交更新 | 订单已部分或全部成交。 |
| 取消 | 只有剩余数量被取消。如果新订单部分成交后立即取消剩余数量，取消通知可能是唯一的订单更新。 |

## 理解交易更新

一笔订单可能与多笔挂单成交。你可能先收到交易的结算结果，再收到撮合通知。

**1. 识别交易**

按交易 ID 查找或创建记录，即使下单请求尚未返回。

**2. 记录成交明细**

分别记录与各笔挂单成交的数量。多笔成交可能属于同一笔交易。

**3. 保留结算结果**

收到确认时，把交易哈希与交易一起保存。如果结算失败，记录失败状态。即使之后才收到撮合通知，也要保留已经收到的结算结果。

## 重新连接后恢复

用户流重新连接后，请[获取未成交订单和近期交易](https://docs.polymarket.com/cn/trading/manage-orders.md)，核对断线期间可能错过的账户变动。


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
