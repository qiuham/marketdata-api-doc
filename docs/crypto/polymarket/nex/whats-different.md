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
source_url: 'https://docs.polymarket.com/nex/whats-different'
updated_at: 2026-12-10
---

# How NEX Works

> How NEX matches orders, settles trades and publishes market data.

NEX is Polymarket's new exchange, with a matching engine and WebSocket stack
rebuilt in Rust. You can try it with your trading stack in the
[sandbox](https://docs.polymarket.com/nex/overview.md).

## Order Execution

The matching engine processes incoming orders against the book and returns the
result without waiting for an on-chain transaction. If an order reaches one of
your own resting orders, NEX cancels its remaining size and keeps any fills
already completed.

The [order event reference](https://docs.polymarket.com/nex/trading-reference.md#order-events) explains how
fills and cancellations appear on the user feed.

## Settlement Updates

Settlement runs separately from matching. Follow the user feed for settlement
updates and transaction hashes. Fills against several makers can share one
settlement ID, with each maker's fill recorded separately.

See [settlement updates](https://docs.polymarket.com/nex/trading-reference.md#settlement-updates) for response
fields, trade states and event ordering.

## Market Data

The market feed sends a book snapshot when you subscribe, followed by updates.
Sequence numbers let your client detect a missed update and rebuild the
affected book.

[WebSocket Feeds](https://docs.polymarket.com/nex/websocket-feeds.md) covers subscriptions.
[Market Feed Sequencing](https://docs.polymarket.com/nex/market-feed-sequencing.md) explains the sequence
fields, rollout dates and how to keep a local book in sync.

## API Integration

Place and cancel orders through the CLOB API, using the host and credentials
for your environment. [Start Trading](https://docs.polymarket.com/nex/start-trading.md) covers API and SDK
setup. The [trading reference](https://docs.polymarket.com/nex/trading-reference.md) has the order-read rules
and error messages.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
