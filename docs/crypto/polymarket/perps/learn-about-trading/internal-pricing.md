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
source_url: 'https://docs.polymarket.com/perps/learn-about-trading/internal-pricing'
updated_at: 2026-12-04
---

# Internal Pricing

> How markets without an external price feed get their Index and Mark from Polymarket’s own order book.

This page covers how Polymarket prices markets that have no reliable external price, such as some Pre-IPO markets, and the limits that keep those prices stable.

> [!NOTE]
>
> The parameters for each internally priced market, such as the smoothing window
> and the Mark band, are set per market and can change with notice. They are
> listed in the market’s specifications.

## Overview

Most markets take their Index from external feeds. See [Index Price](https://docs.polymarket.com/perps/learn-about-trading/index-price.md). When no reliable external price exists, we build the Index from our own order book instead.

| Component | How It Works |
| - | - |
| Index | A smoothed estimate of where our order book can trade a meaningful size. It updates every 200 ms and moves gradually by design. |
| Mark | The median of the same three candidates used for every market, with the Index in place of the external mark, kept within a band around the Index. It drives PnL, margin, liquidations and TP/SL triggers. |
| Funding | Polymarket’s standard funding against the Index. Internally priced markets may use a separate funding cap. See [Funding](https://docs.polymarket.com/perps/learn-about-trading/funding.md). |

## Index Price

### Impact Prices

The Index follows the prices at which a set notional, the impact size, can actually trade.

```text theme={null}
ImpactBid = average price to sell the impact size into the bids
ImpactAsk = average price to buy the impact size from the asks
```

Using a meaningful size, rather than the best bid and ask, means a small order at the top of the book cannot move the Index.

### Book Health Check

The Index updates only when the order book is healthy:

* Both sides can fill the impact size.
* The book is not crossed.
* The gap between the impact bid and impact ask is within the market’s maximum spread.

Otherwise the Index holds its last value.

### Smoothing

Each update moves the Index part of the way toward the impact prices.

```text theme={null}
Gap   = max(ImpactBid − Index, 0) − max(Index − ImpactAsk, 0)
Gap   = clamp(Gap, −MaxGap, +MaxGap)
Index = Index + α × Gap,   where α = 1 − e^(−Δt / τ)
```

* **Dead band.** While the Index sits between the impact bid and impact ask, the gap is zero and the Index does not move.
* **Smoothing window (τ).** Short-lived spikes fade before they move the Index much. Moves that last pass through in full.
* **Maximum gap.** Only part of a very large move counts at once, which limits how fast the Index can travel.

### Speed Limits

The Index can also move at most a set amount within each time window and within a single update.

## Mark Price

Mark is computed as described in [Mark Price](https://docs.polymarket.com/perps/learn-about-trading/mark-price.md), with three differences for internally priced markets:

```text theme={null}
Mark = clamp( median(C1, C2, Index), Index − MarkBand, Index + MarkBand )
```

* **C3 is the Index.** There is no external mark feed, so the third candidate is the Index itself. At least one other candidate must move for the Mark to move.
* **Mark band.** Order book prices outside the band are counted at the band’s edge, and the final Mark is kept within the band. The Mark can lead the Index during a move, but only by up to the band.
* **Speed limit.** The Mark can move at most a set amount within each time window.

Only order book levels and trades at or above the market’s minimum notional count toward C1 and C2.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
