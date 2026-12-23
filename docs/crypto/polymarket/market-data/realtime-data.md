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
source_url: 'https://docs.polymarket.com/market-data/realtime-data'
updated_at: 2026-12-23
---

# Real-Time Data

> Keep market data current with Polymarket's real-time feeds.

Use Polymarket's real-time feeds to react as market conditions and related data
change. They keep the public market data your application depends on current
without repeated polling. For authenticated order and trade updates, see
[Real-Time Order Updates](https://docs.polymarket.com/trading/realtime-order-updates.md).

## Market Stream

Use the market stream to keep your application in sync with changes to a
market's order book and trading state.

> [tab] TypeScript
>
> The unified SDK uses `assetId` for an outcome's trading identifier: a token
> ID for a CTF market or a position ID for a Polymarket Protocol V2 market.
> Use the identifier exposed for that outcome.
>
> Given a `PublicClient` or `SecureClient`, subscribe to the `market` topic with one or
> more outcome IDs:
>
> ```ts theme={null}
> const assetId = "<asset_id>";
>
> const stream = await client.subscribe([
>   {
>     topic: "market",
>     assetIds: [assetId],
>   },
> ]);
>
> for await (const event of stream) {
>   switch (event.type) {
>     case "book":
>       // event: MarketBookEvent
>       break;
>     case "price_change":
>       // event: MarketPriceChangeEvent
>       break;
>     case "last_trade_price":
>       // event: MarketLastTradePriceEvent
>       break;
>     case "tick_size_change":
>       // event: MarketTickSizeChangeEvent
>       break;
>   }
> }
> ```
>
> > [accordion] Standard Market Events
> >
> > #### Order Book
> >
> > ```ts MarketBookEvent Type theme={null}
> > type OrderBookLevel = {
> >   price: DecimalString;
> >   size: DecimalString;
> > };
> >
> > type MarketBookEvent = {
> >   topic: "market";
> >   type: "book";
> >   payload: {
> >     conditionId: ConditionId;
> >     assetId: ClobAssetId;
> >     bids: OrderBookLevel[];
> >     asks: OrderBookLevel[];
> >     sequence?: { epoch: string; value: number };
> >     hash?: string | null;
> >     timestamp?: string | null;
> >     minOrderSize?: DecimalString | null;
> >     tickSize?: DecimalString | null;
> >     negRisk?: boolean | null;
> >     lastTradePrice?: DecimalString | null;
> >   };
> > };
> > ```
> >
> > ```json MarketBookEvent Example theme={null}
> > {
> >   "topic": "market",
> >   "type": "book",
> >   "payload": {
> >     "conditionId": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >     "assetId": "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >     "bids": [{ "price": "0.08", "size": "33343.4" }],
> >     "asks": [{ "price": "0.09", "size": "163939.58" }],
> >     "hash": "0xabc123…",
> >     "timestamp": "1782753357257"
> >   }
> > }
> > ```
> >
> > #### Price Change
> >
> > ```ts MarketPriceChangeEvent Type theme={null}
> > type PriceChange = {
> >   assetId: ClobAssetId;
> >   price: DecimalString;
> >   size: DecimalString;
> >   side: OrderSide;
> >   hash?: string | null;
> >   sequence?: { epoch: string; value: number };
> >   bestBid?: DecimalString | null;
> >   bestAsk?: DecimalString | null;
> > };
> >
> > type MarketPriceChangeEvent = {
> >   topic: "market";
> >   type: "price_change";
> >   payload: {
> >     conditionId: ConditionId;
> >     priceChanges: PriceChange[];
> >     timestamp?: string | null;
> >   };
> > };
> > ```
> >
> > ```json MarketPriceChangeEvent Example theme={null}
> > {
> >   "topic": "market",
> >   "type": "price_change",
> >   "payload": {
> >     "conditionId": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >     "priceChanges": [
> >       {
> >         "assetId": "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >         "price": "0.08",
> >         "size": "33343.4",
> >         "side": "BUY",
> >         "sequence": {
> >           "epoch": "019b1a6e-4c2f-7a3d-8e51-3f9c0b7d2a64",
> >           "value": 42
> >         },
> >         "hash": "56621a121a47ed9333273e21c83b660cff37ae50",
> >         "bestBid": "0.08",
> >         "bestAsk": "0.09"
> >       }
> >     ],
> >     "timestamp": "1782753357257"
> >   }
> > }
> > ```
> >
> > Read `event.payload.sequence` on a book snapshot and `change.sequence` on each
> > entry in `event.payload.priceChanges`. The `epoch` changes when the publisher restarts. Compare `value` only within an epoch.
> > A subscription snapshot can omit `sequence`.
> >
> > If this stream misses a change, close the single-outcome subscription with
> > `await stream.close()` and call `client.subscribe()` again for the same outcome.
> > Wait for its new `book` event before applying further changes.
> >
> > #### Last Trade Price
> >
> > ```ts MarketLastTradePriceEvent Type theme={null}
> > type MarketLastTradePriceEvent = {
> >   topic: "market";
> >   type: "last_trade_price";
> >   payload: {
> >     conditionId: ConditionId;
> >     assetId: ClobAssetId;
> >     price: DecimalString;
> >     size?: DecimalString | null;
> >     feeRateBps?: DecimalString | null; // deprecated, not the fee charged
> >     side: OrderSide;
> >     timestamp?: string | null;
> >     transactionHash?: string | null;
> >   };
> > };
> > ```
> >
> > ```json MarketLastTradePriceEvent Example theme={null}
> > {
> >   "topic": "market",
> >   "type": "last_trade_price",
> >   "payload": {
> >     "conditionId": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >     "assetId": "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >     "price": "0.08",
> >     "size": "219.217767",
> >     "feeRateBps": "0",
> >     "side": "SELL",
> >     "timestamp": "1782753357257",
> >     "transactionHash": "0xeeefff…"
> >   }
> > }
> > ```
> >
> > #### Tick Size Change
> >
> > ```ts MarketTickSizeChangeEvent Type theme={null}
> > type MarketTickSizeChangeEvent = {
> >   topic: "market";
> >   type: "tick_size_change";
> >   payload: {
> >     conditionId: ConditionId;
> >     assetId: ClobAssetId;
> >     oldTickSize?: DecimalString | null;
> >     newTickSize: DecimalString;
> >     timestamp?: string | null;
> >   };
> > };
> > ```
> >
> > ```json MarketTickSizeChangeEvent Example theme={null}
> > {
> >   "topic": "market",
> >   "type": "tick_size_change",
> >   "payload": {
> >     "conditionId": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >     "assetId": "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >     "oldTickSize": "0.01",
> >     "newTickSize": "0.001",
> >     "timestamp": "1782753357257"
> >   }
> > }
> > ```
>
> Enable `customFeatureEnabled` to include top-of-book and market lifecycle
> updates:
>
> ```ts theme={null}
> const stream = await client.subscribe([
>   {
>     topic: "market",
>     assetIds: [assetId],
>     customFeatureEnabled: true,
>   },
> ]);
>
> for await (const event of stream) {
>   switch (event.type) {
>     case "book":
>       // event: MarketBookEvent
>       break;
>     case "price_change":
>       // event: MarketPriceChangeEvent
>       break;
>     case "last_trade_price":
>       // event: MarketLastTradePriceEvent
>       break;
>     case "tick_size_change":
>       // event: MarketTickSizeChangeEvent
>       break;
>     case "best_bid_ask":
>       // event: MarketBestBidAskEvent
>       break;
>     case "new_market":
>       // event: NewMarketEvent
>       break;
>     case "market_resolved":
>       // event: MarketResolvedEvent
>       break;
>   }
> }
> ```
>
> > [accordion] Additional Market Events
> >
> > #### Best Bid and Ask
> >
> > ```ts MarketBestBidAskEvent Type theme={null}
> > type MarketBestBidAskEvent = {
> >   topic: "market";
> >   type: "best_bid_ask";
> >   payload: {
> >     conditionId: ConditionId;
> >     assetId: ClobAssetId;
> >     bestBid?: DecimalString | null;
> >     bestAsk?: DecimalString | null;
> >     spread?: DecimalString | null;
> >     timestamp?: string | null;
> >   };
> > };
> > ```
> >
> > ```json MarketBestBidAskEvent Example theme={null}
> > {
> >   "topic": "market",
> >   "type": "best_bid_ask",
> >   "payload": {
> >     "conditionId": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >     "assetId": "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >     "bestBid": "0.08",
> >     "bestAsk": "0.09",
> >     "spread": "0.01",
> >     "timestamp": "1782753357257"
> >   }
> > }
> > ```
> >
> > #### New Market
> >
> > ```ts NewMarketEvent Type theme={null}
> > type NewMarketEvent = {
> >   topic: "market";
> >   type: "new_market";
> >   payload: {
> >     id: string;
> >     question?: string | null;
> >     market: string;
> >     slug?: string | null;
> >     description?: string | null;
> >     assetIds?: ClobAssetId[] | null;
> >     outcomes?: string[] | null;
> >     eventMessage?: {
> >       id: string;
> >       ticker?: string | null;
> >       slug?: string | null;
> >       title?: string | null;
> >       description?: string | null;
> >     } | null;
> >     timestamp?: string | null;
> >     tags?: string[] | null;
> >     conditionId?: ConditionId | null;
> >     active?: boolean | null;
> >     clobTokenIds?: string[] | null;
> >     sportsMarketType?: string | null;
> >     line?: DecimalString | null;
> >     gameStartTime?: IsoDateTimeString | null;
> >     orderPriceMinTickSize?: DecimalString | null;
> >     groupItemTitle?: string | null;
> >     takerBaseFee?: DecimalString | null;
> >     feesEnabled?: boolean | null;
> >     feeSchedule?: unknown;
> >   };
> > };
> > ```
> >
> > ```json NewMarketEvent Example theme={null}
> > {
> >   "topic": "market",
> >   "type": "new_market",
> >   "payload": {
> >     "id": "123456",
> >     "market": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >     "question": "Will the US confirm that aliens exist before 2027?",
> >     "slug": "will-the-us-confirm-that-aliens-exist-before-2027",
> >     "assetIds": [
> >       "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >       "7305630249804085635496399869905769372294302716159034447326228509068694952392"
> >     ],
> >     "outcomes": ["Yes", "No"],
> >     "active": true,
> >     "timestamp": "1782753357257"
> >   }
> > }
> > ```
> >
> > #### Market Resolved
> >
> > ```ts MarketResolvedEvent Type theme={null}
> > type MarketResolvedEvent = {
> >   topic: "market";
> >   type: "market_resolved";
> >   payload: {
> >     id: string;
> >     conditionId: ConditionId;
> >     assetIds?: ClobAssetId[] | null;
> >     winningAssetId?: ClobAssetId | null;
> >     winningOutcome?: string | null;
> >     eventMessage?: {
> >       id: string;
> >       ticker?: string | null;
> >       slug?: string | null;
> >       title?: string | null;
> >       description?: string | null;
> >     } | null;
> >     timestamp?: string | null;
> >     tags?: string[] | null;
> >   };
> > };
> > ```
> >
> > ```json MarketResolvedEvent Example theme={null}
> > {
> >   "topic": "market",
> >   "type": "market_resolved",
> >   "payload": {
> >     "id": "123456",
> >     "conditionId": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >     "assetIds": [
> >       "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >       "7305630249804085635496399869905769372294302716159034447326228509068694952392"
> >     ],
> >     "winningAssetId": "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >     "winningOutcome": "Yes",
> >     "timestamp": "1782753357257"
> >   }
> > }
> > ```

> [tab] Python
>
> The unified SDK uses `asset_id` for an outcome's trading identifier: a token
> ID for a CTF market or a position ID for a Polymarket Protocol V2 market.
> Use the identifier exposed for that outcome.
>
> Given an `AsyncPublicClient` or `AsyncSecureClient`, subscribe to the market
> stream with a `MarketSpec` containing one or more outcome IDs:
>
> ```python theme={null}
> from polymarket.streams import MarketSpec
>
> asset_id = "<asset_id>"
>
> async with await client.subscribe(
>     MarketSpec(asset_ids=[asset_id]),
> ) as stream:
>     async for event in stream:
>         if event.type == "book":
>             ...  # event: MarketBookEvent
>         elif event.type == "price_change":
>             ...  # event: MarketPriceChangeEvent
>         elif event.type == "last_trade_price":
>             ...  # event: MarketLastTradePriceEvent
>         elif event.type == "tick_size_change":
>             ...  # event: MarketTickSizeChangeEvent
> ```
>
> > [accordion] Standard Market Events
> >
> > #### Order Book
> >
> > ```python MarketBookEvent Type theme={null}
> > class OrderBookLevel:
> >     price: Decimal
> >     size: Decimal
> >
> > class OrderBookSequence:
> >     epoch: str
> >     value: int
> >
> > class MarketBookPayload:
> >     condition_id: ConditionId
> >     asset_id: ClobAssetId
> >     bids: tuple[OrderBookLevel, ...]
> >     asks: tuple[OrderBookLevel, ...]
> >     sequence: OrderBookSequence | None
> >     hash: str | None
> >     timestamp: datetime | None
> >     min_order_size: Decimal | None
> >     tick_size: Decimal | None
> >     neg_risk: bool | None
> >     last_trade_price: Decimal | None
> >
> > class MarketBookEvent:
> >     topic: Literal["market"]
> >     type: Literal["book"]
> >     payload: MarketBookPayload
> > ```
> >
> > ```json MarketBookEvent Example theme={null}
> > {
> >   "topic": "market",
> >   "type": "book",
> >   "payload": {
> >     "condition_id": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >     "asset_id": "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >     "bids": [{ "price": "0.08", "size": "33343.4" }],
> >     "asks": [{ "price": "0.09", "size": "163939.58" }],
> >     "hash": "0xabc123…",
> >     "timestamp": "2026-06-29T17:15:57.257000Z"
> >   }
> > }
> > ```
> >
> > #### Price Change
> >
> > ```python MarketPriceChangeEvent Type theme={null}
> > class PriceChange:
> >     asset_id: ClobAssetId
> >     price: Decimal
> >     size: Decimal
> >     side: Literal["BUY", "SELL"]
> >     sequence: OrderBookSequence | None
> >     hash: str | None
> >     best_bid: Decimal | None
> >     best_ask: Decimal | None
> >
> > class MarketPriceChangePayload:
> >     condition_id: ConditionId
> >     price_changes: tuple[PriceChange, ...]
> >     timestamp: datetime | None
> >
> > class MarketPriceChangeEvent:
> >     topic: Literal["market"]
> >     type: Literal["price_change"]
> >     payload: MarketPriceChangePayload
> > ```
> >
> > ```json MarketPriceChangeEvent Example theme={null}
> > {
> >   "topic": "market",
> >   "type": "price_change",
> >   "payload": {
> >     "condition_id": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >     "price_changes": [
> >       {
> >         "asset_id": "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >         "price": "0.08",
> >         "size": "33343.4",
> >         "side": "BUY",
> >         "sequence": {
> >           "epoch": "019b1a6e-4c2f-7a3d-8e51-3f9c0b7d2a64",
> >           "value": 42
> >         },
> >         "hash": "56621a121a47ed9333273e21c83b660cff37ae50",
> >         "best_bid": "0.08",
> >         "best_ask": "0.09"
> >       }
> >     ],
> >     "timestamp": "2026-06-29T17:15:57.257000Z"
> >   }
> > }
> > ```
> >
> > Read `event.payload.sequence` on a book snapshot and `change.sequence` on each
> > entry in `event.payload.price_changes`. The `epoch` changes when the publisher restarts. Compare `value` only within an epoch.
> > On a subscription snapshot, `sequence` can be `None`.
> >
> > If this stream misses a change, exit the `async with` block and subscribe again
> > with the same `MarketSpec`. Wait for the new `book` event before applying
> > further changes.
> >
> > #### Last Trade Price
> >
> > ```python MarketLastTradePriceEvent Type theme={null}
> > class MarketLastTradePricePayload:
> >     condition_id: ConditionId
> >     asset_id: ClobAssetId
> >     price: Decimal
> >     size: Decimal | None
> >     side: Literal["BUY", "SELL"]
> >     fee_rate_bps: Decimal | None  # deprecated, not the fee charged
> >     transaction_hash: str | None
> >     timestamp: datetime | None
> >
> > class MarketLastTradePriceEvent:
> >     topic: Literal["market"]
> >     type: Literal["last_trade_price"]
> >     payload: MarketLastTradePricePayload
> > ```
> >
> > ```json MarketLastTradePriceEvent Example theme={null}
> > {
> >   "topic": "market",
> >   "type": "last_trade_price",
> >   "payload": {
> >     "condition_id": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >     "asset_id": "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >     "price": "0.08",
> >     "size": "219.217767",
> >     "side": "SELL",
> >     "fee_rate_bps": "0",
> >     "transaction_hash": "0xeeefff…",
> >     "timestamp": "2026-06-29T17:15:57.257000Z"
> >   }
> > }
> > ```
> >
> > #### Tick Size Change
> >
> > ```python MarketTickSizeChangeEvent Type theme={null}
> > class MarketTickSizeChangePayload:
> >     condition_id: ConditionId
> >     asset_id: ClobAssetId
> >     old_tick_size: Decimal | None
> >     new_tick_size: Decimal
> >     timestamp: datetime | None
> >
> > class MarketTickSizeChangeEvent:
> >     topic: Literal["market"]
> >     type: Literal["tick_size_change"]
> >     payload: MarketTickSizeChangePayload
> > ```
> >
> > ```json MarketTickSizeChangeEvent Example theme={null}
> > {
> >   "topic": "market",
> >   "type": "tick_size_change",
> >   "payload": {
> >     "condition_id": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >     "asset_id": "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >     "old_tick_size": "0.01",
> >     "new_tick_size": "0.001",
> >     "timestamp": "2026-06-29T17:15:57.257000Z"
> >   }
> > }
> > ```
>
> Enable `custom_feature_enabled` to include top-of-book and market lifecycle
> updates:
>
> ```python theme={null}
> async with await client.subscribe(
>     MarketSpec(asset_ids=[asset_id], custom_feature_enabled=True),
> ) as stream:
>     async for event in stream:
>         if event.type == "book":
>             ...  # event: MarketBookEvent
>         elif event.type == "price_change":
>             ...  # event: MarketPriceChangeEvent
>         elif event.type == "last_trade_price":
>             ...  # event: MarketLastTradePriceEvent
>         elif event.type == "tick_size_change":
>             ...  # event: MarketTickSizeChangeEvent
>         elif event.type == "best_bid_ask":
>             ...  # event: MarketBestBidAskEvent
>         elif event.type == "new_market":
>             ...  # event: NewMarketEvent
>         elif event.type == "market_resolved":
>             ...  # event: MarketResolvedEvent
> ```
>
> > [accordion] Additional Market Events
> >
> > #### Best Bid and Ask
> >
> > ```python MarketBestBidAskEvent Type theme={null}
> > class MarketBestBidAskPayload:
> >     condition_id: ConditionId
> >     asset_id: ClobAssetId
> >     best_bid: Decimal | None
> >     best_ask: Decimal | None
> >     spread: Decimal | None
> >     timestamp: datetime | None
> >
> > class MarketBestBidAskEvent:
> >     topic: Literal["market"]
> >     type: Literal["best_bid_ask"]
> >     payload: MarketBestBidAskPayload
> > ```
> >
> > ```json MarketBestBidAskEvent Example theme={null}
> > {
> >   "topic": "market",
> >   "type": "best_bid_ask",
> >   "payload": {
> >     "condition_id": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >     "asset_id": "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >     "best_bid": "0.08",
> >     "best_ask": "0.09",
> >     "spread": "0.01",
> >     "timestamp": "2026-06-29T17:15:57.257000Z"
> >   }
> > }
> > ```
> >
> > #### New Market
> >
> > ```python NewMarketEvent Type theme={null}
> > class MarketEventMessage:
> >     id: str
> >     ticker: str | None
> >     slug: str | None
> >     title: str | None
> >     description: str | None
> >
> > class NewMarketPayload:
> >     id: str
> >     market: str
> >     question: str | None
> >     slug: str | None
> >     description: str | None
> >     asset_ids: tuple[ClobAssetId, ...] | None
> >     outcomes: tuple[str, ...] | None
> >     event_message: MarketEventMessage | None
> >     timestamp: datetime | None
> >     tags: tuple[str, ...] | None
> >     condition_id: ConditionId | None
> >     active: bool | None
> >     clob_token_ids: tuple[str, ...] | None
> >     sports_market_type: str | None
> >     line: Decimal | None
> >     game_start_time: datetime | None
> >     order_price_min_tick_size: Decimal | None
> >     group_item_title: str | None
> >     taker_base_fee: Decimal | None  # deprecated, not a fee rate
> >     fees_enabled: bool | None
> >     fee_schedule: object | None
> >
> > class NewMarketEvent:
> >     topic: Literal["market"]
> >     type: Literal["new_market"]
> >     payload: NewMarketPayload
> > ```
> >
> > ```json NewMarketEvent Example theme={null}
> > {
> >   "topic": "market",
> >   "type": "new_market",
> >   "payload": {
> >     "id": "123456",
> >     "market": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >     "question": "Will the US confirm that aliens exist before 2027?",
> >     "slug": "will-the-us-confirm-that-aliens-exist-before-2027",
> >     "asset_ids": [
> >       "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >       "7305630249804085635496399869905769372294302716159034447326228509068694952392"
> >     ],
> >     "outcomes": ["Yes", "No"],
> >     "active": true,
> >     "timestamp": "2026-06-29T17:15:57.257000Z"
> >   }
> > }
> > ```
> >
> > #### Market Resolved
> >
> > ```python MarketResolvedEvent Type theme={null}
> > class MarketResolvedPayload:
> >     id: str
> >     condition_id: ConditionId
> >     asset_ids: tuple[ClobAssetId, ...] | None
> >     winning_asset_id: ClobAssetId | None
> >     winning_outcome: str | None
> >     event_message: MarketEventMessage | None
> >     timestamp: datetime | None
> >     tags: tuple[str, ...] | None
> >
> > class MarketResolvedEvent:
> >     topic: Literal["market"]
> >     type: Literal["market_resolved"]
> >     payload: MarketResolvedPayload
> > ```
> >
> > ```json MarketResolvedEvent Example theme={null}
> > {
> >   "topic": "market",
> >   "type": "market_resolved",
> >   "payload": {
> >     "id": "123456",
> >     "condition_id": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >     "asset_ids": [
> >       "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >       "7305630249804085635496399869905769372294302716159034447326228509068694952392"
> >     ],
> >     "winning_asset_id": "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >     "winning_outcome": "Yes",
> >     "timestamp": "2026-06-29T17:15:57.257000Z"
> >   }
> > }
> > ```

> [tab] API
>
> Connect to the market WebSocket:
>
> ```text theme={null}
> wss://ws-subscriptions-clob.polymarket.com/ws/market
> ```
>
> > [!NOTE]
> >
> > The market WebSocket uses an application-level heartbeat. Send the text frame
> > `PING` every 10 seconds; the server replies with `PONG`.
>
> Once connected, send a `market` subscription frame with one or more outcome
> IDs:
>
> ```json theme={null}
> {
>   "assets_ids": ["<asset_id>"],
>   "type": "market"
> }
> ```
>
> > [accordion] Standard Market Events
> >
> > #### Order Book
> >
> > After the hash change, we plan to add `epoch` and `seq` to each book in the
> > snapshot array sent when you subscribe or add outcomes. This example shows
> > one such book. During rollout, accept snapshots without these fields even
> > when `hash` is empty.
> >
> > ```json theme={null}
> > {
> >   "event_type": "book",
> >   "market": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >   "asset_id": "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >   "timestamp": "1797609900000",
> >   "epoch": "019b1a6e-4c2f-7a3d-8e51-3f9c0b7d2a64",
> >   "seq": 41,
> >   "hash": "",
> >   "bids": [
> >     { "price": "0.08", "size": "33343.4" },
> >     { "price": "0.09", "size": "163939.58" }
> >   ],
> >   "asks": [
> >     { "price": "0.99", "size": "218442.27" },
> >     { "price": "0.98", "size": "13229.55" }
> >   ]
> > }
> > ```
> >
> > #### Price Change
> >
> > The next change for this asset in the same epoch advances `seq` from 41 to 42.
> >
> > ```json theme={null}
> > {
> >   "event_type": "price_change",
> >   "market": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >   "price_changes": [
> >     {
> >       "asset_id": "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >       "price": "0.08",
> >       "size": "33400",
> >       "side": "BUY",
> >       "hash": "",
> >       "best_bid": "0.09",
> >       "best_ask": "0.98",
> >       "epoch": "019b1a6e-4c2f-7a3d-8e51-3f9c0b7d2a64",
> >       "seq": 42
> >     }
> >   ],
> >   "timestamp": "1797609900001"
> > }
> > ```
> >
> > On a `book`, `seq` is the last change included in the snapshot. On each
> > `price_changes[]` entry, it identifies that level change. Compare numbers
> > within the same `epoch`, which changes when the publisher restarts.
> >
> > #### Last Trade Price
> >
> > ```json theme={null}
> > {
> >   "event_type": "last_trade_price",
> >   "market": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >   "asset_id": "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >   "price": "0.08",
> >   "size": "219.217767",
> >   "fee_rate_bps": "0",
> >   "side": "SELL",
> >   "timestamp": "1782753357257",
> >   "transaction_hash": "0xeeefff…"
> > }
> > ```
> >
> > #### Tick Size Change
> >
> > ```json theme={null}
> > {
> >   "event_type": "tick_size_change",
> >   "market": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >   "asset_id": "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >   "old_tick_size": "0.01",
> >   "new_tick_size": "0.001",
> >   "timestamp": "1782753357257"
> > }
> > ```
>
> Enable `custom_feature_enabled` to include top-of-book and market lifecycle
> updates:
>
> ```json theme={null}
> {
>   "assets_ids": ["<asset_id>"],
>   "type": "market",
>   "custom_feature_enabled": true
> }
> ```
>
> > [accordion] Additional Market Events
> >
> > #### Best Bid and Ask
> >
> > ```json theme={null}
> > {
> >   "event_type": "best_bid_ask",
> >   "market": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >   "asset_id": "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >   "best_bid": "0.08",
> >   "best_ask": "0.09",
> >   "spread": "0.01",
> >   "timestamp": "1782753357257"
> > }
> > ```
> >
> > #### New Market
> >
> > ```json theme={null}
> > {
> >   "event_type": "new_market",
> >   "id": "123456",
> >   "question": "Will the US confirm that aliens exist before 2027?",
> >   "market": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >   "slug": "will-the-us-confirm-that-aliens-exist-before-2027",
> >   "assets_ids": [
> >     "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >     "7305630249804085635496399869905769372294302716159034447326228509068694952392"
> >   ],
> >   "outcomes": ["Yes", "No"],
> >   "timestamp": "1782753357257"
> > }
> > ```
> >
> > #### Market Resolved
> >
> > ```json theme={null}
> > {
> >   "event_type": "market_resolved",
> >   "id": "123456",
> >   "market": "0x747dc809fb79e1b05be09c42d6179459a58de2ef3e40f02484a4e1260f741f75",
> >   "assets_ids": [
> >     "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >     "7305630249804085635496399869905769372294302716159034447326228509068694952392"
> >   ],
> >   "winning_asset_id": "107505882767731489358349912513945399560393482969656700824895970500493757150417",
> >   "winning_outcome": "Yes",
> >   "timestamp": "1782753357257"
> > }
> > ```
>
> You can add or remove outcome IDs without opening a new connection:
>
> ```json Subscribe theme={null}
> {
>   "assets_ids": ["<new_asset_id>"],
>   "operation": "subscribe"
> }
> ```
>
> ```json Unsubscribe theme={null}
> {
>   "assets_ids": ["<old_asset_id>"],
>   "operation": "unsubscribe"
> }
> ```
>
> `"initial_dump": false` only skips snapshots on the opening `market` frame. A
> subsequent `subscribe` frame ignores it and always sends a `book` snapshot for
> each outcome ID it adds. To rebuild one book, send `unsubscribe` and then
> `subscribe` for its outcome ID. Discard intervening changes until the new
> snapshot arrives.
>
> If you still verify the deprecated `hash`, check it after applying every entry
> for that outcome in a message. Skip an empty hash. On a mismatch, resubscribe
> to get a fresh stream snapshot.

### Keep a Local Order Book in Sync

Track the bids and asks for each outcome separately. A change on one side of a
binary market and its mirror on the other outcome share a sequence number.

**1. Start From a Snapshot**

Replace the local bids and asks with the snapshot. Record its epoch and
sequence number, including zero. If the snapshot covers changes through 41,
skip changes through 41 in the same epoch and apply 42. If 43 arrives
first, resubscribe.

If the snapshot has no sequence number, clear the old position and apply
changes in arrival order. Start tracking from the first numbered change.
You cannot detect a gap between the snapshot and that change.

**2. Apply Consecutive Changes**

If the last update was 42, apply 43. Skip any update numbered 42 or lower
from the same publisher run. Set the quantity at the affected price to the
new size. Remove the price level when its size reaches zero. A full snapshot
replaces the book unless it is older than your current position in the same
sequence.

**3. Recover After a Missed Change**

If 45 follows 43, you missed a change. Rebuild that outcome's book from a
fresh snapshot and ignore changes until it arrives. Do the same if the
publisher restarts its sequence or a change stops carrying a number. After a
disconnect, start every subscribed book from a fresh snapshot.

## Sports Stream

Use the sports stream to keep live game information current alongside sports
markets. Updates arrive when a game goes live, its score or period changes, or
it ends. NFL and CFB updates can also reflect possession changes.

> [!WARNING]
>
> Sports data is provided for informational purposes only. It may be delayed,
> contain errors, or omit recent events. Polymarket does not provide trading or
> investment advice, and this data should not be used as the basis for a trading
> decision.

> [tab] TypeScript
>
> Given a `PublicClient` or `SecureClient`, subscribe to the `sports` topic to receive
> every game update:
>
> ```ts theme={null}
> const stream = await client.subscribe([{ topic: "sports" }]);
>
> for await (const event of stream) {
>   // event: SportsEvent
> }
> ```
>
> > [accordion] Sports Event
> >
> > ```ts SportsEvent Type theme={null}
> > type SportsEvent = {
> >   topic: "sports";
> >   type: "sport_result";
> >   payload: {
> >     gameId: number;
> >     sportradarGameId?: string | null;
> >     slug?: string | null;
> >     leagueAbbreviation: string;
> >     homeTeam?: string | null;
> >     awayTeam?: string | null;
> >     status: string;
> >     live: boolean;
> >     ended: boolean;
> >     score: string;
> >     period?: string | null;
> >     elapsed?: string | null;
> >     finishedAt?: IsoDateTimeString | null;
> >     turn?: string | null;
> >   };
> > };
> > ```
> >
> > ```json SportsEvent Example theme={null}
> > {
> >   "topic": "sports",
> >   "type": "sport_result",
> >   "payload": {
> >     "gameId": 5127839,
> >     "leagueAbbreviation": "NBA",
> >     "homeTeam": "Los Angeles Lakers",
> >     "awayTeam": "Boston Celtics",
> >     "status": "InProgress",
> >     "live": true,
> >     "ended": false,
> >     "score": "98-94",
> >     "period": "Q4",
> >     "elapsed": "05:12"
> >   }
> > }
> > ```
> >
> > `score` is a combined `"<home>-<away>"` string, not separate home and away
> > fields.

> [tab] Python
>
> Given an `AsyncPublicClient` or `AsyncSecureClient`, subscribe with a
> `SportsSpec` to receive every game update:
>
> ```python theme={null}
> from polymarket.streams import SportsSpec
>
> async with await client.subscribe(SportsSpec()) as stream:
>     async for event in stream:
>         ...  # event: SportsEvent
> ```
>
> > [accordion] Sports Event
> >
> > ```python SportsEvent Type theme={null}
> > class SportsGameResult:
> >     game_id: int
> >     sportradar_game_id: str | None
> >     slug: str | None
> >     league_abbreviation: str
> >     home_team: str | None
> >     away_team: str | None
> >     status: str
> >     live: bool
> >     ended: bool
> >     score: str
> >     period: str | None
> >     elapsed: str | None
> >     finished_at: datetime | None
> >     turn: str | None
> >
> > class SportsResultEvent:
> >     topic: Literal["sports"]
> >     type: Literal["sport_result"]
> >     payload: SportsGameResult
> >
> > SportsEvent = SportsResultEvent
> > ```
> >
> > ```json SportsEvent Example theme={null}
> > {
> >   "topic": "sports",
> >   "type": "sport_result",
> >   "payload": {
> >     "game_id": 5127839,
> >     "league_abbreviation": "NBA",
> >     "home_team": "Los Angeles Lakers",
> >     "away_team": "Boston Celtics",
> >     "status": "InProgress",
> >     "live": true,
> >     "ended": false,
> >     "score": "98-94",
> >     "period": "Q4",
> >     "elapsed": "05:12"
> >   }
> > }
> > ```
> >
> > `score` is a combined `"<home>-<away>"` string, not separate home and away
> > fields.

> [tab] API
>
> Connect to the sports WebSocket:
>
> ```text theme={null}
> wss://sports-api.polymarket.com/ws
> ```
>
> > [!NOTE]
> >
> > The sports WebSocket uses an application-level heartbeat. The server sends the
> > text frame `ping` every 5 seconds; reply with `pong` within 10 seconds or the
> > server closes the connection.
>
> Once connected, the server starts streaming every game update. No
> subscription frame is required.
>
> > [accordion] Sports Event
> >
> > ```json theme={null}
> > {
> >   "gameId": 5127839,
> >   "leagueAbbreviation": "NBA",
> >   "homeTeam": "Los Angeles Lakers",
> >   "awayTeam": "Boston Celtics",
> >   "status": "InProgress",
> >   "live": true,
> >   "ended": false,
> >   "score": "98-94",
> >   "period": "Q4",
> >   "elapsed": "05:12"
> > }
> > ```
> >
> > Sports messages have no envelope or event-type field. Each message is the
> > game update object itself, and `score` is a combined `"<home>-<away>"`
> > string.

### Period Values

The meaning and format of a period depend on the sport:

| Values | Meaning |
| - | - |
| `1H`, `2H` | First or second half |
| `1Q`, `2Q`, `3Q`, `4Q` | Quarter |
| `HT` | Halftime |
| `FT` | Full time in regulation |
| `FT OT` | Full time after overtime |
| `FT NR` | Full time with no result |
| `End 1`, `End 2`, … | End of an MLB inning |
| `1/3`, `2/3`, `3/3` | Map number in a best-of-three series |
| `1/5`, `2/5`, … | Map number in a best-of-five series |

### Game Status Values

Status values vary by sport and are case-sensitive:

| Sport | Values |
| - | - |
| NFL | `Scheduled`, `InProgress`, `Final`, `F/OT`, `Suspended`, `Postponed`, `Delayed`, `Canceled`, `Forfeit`, `NotNecessary` |
| NHL | `Scheduled`, `InProgress`, `Final`, `F/OT`, `F/SO`, `Suspended`, `Postponed`, `Delayed`, `Canceled`, `Forfeit`, `NotNecessary` |
| MLB | `Scheduled`, `InProgress`, `Final`, `Suspended`, `Delayed`, `Postponed`, `Canceled`, `Forfeit`, `NotNecessary` |
| NBA and CBB | `Scheduled`, `InProgress`, `Final`, `F/OT`, `Suspended`, `Postponed`, `Delayed`, `Canceled`, `Forfeit`, `NotNecessary` |
| CFB | `Scheduled`, `InProgress`, `Final`, `F/OT`, `Suspended`, `Postponed`, `Delayed`, `Canceled`, `Forfeit` |
| Soccer | `Scheduled`, `InProgress`, `Break`, `Suspended`, `PenaltyShootout`, `Final`, `Awarded`, `Postponed`, `Canceled` |
| Esports | `not_started`, `running`, `finished`, `postponed`, `canceled` |
| Tennis | `scheduled`, `inprogress`, `suspended`, `finished`, `postponed`, `cancelled` |

## Reference Prices

Use reference prices to show live prices for crypto, stocks, and other assets alongside related markets.

> [!NOTE]
>
> If you use RTDS for price feeds, follow the [RTDS migration
> guide](https://docs.polymarket.com/migrate/rtds-to-polybolt.md).

### Providers

Choose a provider for each subscription.

| Provider | Feeds |
| - | - |
| Chainlink | Crypto spot, supported equity spot, and all 60-second TWAP feeds |
| Pyth | Supported crypto and equity spot feeds |
| Binance | Crypto prices, mostly spot. The `hypeusd` feed uses Binance's `HYPEUSDT` perpetual contract. |

If your chosen provider doesn't serve a symbol, the subscription falls back to that symbol's default provider. See [Supported Symbols](https://docs.polymarket.com/api-reference/live-data/overview.md#supported-symbols) for feed availability and default providers. Check the source reported with spot prices, including after reconnecting.

### Chainlink Feeds

Use Chainlink prices to inform trading decisions in markets that reference those prices.

To use Chainlink feeds through PolyBolt, create Data Streams credentials in the [Chainlink app](https://app.chain.link/). Keep a note of the value labeled **Username**. You'll need it wherever a **Chainlink API key** is required. Use of Chainlink data is subject to the Chainlink Data Streams Terms of Service.

> [!WARNING]
>
> Treat your Chainlink API key as sensitive. Store it on trusted infrastructure
> and keep it out of client-side code and public configuration.

If you're a builder displaying Chainlink prices to end users, connect to PolyBolt from your backend using your Chainlink API key. Deliver prices only to *signed-in users* of your own app over an authenticated WebSocket.

### Crypto Prices

Stream crypto reference prices in USD to keep prices current alongside related markets. Each new subscription starts with a snapshot of up to two minutes of recent prices, followed by live updates.

> [tab] TypeScript
>
> **1. Subscribe**
>
> Call `client.subscribe` with an [authenticated `SecureClient`](https://docs.polymarket.com/getting-started/typescript#wallet-integrations) and choose a provider.
>
> ```ts Pyth theme={null}
> import { PriceProvider } from "@polymarket/client";
>
> const stream = await client.subscribe([
>   {
>     topic: "prices.crypto",
>     symbols: ["btcusd"],
>     provider: PriceProvider.Pyth,
>   },
> ]);
> ```
>
> ```ts Binance theme={null}
> import { PriceProvider } from "@polymarket/client";
>
> const stream = await client.subscribe([
>   {
>     topic: "prices.crypto",
>     symbols: ["btcusd"],
>     provider: PriceProvider.Binance,
>   },
> ]);
> ```
>
> ```ts Chainlink theme={null}
> import { PriceProvider } from "@polymarket/client";
>
> const stream = await client.subscribe([
>   {
>     topic: "prices.crypto",
>     symbols: ["btcusd"],
>     provider: PriceProvider.Chainlink,
>     providerApiKey: "<chainlink_api_key>",
>   },
> ]);
> ```
>
> **2. Loop Through the Stream**
>
> Read the initial snapshot and live updates from the stream.
>
> ```ts theme={null}
> try {
>   for await (const event of stream) {
>     switch (event.type) {
>       case "subscribe": {
>         const history = event.payload.data;
>         // Use the initial snapshot to populate your chart.
>         break;
>       }
>       case "update": {
>         const price = event.payload.value; // Decimal string, for example "78794.15450441".
>         const observedAt = event.payload.timestamp;
>         // Update your chart with the new price and its timestamp.
>         break;
>       }
>       default:
>         continue;
>     }
>   }
> } finally {
>   await stream.close();
> }
> ```
>
> The `subscribe` event provides the initial snapshot in `payload.data`. Each `update` event provides the new price as a decimal string in `payload.value`. Timestamps are numbers representing milliseconds since the Unix epoch.
>
> > [accordion] Output: CryptoPriceEvent
> >
> > **events: CryptoPriceEvent\[]**
> >
> > ```ts CryptoPriceEvent Union theme={null}
> > type CryptoPriceEvent =
> >   | {
> >       topic: "prices.crypto";
> >       type: "subscribe";
> >       timestamp: EpochMilliseconds;
> >       seq?: number;
> >       dropped?: number;
> >       payload: {
> >         symbol: string;
> >         source: PriceSource;
> >         data: { timestamp: EpochMilliseconds; value: DecimalString }[];
> >       };
> >     }
> >   | {
> >       topic: "prices.crypto";
> >       type: "update";
> >       timestamp: EpochMilliseconds;
> >       seq?: number;
> >       dropped?: number;
> >       payload: {
> >         symbol: string;
> >         source: PriceSource;
> >         timestamp: EpochMilliseconds;
> >         value: DecimalString;
> >         receivedAt: EpochMilliseconds | undefined;
> >         isCarriedForward: boolean | undefined;
> >       };
> >     };
> > ```
> >
> > ```json CryptoPriceEvent Example theme={null}
> > [
> >   {
> >     "topic": "prices.crypto",
> >     "type": "subscribe",
> >     "timestamp": 1788886176000,
> >     "seq": 1,
> >     "payload": {
> >       "symbol": "btcusd",
> >       "source": "pyth",
> >       "data": [
> >         {
> >           "timestamp": 1788886057000,
> >           "value": "78803.76173179"
> >         },
> >         {
> >           "timestamp": 1788886058000,
> >           "value": "78801.86287741"
> >         },
> >         {
> >           "timestamp": 1788886059000,
> >           "value": "78798.28703224"
> >         }
> >       ]
> >     }
> >   },
> >   {
> >     "topic": "prices.crypto",
> >     "type": "update",
> >     "timestamp": 1788886177000,
> >     "seq": 5,
> >     "payload": {
> >       "symbol": "btcusd",
> >       "source": "pyth",
> >       "timestamp": 1788886177000,
> >       "value": "78794.15450441"
> >     }
> >   }
> > ]
> > ```

> [tab] Python
>
> **1. Subscribe**
>
> Inside an async function, call `client.subscribe` with an [authenticated `AsyncSecureClient`](https://docs.polymarket.com/getting-started/python#secure-client) and choose a provider.
>
> ```python Pyth theme={null}
> from polymarket.streams import CryptoPriceSpec
>
> stream = await client.subscribe(
>     CryptoPriceSpec(symbols=["btcusd"], provider="pyth")
> )
> ```
>
> ```python Binance theme={null}
> from polymarket.streams import CryptoPriceSpec
>
> stream = await client.subscribe(
>     CryptoPriceSpec(symbols=["btcusd"], provider="binance")
> )
> ```
>
> ```python Chainlink theme={null}
> from polymarket.streams import CryptoPriceSpec
>
> stream = await client.subscribe(
>     CryptoPriceSpec(
>         symbols=["btcusd"],
>         provider="chainlink",
>         provider_api_key="<chainlink_api_key>",
>     )
> )
> ```
>
> **2. Loop Through the Stream**
>
> Read the initial snapshot and live updates from the stream.
>
> ```python theme={null}
> async with stream:
>     async for event in stream:
>         match event.type:
>             case "subscribe":
>                 history = event.payload.data
>                 # Use the initial snapshot to populate your chart.
>             case "update":
>                 # For example, Decimal("78794.15450441").
>                 price = event.payload.value
>                 observed_at = event.payload.timestamp
>                 # Update your chart with the new price and its timestamp.
>             case _:
>                 continue
> ```
>
> The `subscribe` event provides the initial snapshot in `payload.data`. Each `update` event provides the new price as a `Decimal` in `payload.value`. Timestamps are UTC `datetime` objects.
>
> > [accordion] Output: CryptoPriceEvent
> >
> > **event: CryptoPriceEvent**
> >
> > ```python CryptoPriceEvent Union theme={null}
> > class RealtimePricePoint:
> >     timestamp: datetime
> >     value: Decimal
> >
> > class RealtimePriceSnapshot:
> >     symbol: str
> >     source: PriceSource
> >     data: tuple[RealtimePricePoint, ...]
> >
> > class RealtimePriceUpdate:
> >     symbol: str
> >     source: PriceSource
> >     timestamp: datetime
> >     value: Decimal
> >     received_at: datetime | None
> >     is_carried_forward: bool | None
> >
> > class CryptoPriceSnapshotEvent:
> >     topic: Literal["prices.crypto"]
> >     type: Literal["subscribe"]
> >     timestamp: datetime
> >     seq: int | None
> >     dropped: int | None
> >     payload: RealtimePriceSnapshot
> >
> > class CryptoPriceUpdateEvent:
> >     topic: Literal["prices.crypto"]
> >     type: Literal["update"]
> >     timestamp: datetime
> >     seq: int | None
> >     dropped: int | None
> >     payload: RealtimePriceUpdate
> >
> > CryptoPriceEvent = CryptoPriceSnapshotEvent | CryptoPriceUpdateEvent
> > ```
> >
> > ```json CryptoPriceEvent Example theme={null}
> > {
> >   "timestamp": "2026-09-08T16:49:37Z",
> >   "seq": 5,
> >   "topic": "prices.crypto",
> >   "type": "update",
> >   "payload": {
> >     "timestamp": "2026-09-08T16:49:37Z",
> >     "value": "78794.15450441",
> >     "symbol": "btcusd",
> >     "source": "pyth"
> >   }
> > }
> > ```

> [tab] API
>
> Connect to PolyBolt to stream BTC/USD prices.
>
> **1. Connect and Authenticate**
>
> Open a WebSocket connection to `wss://ws-live-v2.polymarket.com/ws`.
> Send your [CLOB API credentials](https://docs.polymarket.com/getting-started/api.md#authentication) in the
> first frame. Choose the auth frame for the provider you plan to use.
>
> ```json Pyth and Binance theme={null}
> {
>   "op": "auth",
>   "rid": "a1",
>   "auth": {
>     "apiKey": "<clob_api_key>",
>     "secret": "<clob_api_secret>",
>     "passphrase": "<clob_api_passphrase>"
>   }
> }
> ```
>
> ```json Chainlink theme={null}
> {
>   "op": "auth",
>   "rid": "a1",
>   "auth": {
>     "apiKey": "<clob_api_key>",
>     "secret": "<clob_api_secret>",
>     "passphrase": "<clob_api_passphrase>"
>   },
>   "chainlink_api_key": "<chainlink_api_key>"
> }
> ```
>
> **2. Subscribe to Crypto Prices**
>
> Wait for the `authed` response, then send a subscription frame. This example
> uses Pyth. Set `provider` to `binance` or `chainlink` to choose another provider.
>
> ```json theme={null}
> {
>   "op": "subscribe",
>   "rid": "s1",
>   "subscriptions": [
>     {
>       "channel": "price.crypto",
>       "filter": {
>         "symbol": "btcusd",
>         "provider": "pyth"
>       }
>     }
>   ]
> }
> ```
>
> **3. Read the Initial Snapshot**
>
> After the `subscribed` acknowledgement, the first price data frame has
> `snapshot: true`. Use the recent prices in `payload.data` to populate your
> chart.
>
> ```json theme={null}
> {
>   "v": 1,
>   "channel": "price.crypto",
>   "seq": 1,
>   "ts": 1788973000000,
>   "snapshot": true,
>   "payload": {
>     "symbol": "btcusd",
>     "source": "pyth",
>     "data": [
>       {
>         "timestamp": 1788972880000,
>         "value": 64123.5,
>         "full_accuracy_value": "64123.50000000"
>       },
>       {
>         "timestamp": 1788972881000,
>         "value": 64125.1,
>         "full_accuracy_value": "64125.10000000"
>       }
>     ]
>   }
> }
> ```
>
> Use `full_accuracy_value` for the exact decimal price in snapshot points
> and live updates.
>
> **4. Read Live Updates**
>
> Each live update carries the latest price and its timestamp in `payload`.
>
> ```json theme={null}
> {
>   "v": 1,
>   "channel": "price.crypto",
>   "seq": 2,
>   "ts": 1788973001000,
>   "payload": {
>     "symbol": "btcusd",
>     "value": 64126.0,
>     "full_accuracy_value": "64126.00000000",
>     "timestamp": 1788973001000,
>     "source": "pyth"
>   }
> }
> ```

### Equity Prices

Stream reference prices for stocks, ETFs, forex pairs, precious metals, and commodities. Each new subscription starts with a snapshot of recent prices, typically covering up to two minutes, followed by live updates.

> [tab] TypeScript
>
> **1. Subscribe**
>
> Call `client.subscribe` with an [authenticated `SecureClient`](https://docs.polymarket.com/getting-started/typescript#wallet-integrations) and choose a provider.
>
> ```ts Pyth theme={null}
> import { PriceProvider } from "@polymarket/client";
>
> const stream = await client.subscribe([
>   { topic: "prices.equity", symbol: "aapl", provider: PriceProvider.Pyth },
> ]);
> ```
>
> ```ts Chainlink theme={null}
> import { PriceProvider } from "@polymarket/client";
>
> const stream = await client.subscribe([
>   {
>     topic: "prices.equity",
>     symbol: "eurusd",
>     provider: PriceProvider.Chainlink,
>     providerApiKey: "<chainlink_api_key>",
>   },
> ]);
> ```
>
> **2. Loop Through the Stream**
>
> Read the initial snapshot and live updates from the stream.
>
> ```ts theme={null}
> try {
>   for await (const event of stream) {
>     switch (event.type) {
>       case "subscribe": {
>         const history = event.payload.data;
>         // Use the initial snapshot to populate your chart.
>         break;
>       }
>       case "update": {
>         const price = event.payload.value; // Decimal string, for example "316.1".
>         const observedAt = event.payload.timestamp;
>         // Update your chart with the new price and its timestamp.
>         break;
>       }
>       default:
>         continue;
>     }
>   }
> } finally {
>   await stream.close();
> }
> ```
>
> The `subscribe` event provides the initial snapshot in `payload.data`. Each `update` event provides the new price as a decimal string in `payload.value`. Timestamps are numbers representing milliseconds since the Unix epoch.
>
> > [accordion] Output: EquityPriceEvent
> >
> > **events: EquityPriceEvent\[]**
> >
> > ```ts EquityPriceEvent Union theme={null}
> > import type { EquityMarketStatus } from "@polymarket/client";
> >
> > type EquityPriceEvent =
> >   | {
> >       topic: "prices.equity";
> >       type: "subscribe";
> >       timestamp: EpochMilliseconds;
> >       seq?: number;
> >       dropped?: number;
> >       payload: {
> >         symbol: string;
> >         marketStatus?: EquityMarketStatus;
> >         data: { timestamp: EpochMilliseconds; value: DecimalString }[];
> >       };
> >     }
> >   | {
> >       topic: "prices.equity";
> >       type: "update";
> >       timestamp: EpochMilliseconds;
> >       seq?: number;
> >       dropped?: number;
> >       payload: {
> >         symbol: string;
> >         marketStatus?: EquityMarketStatus;
> >         timestamp: EpochMilliseconds;
> >         value: DecimalString;
> >         receivedAt: EpochMilliseconds | undefined;
> >         isCarriedForward: boolean | undefined;
> >       };
> >     };
> > ```
> >
> > ```json EquityPriceEvent Example theme={null}
> > [
> >   {
> >     "topic": "prices.equity",
> >     "type": "subscribe",
> >     "timestamp": 1788886176400,
> >     "seq": 1,
> >     "payload": {
> >       "symbol": "aapl",
> >       "marketStatus": "open",
> >       "data": [
> >         {
> >           "timestamp": 1788886056800,
> >           "value": "316.11"
> >         },
> >         {
> >           "timestamp": 1788886057000,
> >           "value": "316.11"
> >         },
> >         {
> >           "timestamp": 1788886057200,
> >           "value": "316.11001"
> >         }
> >       ]
> >     }
> >   },
> >   {
> >     "topic": "prices.equity",
> >     "type": "update",
> >     "timestamp": 1788886176600,
> >     "seq": 2,
> >     "payload": {
> >       "symbol": "aapl",
> >       "marketStatus": "open",
> >       "timestamp": 1788886176600,
> >       "value": "316.1",
> >       "receivedAt": 1788886176600
> >     }
> >   }
> > ]
> > ```

> [tab] Python
>
> **1. Subscribe**
>
> Inside an async function, call `client.subscribe` with an [authenticated `AsyncSecureClient`](https://docs.polymarket.com/getting-started/python#secure-client) and choose a provider.
>
> ```python Pyth theme={null}
> from polymarket.streams import EquityPriceSpec
>
> stream = await client.subscribe(
>     EquityPriceSpec(symbol="aapl", provider="pyth")
> )
> ```
>
> ```python Chainlink theme={null}
> from polymarket.streams import EquityPriceSpec
>
> stream = await client.subscribe(
>     EquityPriceSpec(
>         symbol="eurusd",
>         provider="chainlink",
>         provider_api_key="<chainlink_api_key>",
>     )
> )
> ```
>
> **2. Loop Through the Stream**
>
> Read the initial snapshot and live updates from the stream.
>
> ```python theme={null}
> async with stream:
>     async for event in stream:
>         match event.type:
>             case "subscribe":
>                 history = event.payload.data
>                 # Use the initial snapshot to populate your chart.
>             case "update":
>                 # For example, Decimal("316.1").
>                 price = event.payload.value
>                 observed_at = event.payload.timestamp
>                 # Update your chart with the new price and its timestamp.
>             case _:
>                 continue
> ```
>
> The `subscribe` event provides the initial snapshot in `payload.data`. Each `update` event provides the new price as a `Decimal` in `payload.value`. Timestamps are UTC `datetime` objects.
>
> For live updates only, set `types=["update"]`. Omit `types` or pass an empty list to receive history and updates. Updates may include `received_at` and `is_carried_forward`.
>
> > [accordion] Output: EquityPriceEvent
> >
> > **event: EquityPriceEvent**
> >
> > ```python EquityPriceEvent Union theme={null}
> > from polymarket.streams import EquityMarketStatus
> >
> > class RealtimePricePoint:
> >     timestamp: datetime
> >     value: Decimal
> >
> > class RealtimeEquityPriceSnapshot:
> >     symbol: str
> >     market_status: EquityMarketStatus | None = None
> >     data: tuple[RealtimePricePoint, ...]
> >
> > class RealtimeEquityPriceUpdate:
> >     symbol: str
> >     market_status: EquityMarketStatus | None = None
> >     timestamp: datetime
> >     value: Decimal
> >     received_at: datetime | None
> >     is_carried_forward: bool | None
> >
> > class EquityPriceSnapshotEvent:
> >     topic: Literal["prices.equity"]
> >     type: Literal["subscribe"]
> >     timestamp: datetime
> >     seq: int | None
> >     dropped: int | None
> >     payload: RealtimeEquityPriceSnapshot
> >
> > class EquityPriceUpdateEvent:
> >     topic: Literal["prices.equity"]
> >     type: Literal["update"]
> >     timestamp: datetime
> >     seq: int | None
> >     dropped: int | None
> >     payload: RealtimeEquityPriceUpdate
> >
> > EquityPriceEvent = EquityPriceSnapshotEvent | EquityPriceUpdateEvent
> > ```
> >
> > ```json EquityPriceEvent Example theme={null}
> > {
> >   "timestamp": "2026-09-08T16:49:36.600000Z",
> >   "seq": 2,
> >   "topic": "prices.equity",
> >   "type": "update",
> >   "payload": {
> >     "timestamp": "2026-09-08T16:49:36.600000Z",
> >     "value": "316.1",
> >     "symbol": "aapl",
> >     "market_status": "open",
> >     "received_at": "2026-09-08T16:49:36.600000Z"
> >   }
> > }
> > ```

> [tab] API
>
> Connect to PolyBolt to stream equity prices.
>
> **1. Connect and Authenticate**
>
> Open a WebSocket connection to `wss://ws-live-v2.polymarket.com/ws`.
> Send your [CLOB API credentials](https://docs.polymarket.com/getting-started/api.md#authentication) in the
> first frame. Choose the auth frame for the provider you plan to use.
>
> ```json Pyth theme={null}
> {
>   "op": "auth",
>   "rid": "a1",
>   "auth": {
>     "apiKey": "<clob_api_key>",
>     "secret": "<clob_api_secret>",
>     "passphrase": "<clob_api_passphrase>"
>   }
> }
> ```
>
> ```json Chainlink theme={null}
> {
>   "op": "auth",
>   "rid": "a1",
>   "auth": {
>     "apiKey": "<clob_api_key>",
>     "secret": "<clob_api_secret>",
>     "passphrase": "<clob_api_passphrase>"
>   },
>   "chainlink_api_key": "<chainlink_api_key>"
> }
> ```
>
> **2. Subscribe to Equity Prices**
>
> Wait for the `authed` response, then send a subscription frame. This example
> requests AAPL from Pyth. For a Chainlink example, set `symbol` to `eurusd`
> and `provider` to `chainlink`.
>
> ```json theme={null}
> {
>   "op": "subscribe",
>   "rid": "s2",
>   "subscriptions": [
>     {
>       "channel": "price.equity",
>       "filter": {
>         "symbol": "aapl",
>         "provider": "pyth"
>       }
>     }
>   ]
> }
> ```
>
> **3. Read the Initial Snapshot**
>
> After the `subscribed` acknowledgement, the first price data frame has
> `snapshot: true`. Use the recent prices in `payload.data` to populate your
> chart.
>
> ```json theme={null}
> {
>   "v": 1,
>   "channel": "price.equity",
>   "seq": 1,
>   "ts": 1788886176400,
>   "snapshot": true,
>   "payload": {
>     "data": [
>       {
>         "full_accuracy_value": "316.11",
>         "timestamp": 1788886056800,
>         "value": 316.11
>       },
>       {
>         "full_accuracy_value": "316.11",
>         "timestamp": 1788886057000,
>         "value": 316.11
>       }
>     ],
>     "symbol": "aapl",
>     "source": "pyth"
>   }
> }
> ```
>
> Use `full_accuracy_value` for the exact decimal price in snapshot points
> and live updates.
>
> **4. Read Live Updates**
>
> Each live update carries the latest price and its timestamp in `payload`.
>
> ```json theme={null}
> {
>   "v": 1,
>   "channel": "price.equity",
>   "seq": 2,
>   "ts": 1788886176600,
>   "payload": {
>     "full_accuracy_value": "316.1",
>     "received_at": 1788886176600,
>     "symbol": "aapl",
>     "source": "pyth",
>     "timestamp": 1788886176600,
>     "value": 316.1
>   }
> }
> ```

#### Read the Market Status

Use market status to distinguish a closed market from a price that has stopped
updating. Status describes the instrument priced by the provider, so two
providers can report different states for the same symbol. For example, a
Chainlink series can remain open over a weekend while a Pyth series follows the
underlying exchange's session hours.

| Status | Meaning |
| - | - |
| `open` | The provider reports that its instrument's market is trading. |
| `closed` | The provider reports that its instrument's market is closed. |
| `unknown` | The provider cannot determine the market's state. |
| Not stated | No status was supplied. Do not assume the market is open. |

> [tab] TypeScript
>
> In SDK 0.14.0 and later, read `payload.marketStatus` on both `subscribe` snapshots
> and `update` events. Import `EquityMarketStatus` from `@polymarket/client` and use
> an existing authenticated `SecureClient`:
>
> ```ts theme={null}
> import { EquityMarketStatus, PriceProvider } from "@polymarket/client";
>
> const stream = await client.subscribe([
>   { topic: "prices.equity", symbol: "aapl", provider: PriceProvider.Pyth },
> ]);
>
> try {
>   for await (const event of stream) {
>     const status = event.payload.marketStatus;
>     if (status === EquityMarketStatus.Closed) {
>       console.log(event.payload.symbol, "Market closed");
>     } else if (status === EquityMarketStatus.Unknown || status === undefined) {
>       console.log(event.payload.symbol, "Market state unavailable");
>     }
>   }
> } finally {
>   await stream.close();
> }
> ```
>
> `EquityMarketStatus.Open`, `.Closed`, and `.Unknown` correspond to the three stated
> values. `undefined` means not stated. The same field is available on
> `prices.equity.twap`. Subscribe with `{ topic: "prices.equity.twap", symbol: "eurusd", provider: PriceProvider.Chainlink }`.
> In a snapshot, status is on `payload`, alongside `data`, rather than on each
> historical price point.

> [tab] Python
>
> In SDK 0.14.0 and later, read `payload.market_status` on both `subscribe` snapshots
> and `update` events. Import `EquityMarketStatus` from `polymarket.streams` and use
> an existing authenticated `AsyncSecureClient`:
>
> ```python theme={null}
> from polymarket.streams import EquityMarketStatus, EquityPriceSpec
>
> async with await client.subscribe(EquityPriceSpec(symbol="aapl", provider="pyth")) as stream:
>     async for event in stream:
>         status = event.payload.market_status
>         if status == EquityMarketStatus.CLOSED:
>             print(event.payload.symbol, "Market closed")
>         elif status is None or status == EquityMarketStatus.UNKNOWN:
>             print(event.payload.symbol, "Market state unavailable")
> ```
>
> `EquityMarketStatus.OPEN`, `.CLOSED`, and `.UNKNOWN` correspond to the three stated
> values. `None` means not stated. For equity TWAP, import `EquityTwapPriceSpec` from
> `polymarket.streams` and pass `EquityTwapPriceSpec(symbol="eurusd", provider="chainlink")`. Its payload
> has the same `market_status` field. In a snapshot, read status from `payload`,
> rather than from the historical points in `payload.data`.

> [tab] API
>
> Read `payload.market_status` on `price.equity` and `price.equity.twap`. A missing
> field means not stated. On an authenticated PolyBolt WebSocket connection,
> send this subscription frame:
>
> ```json Subscribe theme={null}
> {
>   "op": "subscribe",
>   "rid": "s2",
>   "subscriptions": [
>     {
>       "channel": "price.equity",
>       "filter": { "symbol": "aapl", "provider": "pyth" }
>     }
>   ]
> }
> ```
>
> These examples show a received status-only spot update and a snapshot with
> status at batch level:
>
> ```json Status-Only Update theme={null}
> {
>   "v": 1,
>   "channel": "price.equity",
>   "seq": 41,
>   "ts": 1792526399800,
>   "payload": {
>     "symbol": "aapl",
>     "value": 262.71,
>     "full_accuracy_value": "262.71",
>     "timestamp": 1792526399800,
>     "received_at": 1792526401200,
>     "is_carried_forward": true,
>     "source": "pyth",
>     "market_status": "closed"
>   }
> }
> ```
>
> ```json Snapshot theme={null}
> {
>   "v": 1,
>   "channel": "price.equity",
>   "seq": 1,
>   "ts": 1792526399800,
>   "snapshot": true,
>   "payload": {
>     "symbol": "aapl",
>     "source": "pyth",
>     "market_status": "closed",
>     "data": [
>       {
>         "timestamp": 1792526399800,
>         "value": 262.71,
>         "full_accuracy_value": "262.71"
>       }
>     ]
>   }
> }
> ```
>
> See the [PolyBolt overview](https://docs.polymarket.com/api-reference/live-data/overview.md#read-the-market-status)
> for the wire contract and provider behavior.

A spot status change can repeat the last price and its timestamp. The update is
marked as carried forward (`isCarriedForward` in TypeScript,
`is_carried_forward` in Python and the API). **Do not discard an update solely
because its price timestamp repeats**: doing so can hide a market close or reopen.
Equity TWAP status changes arrive with a new price.

While status is closed or unknown, a snapshot can retain a closing price older
than the usual two-minute history window. Re-read status and source after every
reconnect. SDK cached spot snapshots retain the last stated status when a later
update omits it. A status change on an older price does not roll newer history
back. An unstated live update still has `undefined` or `None` for its own status.

During market hours, prices can update up to five times per second for each feed.

### TWAP Prices

Stream time-weighted average prices (TWAPs) for crypto assets. Each new subscription starts with a snapshot of up to two minutes of recent TWAP values, followed by live updates. Each value represents a 60-second average.

Chainlink serves all TWAP feeds. See [Chainlink Feeds](#chainlink-feeds) to set up your API key.

> [tab] TypeScript
>
> **1. Subscribe**
>
> Call `client.subscribe` with an [authenticated `SecureClient`](https://docs.polymarket.com/getting-started/typescript#wallet-integrations) to subscribe to the BTC/USD TWAP.
>
> ```ts theme={null}
> import { PriceProvider } from "@polymarket/client";
>
> const stream = await client.subscribe([
>   {
>     topic: "prices.crypto.twap",
>     symbols: ["btcusd"],
>     provider: PriceProvider.Chainlink,
>     providerApiKey: "<chainlink_api_key>",
>   },
> ]);
> ```
>
> **2. Loop Through the Stream**
>
> Read the initial snapshot and live updates from the stream.
>
> ```ts theme={null}
> try {
>   for await (const event of stream) {
>     switch (event.type) {
>       case "subscribe": {
>         const history = event.payload.data;
>         // Use the initial snapshot to populate your chart.
>         break;
>       }
>       case "update": {
>         const price = event.payload.value; // Decimal string, for example "78803.715261094101516288".
>         const observedAt = event.payload.timestamp;
>         // Update your chart with the new price and its timestamp.
>         break;
>       }
>       default:
>         continue;
>     }
>   }
> } finally {
>   await stream.close();
> }
> ```
>
> The `subscribe` event provides an initial snapshot in `payload.data`. Each `update` event provides the new price as a decimal string in `payload.value`.
>
> Use a canonical symbol such as `btcusd`. The returned `windowSeconds: 60` describes the lookback period, not the update interval. Use `payload.timestamp` to check price freshness.
>
> > [accordion] Output: CryptoTwapPriceEvent
> >
> > **events: CryptoTwapPriceEvent\[]**
> >
> > ```ts CryptoTwapPriceEvent Union theme={null}
> > type CryptoTwapPriceEvent =
> >   | {
> >       topic: "prices.crypto.twap";
> >       type: "subscribe";
> >       timestamp: EpochMilliseconds;
> >       seq?: number;
> >       dropped?: number;
> >       payload: {
> >         symbol: string;
> >         data: { timestamp: EpochMilliseconds; value: DecimalString }[];
> >         windowSeconds: 60;
> >       };
> >     }
> >   | {
> >       topic: "prices.crypto.twap";
> >       type: "update";
> >       timestamp: EpochMilliseconds;
> >       seq?: number;
> >       dropped?: number;
> >       payload: {
> >         symbol: string;
> >         timestamp: EpochMilliseconds;
> >         value: DecimalString;
> >         windowSeconds: 60;
> >       };
> >     };
> > ```
> >
> > ```json CryptoTwapPriceEvent Example theme={null}
> > [
> >   {
> >     "topic": "prices.crypto.twap",
> >     "type": "subscribe",
> >     "timestamp": 1788886175000,
> >     "seq": 2,
> >     "payload": {
> >       "symbol": "btcusd",
> >       "data": [
> >         {
> >           "timestamp": 1788886057000,
> >           "value": "78788.525642908795142144"
> >         },
> >         {
> >           "timestamp": 1788886058000,
> >           "value": "78788.786579938813673472"
> >         },
> >         {
> >           "timestamp": 1788886059000,
> >           "value": "78789.052518750893375488"
> >         }
> >       ],
> >       "windowSeconds": 60
> >     }
> >   },
> >   {
> >     "topic": "prices.crypto.twap",
> >     "type": "update",
> >     "timestamp": 1788886177000,
> >     "seq": 3,
> >     "payload": {
> >       "symbol": "btcusd",
> >       "timestamp": 1788886177000,
> >       "value": "78803.715261094101516288",
> >       "windowSeconds": 60
> >     }
> >   }
> > ]
> > ```

> [tab] Python
>
> **1. Subscribe**
>
> Inside an async function, call `client.subscribe` with an [authenticated `AsyncSecureClient`](https://docs.polymarket.com/getting-started/python#secure-client) to subscribe to the BTC/USD TWAP.
>
> ```python theme={null}
> from polymarket.streams import CryptoTwapPriceSpec
>
> stream = await client.subscribe(
>     CryptoTwapPriceSpec(symbols=["btcusd"], provider="chainlink", provider_api_key="<chainlink_api_key>")
> )
> ```
>
> **2. Loop Through the Stream**
>
> Read the initial snapshot and live updates from the stream.
>
> ```python theme={null}
> async with stream:
>     async for event in stream:
>         match event.type:
>             case "subscribe":
>                 history = event.payload.data
>                 # Use the initial snapshot to populate your chart.
>             case "update":
>                 # For example, Decimal("78803.715261094101516288").
>                 price = event.payload.value
>                 observed_at = event.payload.timestamp
>                 # Update your chart with the new price and its timestamp.
>             case _:
>                 continue
> ```
>
> The `subscribe` event provides an initial snapshot in `payload.data`. Each `update` event provides the new price as a `Decimal` in `payload.value`. Timestamps are UTC `datetime` objects.
>
> `payload.window_seconds` is always `60` and describes the lookback window. Use `payload.timestamp` to check price freshness.
>
> > [accordion] Output: CryptoTwapPriceEvent
> >
> > **event: CryptoTwapPriceEvent**
> >
> > ```python CryptoTwapPriceEvent Union theme={null}
> > class RealtimePricePoint:
> >     timestamp: datetime
> >     value: Decimal
> >
> > class RealtimeTwapSnapshot:
> >     symbol: str
> >     data: tuple[RealtimePricePoint, ...]
> >     window_seconds: Literal[60]
> >
> > class RealtimeTwapUpdate:
> >     symbol: str
> >     timestamp: datetime
> >     value: Decimal
> >     window_seconds: Literal[60]
> >
> > class CryptoTwapPriceSnapshotEvent:
> >     topic: Literal["prices.crypto.twap"]
> >     type: Literal["subscribe"]
> >     timestamp: datetime
> >     seq: int | None
> >     dropped: int | None
> >     payload: RealtimeTwapSnapshot
> >
> > class CryptoTwapPriceUpdateEvent:
> >     topic: Literal["prices.crypto.twap"]
> >     type: Literal["update"]
> >     timestamp: datetime
> >     seq: int | None
> >     dropped: int | None
> >     payload: RealtimeTwapUpdate
> >
> > CryptoTwapPriceEvent = CryptoTwapPriceSnapshotEvent | CryptoTwapPriceUpdateEvent
> > ```
> >
> > ```json CryptoTwapPriceEvent Example theme={null}
> > {
> >   "timestamp": "2026-09-08T16:49:37Z",
> >   "seq": 3,
> >   "topic": "prices.crypto.twap",
> >   "type": "update",
> >   "payload": {
> >     "timestamp": "2026-09-08T16:49:37Z",
> >     "value": "78803.715261094101516288",
> >     "symbol": "btcusd",
> >     "window_seconds": 60
> >   }
> > }
> > ```

> [tab] API
>
> Connect to PolyBolt to subscribe to the 60-second BTC/USD TWAP.
>
> **1. Connect and Authenticate**
>
> Open a WebSocket connection to `wss://ws-live-v2.polymarket.com/ws`. Send
> your CLOB API credentials and your Chainlink API key in the first frame.
>
> ```json theme={null}
> {
>   "op": "auth",
>   "rid": "a1",
>   "auth": {
>     "apiKey": "<clob_api_key>",
>     "secret": "<clob_api_secret>",
>     "passphrase": "<clob_api_passphrase>"
>   },
>   "chainlink_api_key": "<chainlink_api_key>"
> }
> ```
>
> If you already authenticated without `chainlink_api_key`, open a new
> connection and send this frame there.
>
> **2. Subscribe to the BTC/USD TWAP**
>
> Wait for the `authed` response, then send the subscription frame.
>
> ```json theme={null}
> {
>   "op": "subscribe",
>   "rid": "s3",
>   "subscriptions": [
>     {
>       "channel": "price.crypto.twap",
>       "filter": {
>         "symbol": "btcusd",
>         "window_seconds": 60,
>         "provider": "chainlink"
>       }
>     }
>   ]
> }
> ```
>
> **3. Read the Initial Snapshot**
>
> After the `subscribed` acknowledgement, the first price data frame has
> `snapshot: true`. Use the recent TWAP values in `payload.data` to populate
> your chart.
>
> ```json theme={null}
> {
>   "v": 1,
>   "channel": "price.crypto.twap",
>   "seq": 2,
>   "ts": 1788886175000,
>   "snapshot": true,
>   "payload": {
>     "symbol": "btcusd",
>     "source": "chainlink",
>     "window_seconds": 60,
>     "data": [
>       {
>         "timestamp": 1788886057000,
>         "value": 78788.52564290879,
>         "full_accuracy_value": "78788.525642908795142144"
>       },
>       {
>         "timestamp": 1788886058000,
>         "value": 78788.78657993881,
>         "full_accuracy_value": "78788.786579938813673472"
>       }
>     ]
>   }
> }
> ```
>
> Use `full_accuracy_value` for the exact decimal price in both the snapshot
> points and updates. Price timestamps are in Unix milliseconds.
>
> **4. Read Live Updates**
>
> Each update carries the latest TWAP and its timestamp in `payload`.
>
> ```json theme={null}
> {
>   "v": 1,
>   "channel": "price.crypto.twap",
>   "seq": 3,
>   "ts": 1788886177000,
>   "payload": {
>     "symbol": "btcusd",
>     "source": "chainlink",
>     "timestamp": 1788886177000,
>     "window_seconds": 60,
>     "value": 78803.7152610941,
>     "full_accuracy_value": "78803.715261094101516288"
>   }
> }
> ```

## Comments

> [!WARNING]
>
> Live comment and reaction streaming is being retired without a replacement
> streaming channel. Check below for the corresponding fetch method.

> [tab] TypeScript
>
> Create a public client and call `client.listComments()` to list comments for an event. This method does not provide live comment or reaction events.
>
> ```ts theme={null}
> import {
>   CommentParentEntityType,
>   createPublicClient,
> } from "@polymarket/client";
>
> const client = createPublicClient();
> const pages = client.listComments({
>   parentEntityId: "18396",
>   parentEntityType: CommentParentEntityType.Event,
>   pageSize: 20,
>   order: "id",
>   ascending: true,
> });
> const page = await pages.firstPage();
>
> console.log(page.items);
> ```
>
> `page.items` contains `Comment` objects. Check `page.hasMore` for more results and continue with `pages.from(page.nextCursor)`.
>
> > [accordion] Output: Comment
> >
> > One comment from `page.items`, serialized as JSON with selected fields shown.
> >
> > ```json theme={null}
> > {
> >   "id": "1020073",
> >   "body": "@truce @yayyo",
> >   "parentEntityType": "Event",
> >   "parentEntityID": "18396",
> >   "createdAt": "2025-02-12T00:48:05.40822Z",
> >   "reactionCount": 2
> > }
> > ```

> [tab] Python
>
> Create a public client and call `client.list_comments()` to list comments for an event. This method does not provide live comment or reaction events.
>
> ```python theme={null}
> from polymarket import AsyncPublicClient
>
> async with AsyncPublicClient() as client:
>     pages = client.list_comments(
>         parent_entity_id="18396",
>         parent_entity_type="Event",
>         page_size=20,
>         order="id",
>         ascending=True,
>     )
>     page = await pages.first_page()
>
>     print(page.items)
> ```
>
> `page.items` contains `Comment` objects. Check `page.has_more` for more results and continue with `pages.from_cursor(page.next_cursor)`.
>
> > [accordion] Output: Comment
> >
> > One comment from `page.items`, serialized as JSON with selected fields shown.
> >
> > ```json theme={null}
> > {
> >   "id": "1020073",
> >   "body": "@truce @yayyo",
> >   "parent_entity_type": "Event",
> >   "parent_entity_id": "18396",
> >   "created_at": "2025-02-12T00:48:05.408220Z",
> >   "reaction_count": 2
> > }
> > ```

> [tab] API
>
> Use `GET /comments` on the Gamma API to list comments for an event. This request does not provide live comment or reaction events.
>
> ```bash theme={null}
> curl --get "https://gamma-api.polymarket.com/comments" \
>   --data-urlencode "parent_entity_id=18396" \
>   --data-urlencode "parent_entity_type=Event" \
>   --data-urlencode "limit=20" \
>   --data-urlencode "offset=0" \
>   --data-urlencode "order=id" \
>   --data-urlencode "ascending=true"
> ```
>
> The response is an array of comments.
>
> > [accordion] Output: Comment\[]
> >
> > First comment in the response, with selected fields shown.
> >
> > ```json theme={null}
> > [
> >   {
> >     "id": "1020073",
> >     "body": "@truce @yayyo",
> >     "parentEntityType": "Event",
> >     "parentEntityID": 18396,
> >     "createdAt": "2025-02-12T00:48:05.40822Z",
> >     "reactionCount": 2
> >   }
> > ]
> > ```


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
