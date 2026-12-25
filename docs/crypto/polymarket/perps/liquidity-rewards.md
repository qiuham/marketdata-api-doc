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
source_url: 'https://docs.polymarket.com/perps/liquidity-rewards'
updated_at: 2026-12-25
---

# Liquidity Rewards

> Earn pUSD rewards by providing two-sided liquidity on Perps, including shared Pre-IPO and Compute pools

Provide two-sided liquidity in eligible Perps markets to earn a share of the
daily reward pools.

Liquidity pool rewards are scored and accrued daily for 24-hour periods from 12:00 UTC to
12:00 UTC. Each period is labeled by its end date. Rewards are paid weekly in
pUSD.

## How Rewards Are Allocated

The program uses daily pools for individual markets and shared category pools
for Pre-IPO and Compute markets. Each firm receives one score per market,
combining its declared and linked accounts. An account that is not grouped
with others is scored independently.

| Market Group | Markets | Daily Pool | Allocation |
| - | -: | -: | - |
| Individual markets | 28 | \$325 | Per market |
| Individual markets | 42 | \$100 | Per market |
| Pre-IPO | 5 | \$10,000 | Shared across the category |
| Compute | 3 | \$5,000 | Shared across the category |
| Asset Tier 1 | 6 | No pool | — |

Tier 4 is retired. Its nine surviving markets move to Asset Tier 3 in the
\$325/day group. ANT also uses the \$325/day pool and Asset Tier 3 rules.
NET is included in the \$325/day group.

### Shared Category Pools

The Pre-IPO pool is \$10,000 per day across its participating markets. The
Compute pool is \$5,000 per day across H100, B200, and B300. These are shared
totals across qualifying firms, rather than amounts paid to each firm. Taker
fees on these markets are discounted by 50%.

To earn from a category pool, a firm must qualify on **every participating
market in that category**, including at least 50% uptime on each. The quoted
notional, maker-share, and scoring requirements are listed below.

Markets enter the category pools as their launch programs end:

| Market | Category Pool Start |
| - | - |
| OPENAI | December 5, 2026 |
| H100, B200, B300 | December 7, 2026 |
| PERPLEXITY, COGNITION, ANDURIL | December 9, 2026 |
| DATABRICKS | December 10, 2026 |

