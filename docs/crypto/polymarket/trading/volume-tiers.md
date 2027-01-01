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
updated_at: 2027-01-01
---

# Rate Limits and Volume Tiers

> Check your CLOB order and cancel limits by trading volume and see who qualifies for PrivateLink.

On Polymarket International, your trading volume over the past 30 days
determines how quickly you can place and cancel orders on the CLOB.

> [!WARNING]
>
> These limits take effect on **January 22, 2027**. Until then, the [current
> trading limits](https://docs.polymarket.com/api-reference/trading-rate-limits.md#volume-tiers) apply.

## Find Your Tier

Tiers update daily. You earn a tier at the **Volume to Earn** threshold and
keep it while your qualifying volume meets the **Volume to Keep** threshold.

| Tier | Volume to Earn | Volume to Keep | Orders/s | Order Burst | Cancel Tokens/s |
| - | -: | -: | -: | -: | -: |
| Public | — | — | 40 | 120 | 80 |
| 1 | \$80,000 | \$72,000 | 80 | 240 | 160 |
| 2 | \$120,000 | \$108,000 | 150 | 450 | 300 |
| 3 | \$250,000 | \$200,000 | 200 | 600 | 400 |
| 4 | \$500,000 | \$400,000 | 300 | 900 | 600 |
| 5 | \$1M | \$800,000 | 400 | 1,200 | 800 |
| 6 | \$4M | \$3.2M | 800 | 2,400 | 1,600 |
| 7 | \$10M | \$8M | 1,600 | 4,800 | 3,200 |

Order burst is how many orders you can send at once from a full bucket.
Cancellations use a [separate bucket](https://docs.polymarket.com/api-reference/trading-rate-limits.md#how-rate-limits-work).
Your order rate may drop at launch. [Compare your current limits](https://docs.polymarket.com/api-reference/trading-rate-limits.md#check-your-tier).

### How Volume Counts

Each fill counts in dollars (shares × fill price). Maker and taker fills count equally.

* Fee-paying markets count at 100%. Fee-free and promotional markets count at 25%, with no cap.
* Linked wallets pool their volume and share one set of limits. Self-trades and trades between linked wallets do not count.

### Tier Reviews

Market makers active on fee-free markets and traders with proof of equivalent
volume on another exchange can [apply for a grant](https://docs.google.com/forms/d/e/1FAIpQLSc9GdBZrZH_mqivaJ9zQSpL2rpE-2ni_P9wScJRAW7QX9iwww/viewform?usp=publish-editor)
for a higher tier or London PrivateLink access.
Grants normally last 30 days. Market makers quoting thin fee-paying markets
can also [request an individual tier review](https://docs.polymarket.com/api-reference/trading-rate-limits.md#get-help).

## Get PrivateLink Access

The same rate limits apply on PrivateLink and the public internet.

* **Dublin.** One filled API order in the past 30 days qualifies you to [request access](https://docs.polymarket.com/trading/dublin-privatelink.md#request-access). There is no minimum volume, identity check, or Polymarket access fee.
* **London.** If you trade for your own account, [submit a co-location request](https://docs.polymarket.com/api-reference/geoblock.md#server-infrastructure-and-co-location). If you've already submitted one, we'll contact you directly. London requires identity or business verification. You also need Tier 3 (\$250,000) and one filled API order in the past 30 days, or an approved [grant](https://docs.google.com/forms/d/e/1FAIpQLSc9GdBZrZH_mqivaJ9zQSpL2rpE-2ni_P9wScJRAW7QX9iwww/viewform?usp=publish-editor).

London's proximity to the matching engine gives fast takers an advantage on
markets without a taker delay. Polymarket will review the entry threshold
30 days after launch.

### Existing Connections

Existing Dublin users keep access. Existing London users have 14 days from
launch (**February 5, 2027** on the current schedule) to qualify. You need
current verification and either \$200,000 in 30-day volume or an approved
grant. If your volume falls short at the deadline or later and you have no
grant, you get 14 days' notice before a move to Dublin.

After 60 days without an API order, Polymarket emails you. You have seven
days to resume trading and keep your connection.

### Common concerns

**If I have multiple accounts, does my volume combine for PrivateLink?**\
Yes. Volume across your linked wallets is combined, and it counts toward your
tier and the \$250,000 London requirement. Trades between your own linked
wallets don't count.

**Will sharing one limit hurt my linked wallets?**\
For almost everyone, no. In a week of December data, active linked groups
would have lost less than 0.01% of their orders by sharing one limit. Linked
wallets already share a limit today. Combining their volume also helps you
reach a higher tier than each wallet would alone.

**Why not give each wallet its own limit?**\
It would let accounts get more capacity by splitting activity across wallets,
without trading more. Limits should grow with trading volume, not the number
of wallets.

**Will my limits go down?**\
Some will, so check the tier table. Based on the same week, fewer than 0.5%
of active API accounts would hit the new limits more often than they do today.

**Why does London need \$250k in volume?**\
London is our fastest connection. Opening it to everyone now would make it
easier for fast takers to pick off resting quotes on markets without a taker
delay. We'll review the requirement after 30 days, and plan to lower it once
cancel priority and automated setup are live.

**What if I don't meet the London requirement?**\
You can use Dublin with no KYC or volume requirement, as long as you've had
one filled API order in the last 30 days. You can also [apply for a London grant](https://docs.google.com/forms/d/e/1FAIpQLSc9GdBZrZH_mqivaJ9zQSpL2rpE-2ni_P9wScJRAW7QX9iwww/viewform?usp=publish-editor)
with equivalent volume on another exchange, or as a market maker on
fee-free markets. London always requires KYC.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
