---
exchange: deribit
source_url: https://docs.deribit.com/api-reference/trading/private-get_settlement_history_by_currency
api_type: JSON-RPC
updated_at: 2026-12-23 19:04:39.231744
---

# private/get_settlement_history_by_currency

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.deribit.com/llms.txt
> Use this file to discover all available pages before exploring further.


> Retrieves settlement, delivery, and exercise events that have affected your account for a specific currency.

**Account values:** `position`, `profit_loss` and `funding` are your account's own values. `session_profit_loss` is the exception: it is a platform-wide value, the same on every record from the same settlement session.

**Settlement vs. delivery:** Settlement is a daily event (at 08:00 UTC) for futures and perpetual positions that converts unrealized profit and loss into realized profit and loss. Option positions do not settle. Delivery is a one-time event that occurs when a futures or options contract expires — any remaining open position is closed at the delivery price. Delivery does not apply to perpetual or spot instruments. Both events take place at 08:00 UTC, which is why they are sometimes conflated.

Results can be filtered by settlement type and timestamp. Use pagination parameters (`count` and `continuation`) to retrieve large settlement histories. This data is useful for tracking account-affecting settlement events and understanding how contract expirations impact your account.

**Scope:** `trade:read`

[Try in API console](https://test.deribit.com/api_console?method=%2Fprivate%2Fget_settlement_history_by_currency)


## OpenAPI

````yaml /specifications/deribit_openapi.json get /private/get_settlement_history_by_currency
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
  /private/get_settlement_history_by_currency:
    get:
      tags:
        - Trading
        - Private
      description: >+
        Retrieves settlement, delivery, and exercise events that have affected
        your account for a specific currency.


        **Account values:** `position`, `profit_loss` and `funding` are your
        account's own values. `session_profit_loss` is the exception: it is a
        platform-wide value, the same on every record from the same settlement
        session.


        **Settlement vs. delivery:** Settlement is a daily event (at 08:00 UTC)
        for futures and perpetual positions that converts unrealized profit and
        loss into realized profit and loss. Option positions do not settle.
        Delivery is a one-time event that occurs when a futures or options
        contract expires — any remaining open position is closed at the delivery
        price. Delivery does not apply to perpetual or spot instruments. Both
        events take place at 08:00 UTC, which is why they are sometimes
        conflated.


        Results can be filtered by settlement type and timestamp. Use pagination
        parameters (`count` and `continuation`) to retrieve large settlement
        histories. This data is useful for tracking account-affecting settlement
        events and understanding how contract expirations impact your account.


        **Scope:** `trade:read`


        [Try in API
        console](https://test.deribit.com/api_console?method=%2Fprivate%2Fget_settlement_history_by_currency)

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
        - in: query
          name: type
          required: false
          schema:
            $ref: '#/components/schemas/settlement_type'
          description: Settlement type
        - name: count
          required: false
          in: query
          schema:
            type: integer
            maximum: 1000
            minimum: 1
          description: Number of requested items, default - `20`, maximum - `1000`
        - name: continuation
          in: query
          required: false
          schema:
            type: string
            example: xY7T6cutS3t2B9YtaDkE6TS379oKnkzTvmEDUnEUP2Msa9xKWNNaT
          description: Continuation token for pagination
        - in: query
          name: search_start_timestamp
          required: false
          schema:
            $ref: '#/components/schemas/timestamp'
          description: >-
            The latest timestamp to return result from (milliseconds since the
            UNIX epoch)
      requestBody:
        content:
          application/json:
            examples:
              request:
                summary: JSON-RPC Request Example
                value:
                  jsonrpc: '2.0'
                  id: 8304
                  method: private/get_settlement_history_by_currency
                  params:
                    currency: BTC
                    type: delivery
                    count: 1
        description: JSON-RPC request body
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PrivateSettlementResponse'
              examples:
                response:
                  summary: Response example
                  value:
                    jsonrpc: '2.0'
                    id: 6074
                    result:
                      settlements:
                        - type: delivery
                          timestamp: 1550242800013
                          session_profit_loss: 485.61606596
                          profit_loss: -0.251617338
                          position: 13
                          mark_price: 0.121679828
                          instrument_name: BTC-15FEB19-4000-P
                          index_price: 3566.08
                      continuation: >-
                        AHmpC39UH5EeGVjryrf731YEhjL16oqCQorSvBFZFAbbwvCN7GCbMFgno7U5JKW
          description: Success response
      x-codeSamples:
        - lang: bash
          label: cURL
          source: |-
            curl --request POST \
              --url https://test.deribit.com/api/v2/private/get_settlement_history_by_currency \
              --header 'Authorization: Bearer <ACCESS_TOKEN>' \
              --header 'Content-Type: application/json' \
              --data '{
              "jsonrpc": "2.0",
              "id": 8304,
              "method": "private/get_settlement_history_by_currency",
              "params": {
                "currency": "BTC",
                "type": "delivery",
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
    settlement_type:
      enum:
        - settlement
        - delivery
        - bankruptcy
      type: string
      description: >-
        The type of settlement event. `settlement`: daily settlement of futures
        and perpetual positions at 08:00 UTC, converting unrealized profit and
        loss into realized profit and loss (option positions do not settle).
        `delivery`: one-time expiration of a futures or options contract at
        08:00 UTC, closing any remaining open position at the delivery price
        (does not apply to perpetual or spot instruments). `bankruptcy`:
        historical only; no longer produced.
    timestamp:
      example: 1536569522277
      type: integer
      description: The timestamp (milliseconds since the Unix epoch)
    PrivateSettlementResponse:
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
          properties:
            continuation:
              $ref: '#/components/schemas/continuation'
            settlements:
              type: array
              items:
                $ref: '#/components/schemas/user_settlement'
          required:
            - continuation
            - settlements
          type: object
      required:
        - result
        - jsonrpc
      type: object
    continuation:
      example: xY7T6cutS3t2B9YtaDkE6TS379oKnkzTvmEDUnEUP2Msa9xKWNNaT
      type: string
      description: Continuation token for pagination.
    user_settlement:
      properties:
        funding:
          example: -0.000002511
          type: number
          description: >-
            Funding paid or received by the user in the settlement session (in
            settlement currency). Present only on `settlement` records of
            perpetual instruments.
        funded:
          example: 0
          type: number
          description: >-
            funded amount (historical `bankruptcy` records only; no longer
            produced)
        index_price:
          example: 11008.37
          type: number
          description: >-
            Underlying index price at the time of the event (in quote currency).
            For `delivery` and `exercise`, the delivery price. Settlement,
            delivery and exercise only.
        instrument_name:
          example: BTC-30MAR18
          type: string
          description: Instrument name (settlement, delivery and exercise only)
        mark_price:
          example: 11000
          type: number
          description: >-
            Mark price at the settlement time (in quote currency). For
            `delivery` and `exercise`, the price at which the position was
            closed. Settlement, delivery and exercise only.
        position:
          example: 1000
          type: number
          description: >-
            The user's position size in the instrument at the time of the event.
            For futures, in quote currency; for options, in contracts. Negative
            for short positions. Settlement, delivery and exercise only.
        profit_loss:
          example: -0.001783937
          type: number
          description: >-
            The user's profit and loss in this instrument from this event, in
            the instrument's settlement currency. For `settlement`, the P&L from
            the change in mark price since the previous settlement (or since the
            position was opened, if later); funding is reported separately in
            `funding`. For `delivery` and `exercise`, the P&L from closing the
            position at the delivery price. Settlement, delivery and exercise
            only.
        session_bankruptcy:
          example: 0.001160788
          type: number
          description: >-
            value of session bankruptcy (in base currency; historical
            `bankruptcy` records only; no longer produced)
        session_profit_loss:
          example: 4587.697221535
          type: number
          description: >-
            Platform-wide value, **not** the user's P&L: the total profit of all
            accounts that ended the settlement session with a net profit, in
            settlement currency. Each account's P&L is netted across all
            instruments settled in the session, and accounts with a net loss are
            excluded. The same value is returned on every record from the same
            session. The user's own result is in `profit_loss`.
        session_tax:
          example: -0.001160788
          type: number
          description: >-
            total amount of paid taxes/fees (in base currency; historical
            `bankruptcy` records only; no longer produced)
        session_tax_rate:
          example: 0.000103333
          type: number
          description: >-
            rate of paid taxes/fees (in base currency; historical `bankruptcy`
            records only; no longer produced)
        socialized:
          example: -0.001160788
          type: number
          description: >-
            the amount of the socialized losses (in base currency; historical
            `bankruptcy` records only; no longer produced)
        timestamp:
          $ref: '#/components/schemas/timestamp'
        type:
          $ref: '#/components/schemas/settlement_event_type'
      required:
        - type
        - timestamp
        - session_profit_loss
        - position
        - instrument_name
        - index_price
      type: object
    settlement_event_type:
      enum:
        - settlement
        - delivery
        - exercise
        - bankruptcy
      type: string
      description: >-
        The type of settlement event. `settlement`: daily settlement of futures
        and perpetual positions at 08:00 UTC, converting unrealized profit and
        loss into realized profit and loss (option positions do not settle).
        `delivery`: one-time expiration of a futures or options contract at
        08:00 UTC, closing any remaining open position at the delivery price
        (does not apply to perpetual or spot instruments). `exercise`:
        expiration of an option on a futures contract, delivered into a position
        in the underlying future; it cannot be used as the `type` filter.
        `bankruptcy`: historical only; no longer produced.

````

## Related topics

- [public/get_last_settlements_by_currency](https://docs.deribit.com/api-reference/market-data/public-get_last_settlements_by_currency.md)
- [public/get_last_settlements_by_instrument](https://docs.deribit.com/api-reference/market-data/public-get_last_settlements_by_instrument.md)
- [Market Data Collection](https://docs.deribit.com/articles/market-data-collection-best-practices.md)
- [JSON-RPC API Changelog](https://docs.deribit.com/changelogs/jsonrpc.md)
- [Coinbase International Exchange API Migration](https://docs.deribit.com/articles/intx-api-migration.md)