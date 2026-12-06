---
api_type: reference
source_type: llms_txt
version: ''
scope: crypto
asset_class: digital_asset
domain: exchanges
provider: kraken
provider_name: Kraken
product: api
product_id: kraken
source_url: 'https://docs.kraken.com/institutional/guides/overview'
updated_at: 2026-12-06
---

# Institutional overview

> OTC trading, custody, and prime brokerage APIs — designed for institutions managing large positions or client assets

Kraken's Institutional platform covers three services: OTC, Custody, and Prime. Prime is available over REST, FIX, and WebSocket. Access to all Institutional APIs requires onboarding through your Kraken Account Manager.

## Services overview

| Service | What it does | Protocol |
| :- | :- | :- |
| **OTC** | Execute large block trades off the order book with minimal market impact | REST |
| **Custody** | Secure digital asset storage with segregated accounts, deposits, and withdrawals | REST |
| **Prime REST** | Settle Prime trading activity through settlement batches | REST |
| **Prime FIX** | Order entry, order updates, and market data over FIX 4.4 | FIX 4.4 |
| **Prime WebSocket** | Order entry, RFQ, market data, and real-time account streams | WebSocket |

## What can I build?

> [card] Block trading desk
>
> Use the **OTC REST** API to request quotes and execute large trades at negotiated prices, avoiding slippage on the public order book. Suitable for single-asset and cross-asset block trades.

> [card] Institutional custody
>
> Use the **Custody REST** API to manage segregated wallets, automate deposit monitoring, initiate withdrawals, and reconcile client balances programmatically.

> [card] Prime order management
>
> Use **Prime FIX** for session-based order entry and market data, with cancel on disconnect and FIX message recovery on order sessions. Suited to systematic trading workflows that already speak FIX.

> [card] Real-time prime data
>
> Use **Prime WebSocket** to place orders, request quotes, and stream market data, fills, exposure, and balances into your own execution or risk systems. Use **Prime REST** to settle the resulting positions.

## Choosing your protocol

| Need | Use |
| :- | :- |
| Large off-book trade at a specific price | OTC REST |
| Programmatic custody and asset movement | Custody REST |
| Order entry with FIX session recovery | Prime FIX |
| Order entry, RFQ, and real-time fills, exposure, and balances | Prime WebSocket |
| FIX order entry plus account streams such as balances and exposure | Prime FIX + Prime WebSocket |
| Settlement of Prime trades | Prime REST |

## Getting started

All Institutional API access requires onboarding. Contact your Account Manager or reach out at [institutional@kraken.com](mailto:institutional@kraken.com) to:

* Request API credentials for the services you need
* Get your FIX session details and allowlist your IP addresses if using Prime FIX
* Complete any required NDA or compliance documentation

> [card] [Custody REST authentication](https://docs.kraken.com/institutional/guides/custody-rest-auth.md)
>
> How to authenticate requests to the Custody REST API

> [card] [Prime WebSocket authentication](https://docs.kraken.com/institutional/guides/prime-websocket-auth.md)
>
> How to authenticate and subscribe to Prime WebSocket channels
