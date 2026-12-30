---
exchange: deribit
source_url: https://docs.deribit.com/api-reference/wallet/private-get_transfers
api_type: JSON-RPC
updated_at: 2026-12-30 19:05:37.717383
---

# private/get_transfers

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.deribit.com/llms.txt
> Use this file to discover all available pages before exploring further.


> Retrieve the user's transfers list. Returns a list of internal transfers between accounts, subaccounts, or to other users, including their status, amounts, and other relevant details, together with the total number of transfers available in `count`.

`currency` is required and must be a portfolio currency. Items are ordered newest first. For each transfer `direction` is `payment` when the account sent the funds and `income` when it received them.

**📖 Related Article:** [Managing Transfers](https://docs.deribit.com/articles/managing-transfers-api)

**Scope:** `wallet:read`

[Try in API console](https://test.deribit.com/api_console?method=%2Fprivate%2Fget_transfers)


## OpenAPI

````yaml /specifications/deribit_openapi.json get /private/get_transfers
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
  /private/get_transfers:
    get:
      tags:
        - Wallet
        - Private
      description: >+
        Retrieve the user's transfers list. Returns a list of internal transfers
        between accounts, subaccounts, or to other users, including their
        status, amounts, and other relevant details, together with the total
        number of transfers available in `count`.


        `currency` is required and must be a portfolio currency. Items are
        ordered newest first. For each transfer `direction` is `payment` when
        the account sent the funds and `income` when it received them.


        **📖 Related Article:** [Managing
        Transfers](https://docs.deribit.com/articles/managing-transfers-api)


        **Scope:** `wallet:read`


        [Try in API
        console](https://test.deribit.com/api_console?method=%2Fprivate%2Fget_transfers)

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
        - name: count
          in: query
          required: false
          schema:
            type: integer
            minimum: 1
            example: 10
          description: >-
            Number of requested items, default - `10`. Must be a positive
            integer.
        - name: offset
          in: query
          required: false
          schema:
            type: integer
            minimum: 0
            example: 0
          description: The offset for pagination, default - `0`. Must not be negative.
      requestBody:
        content:
          application/json:
            examples:
              request:
                summary: JSON-RPC Request Example
                value:
                  jsonrpc: '2.0'
                  id: 7606
                  method: private/get_transfers
                  params:
                    currency: BTC
                    count: 10
        description: JSON-RPC request body
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PrivateGetTransfersResponse'
              examples:
                response:
                  summary: Response example
                  value:
                    jsonrpc: '2.0'
                    id: 7606
                    result:
                      count: 2
                      data:
                        - amount: 0.2
                          created_timestamp: 1550579457727
                          currency: BTC
                          direction: payment
                          id: 2
                          other_side: <WALLET_ADDRESS_2>
                          note: ''
                          state: prepared
                          type: user
                          updated_timestamp: 1550579457727
                        - amount: 0.3
                          created_timestamp: 1550579255800
                          currency: BTC
                          direction: payment
                          id: 1
                          other_side: <SUBACCOUNT_LABEL>
                          note: ''
                          state: confirmed
                          type: subaccount
                          updated_timestamp: 1550579255800
          description: Success response
      x-codeSamples:
        - lang: bash
          label: cURL
          source: |-
            curl --request POST \
              --url https://test.deribit.com/api/v2/private/get_transfers \
              --header 'Authorization: Bearer <ACCESS_TOKEN>' \
              --header 'Content-Type: application/json' \
              --data '{
              "jsonrpc": "2.0",
              "id": 7606,
              "method": "private/get_transfers",
              "params": {
                "currency": "BTC",
                "count": 10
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
    PrivateGetTransfersResponse:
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
            data:
              type: array
              items:
                $ref: '#/components/schemas/transfer_item'
            count:
              $ref: '#/components/schemas/result_count'
          required:
            - data
            - count
      required:
        - result
        - jsonrpc
      type: object
    transfer_item:
      properties:
        id:
          $ref: '#/components/schemas/transfer_id'
        created_timestamp:
          $ref: '#/components/schemas/timestamp'
        type:
          $ref: '#/components/schemas/transfer_type'
        currency:
          $ref: '#/components/schemas/currency'
        amount:
          $ref: '#/components/schemas/currency_amount'
        other_side:
          $ref: '#/components/schemas/transfer_other_side'
        state:
          $ref: '#/components/schemas/transfer_state'
        direction:
          $ref: '#/components/schemas/transfer_direction'
        updated_timestamp:
          $ref: '#/components/schemas/timestamp'
        source:
          type: integer
          description: Source account id; present for subaccount transfer submissions.
        note:
          type: string
          description: Transfer note (empty string if unset).
        nonce:
          type: string
          description: Optional idempotency nonce if provided in the request
      required:
        - currency
        - id
        - type
        - amount
        - state
        - other_side
        - updated_timestamp
        - created_timestamp
      type: object
    result_count:
      example: 101
      type: integer
      description: Total number of results available
    transfer_id:
      example: 12
      type: integer
      description: Id of transfer
    timestamp:
      example: 1536569522277
      type: integer
      description: The timestamp (milliseconds since the Unix epoch)
    transfer_type:
      enum:
        - user
        - subaccount
      type: string
      description: >-
        Type of transfer: `user` - sent to user, `subaccount` - sent to
        subaccount
    currency_amount:
      example: 1
      type: number
      description: Amount of funds in given currency
    transfer_other_side:
      example: Smith
      type: string
      description: >-
        For transfer from/to subaccount returns this subaccount name, for
        transfer to other account returns address, for transfer from other
        account returns that accounts username.
    transfer_state:
      type: string
      description: >-
        Transfer state, allowed values : `prepared`, `confirmed`, `cancelled`,
        `waiting_for_admin`, `insufficient_funds`,  `withdrawal_limit` otherwise
        rejection reason
    transfer_direction:
      enum:
        - payment
        - income
      type: string
      description: Transfer direction

````

## Related topics

- [Managing Transfers](https://docs.deribit.com/articles/managing-transfers-api.md)
- [Using the currency Parameter](https://docs.deribit.com/articles/currency-parameter.md)
- [private/get_transaction_log](https://docs.deribit.com/api-reference/account-management/private-get_transaction_log.md)
- [private/get_ctn_id](https://docs.deribit.com/api-reference/wallet/private-get_ctn_id.md)
- [private/get_address_book](https://docs.deribit.com/api-reference/wallet/private-get_address_book.md)