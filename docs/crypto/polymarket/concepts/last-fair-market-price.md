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
source_url: 'https://docs.polymarket.com/concepts/last-fair-market-price'
updated_at: 2026-12-22
---

# Last Fair Market Price

> How a market resolves when its event cannot produce a result

Most markets resolve so that winning tokens redeem for **\$1.00** and losing tokens for **\$0.00**. Some markets cannot resolve that way, because the event did not happen as the market requires. For example, a match is walked over, a game is cancelled, or a player does not participate in the specified event.

When that happens, the market's rules may provide that it resolves at its **last fair market price** (LFMP). This is a price between \$0.00 and \$1.00 that reflects what the market was worth just before the event that triggered LFMP became known.

> [!WARNING]
>
> **Read the rules.** Each market's rules say exactly when LFMP applies. Older markets may still say they resolve **50-50** in the same situations. The rules of your market decide, not this page.

## What the resolution price means

A market that resolves at **\$0.64** means:

* Each **Yes** token redeems for **\$0.64**.
* Each **No** token redeems for **\$0.36**.

The two always add up to \$1.00.

In an event with several outcomes, such as a soccer match with Team A, Draw and Team B, each outcome is priced the same way. Only one outcome could have occurred, so the prices are then adjusted to sum to exactly \$1.00.

## When a market resolves at LFMP

Only the market's rules can trigger LFMP. The most common cases are:

* **The event never starts.** A walkover, withdrawal, cancellation or forfeit before play begins.
* **A postponement that runs past the postponement window** in the rules. The window depends on the market, so check its rules.
* **A player prop where the player does not participate**, when the rules say so.
* **The event starts but is never completed, and no official result is declared.** For example, a soccer match abandoned at half-time and not replayed. Markets that can be unconditionally resolved based on play already completed may resolve accordingly during the event. For example, "over 0.5 goals" after a goal was scored may have already resolved during the match. All other markets listed for the event resolve at LFMP.
* **A tennis match that is not completed.** If a player retires or is disqualified, the match winner market resolves to the official winner. Other markets resolve on the play only where the completed play already decided them, such as a completed set. Markets that have not been definitively determined, such as the score of a set that was never played, resolve at LFMP. So certain markets in one match can resolve on the result, while other markets resolve at LFMP.
* **A part of a match that is never reached**, such as an esports map that is not played because the series was already decided.

### When a market does not resolve at LFMP

* **Rescheduled inside the window.** The market stays open and resolves on the rescheduled result.
* **The event is completed and has an official result.** The market resolves on that result, even if something unusual happened. This includes a game declared official after being stopped early.
* **A real draw or tie that the rules settle at 50-50**, such as a draw in some combat sports. That is a result, not LFMP.

## How the price is set

The price reflects what the market was worth **just before the event that triggered LFMP first became known to, or was reasonably anticipated by, market participants**. It starts from the market's own trading and also weighs prices for the same outcome on other platforms, along with other information available to the market at the time.

A market may stay open after a postponement or cancellation is announced. Any trades placed after the announcement still stand, but they don't affect the resolution price.

### Why not just 50-50?

50-50 says both outcomes were equally likely. That is rarely true. If one side was a strong favorite before the news, resolving 50-50 moves value from its holders to the other side without regard to how the market was priced. A fair price returns each position to roughly what it was worth before the event was cancelled, postponed or stopped.

## Examples

> [!NOTE]
>
> These examples are made up for illustration.

### A walkover before the match

A tennis match between **Player A** and **Player B** is scheduled for 3:00 PM UTC. The rules say a walkover resolves at the last fair market price.

| Time (UTC) | What happens | Price of "Player A" |
| - | - | - |
| 10:00 AM – 1:30 PM | Normal trading, with Player A the underdog | Between \$0.09 and \$0.11 |
| 1:40 PM | The tournament announces that Player B has withdrawn | |
| 1:45 PM – 2:15 PM | Trades after the news, from traders expecting Player A to advance | About \$0.95 |

* **Cut-off:** 1:40 PM UTC, when the withdrawal was announced.
* **Resolution:** roughly **\$0.10**, from the trading before the cut-off. Each Player A token redeems for \$0.10, and each Player B token for \$0.90.
* The trades at roughly \$0.95 after the withdrawal are not used. Someone who bought Player A at \$0.95 after the announcement redeems at \$0.10.

### A soccer match abandoned during play

**Team A** is heavily favored over **Team B**. The event has three markets: Team A, Draw, and Team B. The rules say that if the match is abandoned and not replayed within the window, the markets resolve at the last fair market price.