Eligible Pre-IPO listings also offer a separate
[New Listing Quoting Bonus](#pre-ipo-new-listing-quoting-bonus).

Ramp, Revolut, and Stripe are scheduled to open in post-only mode on
December 11, 2026 at 10:00 AM ET (15:00 UTC). These upcoming listings will join
the shared Pre-IPO pool
and use the same seven-day listing bonus structure. They are not included
in the active-market counts above.

DeepSeek’s listing bonus is active. It is scheduled to join the shared Pre-IPO
pool on December 15, 2026 at 7:00 AM ET (12:00 UTC).

The asset tiers below classify markets for liquidity rewards. They are
separate from the trading-volume tiers used to determine fees.

> [accordion] Markets by Pool, Asset Tier, and Cap Class
>
> The cap class identifies the per-side book caps used in scoring. RWA means
> real-world assets. Both distance-band caps for each class are listed under
> [Book-Level Size Caps](#liquidity-score).
>
> | Daily Pool | Asset Tier | Cap Class | Markets |
> | - | - | - | - |
> | \$325 per market | 3 | Tier 3 crypto | 1000PEPE, AAVE, ARB, CASHCAT, DOGE, ENA, FARTCOIN, JUP, LIT, MORPHO, PONS, PRL, UNI, VVV, XMR, ZRO |
> | \$325 per market | 3 | Tier 3 RWA | ANT, BABA, CBRS, CRWV, CXMT, DELL, MRVL, NET, NCLD, SOXL, UNITREE, ZM |
> | \$100 per market | 2 | Tier 2 crypto | BNB, HYPE, SOL, XRP |
> | \$100 per market | 2 | Tier 2 RWA | AAPL, AMD, AMZN, AVGO, BRENTOIL, CL, CRCL, DRAM, GOOGL, HOOD, INTC, META, MSFT, MSTR, MU, NBIS, NVDA, ORCL, PLTR, RKLB, SKHX, SKHY, SNDK, SPCX, TSLA, TSM |
> | \$100 per market | 3 | Tier 3 crypto | AVAX, LINK, NEAR, PUMP, WLD, ZEC |
> | \$100 per market | 3 | Tier 3 RWA | ARM, ASML, COIN, EWY, QCOM, SMSN |
> | \$10,000 shared | Pre-IPO | Pre-IPO / Compute | OPENAI, DATABRICKS, PERPLEXITY, COGNITION, ANDURIL |
> | \$5,000 shared | Compute | Pre-IPO / Compute | H100, B200, B300 |
> | No pool | 1 | Not applicable | BTC, ETH, GOLD, NAS100, SILVER, SP500 |

A firm's reward is its share of the market's total daily score multiplied by
the market's allocated daily pool. The same calculation applies to each
market's allocation within a shared category pool. Open-interest rewards are
not part of this program.

## Eligibility And Maker Share

To qualify for rewards in a market, a firm's combined maker volume across all
markets in that asset tier must represent at least **1% of the tier's total
maker volume over the trailing seven days**. Pre-IPO and Compute markets
are measured separately: a firm must reach at least **1% of each market's
trailing seven-day maker volume**. For example, H100 volume is measured against
H100 alone, not the combined Compute category. Maker share determines
eligibility; it does not multiply the reward score.

Fills against the firm's own accounts, sub-accounts, linked accounts, and
mirrored pairs do not count toward maker share.

Give your Polymarket representative a complete list of the accounts and
sub-accounts your firm uses to quote. Polymarket combines accounts it identifies
as linked and scores them as one firm.

## Liquidity Score

The order book is sampled repeatedly throughout each reward period. Each
sample is a snapshot. Resting liquidity within 50 basis points of the reference
midpoint can score.

### Distance Tiers

| Distance From Midpoint | Asset Tier 2 Weight | Asset Tier 3, Pre-IPO and Compute Weight |
| - | -: | -: |
| Within 5 bps | 1.00 | 1.00 |
| More than 5 bps and within 10 bps | 0.50 | 0.60 |
| More than 10 bps and within 20 bps | 0.25 | 0.40 |
| More than 20 bps and within 50 bps | 0.10 | 0.20 |
| Beyond 50 bps | 0 | 0 |

The reference midpoint is the average of the highest bid and lowest ask price
levels that each contain at least \$1,000 in aggregate resting order notional.
The \$1,000 minimum applies to each price level separately, rather than
cumulative depth across levels. Quoted notional is order price multiplied by
quantity.

> [accordion] Book-Level Size Caps
>
> Each market has a cap shared across eligible firms. The cap applies
> separately to each side and to two distance groups: within 10 bps, and more
> than 10 bps through 50 bps.
>
> | Cap Class | Within 10 bps per Side | More Than 10 bps Through 50 bps per Side |
> | - | -: | -: |
> | Tier 2 crypto | \$130,000 | \$120,000 |
> | Tier 2 RWA | \$200,000 | \$200,000 |
> | Tier 3 crypto | \$25,000 | \$45,000 |
> | Tier 3 RWA | \$15,000 | \$55,000 |
> | Pre-IPO / Compute | \$30,000 | \$110,000 |
>
> If eligible firms' combined size exceeds a cap, their credited size in that
> side and distance group is reduced proportionally before the scoring weights
> are applied. Their quoted notional counts toward the cap even in snapshots
> where they fail the minimum two-sided size requirement.

### Two-Sided Liquidity

A snapshot scores only when the firm meets the minimum quoted notional on both
sides. The minimum is measured before the book-level caps are applied.

| Requirement | Asset Tier 2 | Asset Tier 3 | Pre-IPO and Compute |
| - | - | - | - |
| Minimum quoted notional per side | \$5,000 within 10 bps | \$1,000 within 10 bps | \$1,000 within 50 bps |
| Minimum uptime | 70% of snapshots | 50% of snapshots | 50% of snapshots |

Pre-IPO and Compute markets use Asset Tier 3 scoring weights, with their
minimum-size requirement measured within 50 bps instead of 10 bps.

Weighted bid and ask sizes are added separately, then combined using the
smaller side:

```text theme={null}
snapshot_score = 2 × min(weighted_bid, weighted_ask)
```

A snapshot scores zero if the minimum two-sided quoted notional is not met.

## Uptime

Uptime is the share of completed snapshots in which the firm meets the minimum
quoted notional on both sides:

```text theme={null}
uptime = qualifying_snapshots / completed_snapshots
```

It uses a trailing seven-day lookback, starting no earlier than the new
program's launch or the market's listing. Firms must meet the minimum uptime
for their market shown above.

A firm's daily score is the average of all its snapshot scores during the
reward period. Snapshots with no quotes count as zero.

## Summary Of Program Parameters

| Parameter | Value |
| - | - |
| Daily pools | $325 or $100 per market; $10,000 shared Pre-IPO pool; $5,000 shared Compute pool |
| Reward period | 12:00 UTC to 12:00 UTC |
| Reward payouts | Weekly, in pUSD |
| New listing quoting bonus | \$5,000 per day per qualifying firm per listing for seven days; top two firms, paid after the window |
| Maker-share lookback | 7 days |
| Eligibility threshold | 1% maker share within the asset tier; each Pre-IPO and Compute market measured separately |
| Minimum uptime | 70% for Asset Tier 2; 50% for Asset Tier 3, Pre-IPO and Compute markets |
| Uptime lookback | 7 days, starting no earlier than program launch or market listing |
| Scoring bands | 5, 10, 20, and 50 bps |
| Band weights | Vary by asset tier; see Distance Tiers |
| Credited notional cap | Shared per market, side, and distance group; varies by cap class |
| Reference price | Midpoint of bid and ask price levels with at least \$1,000 each |
| Side combination | Twice the smaller weighted bid or ask size |

## Pre-IPO New Listing Quoting Bonus

The top two qualifying firms on each eligible Pre-IPO listing earn
**\$5,000 per day per firm, per listing, for seven days**. Uptime is scored daily, and
the bonus is paid in pUSD after the seven-day window ends. This is separate
from the shared Pre-IPO maker-pool rewards.

The bonus is calculated **separately for each listing**. A firm that qualifies
on multiple listings can earn a separate bonus on each.

### Qualification

Firms must quote **all markets with an active listing bonus** to qualify.

For each listing, a firm must meet both depth requirements on both sides of
the book in at least **50% of each day's snapshots**:

| Requirement | Per Side |
| - | - |
| Within 50 bps of the reference midpoint | At least \$1,000 additional depth above the quotes used for maker-pool qualification |
| Within 100 bps of the reference midpoint | At least \$3,000 depth |

Quotes used to meet the maker-pool minimum do not count again toward the
additional \$1,000 requirement within 50 bps.

The firm must qualify on **all seven days**. Missing any day forfeits the
bonus; there is no partial payout. Linked accounts are combined as one
firm for each listing. Declare every quoting account and sub-account.

### Ranking And Payment

Qualifying firms are ranked by their average daily uptime on the listing
over the seven-day window, highest first. Ties are broken by higher average
depth within 50 bps.

Each of the top two firms receives the seven days of accrued bonuses after
the window ends. If fewer than two firms qualify on all seven days, each
qualifying firm receives the bonus.

### Bonus Windows

| Markets | Bonus Window |
| - | - |
| PERPLEXITY, COGNITION, ANDURIL | December 9, 2026 at 7:00 AM ET (12:00 UTC) – December 16, 2026 at 7:00 AM ET (12:00 UTC) |
| DEEPSEEK | December 14, 2026 at 7:00 AM ET (12:00 UTC) – December 21, 2026 at 7:00 AM ET (12:00 UTC) |

Each bonus day runs from 12:00 UTC to 12:00 UTC, matching the liquidity
pool reward periods.

## Pre-IPO Launch Taker Rewards

The OpenAI and Databricks launch programs have separate, time-limited maker
and taker cash pools. The new Perplexity, Cognition, and Anduril listings use
the shared Pre-IPO maker pool and a 50% taker-fee discount, rather than a new
daily cash taker pool for each market.

### Pre-IPO Launch Markets

| Market | Cash Reward Window | Daily Maker Pool | Daily Taker Pool |
| - | - | -: | -: |
| OPENAI | 12:00 UTC Nov 28 – 12:00 UTC Dec 5, 2026 (ended) | \$3,000 | \$3,000 |
| DATABRICKS | Through December 9, 2026 (ended) | \$3,000 | \$3,000 |

OpenAI's taker reward days run from 12:00 UTC to 12:00 UTC. Databricks' taker
reward days run from 12:00 PM ET (17:00 UTC) to the same time the next day.
Cash taker rewards are paid in pUSD after review. Maker rewards follow the
weekly liquidity-reward payout schedule above.

### How Taker Rewards Are Allocated

An account's reward in a market is its share of that day's total eligible taker
volume in that market, multiplied by the market's daily pool, up to 5% of the
pool. Volume in one market does not count toward another market's pool.

```text theme={null}
daily_reward = min(account_volume / total_volume × daily_pool, 5% × daily_pool)
```

Amounts not paid out because of the cap are not redistributed.

### Taker Eligibility

An account qualifies in a market for a reward period when its eligible taker
volume in that market in that period is at least **\$1,000**. Linked accounts
are combined and scored as one account.

| Counts | Does not count |
| - | - |
| Taker fills in the market, by notional | Maker fills |
| Fills within the reward period | Liquidations |
| | Fills against your own, sub- or linked accounts |
| | Volume flagged as wash trading or self-trading |

### Taker Program Parameters

| Parameter | Value |
| - | - |
| Daily pool | \$3,000 per market during the listed launch window |
| Duration | See Pre-IPO Launch Markets |
| Reward period | OpenAI: 12:00 UTC to 12:00 UTC; Databricks: 17:00 UTC to 17:00 UTC |
| Reward payouts | After review, in pUSD |
| Minimum to qualify | \$1,000 eligible taker volume per market per period |
| Max per account | 5% of the market's daily pool (for example, \$150 on a \$3,000 pool) |

> [!NOTE]
>
> Polymarket may change program parameters or disqualify activity that is
> manipulative, abusive, or otherwise violates the Terms of Service.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
