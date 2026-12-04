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
source_url: 'https://docs.polymarket.com/migrate/polymarket-v2/overview'
updated_at: 2026-12-04
---

# Migrate to Polymarket Protocol V2

> Add V2 markets to an existing SDK, API, or smart-contract integration.

> [!TIP]
>
> **App and website users:** No technical migration is required. Complete any
> approval prompts shown in the app.

Polymarket Protocol V2 introduces new position tokens and contracts for
trading, position operations, and resolution. Follow the guide for your
integration while retaining CTF support. Existing CTF holdings are not converted.

## Rollout Timeline

New markets are being created on Polymarket Protocol V2 in phases. Existing CTF
markets keep their current contracts for trading, settlement, and redemption.
Keep your integration compatible with both Polymarket Protocol V2 and CTF (V1).

All dates are in **2026**, and times are **Eastern Standard Time (EST, UTC−5)**.
The rollout changes market creation; trading start times vary by series.

| Phase | Markets |
| - | - |
| **Phase 1** Monday, November 23, at 8:30 AM | BNB, DOGE, HYPE, SOL, XRP, and ZEC Up/Down, each at 5-minute and 15-minute intervals. Also NYC highest temperature, Warsaw highest temperature, and Munich lowest temperature. |
| **Phase 2** Tuesday, December 1, at 2:00 PM | New crypto, finance, commodities, and weather markets are now being created on V2. |
| **Phase 3** Wednesday, December 2 | Future games for major sports leagues will begin being created on V2. These markets are created two weeks before the games. |

Further rollout updates will be posted here and on
[Polymarket Developers on X](https://x.com/PolymarketDevs).

## What Changes

* **Market identifiers:** Integrations select V2 position IDs or CTF token IDs using the market's version.
* **Trading:** V2 orders use ExchangeV3, signing domain version `"3"`, and new approval targets. CLOB balance and allowance requests for V2 positions use `CONDITIONAL-V2`.
* **Position operations:** V2 balances live in PositionManager. V2 split, merge, and redemption use Router, with updated calls and payout handling.

## Migration Guides

How does your integration connect to Polymarket?

Select all that apply.

For integrations already using pUSD and the CTFExchangeV2 order format,
collateral, wallets, CLOB credentials, and endpoints stay the same.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
