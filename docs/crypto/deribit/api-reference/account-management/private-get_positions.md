---
exchange: deribit
source_url: https://docs.deribit.com/api-reference/account-management/private-get_positions
api_type: JSON-RPC
updated_at: 2026-12-18 19:00:16.613103
---

# private/get_positions

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.deribit.com/llms.txt
> Use this file to discover all available pages before exploring further.


> Retrieves all open positions for the authenticated account. Returns position details including size, average entry price, mark price, unrealized P&L, initial margin, maintenance margin, and other position-related information.

Results can be filtered by currency and instrument kind (future, option, etc.). To retrieve positions for a specific subaccount, use the `subaccount_id` parameter. Spot holdings are balances, not positions — `kind: "spot"` is rejected. Prefer `currency: "any"` over looping currencies.

**📖 Related Articles:** 
- [Using the currency Parameter](https://docs.deribit.com/articles/currency-parameter)
- [Spot Trading: Deribit and Coinbase-Routed Instruments](https://docs.deribit.com/articles/spot-trading-venues)

**Scope:** `trade:read`

[Try in API console](https://test.deribit.com/api_console?method=%2Fprivate%2Fget_positions)


## OpenAPI

````yaml /specifications/deribit_openapi.json get /private/get_positions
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
  /private/get_positions:
    get:
      tags:
        - Account Management
        - Private
      description: >+
        Retrieves all open positions for the authenticated account. Returns
        position details including size, average entry price, mark price,
        unrealized P&L, initial margin, maintenance margin, and other
        position-related information.


        Results can be filtered by currency and instrument kind (future, option,
        etc.). To retrieve positions for a specific subaccount, use the
        `subaccount_id` parameter. Spot holdings are balances, not positions —
        `kind: "spot"` is rejected. Prefer `currency: "any"` over looping
        currencies.


        **📖 Related Articles:** 

        - [Using the currency
        Parameter](https://docs.deribit.com/articles/currency-parameter)

        - [Spot Trading: Deribit and Coinbase-Routed
        Instruments](https://docs.deribit.com/articles/spot-trading-venues)


        **Scope:** `trade:read`


        [Try in API
        console](https://test.deribit.com/api_console?method=%2Fprivate%2Fget_positions)

      parameters:
        - name: currency
          in: query
          schema:
            $ref: '#/components/schemas/currency_with_any'
            example: BTC
          required: false
        - name: kind
          in: query
          schema:
            $ref: '#/components/schemas/kind_without_spot'
            example: future
          description: Kind filter on positions
          required: false
        - name: subaccount_id
          in: query
          schema:
            type: integer
          required: false
          description: The user id for the subaccount
      requestBody:
        content:
          application/json:
            examples:
              request:
                summary: JSON-RPC Request Example
                value:
                  jsonrpc: '2.0'
                  id: 2236
                  method: private/get_positions
                  params:
                    currency: BTC
                    kind: future
        description: JSON-RPC request body
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PrivateGetPositionsResponse'
              examples:
                response:
                  summary: Response example
                  value:
                    jsonrpc: '2.0'
                    id: 2236
                    result:
                      - average_price: 7440.18
                        delta: 0.006687487
                        direction: buy
                        estimated_liquidation_price: null
                        floating_profit_loss: 0
                        index_price: 7466.79
                        initial_margin: 0.000197283
                        instrument_name: BTC-PERPETUAL
                        interest_value: 1.7362511643080387
                        kind: future
                        leverage: 35.639422
                        maintenance_margin: 0.000143783
                        mark_price: 7476.65
                        open_orders_margin: 0.000197288
                        realized_funding: -1.e-8
                        realized_profit_loss: -9.e-9
                        settlement_price: 7476.65
                        size: 50
                        size_currency: 0.006687487
                        total_profit_loss: 0.000032781
                        user_id: 1234
          description: Success response
        '400':
          $ref: '#/components/responses/ErrorMessageResponse'
      x-codeSamples:
        - lang: bash
          label: cURL
          source: |-
            curl --request POST \
              --url https://test.deribit.com/api/v2/private/get_positions \
              --header 'Authorization: Bearer <ACCESS_TOKEN>' \
              --header 'Content-Type: application/json' \
              --data '{
              "jsonrpc": "2.0",
              "id": 2236,
              "method": "private/get_positions",
              "params": {
                "currency": "BTC",
                "kind": "future"
              }
            }'
components:
  schemas:
    currency_with_any:
      enum:
        - BTC
        - ETH
        - USDC
        - USDT
        - EURR
        - any
      type: string
      description: Currency name or `"any"` if don't care
    kind_without_spot:
      enum:
        - future
        - option
        - future_combo
        - option_combo
      type: string
      description: >-
        Instrument kind: `"future"`, `"option"`, `"future_combo"`,
        `"option_combo"` (spot is excluded as spot trades are settled
        immediately and have no open positions)
    PrivateGetPositionsResponse:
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
          type: array
          items:
            $ref: '#/components/schemas/position_with_open_orders_margin'
      required:
        - result
        - jsonrpc
      type: object
    position_with_open_orders_margin:
      allOf:
        - $ref: '#/components/schemas/position'
        - properties:
            estimated_liquidation_price:
              type: number
              nullable: true
              description: >-
                [DEPRECATED] Estimated liquidation price, present only for
                futures positions and always `null` — the value is no longer
                computed. The Estimated Liquidation Price (ELP) remains
                available via the Position Builder API.
            open_orders_margin:
              type: number
              description: Open orders margin, present only for future positions
    ErrorMessageResponse:
      properties:
        jsonrpc:
          type: string
          enum:
            - '2.0'
          description: The JSON-RPC version (2.0)
        id:
          type: integer
          description: The id that was sent in the request
        error:
          type: object
          properties:
            code:
              type: integer
            message:
              type: string
            data:
              description: Optional error details.
          required:
            - code
            - message
      required:
        - error
        - jsonrpc
      type: object
    position:
      properties:
        instrument_name:
          $ref: '#/components/schemas/instrument_name'
        kind:
          $ref: '#/components/schemas/kind'
        user_id:
          $ref: '#/components/schemas/user_id'
        average_price:
          type: number
          description: Average price of trades that built this position
        direction:
          $ref: '#/components/schemas/position_direction'
        mark_price:
          type: number
          description: Current mark price for position's instrument
        delta:
          type: number
          description: |
            Position delta expressed in the instrument's base currency
            (e.g., BTC for BTC instruments or AVAX for AVAX_USDC instruments).
            This applies to both inverse and linear instruments.
        gamma:
          type: number
          description: Only for options, Gamma parameter
        vega:
          type: number
          description: Only for options, Vega parameter
        theta:
          type: number
          description: Only for options, Theta parameter
        index_price:
          type: number
          description: Current index price
        initial_margin:
          type: number
          description: Initial margin
        maintenance_margin:
          type: number
          description: Maintenance margin
        settlement_price:
          type: number
          description: >-
            Optional (not added for spot). Last settlement price for position's
            instrument 0 if instrument wasn't settled yet
        total_profit_loss:
          type: number
          description: Profit or loss from position
        floating_profit_loss:
          type: number
          description: Floating profit or loss
        realized_profit_loss:
          type: number
          description: Realized profit or loss
        size:
          type: number
          description: >-
            Position size for futures size in quote currency (e.g. USD), for
            options size is in base currency (e.g. BTC)
        size_currency:
          type: number
          description: Only for futures, position size in base currency
        average_price_usd:
          type: number
          description: Only for options, average price in USD
        floating_profit_loss_usd:
          type: number
          description: Only for options, floating profit or loss in USD
        leverage:
          type: number
          description: >
            Current available leverage for a future position. A JSON number, not
            an integer: at the instrument cap this is typically a whole value
            such as `50.0`; for large positions the initial-margin curve can
            taper it to a fractional value (rounded to 6 decimal places), for
            example `35.639422`.
        realized_funding:
          type: number
          description: >-
            Realized Funding in current session included in session realized
            profit or loss, only for positions of perpetual instruments
        interest_value:
          type: number
          description: Value used to calculate `realized_funding` (perpetual only)
      required:
        - instrument_name
        - kind
        - user_id
        - average_price
        - direction
        - mark_price
        - delta
        - index_price
        - initial_margin
        - maintenance_margin
        - settlement_price
        - total_profit_loss
        - floating_profit_loss
        - realized_profit_loss
        - size
      type: object
    instrument_name:
      example: BTC-PERPETUAL
      type: string
      description: Unique instrument identifier
    kind:
      enum:
        - future
        - option
        - spot
        - future_combo
        - option_combo
      type: string
      description: >-
        Instrument kind: `"future"`, `"option"`, `"spot"`, `"future_combo"`,
        `"option_combo"`
    user_id:
      example: 57874
      type: integer
      description: Unique user identifier
    position_direction:
      enum:
        - buy
        - sell
        - zero
      type: string
      description: 'Direction: `buy`, `sell` or `zero`'
  responses:
    ErrorMessageResponse:
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorMessageResponse'
      description: Success response

````

## Related topics

- [private/get_position](https://docs.deribit.com/api-reference/account-management/private-get_position.md)
- [Moving Positions](https://docs.deribit.com/articles/moving-positions-api.md)
- [Using the currency Parameter](https://docs.deribit.com/articles/currency-parameter.md)
- [JSON-RPC API Changelog](https://docs.deribit.com/changelogs/jsonrpc.md)
- [Managing Subaccounts](https://docs.deribit.com/articles/managing-subaccounts-api.md)