| When | What happens | Team A | Draw | Team B |
| - | - | - | - | - |
| Before kickoff | Normal trading | \$0.75 | \$0.17 | \$0.08 |
| 30th minute | Team A scores, 1–0 | \$0.88 | \$0.09 | \$0.03 |
| 66th minute | Last trading before the stoppage | \$0.90 | \$0.08 | \$0.02 |
| 67th minute | The match is abandoned and not replayed within the window | | | |

* **The moment that counts** is the abandonment in the 67th minute, not kickoff.
* **Resolution:** Team A **\$0.90**, Draw **\$0.08**, Team B **\$0.02**, the prices just before play stopped. Each Yes token redeems at its market's price, and the three sum to \$1.00.
* **Markets already decided still resolve on the play.** A market on "over 0.5 goals" was decided by Team A's goal, so it resolves Yes.
* **Why not the pre-match price?** Play had already happened, and Team A was leading. Resolving at the \$0.75 from before kickoff would ignore the 67 minutes that were played.
* Trades placed after the abandonment do not impact LFMP.

## FAQs

> [accordion] What is "last fair market price"?
>
> It is the price a market resolves at when its event cannot produce a result. It reflects what the market was worth just before the event that triggered LFMP became known, not the last trade before trading stopped.

> [accordion] Why did my market resolve at a price instead of Yes or No?
>
> Something happened that the market's rules treat as a "no result", such as a walkover, a cancellation or a postponement past the postponement window. The rules specify that the market resolves at its last fair market price rather than \$1.00 or \$0.00.

> [accordion] One market in my multi-outcome event resolves at LFMP. What happens to the others?
>
> In a [negative risk](https://docs.polymarket.com/concepts/negative-risk.md) event, where only one outcome can win, the markets resolve together. If one market in the event resolves at LFMP, every market in the event resolves at LFMP. The prices are then adjusted in proportion so they add up to exactly \$1.00. For example, if a soccer match is abandoned, Team A, Draw and Team B all resolve at LFMP, and the three prices sum to \$1.00. An outcome that had already been ruled out stays at \$0.00. This does not apply when one outcome simply drops out, such as a player who withdraws from a tournament. That market usually resolves No under its rules, and the rest of the event carries on.

> [accordion] My market says it resolves 50-50 if the event is cancelled. Does LFMP apply?
>
> No. Each market resolves by its own rules. If its rules say 50-50, it resolves 50-50.

> [accordion] The game was postponed. Will my market resolve straight away?
>
> No. If the event is rescheduled inside the postponement window in the rules, the market stays open and resolves on the rescheduled result. Only once the postponement window has passed, or the event is cancelled, does it resolve at LFMP. If the rules have no postponement window, the market stays open until the event is played.

> [accordion] The match started but was abandoned. What happens?
>
> Your market's rules always govern, so check them first. If an official result is declared, markets resolve on the official result. If the match is never completed and no official result is declared, markets that can be unconditionally resolved based on play already completed will resolve based on that play. All other markets resolve at LFMP, priced from the moment play stopped, not from before the match.

> [accordion] A player retired mid-match. What happens?
>
> The match winner market resolves to the official winner. Other markets resolve on the result where the completed play already decided them, such as a completed set. Markets that have not been definitively determined resolve at LFMP. So certain markets in one match can resolve on the result, while other markets resolve at LFMP.

> [accordion] My player didn't play. What happens to my prop?
>
> If the rules say so, the prop resolves at its price from before the news that the player was out, such as an injury report or the lineup announcement.

> [accordion] How is the price worked out?
>
> From the market's own trading before the event that triggered LFMP became known. Prices for the same outcome on other platforms are taken into account, along with other information available to the market at the time.

> [accordion] Why don't trades after the news impact LFMP?
>
> Trades after the news are made with knowledge the market had not yet priced. Those trades still stand, but the tokens redeem at LFMP.

> [accordion] How does LFMP affect a combo?
>
> The leg stays in the combo priced at LFMP, and the combo's payout is multiplied by that price. A leg at LFMP never rescues a combo that already has a losing leg. See [Combinatorial positions](https://docs.polymarket.com/trading/positions/combinatorial.md).

> [accordion] Will the same event resolve at the same price on Polymarket US?
>
> Not necessarily. Both use the same approach, but each market's price starts from its own trading, so the two can differ. Each market also follows its own rules, so the same situation can resolve at LFMP on one and 50-50 on the other.

> [accordion] Can a postponement resolve differently here than elsewhere?
>
> Yes. Each market's rules set its own postponement window, and other platforms may have a different postponement window. A market on a match rescheduled three days after its originally scheduled date and time can stay open on one platform and resolve at LFMP on another.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
