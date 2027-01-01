---
exchange: deribit
source_url: https://docs.deribit.com/api-reference/wallet/private-submit_transfer_to_user
api_type: JSON-RPC
updated_at: 2027-01-01 19:02:57.921950
---

# private/submit_transfer_to_user

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.deribit.com/llms.txt
> Use this file to discover all available pages before exploring further.


> Transfer funds to another user. This method allows you to send funds from your main account to another Deribit user's account. The transfer is processed internally and does not require blockchain transactions.

The destination must be an address of type `transfer` in your address book (see `private/add_to_address_book`) whose security delay has passed; any other value fails with `-32602` (`address not from address book` or `address is not usable yet`).

**Confirmation**

- If the destination address is trusted, the transfer is created in state `confirmed` (or `waiting_for_admin` when it needs manual approval).
- Otherwise the transfer is created in state `prepared` and a confirmation link is sent by email. It is executed once confirmed and can be cancelled before that with `private/cancel_transfer_by_id`.

**Constraints**

- Only the main account can transfer to another user; calling with a subaccount fails with `12100` (`transfer_not_allowed`). The same error is returned when transfers to other users are not enabled for the account or the currency.
- While a settlement of the transferred currency is running, the request fails with `10041` (`settlement_in_progress`).
- For a transfer that the backend classifies as a withdrawal, the request fails with `13022` (`withdrawals_disabled`) if withdrawals are disabled for the sending account.
- A `destination` that does not resolve to a valid recipient fails with `-32602` (`invalid_destination`).
- Under heavy load the request can fail with `10047` (`matching_engine_queue_full`) or `10050` (`lock_time_exceeded`); retry later.
- Other errors: `10009` (`not_enough_funds`), `11098` (`account_locked`), `13028` (`temporarily_unavailable`, `reason` `transfer_limit`), and `-32602` for a non-positive amount or an amount with excess precision.

**📖 Related Article:** [Managing Transfers](https://docs.deribit.com/articles/managing-transfers-api)

**Scope:** `wallet:read_write` and mainaccount

[Try in API console](https://test.deribit.com/api_console?method=%2Fprivate%2Fsubmit_transfer_to_user)


## OpenAPI

````yaml /specifications/deribit_openapi.json get /private/submit_transfer_to_user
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
  /private/submit_transfer_to_user:
    get:
      tags:
        - Wallet
        - Private
      description: >+
        Transfer funds to another user. This method allows you to send funds
        from your main account to another Deribit user's account. The transfer
        is processed internally and does not require blockchain transactions.


        The destination must be an address of type `transfer` in your address
        book (see `private/add_to_address_book`) whose security delay has
        passed; any other value fails with `-32602` (`address not from address
        book` or `address is not usable yet`).


        **Confirmation**


        - If the destination address is trusted, the transfer is created in
        state `confirmed` (or `waiting_for_admin` when it needs manual
        approval).

        - Otherwise the transfer is created in state `prepared` and a
        confirmation link is sent by email. It is executed once confirmed and
        can be cancelled before that with `private/cancel_transfer_by_id`.


        **Constraints**


        - Only the main account can transfer to another user; calling with a
        subaccount fails with `12100` (`transfer_not_allowed`). The same error
        is returned when transfers to other users are not enabled for the
        account or the currency.

        - While a settlement of the transferred currency is running, the request
        fails with `10041` (`settlement_in_progress`).

        - For a transfer that the backend classifies as a withdrawal, the
        request fails with `13022` (`withdrawals_disabled`) if withdrawals are
        disabled for the sending account.

        - A `destination` that does not resolve to a valid recipient fails with
        `-32602` (`invalid_destination`).

        - Under heavy load the request can fail with `10047`
        (`matching_engine_queue_full`) or `10050` (`lock_time_exceeded`); retry
        later.

        - Other errors: `10009` (`not_enough_funds`), `11098`
        (`account_locked`), `13028` (`temporarily_unavailable`, `reason`
        `transfer_limit`), and `-32602` for a non-positive amount or an amount
        with excess precision.


        **📖 Related Article:** [Managing
        Transfers](https://docs.deribit.com/articles/managing-transfers-api)


        **Scope:** `wallet:read_write` and mainaccount


        [Try in API
        console](https://test.deribit.com/api_console?method=%2Fprivate%2Fsubmit_transfer_to_user)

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
        - name: amount
          in: query
          required: true
          schema:
            type: number
            exclusiveMinimum: true
            minimum: 0
            example: 13.456
          description: >-
            Amount of funds to be transferred. Must be greater than `0`. The
            amount must not have more decimal places than the currency allows
            for transfers: excess precision is rejected with `-32602` (`too big
            precision`), not rounded.
        - name: destination
          in: query
          required: true
          schema:
            type: string
            example: '0x4aa0753d798d668056920094d65321a8e8913e26'
          description: >-
            Destination wallet's address taken from the address book (type
            `transfer`)
      requestBody:
        content:
          application/json:
            examples:
              request:
                summary: JSON-RPC Request Example
                value:
                  jsonrpc: '2.0'
                  id: 9421
                  method: private/submit_transfer_to_user
                  params:
                    currency: ETH
                    amount: 13.456
                    destination: '0x4aa0753d798d668056920094d65321a8e8913e26'
        description: JSON-RPC request body
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PrivateSubmitTransferResponse'
              examples:
                response:
                  summary: Response example
                  value:
                    jsonrpc: '2.0'
                    id: 9421
                    result:
                      updated_timestamp: 1550232862350
                      type: user
                      note: ''
                      state: prepared
                      other_side: <WALLET_ADDRESS_4>
                      id: 3
                      direction: payment
                      currency: ETH
                      created_timestamp: 1550232862350
                      amount: 13.456
          description: Success response
      x-codeSamples:
        - lang: bash
          label: cURL
          source: |-
            curl --request POST \
              --url https://test.deribit.com/api/v2/private/submit_transfer_to_user \
              --header 'Authorization: Bearer <ACCESS_TOKEN>' \
              --header 'Content-Type: application/json' \
              --data '{
              "jsonrpc": "2.0",
              "id": 9421,
              "method": "private/submit_transfer_to_user",
              "params": {
                "currency": "ETH",
                "amount": 13.456,
                "destination": "0x4aa0753d798d668056920094d65321a8e8913e26"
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
    PrivateSubmitTransferResponse:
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
          $ref: '#/components/schemas/transfer_item'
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

- [private/add_to_address_book](https://docs.deribit.com/api-reference/wallet/private-add_to_address_book.md)
- [private/submit_transfer_to_subaccount](https://docs.deribit.com/api-reference/wallet/private-submit_transfer_to_subaccount.md)
- [private/submit_transfer_between_subaccounts](https://docs.deribit.com/api-reference/wallet/private-submit_transfer_between_subaccounts.md)
- [private/get_transfers](https://docs.deribit.com/api-reference/wallet/private-get_transfers.md)
- [Managing Transfers](https://docs.deribit.com/articles/managing-transfers-api.md)