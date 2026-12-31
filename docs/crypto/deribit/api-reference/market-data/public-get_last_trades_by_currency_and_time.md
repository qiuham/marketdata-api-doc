---
exchange: deribit
source_url: https://docs.deribit.com/api-reference/market-data/public-get_last_trades_by_currency_and_time
api_type: JSON-RPC
updated_at: 2026-12-31 19:06:24.167542
---

# public/get_last_trades_by_currency_and_time

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.deribit.com/llms.txt
> Use this file to discover all available pages before exploring further.


> Retrieves the latest trades that have occurred for instruments in a specific currency within a specified time range. Returns trade details including price, amount, direction, timestamp, and trade ID.

At least one of `start_timestamp` and `end_timestamp` is required; both can be sent together. Results can be filtered by instrument kind (and, for options, by `option_kind`). Use the `count` parameter to limit the number of trades returned (default `10`, maximum `1000`), and `sorting` to control the order.

**Constraints:**
- `option_kind` is accepted only together with `kind=option`.
- Timestamps must be non-negative integers. `start_timestamp` cannot be in the future or later than `end_timestamp` (`-32602`, with the reason in `data.reason`).
- `count` above `1000` returns `-32602` (`value is too high`).
- If `end_timestamp` is older than the recent trade history kept by the server, the call succeeds with `trades: []` and `has_more: false`. An empty result therefore does not prove that no trades ever existed in that period.
- When `sorting` is omitted, results are ascending if a start bound is supplied and descending otherwise.

**Note:** Block RFQ trades with delayed publication are returned only after their publication time (`block_delayed`). They keep their original `timestamp` and `trade_seq`, so results for a past time or sequence range can gain trades after publication.

