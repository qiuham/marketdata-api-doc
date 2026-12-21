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
source_url: 'https://docs.polymarket.com/trading/realtime-order-updates'
updated_at: 2026-12-21
---

# Real-Time Order Updates

> React to authenticated order and trade activity as it happens.

Use real-time order updates to keep your view of a trading account current
without polling. The user stream reports changes to the account's orders and
the trades created when those orders match. For public order-book and market updates, see [Real-Time
Data](https://docs.polymarket.com/market-data/realtime-data.md).

> [!NOTE]
>
> Before subscribing, authenticate the account whose activity you want to
> monitor. See [Wallets and Authentication](https://docs.polymarket.com/trading/wallets-auth.md).

## User Stream

Follow all orders and trades for an account, or choose individual markets
to monitor.

> [tab] TypeScript
>
> Given a `SecureClient`, subscribe to the `user` topic:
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
> > [accordion] User Events
> >
> > #### Order Update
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
> > For an incoming order, read `orderEventType` together with `status`:
> >
> > * `PLACEMENT` with `MATCHED`: the order filled completely on entry.
> > * `CANCELLATION` with `MATCHED`: part filled and the remainder was canceled.
> >   This can be the only order event you receive.
> > * `CANCELLATION` with `CANCELED`: the incoming order was canceled without a fill.
> >
> > #### Trade Update
> >
> > ```ts UserTradeEvent Type theme={null}
> > type TradeMakerOrder = {
> >   orderId: string;
> >   owner: string;
> >   makerAddress?: string | null;
> >   matchedAmount: DecimalString;
> >   price: DecimalString;
> >   feeRateBps?: DecimalString | null; // deprecated, not the fee charged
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
> >     feeRateBps?: DecimalString | null; // deprecated, not the fee charged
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
> > For new trades, `TRADE_STATUS_MATCHED` reports the fill and
> > `TRADE_STATUS_CONFIRMED` or `TRADE_STATUS_FAILED` reports the settlement result.
> > On confirmation, read `event.payload.transactionHash`.
>
> Use `sizeMatched` on order updates for cumulative filled quantity. For
> individual fills, match trade updates by `takerOrderId` or
> `makerOrders[].orderId`. `associateTrades` may be absent or empty; neither
> means the order has no fills.
>
> To receive updates only for selected markets, pass their condition IDs in
> `markets`:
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
> Given an `AsyncSecureClient`, subscribe with `UserSpec`.
> Real-time subscriptions are not available from the synchronous
> `SecureClient`.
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
> > [accordion] User Events
> >
> > #### Order Update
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
> > For an incoming order, read `order_event_type` together with `status`:
> >
> > * `PLACEMENT` with `MATCHED`: the order filled completely on entry.
> > * `CANCELLATION` with `MATCHED`: part filled and the remainder was canceled.
> >   This can be the only order event you receive.
> > * `CANCELLATION` with `CANCELED`: the incoming order was canceled without a fill.
> >
> > #### Trade Update
> >
> > ```python UserTradeEvent Type theme={null}
> > class UserTradeMakerOrder:
> >     order_id: str
> >     owner: str
> >     maker_address: str | None
> >     matched_amount: Decimal
> >     price: Decimal
> >     fee_rate_bps: Decimal | None  # deprecated, not the fee charged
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
> >     fee_rate_bps: Decimal | None  # deprecated, not the fee charged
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
> > For new trades, `MATCHED` reports the fill and `CONFIRMED` or `FAILED` reports
> > the settlement result. On confirmation, read `event.payload.transaction_hash`.
>
> Use `size_matched` on order updates for cumulative filled quantity. For
> individual fills, match trade updates by `taker_order_id` or
> `maker_orders[].order_id`. `associate_trades` may be absent or empty; neither
> means the order has no fills.
>
> To receive updates only for selected markets, pass their condition IDs to
> `UserSpec`:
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
> Connect to the authenticated user WebSocket:
>
> ```text theme={null}
> wss://ws-subscriptions-clob.polymarket.com/ws/user
> ```
>
> > [!NOTE]
> >
> > The user WebSocket uses an application-level heartbeat. Send the text frame
> > `PING` every 10 seconds. The server replies with `PONG`.
>
> Send the `user` subscription frame immediately after connecting. The server
> can close an unsubscribed connection. Use the credentials from
> [API Authentication](https://docs.polymarket.com/getting-started/api.md#authentication):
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
> > Keep CLOB API credentials in a server environment. Never expose them in
> > client-side code.
>
> On the wire, `event_type` distinguishes order and trade events. For an
> order event, `type` identifies whether the order was placed, updated, or
> canceled.
>
> > [accordion] User Events
> >
> > #### Order Update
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
> > For an incoming order, read `type` together with `status`:
> >
> > * `PLACEMENT` with `MATCHED`: the order filled completely on entry.
> > * `CANCELLATION` with `MATCHED`: part filled and the remainder was canceled.
> >   This can be the only order event you receive.
> > * `CANCELLATION` with `CANCELED`: the incoming order was canceled without a fill.
> >
> > #### Trade Update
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
> > A `MATCHED` trade has an empty `transaction_hash`. The hash arrives with
> > `CONFIRMED`.
>
> Use `size_matched` on order events for cumulative filled quantity. For
> individual fills, match trade events by `taker_order_id` or
> `maker_orders[].order_id`. `associate_trades` may be absent, `null`, or empty;
> none of these means the order has no fills.
>
> To receive updates only for selected markets, include their condition IDs
> in the initial subscription frame:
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
> You can add or remove market filters without reconnecting:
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
> A burst of events can disconnect a slow consumer. Reconnect, resend your
> subscription, then [reconcile missed activity](#recover-after-reconnecting).

## Understand Order Updates

Order updates tell you when an order starts resting, fills, or is canceled. If
an order was accepted into a delay, use the update at release to find out how
much filled and whether any quantity is still open.

| Update | Meaning |
| - | - |
| Placement | The exchange accepted the order. A placement for an order that filled completely on entry is its final order update. |
| Update | Some or all of the order matched. |
| Cancellation | Only the remaining quantity was canceled. After a partial fill on entry, this can be the only order update. |

## Understand Trade Updates

An order can fill against several makers, and you may learn that a trade
has settled before you hear about the match.

**1. Identify the Trade**

Use the trade ID to find or create its record, even if you are still waiting
for the order submission to finish.

**2. Record the Fills**

Record the quantity filled against each maker. Several fills can belong to
the same trade.

**3. Keep the Settlement Result**

On confirmation, save the transaction hash with the trade. On failure,
record the failed settlement. Keep that result if the match update arrives
later.

## Recover After Reconnecting

Once the user stream reconnects, [fetch open orders and recent trades](https://docs.polymarket.com/trading/manage-orders.md)
to reconcile changes you may have missed while disconnected.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
