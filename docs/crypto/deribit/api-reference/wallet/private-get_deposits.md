---
exchange: deribit
source_url: https://docs.deribit.com/api-reference/wallet/private-get_deposits
api_type: JSON-RPC
updated_at: 2026-12-29 19:06:56.195830
---

# private/get_deposits

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.deribit.com/llms.txt
> Use this file to discover all available pages before exploring further.


> Retrieve the latest user deposits. Returns a list of deposit transactions with their status, amounts, addresses, and other relevant details, together with the total number of deposits available in `count`.

`currency` is required. Legacy wallet type accounts can request wallet currencies only; Coinbase wallet type accounts can request any portfolio currency.

A deposit rejected during compliance checks and returned to the sender is reported with `state` `refunded` and the `refund_transaction_id` of the refund.

**Coinbase wallet type**

The list contains the Coinbase deposits of the account (objects with a `uuid`) first, followed by the historical legacy deposits. `count` is the total of both groups, and `offset` and `count` apply to this combined sequence. Items are ordered newest first within each group, but the two groups are not merged by timestamp. Fields that are not set are omitted from Coinbase deposit objects.

**📖 Related Article:** [Managing Deposits](https://docs.deribit.com/articles/managing-deposits-api)

**Scope:** `wallet:read`

[Try in API console](https://test.deribit.com/api_console?method=%2Fprivate%2Fget_deposits)


## OpenAPI

````yaml /specifications/deribit_openapi.json get /private/get_deposits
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
  /private/get_deposits:
    get:
      tags:
        - Wallet
        - Private
      description: >+
        Retrieve the latest user deposits. Returns a list of deposit
        transactions with their status, amounts, addresses, and other relevant
        details, together with the total number of deposits available in
        `count`.


        `currency` is required. Legacy wallet type accounts can request wallet
        currencies only; Coinbase wallet type accounts can request any portfolio
        currency.


        A deposit rejected during compliance checks and returned to the sender
        is reported with `state` `refunded` and the `refund_transaction_id` of
        the refund.


        **Coinbase wallet type**


        The list contains the Coinbase deposits of the account (objects with a
        `uuid`) first, followed by the historical legacy deposits. `count` is
        the total of both groups, and `offset` and `count` apply to this
        combined sequence. Items are ordered newest first within each group, but
        the two groups are not merged by timestamp. Fields that are not set are
        omitted from Coinbase deposit objects.


        **📖 Related Article:** [Managing
        Deposits](https://docs.deribit.com/articles/managing-deposits-api)


        **Scope:** `wallet:read`


        [Try in API
        console](https://test.deribit.com/api_console?method=%2Fprivate%2Fget_deposits)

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
                  id: 5611
                  method: private/get_deposits
                  params:
                    currency: BTC
                    count: 10
                    offset: 0
              coinbaseRequest:
                summary: Coinbase Request
                value:
                  jsonrpc: '2.0'
                  id: 5612
                  method: private/get_deposits
                  params:
                    currency: ETH
                    count: 2
                    offset: 0
        description: JSON-RPC request body
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PrivateGetDepositsResponse'
              examples:
                response:
                  summary: Response example
                  value:
                    jsonrpc: '2.0'
                    id: 5611
                    result:
                      count: 1
                      data:
                        - address: 2N35qDKDY22zmJq9eSyiAerMD4enJ1xx6ax
                          amount: 5
                          currency: BTC
                          received_timestamp: 1549295017670
                          state: completed
                          transaction_id: >-
                            230669110fdaf0a0dbcdc079b6b8b43d5af29cc73683835b9bc6b3406c065fda
                          updated_timestamp: 1549295130159
                coinbaseResponse:
                  summary: Coinbase response example
                  value:
                    jsonrpc: '2.0'
                    id: 5612
                    result:
                      count: 2
                      data:
                        - uuid: <DEPOSIT_ID_3>
                          currency: ETH
                          transfer_idem: <CUSTODIAN_TRANSFER_ID_1>
                          address: <WALLET_ADDRESS_1>
                          amount: 1.25
                          state: completed
                          transaction_id: <TRANSACTION_HASH_1>
                          source_address: <WALLET_ADDRESS_3>
                          received_timestamp: 1719995033041
                          updated_timestamp: 1719995133041
                          clearance_state: success
                          note: ''
                          network: networks/ethereum-mainnet
                          network_display_name: Ethereum
                        - address: <WALLET_ADDRESS_4>
                          amount: 5
                          currency: ETH
                          received_timestamp: 1549295017670
                          state: completed
                          transaction_id: <TRANSACTION_HASH_2>
                          updated_timestamp: 1549295130159
          description: Success response
      x-codeSamples:
        - lang: bash
          label: cURL
          source: |-
            curl --request POST \
              --url https://test.deribit.com/api/v2/private/get_deposits \
              --header 'Authorization: Bearer <ACCESS_TOKEN>' \
              --header 'Content-Type: application/json' \
              --data '{
              "jsonrpc": "2.0",
              "id": 5611,
              "method": "private/get_deposits",
              "params": {
                "currency": "BTC",
                "count": 10,
                "offset": 0
              }
            }'
        - lang: bash
          label: cURL (Coinbase)
          source: |-
            curl --request POST \
              --url https://test.deribit.com/api/v2/private/get_deposits \
              --header 'Authorization: Bearer <ACCESS_TOKEN>' \
              --header 'Content-Type: application/json' \
              --data '{
              "jsonrpc": "2.0",
              "id": 5612,
              "method": "private/get_deposits",
              "params": {
                "currency": "ETH",
                "count": 2,
                "offset": 0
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
    PrivateGetDepositsResponse:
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
                anyOf:
                  - $ref: '#/components/schemas/deposit'
                  - type: object
                    properties:
                      uuid:
                        type: string
                        example: <DEPOSIT_ID>
                        description: Unique identifier (UUID7) of the deposit
                      currency:
                        $ref: '#/components/schemas/currency'
                      transfer_idem:
                        type: string
                        example: <CUSTODIAN_TRANSFER_ID>
                        description: >-
                          Idempotency identifier of the transfer at the
                          custodian
                      address:
                        type: string
                        example: <WALLET_ADDRESS>
                        description: Deposit address that received the funds
                      amount:
                        $ref: '#/components/schemas/currency_amount'
                      state:
                        type: string
                        enum:
                          - completed
                        description: State of the deposit
                      transaction_id:
                        type: string
                        description: Hash of the on-chain transaction
                      source_address:
                        type: string
                        description: Address the funds were sent from
                      received_timestamp:
                        $ref: '#/components/schemas/timestamp'
                      updated_timestamp:
                        $ref: '#/components/schemas/timestamp'
                      clearance_state:
                        type: string
                        enum:
                          - success
                          - pending
                        description: >-
                          Compliance clearance state of the deposit, `success`
                          or `pending`
                      note:
                        type: string
                        description: >-
                          Note attached to the deposit; empty string when not
                          set
                      network:
                        type: string
                        example: networks/ethereum-mainnet
                        description: >-
                          Network resource name of the deposit (e.g.
                          `"networks/ethereum-mainnet"`)
                      network_display_name:
                        type: string
                        example: Ethereum
                        description: Human-readable name of the network (e.g. `"Ethereum"`)
                      destination_tag:
                        type: string
                        description: Destination tag / memo of the deposit
                    required:
                      - uuid
                      - currency
                      - amount
                      - state
                      - received_timestamp
                      - updated_timestamp
                      - note
                    description: >-
                      Deposit of a Coinbase wallet type account. Fields that are
                      not set are omitted from the response.
              description: >-
                Deposits, newest first within each group. Legacy wallet type
                accounts receive legacy deposit objects. Coinbase wallet type
                accounts receive Coinbase deposit objects first, followed by
                their historical legacy deposit objects.
            count:
              $ref: '#/components/schemas/result_count'
          required:
            - data
            - count
      required:
        - result
        - jsonrpc
      type: object
    deposit:
      properties:
        currency:
          $ref: '#/components/schemas/currency'
        address:
          $ref: '#/components/schemas/currency_address'
        amount:
          $ref: '#/components/schemas/currency_amount'
        state:
          $ref: '#/components/schemas/deposit_state'
        transaction_id:
          $ref: '#/components/schemas/currency_transaction_id'
        source_address:
          $ref: '#/components/schemas/currency_address'
        received_timestamp:
          $ref: '#/components/schemas/timestamp'
        updated_timestamp:
          $ref: '#/components/schemas/timestamp'
        note:
          type: string
        clearance_state:
          $ref: '#/components/schemas/clearance_state'
        refund_transaction_id:
          $ref: '#/components/schemas/currency_transaction_id'
      required:
        - currency
        - address
        - amount
        - state
        - transaction_id
        - received_timestamp
        - updated_timestamp
      type: object
    currency_amount:
      example: 1
      type: number
      description: Amount of funds in given currency
    timestamp:
      example: 1536569522277
      type: integer
      description: The timestamp (milliseconds since the Unix epoch)
    result_count:
      example: 101
      type: integer
      description: Total number of results available
    currency_address:
      example: 1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa
      type: string
      description: Address in proper format for currency
    deposit_state:
      enum:
        - pending
        - completed
        - rejected
        - replaced
        - refunded
      type: string
      description: >-
        Deposit state. Allowed values: <li><code>pending</code>: deposit
        detected on blockchain/system, compliance not yet finished</li>
        <li><code>completed</code>: compliance check finished successfully</li>
        <li><code>rejected</code>: deposit failed compliance and must be handled
        manually</li> <li><code>replaced</code>: deposit transaction was
        replaced on the blockchain and should have a new transaction hash</li>
        <li><code>refunded</code>: rejected deposit returned to its sender;
        refund_transaction_id identifies the refund</li>
    currency_transaction_id:
      nullable: true
      example: 1b1fb5568515e2b79503501e3d3680b2d0838d5dfc2d15a04eb8cd9fbbe0b572
      type: string
      description: >-
        Transaction id in proper format for currency, `null` if id is not
        available
    clearance_state:
      enum:
        - in_progress
        - pending_admin_decision
        - pending_user_input
        - success
        - failed
        - cancelled
        - refund_initiated
        - refunded
      type: string
      description: >-
        Clearance state indicating the current status of the transaction
        clearance process. Allowed values: <li><code>in_progress</code>:
        clearance process is in progress</li>
        <li><code>pending_admin_decision</code>: transaction is under manual
        review by Deribit admin</li> <li><code>pending_user_input</code>: user
        should provide additional information regarding the transaction</li>
        <li><code>success</code>: clearance process completed successfully</li>
        <li><code>failed</code>: clearance process failed, transaction is
        rejected</li> <li><code>cancelled</code>: transaction is cancelled
        (currently used only for withdrawals, meaning the withdrawal is
        cancelled)</li> <li><code>refund_initiated</code>: clearance process
        failed, transaction refund is initiated, funds are removed from Deribit
        balance (valid for deposits only)</li> <li><code>refunded</code>:
        clearance process failed, deposit amount is refunded back to the client
        (valid for deposits only)</li>

````

## Related topics

- [Managing Deposits](https://docs.deribit.com/articles/managing-deposits-api.md)
- [Using the currency Parameter](https://docs.deribit.com/articles/currency-parameter.md)
- [private/get_current_deposit_address](https://docs.deribit.com/api-reference/wallet/private-get_current_deposit_address.md)
- [private/get_address_book](https://docs.deribit.com/api-reference/wallet/private-get_address_book.md)
- [private/get_transaction_log](https://docs.deribit.com/api-reference/account-management/private-get_transaction_log.md)