---
exchange: deribit
source_url: https://docs.deribit.com/api-reference/account-management/private-get_currencies
api_type: JSON-RPC
updated_at: 2026-12-11 19:02:42.969161
---

# private/get_currencies

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.deribit.com/llms.txt
> Use this file to discover all available pages before exploring further.


> Returns a list of cryptocurrencies available for the authenticated user's account.

This method takes no parameters. Drive wallet and balance requests from this list rather than hardcoding currencies or using `public/get_currencies`.

**📖 Related Article:** [Using the currency Parameter](https://docs.deribit.com/articles/currency-parameter)

[Try in API console](https://test.deribit.com/api_console?method=%2Fprivate%2Fget_currencies)


## OpenAPI

````yaml /specifications/deribit_openapi.json get /private/get_currencies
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
  /private/get_currencies:
    get:
      tags:
        - Account Management
        - Private
      description: >+
        Returns a list of cryptocurrencies available for the authenticated
        user's account.


        This method takes no parameters. Drive wallet and balance requests from
        this list rather than hardcoding currencies or using
        `public/get_currencies`.


        **📖 Related Article:** [Using the currency
        Parameter](https://docs.deribit.com/articles/currency-parameter)


        [Try in API
        console](https://test.deribit.com/api_console?method=%2Fprivate%2Fget_currencies)

      requestBody:
        content:
          application/json:
            examples:
              request:
                summary: JSON-RPC Request Example
                value:
                  jsonrpc: '2.0'
                  id: 7538
                  method: private/get_currencies
                  params: {}
        description: JSON-RPC request body
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PrivateGetCurrenciesResponse'
              examples:
                response:
                  summary: Response example
                  value:
                    jsonrpc: '2.0'
                    id: 7538
                    result:
                      - currency: btc
                      - currency: eth
                      - currency: usdc
          description: Success response
      x-codeSamples:
        - lang: bash
          label: cURL
          source: |-
            curl --request POST \
              --url https://test.deribit.com/api/v2/private/get_currencies \
              --header 'Authorization: Bearer <ACCESS_TOKEN>' \
              --header 'Content-Type: application/json' \
              --data '{
              "jsonrpc": "2.0",
              "id": 7538,
              "method": "private/get_currencies",
              "params": {}
            }'
components:
  schemas:
    PrivateGetCurrenciesResponse:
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
            type: object
            properties:
              currency:
                type: string
                example: btc
                description: Currency code
            required:
              - currency
      required:
        - result
        - jsonrpc
      type: object

````

## Related topics

- [Using the currency Parameter](https://docs.deribit.com/articles/currency-parameter.md)
- [private/get_deposits](https://docs.deribit.com/api-reference/wallet/private-get_deposits.md)
- [private/get_transfers](https://docs.deribit.com/api-reference/wallet/private-get_transfers.md)
- [private/get_withdrawals](https://docs.deribit.com/api-reference/wallet/private-get_withdrawals.md)
- [private/get_margins](https://docs.deribit.com/api-reference/trading/private-get_margins.md)