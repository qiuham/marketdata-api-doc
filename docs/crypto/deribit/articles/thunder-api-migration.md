---
exchange: deribit
source_url: https://docs.deribit.com/articles/thunder-api-migration
api_type: Guide
updated_at: 2026-12-23 19:04:34.150063
---

# Legacy Thunder API Migration Guide

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.deribit.com/llms.txt
> Use this file to discover all available pages before exploring further.


> Move market data, trading, and reconciliation workflows off legacy Thunder multicast and FIX before the planned 2 February 2027 retirement.

Deribit plans to retire the legacy Thunder multicast feed (`239.111.111.*`) and [legacy FIX 4.4 API](https://docs.deribit.com/fix-api/production/overview.md) on **2 February 2027**. This guide shows how to identify affected integrations, choose replacements, and test before switching. **Starbase and JSON-RPC are not affected.** In particular, Starbase FIX Drop Copy is a different service from legacy FIX 4.4.

## 1. Find affected integrations

* **Multicast:** Check for subscriptions to `239.111.111.*`. If you receive data through a vendor, relay, or hosted service, ask whether its upstream feed is the [legacy Thunder multicast feed](https://support.deribit.com/hc/en-us/articles/28388653259165-Multicast-Channels) and when it will switch.
* **FIX:** Check for clients using the Deribit FIX 4.4 gateway, including `fix.deribit.com` and test integrations using `fix-test.deribit.com`. Ask vendors that manage your connections whether they use legacy FIX on your behalf.
* **Backup and test:** Include disaster recovery, standby, and test-only consumers. Record which instruments, order types, market data fields, and trade or order reports each integration needs.

## 2. Choose a replacement for each workflow

| Workflow | Standard Deribit API | If you have Starbase access |
| - | - | - |
| Public market data and pricing | [JSON-RPC WebSocket subscriptions](https://docs.deribit.com/articles/notifications.md) for books, trades, and tickers. | [Starbase SBE multicast](https://docs.deribit.com/starbase/multicast-channels.md) for low-latency derivatives market data. |
| Order entry and management | [JSON-RPC](https://docs.deribit.com/articles/json-rpc-overview.md) for trading over WebSocket or HTTP. | [Starbase SBE order entry](https://docs.deribit.com/starbase/binary-api-reference.md) for supported derivatives workflows. |
| Order and trade reporting | Authenticated [WebSocket user notifications](https://docs.deribit.com/articles/notifications.md) for live order and trade updates. Use [order and trade history](https://docs.deribit.com/articles/accessing-historical-trades-orders.md) to reconcile after a gap. | [Starbase FIX Drop Copy](https://docs.deribit.com/starbase/fix-drop-copy-api.md) for clients trading through a Starbase order-entry gateway. It is a reporting feed, not an order-entry API. |
| Instrument discovery and trading status | [public/get\_instruments](https://docs.deribit.com/api-reference/market-data/public-get_instruments.md) for instrument definitions and `state`, and [public/ticker](https://docs.deribit.com/api-reference/market-data/public-ticker.md) for last price and 24-hour volume, high, and low. For combo instruments, use [public/get\_combo\_details](https://docs.deribit.com/api-reference/combo-books/public-get_combo_details.md). | [Starbase Reference Data](https://docs.deribit.com/starbase/reference-data.md): the SBE `InstrumentDefinition` feed, or Starbase REST `get_instruments` for a subset of the fields. |
| Positions | [private/get\_positions](https://docs.deribit.com/api-reference/account-management/private-get_positions.md) for current positions, and [private/get\_position](https://docs.deribit.com/api-reference/account-management/private-get_position.md) for one instrument. | Positions are available through the standard APIs; SBE and FIX Drop Copy carry the position changes that occur during trading. |
| Account equity, balance, and margin | [private/get\_account\_summary](https://docs.deribit.com/api-reference/account-management/private-get_account_summary.md) for equity, balance, and margin per currency or portfolio margin. | Query the standard API for the Starbase portfolio; FIX Drop Copy carries trades, not balances. |

The replacements are not drop-in compatible. Check product coverage, fields, update frequency, and recovery behavior before committing to a path. Use JSON-RPC for spot trading; Starbase is derivatives-only and requires [onboarding and private connectivity](https://docs.deribit.com/starbase/quickstart.md).

## 3. Test the replacement

1. **Set up test access.** Follow the [Deribit API quickstart](https://docs.deribit.com/articles/deribit-quickstart.md) for JSON-RPC or the [Starbase quickstart](https://docs.deribit.com/starbase/quickstart.md) for Starbase. Test and production use separate credentials.
2. **Validate market data and recovery.** Compare the instruments and fields your pricing or trading systems consume. For WebSocket order books, test snapshot and incremental handling and resubscribe if `prev_change_id` does not match the last `change_id`. For Starbase SBE, test [order book reconstruction](https://docs.deribit.com/starbase/order-book-maintenance.md) and [gap recovery](https://docs.deribit.com/starbase/retransmit-gateway.md) with the Starbase schema and channels.
3. **Exercise the full order lifecycle.** In test, place, amend, and cancel orders. Verify rejects, partial fills, and reconnect behavior for the products and order types you use. Check how the new API identifies orders and trades before relying on those IDs for reconciliation.
4. **Reconcile reference, position, and account data.** Compare instrument definitions, position sizes and average prices, and equity, balance, and margin against the values the legacy FIX integration reported at the same timestamp. Check how each API expresses contract size and quantity increments (`ContractMultiplier` on FIX), and whether combo instruments appear where you expect them.
5. **Rehearse failover.** Simulate a disconnect and verify that you can recover without skipping or double-counting events. Test the backup path as well as the primary one.

## 4. Switch before the retirement date

Run the old and new data or reporting feeds in parallel where possible. Keep only one order-entry path active per strategy during the cutover so it cannot submit duplicate orders. Confirm that your replacement can see and manage any open orders you intend to carry over. Once primary and backup integrations are verified, remove their dependency on legacy multicast or FIX.

If a provider has not confirmed its migration or a replacement does not support your workflow, contact your Deribit representative or [Deribit Support](https://support.deribit.com/). Include the interface you use, affected instruments and features, and whether the integration is primary, backup, or test-only. Do not send API keys or secrets.


## Related topics

- [Deribit Production FIX API Overview](https://docs.deribit.com/fix-api/production/overview.md)
- [FIX API Changelog](https://docs.deribit.com/changelogs/fix.md)
- [Market Data Collection](https://docs.deribit.com/articles/market-data-collection-best-practices.md)
- [Starbase API Overview](https://docs.deribit.com/starbase/overview.md)
- [Coinbase International Exchange API Migration](https://docs.deribit.com/articles/intx-api-migration.md)