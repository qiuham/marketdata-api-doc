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
source_url: 'https://docs.polymarket.com/concepts/directional-markets'
updated_at: 2026-12-17
---

# Directional Markets

> How thresholds resolve and linked positions release collateral

A directional market asks whether a value, such as the price of Bitcoin, will finish at or above a threshold. A **directional event** groups markets with different thresholds for the same value. Each threshold is called a **line**.

## How Markets Resolve

Consider an event about the price of Bitcoin on December 31, 2026 with lines at \$100,000, \$110,000, \$120,000, and \$130,000. If Bitcoin closes at \$115,000, the first two markets resolve Yes and the remaining two resolve No.

| Market | Resolves |
| - | - |
| \$100,000 or higher | Yes |
| \$110,000 or higher | Yes |
| \$120,000 or higher | No |
| \$130,000 or higher | No |

The lines divide possible values into ranges called **buckets**. These four lines create five buckets. One is below \$100,000, three are between neighboring lines, and one is at or above \$130,000. The final value lands in exactly one bucket. In this example, \$115,000 lands in the bucket from \$110,000 up to \$120,000.

## Collateral Return

A Yes position on a lower line and a No position on a higher line are linked. For example, hold one Yes share at \$100,000 and one No share at \$120,000. At least one share pays out for any final value.

| Final value | Winning shares | Total payout |
| - | - | - |
| Below \$100,000 | No | 1 pUSD |
| \$100,000 up to \$120,000 | Yes and No | 2 pUSD |
| \$120,000 or higher | Yes | 1 pUSD |

Before resolution, you can merge that pair to receive 1 pUSD and one Yes token for each intervening bucket. The bucket tokens preserve the extra payout if the final value lands between the two lines. You can also reverse the merge by spending 1 pUSD and the bucket tokens to rebuild the pair.

* [Identify a Directional Event](https://docs.polymarket.com/market-data/market-details.md#identify-the-event-type)
* [Return Collateral](https://docs.polymarket.com/trading/positions/manage.md#return-collateral)
* [Rebuild Threshold Positions](https://docs.polymarket.com/trading/positions/manage.md#rebuild-threshold-positions)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
