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
source_url: 'https://docs.polymarket.com/perps/learn-about-trading/index-price'
updated_at: 2026-12-04
---

# Index Price

> How the Index Price is computed for Perps

Index Price is Polymarket's estimate of the underlying asset's fair value,
published every 200 milliseconds per market. Most markets use external price
feeds, aggregated to resist stale or anomalous inputs. Markets without a reliable
external price use [Internal Pricing](https://docs.polymarket.com/perps/learn-about-trading/internal-pricing.md).

## Feed Sources

Index Price can use feeds from external sources such as:

* Pyth
* Chainlink Data Streams
* Hyperliquid

## Feed Selection

The system selects different feeds based on the current market session so it can
use the most accurate feed set for each market. See [Market Sessions](https://docs.polymarket.com/perps/learn-about-trading/market-sessions.md).

## Aggregation

Index Price is computed as a weighted average across the selected feeds after
dropping stale prices and filtering outliers. This prevents any single stale or
anomalous feed from moving the Index.

The same aggregation approach is used to build the [C3 candidate in Mark Price](https://docs.polymarket.com/perps/learn-about-trading/mark-price.md),
using a separate mark feed set.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
