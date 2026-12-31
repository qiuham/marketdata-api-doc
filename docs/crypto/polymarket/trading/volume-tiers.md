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
source_url: 'https://docs.polymarket.com/trading/volume-tiers'
updated_at: 2026-12-31
---

# Rate Limits and Volume Tiers

> Find your CLOB order and cancel limits and check whether your tier qualifies for AWS PrivateLink.

Polymarket International will use your 30-day weighted volume (wV) to set your
tier. Your tier determines how many orders you can place or cancel per second
and whether you qualify for AWS PrivateLink.

> [!WARNING]
>
> These tiers take effect on **January 14, 2027**. Until then, the [current
> limits](https://docs.polymarket.com/api-reference/trading-rate-limits.md#volume-tiers) apply.

## Find Your Tier

Polymarket updates your tier daily. You move up when your rolling 30-day wV
reaches a tier's entry threshold. Once you earn a tier, your volume can fall
below the entry threshold. You move down at the daily update if your wV falls
below the threshold to keep it.

| Tier | wV to Earn | wV to Keep | PrivateLink Region |
| - | -: | -: | - |
| Public | — | — | None |
| 0 | \$80,000 | \$72,000 | Dublin |
| 1 | \$250,000 | \$200,000 | London |
| 2 | \$1M | \$800,000 | London |
| 3 | \$4M | \$3.2M | London |
| 4 | \$10M | \$8M | London |

For example, if you're on the Public tier, you earn Tier 0 at \$80,000 in wV.
If your wV later drops to \$75,000, you keep Tier 0. If it drops below
\$72,000, Public limits apply at the next daily update.

## Calculate Your Weighted Volume

For each eligible fill, multiply the dollars traded by one minus the fill price.
Use the price in dollars per share. Add the results for the last 30 days.

```text theme={null}
Trade size = shares filled × fill price
Weighted volume = trade size × (1 − fill price) × bonus multiplier
```

The multiplier is 1 unless Polymarket applies a market bonus. For example,
without a bonus, a \$100,000 fill at 50¢ earns \$50,000 in wV. The same
dollar amount filled at 95¢ earns \$5,000.

* Maker and taker fills on fee-paying markets count equally. Fills on fee-free
  or promotional markets contribute zero.
* Self-trades and trades between your linked accounts contribute zero.
* Linked accounts pool their eligible volume, earn one tier, and share its
  order and cancel allowances.

## Trading Limits by Tier

Orders and cancellations use separate token buckets. The per-second rates
show how many tokens each bucket regains per second. The order burst is the
number of tokens a full order bucket holds. Each order uses one token, so a
batch of 10 orders consumes 10 tokens.

| Tier | Order Tokens/s | Order Burst (Orders) | Cancel Tokens/s |
| - | -: | -: | -: |
| Public | 40 | 120 | 80 |
| 0 | 80 | 240 | 160 |
| 1 | 200 | 600 | 400 |
| 2 | 400 | 1,200 | 800 |
| 3 | 800 | 2,400 | 1,600 |
| 4 | 1,600 | 4,800 | 3,200 |

You can [check your assigned tier](https://docs.polymarket.com/api-reference/trading-rate-limits.md#check-your-tier).
See [CLOB Trading Rate Limits](https://docs.polymarket.com/api-reference/trading-rate-limits.md#how-rate-limits-work)
for cancellation costs, batch behavior, and how to retry a rate-limited request.

## Get PrivateLink Access

PrivateLink connects your AWS VPC to Polymarket's production trading API and
WebSocket feeds. When you qualify, Polymarket will email you if you have an
email address on file. Have the 12-digit AWS account ID that will own the
endpoint ready.

* **Dublin (Tier 0).** You can [request Dublin access and set up your VPC endpoint](https://docs.polymarket.com/trading/dublin-privatelink.md#request-access)
  without identity verification.
* **London (Tiers 1–4).** If you trade for your own account, use the
  [London co-location form](https://docs.polymarket.com/api-reference/geoblock.md#server-infrastructure-and-co-location)
  to start identity or business verification. Complete verification before
  requesting the connection.

### If Your Volume Drops

Polymarket checks PrivateLink eligibility daily at **00:00 UTC**. If your wV
falls below the threshold to keep your region's access, you have **48 hours**
to qualify again. The grace period applies to the private connection. Your
trading limits still follow your tier at each daily update.

If you still fall short at the end of the grace period, you lose access to that
region. If you lose London eligibility but still qualify for Tier 0, you can
request Dublin access. You can request access to your previous region again
once you qualify.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