**Note:** For currencies with spot instruments routed to Coinbase Exchange, this call is not supported when `kind` is `spot` or `any` (error `11060`, `not_supported_for_coinbase_routed_spot`) — and `any` is the default when `kind` is omitted, so pass a derivative `kind` (for example `future` or `option`) to avoid it. A currency counts as routed when it is the base or the quote of a routed pair. Other kinds are unaffected. Use [Get product trades](https://docs.cdp.coinbase.com/api-reference/exchange-api/rest-api/products/get-product-trades) directly for full trade history by instrument.

**📖 Related Articles:** 
- [Using the currency Parameter](https://docs.deribit.com/articles/currency-parameter)
- [Spot Trading: Deribit and Coinbase-Routed Instruments](https://docs.deribit.com/articles/spot-trading-venues)

[Try in API console](https://test.deribit.com/api_console?method=%2Fpublic%2Fget_last_trades_by_currency_and_time)


## OpenAPI

````yaml /specifications/deribit_openapi.json get /public/get_last_trades_by_currency_and_time
openapi: 3.0.0
info:
  title: Deribit API
  version: 2.1.1
servers:
  - url: https://test.deribit.com/api/v2
security: []
tags:
  - name: WebSocket Only
    description: Can only be used over websockets.
  - name: Public
    description: Public methods can be used without authentication.
  - name: Private
    description: >-
      <p>Private methods require authentication. All requests must include a
      valid OAuth2 token.</p>

      <p>A token can be requested using the <a
      href="#public-auth">/public/auth</a> method.</p>

      <p>When using the websockets protocol, the token must be included as a
      parameter <code>access_token</code> in the message. When using REST (HTTP
      GET), the token may also be passed in the <code>Authorization</code>
      header.</p>
  - name: Authentication
  - name: Session Management
  - name: Subscription Management
    description: >-
      Subscription works as [notifications](#notifications), so users will
      automatically (after subscribing) receive messages from the server.
      Overview for each channel response format is described in
      [subscriptions](#subscriptions) section.
  - name: Account Management
  - name: Trading
  - name: Market Data
  - name: Wallet
  - name: Chat
  - name: lsp
    description: >-
      Methods and notifications for the Liquidity Support Program (LSP), the
      mechanism that assigns risk from liquidated positions to designated LSP
      participant subaccounts before falling back to auto-deleveraging (ADL).
paths:
  /public/get_last_trades_by_currency_and_time:
    get:
      tags:
        - Market Data
        - Public
      description: >+
        Retrieves the latest trades that have occurred for instruments in a
        specific currency within a specified time range. Returns trade details
        including price, amount, direction, timestamp, and trade ID.


        At least one of `start_timestamp` and `end_timestamp` is required; both
        can be sent together. Results can be filtered by instrument kind (and,
        for options, by `option_kind`). Use the `count` parameter to limit the
        number of trades returned (default `10`, maximum `1000`), and `sorting`
        to control the order.


        **Constraints:**

        - `option_kind` is accepted only together with `kind=option`.

        - Timestamps must be non-negative integers. `start_timestamp` cannot be
        in the future or later than `end_timestamp` (`-32602`, with the reason
        in `data.reason`).

        - `count` above `1000` returns `-32602` (`value is too high`).

        - If `end_timestamp` is older than the recent trade history kept by the
        server, the call succeeds with `trades: []` and `has_more: false`. An
        empty result therefore does not prove that no trades ever existed in
        that period.

        - When `sorting` is omitted, results are ascending if a start bound is
        supplied and descending otherwise.


        **Note:** Block RFQ trades with delayed publication are returned only
        after their publication time (`block_delayed`). They keep their original
        `timestamp` and `trade_seq`, so results for a past time or sequence
        range can gain trades after publication.


        **Note:** For currencies with spot instruments routed to Coinbase
        Exchange, this call is not supported when `kind` is `spot` or `any`
        (error `11060`, `not_supported_for_coinbase_routed_spot`) — and `any` is
        the default when `kind` is omitted, so pass a derivative `kind` (for
        example `future` or `option`) to avoid it. A currency counts as routed
        when it is the base or the quote of a routed pair. Other kinds are
        unaffected. Use [Get product
        trades](https://docs.cdp.coinbase.com/api-reference/exchange-api/rest-api/products/get-product-trades)
        directly for full trade history by instrument.


        **📖 Related Articles:** 

        - [Using the currency
        Parameter](https://docs.deribit.com/articles/currency-parameter)

        - [Spot Trading: Deribit and Coinbase-Routed
        Instruments](https://docs.deribit.com/articles/spot-trading-venues)


        [Try in API
        console](https://test.deribit.com/api_console?method=%2Fpublic%2Fget_last_trades_by_currency_and_time)

      parameters:
        - name: currency
          required: true
          in: query
          schema:
            $ref: '#/components/schemas/currency'
          description: >
            The currency symbol.


            **📖 Related Article:** [Using the currency
            Parameter](https://docs.deribit.com/articles/currency-parameter)
        - name: kind
          required: false
          in: query
          schema:
            $ref: '#/components/schemas/kind_with_combo_all'
          description: >-
            Instrument kind, `"combo"` for any combo or `"any"` for all. If not
            provided instruments of all kinds are considered
        - name: option_kind
          in: query
          required: false
          schema:
            type: string
            enum:
              - call
              - put
              - any
          description: >-
            Option type filter: `call`, `put` or `any`. Valid only when `kind`
            is `option`; with any other `kind` the request fails with `-32602`.
            Omitting it is equivalent to `any`.
        - name: start_timestamp
          in: query
          required: false
          schema:
            $ref: '#/components/schemas/timestamp'
            example: 1770984000000
          description: >-
            The earliest timestamp to return result from (milliseconds since the
            UNIX epoch). Non-negative integer. Cannot be in the future or later
            than `end_timestamp`. At least one of `start_timestamp` and
            `end_timestamp` must be provided.
        - name: end_timestamp
          in: query
          required: false
          schema:
            $ref: '#/components/schemas/timestamp'
            example: 1770987600000
          description: >-
            The most recent timestamp to return result from (milliseconds since
            the UNIX epoch). Non-negative integer. If it is older than the
            recent trade history kept by the server, an empty result is returned
            (see the method description). At least one of `start_timestamp` and
            `end_timestamp` must be provided.
        - name: count
          required: false
          in: query
          schema:
            type: integer
            maximum: 1000
            minimum: 1
          description: Number of requested items, default - `10`, maximum - `1000`
        - name: sorting
          in: query
          required: false
          schema:
            $ref: '#/components/schemas/sorting'
          description: >-
            Direction of results sorting: `asc` (oldest first) or `desc` (newest
            first). When omitted or `default`, results are ascending if a start
            bound (`start_timestamp`) is supplied and descending otherwise, so
            the default is a deterministic order. An explicit `asc` / `desc` is
            always honoured.
      requestBody:
        content:
          application/json:
            examples:
              request:
                summary: JSON-RPC Request Example
                value:
                  jsonrpc: '2.0'
                  id: 1469
                  method: public/get_last_trades_by_currency_and_time
                  params:
                    currency: BTC
                    start_timestamp: 1770984000000
                    end_timestamp: 1770987600000
                    count: 1
        description: JSON-RPC request body
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PublicTradesHistoryResponse'
              examples:
                response:
                  summary: Response example
                  value:
                    jsonrpc: '2.0'
                    id: 1469
                    result:
                      trades:
                        - trade_seq: 467
                          trade_id: '415305279'
                          timestamp: 1770984454552
                          tick_direction: 2
                          price: 0.0525
                          mark_price: 0.05253883
                          iv: 45.91
                          instrument_name: BTC-24APR26-72000-C
                          index_price: 66930.31
                          direction: buy
                          amount: 3
                          contracts: 3
                      has_more: true
          description: Success response
      x-codeSamples:
        - lang: bash
          label: cURL
          source: |-
            curl --request POST \
              --url https://test.deribit.com/api/v2/public/get_last_trades_by_currency_and_time \
              --header 'Content-Type: application/json' \
              --data '{
              "jsonrpc": "2.0",
              "id": 1469,
              "method": "public/get_last_trades_by_currency_and_time",
              "params": {
                "currency": "BTC",
                "start_timestamp": 1770984000000,
                "end_timestamp": 1770987600000,
                "count": 1
              }
            }'
components:
  schemas:
    currency:
      enum:
        - BTC
        - ETH
        - USDC
        - USDT
        - EURR
      type: string
      description: Currency, i.e `"BTC"`, `"ETH"`, `"USDC"`
    kind_with_combo_all:
      enum:
        - future
        - option
        - spot
        - future_combo
        - option_combo
        - combo
        - any
      type: string
      description: >-
        Instrument kind: `"future"`, `"option"`, `"spot"`, `"future_combo"`,
        `"option_combo"`, `"combo"` for any combo or `"any"` for all
    timestamp:
      example: 1536569522277
      type: integer
      description: The timestamp (milliseconds since the Unix epoch)
    sorting:
      enum:
        - asc
        - desc
        - default
      type: string
    PublicTradesHistoryResponse:
      properties:
        jsonrpc:
          type: string
          enum:
            - '2.0'
          description: The JSON-RPC version (2.0)
        id:
          type: integer
          description: The id that was sent in the request
        result:
          type: object
          properties:
            trades:
              type: array
              items:
                $ref: '#/components/schemas/public_trade'
            has_more:
              type: boolean
          required:
            - trades
            - has_more
      required:
        - result
        - jsonrpc
      type: object
    public_trade:
      properties:
        trade_id:
          $ref: '#/components/schemas/trade_id'
        trade_seq:
          $ref: '#/components/schemas/trade_seq'
        instrument_name:
          $ref: '#/components/schemas/instrument_name'
        timestamp:
          $ref: '#/components/schemas/trade_timestamp'
        starbase_timestamp:
          $ref: '#/components/schemas/starbase_timestamp'
          description: >-
            Optional field: the Starbase causal timestamp of the trade, in
            nanoseconds since the UNIX epoch (present only for trades matched in
            Starbase)
        direction:
          $ref: '#/components/schemas/direction'
          description: Trade direction of the taker
        tick_direction:
          $ref: '#/components/schemas/tick_direction'
        index_price:
          type: number
          description: Index Price at the moment of trade
        price:
          $ref: '#/components/schemas/price'
          description: The price of the trade
        amount:
          type: number
          description: >-
            Trade amount. For perpetual and inverse futures the amount is in USD
            units. For options and linear futures it is the underlying base
            currency coin.
        contracts:
          type: number
          description: >-
            Trade size in contract units (optional, may be absent in historical
            trades)
        iv:
          type: number
          description: Option implied volatility for the price (Option only)
        liquidation:
          type: string
          enum:
            - M
            - T
            - MT
          description: >-
            Optional field (only for trades caused by liquidation): `"M"` when
            maker side of trade was under liquidation, `"T"` when taker side was
            under liquidation, `"MT"` when both sides of trade were under
            liquidation
        mark_price:
          type: number
          nullable: true
          description: Mark Price at the moment of trade
        block_trade_id:
          $ref: '#/components/schemas/block_trade_id_in_result'
        block_trade_leg_count:
          $ref: '#/components/schemas/block_trade_leg_count'
        block_delayed:
          $ref: '#/components/schemas/block_delayed'
        combo_id:
          type: string
          description: >-
            Optional field containing combo instrument name if the trade is a
            combo trade
        combo_trade_id:
          type: string
          description: >-
            Optional field containing combo trade identifier if the trade is a
            combo trade
        starbase_match_id:
          type: integer
          description: >-
            Optional field containing the Starbase match identifier (present
            only for trades matched via Starbase)
        block_rfq_id:
          type: integer
          description: ID of the Block RFQ - when trade was part of the Block RFQ
        legs:
          type: array
          items:
            $ref: '#/components/schemas/public_trade'
          description: Leg trades, present when querying only combo trades.
      required:
        - trade_id
        - instrument_name
        - timestamp
        - trade_seq
        - direction
        - tick_direction
        - index_price
        - price
        - amount
        - mark_price
      type: object
    trade_id:
      type: string
      description: Unique (per currency) trade identifier
    trade_seq:
      type: integer
      description: The sequence number of the trade within instrument
    instrument_name:
      example: BTC-PERPETUAL
      type: string
      description: Unique instrument identifier
    trade_timestamp:
      example: 1517329113791
      type: integer
      description: The timestamp of the trade (milliseconds since the UNIX epoch)
    starbase_timestamp:
      example: 1536569522277000000
      type: integer
      description: >-
        The Starbase causal timestamp of the trade (nanoseconds since the Unix
        epoch)
    direction:
      enum:
        - buy
        - sell
      type: string
      description: 'Direction: `buy`, or `sell`'
    tick_direction:
      enum:
        - 0
        - 1
        - 2
        - 3
      type: integer
      description: >-
        Direction of the "tick" (`0` = Plus Tick, `1` = Zero-Plus Tick, `2` =
        Minus Tick, `3` = Zero-Minus Tick).
    price:
      type: number
      description: >-
        Price in the instrument's price units (quote currency for futures and
        spot).
    block_trade_id_in_result:
      example: '154'
      type: string
      description: ID of the Block Trade or Block RFQ trade, when the trade was part of one
    block_trade_leg_count:
      example: 3
      type: integer
      description: >-
        Number of legs in the Block Trade or Block RFQ trade, when the trade was
        part of one
    block_delayed:
      example: 1730827181502
      type: integer
      description: >-
        Optional field (only for Block RFQ trades with delayed publication): the
        time the trade is published to public data feeds, in milliseconds since
        the UNIX epoch. Until then, the trade is returned only to its
        counterparties and is not included in public trades or the Block RFQ
        trade tape. The trade never updates the ticker `last_price` or tick
        direction, or the 24-hour `high`, `low` and `price_change`; its volume
        is reported in `volume_delayed`.

````

## Related topics

- [Spot Trading: Deribit and Coinbase-Routed Instruments](https://docs.deribit.com/articles/spot-trading-venues.md)
- [Using the currency Parameter](https://docs.deribit.com/articles/currency-parameter.md)
- [JSON-RPC API Changelog](https://docs.deribit.com/changelogs/jsonrpc.md)
- [Market Data Collection](https://docs.deribit.com/articles/market-data-collection-best-practices.md)
- [public/get_last_trades_by_currency](https://docs.deribit.com/api-reference/market-data/public-get_last_trades_by_currency.md)