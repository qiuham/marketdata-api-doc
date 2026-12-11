---
exchange: deribit
source_url: https://docs.deribit.com/api-reference/account-management/private-set_email_language
api_type: JSON-RPC
updated_at: 2026-12-11 19:02:43.438663
---

# private/set_email_language

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.deribit.com/llms.txt
> Use this file to discover all available pages before exploring further.


> Sets the preferred language for email notifications sent to the authenticated account. Supported languages include English (`en`), Korean (`ko`), Chinese (`zh`), Japanese (`ja`), and Russian (`ru`).

All future email notifications will be sent in the selected language. This setting does not affect the language of the web interface or API responses.

**Scope:** `account:read_write`

[Try in API console](https://test.deribit.com/api_console?method=%2Fprivate%2Fset_email_language)


## OpenAPI

````yaml /specifications/deribit_openapi.json get /private/set_email_language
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
  /private/set_email_language:
    get:
      tags:
        - Account Management
        - Private
      description: >+
        Sets the preferred language for email notifications sent to the
        authenticated account. Supported languages include English (`en`),
        Korean (`ko`), Chinese (`zh`), Japanese (`ja`), and Russian (`ru`).


        All future email notifications will be sent in the selected language.
        This setting does not affect the language of the web interface or API
        responses.


        **Scope:** `account:read_write`


        [Try in API
        console](https://test.deribit.com/api_console?method=%2Fprivate%2Fset_email_language)

      parameters:
        - in: query
          name: language
          required: true
          schema:
            type: string
            example: en
          description: >-
            The abbreviated language name. Valid values include `"en"`, `"ko"`,
            `"zh"`,  `"ja"`, `"ru"`
      requestBody:
        content:
          application/json:
            examples:
              request:
                summary: JSON-RPC Request Example
                value:
                  jsonrpc: '2.0'
                  id: 3269
                  method: private/set_email_language
                  params:
                    language: en
        description: JSON-RPC request body
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OkResponse'
              examples:
                response:
                  summary: Response example
                  value:
                    jsonrpc: '2.0'
                    id: 3269
                    result: ok
          description: Success response
      x-codeSamples:
        - lang: bash
          label: cURL
          source: |-
            curl --request POST \
              --url https://test.deribit.com/api/v2/private/set_email_language \
              --header 'Authorization: Bearer <ACCESS_TOKEN>' \
              --header 'Content-Type: application/json' \
              --data '{
              "jsonrpc": "2.0",
              "id": 3269,
              "method": "private/set_email_language",
              "params": {
                "language": "en"
              }
            }'
components:
  schemas:
    OkResponse:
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
          type: string
          enum:
            - ok
          description: Result of method execution. `ok` in case of success
      required:
        - result
        - jsonrpc
      type: object

````

## Related topics

- [private/get_email_language](https://docs.deribit.com/api-reference/account-management/private-get_email_language.md)
- [private/set_email_for_subaccount](https://docs.deribit.com/api-reference/account-management/private-set_email_for_subaccount.md)
- [private/withdraw](https://docs.deribit.com/api-reference/wallet/private-withdraw.md)
- [private/set_address_requires_security_key](https://docs.deribit.com/api-reference/wallet/private-set_address_requires_security_key.md)
- [private/get_subaccounts](https://docs.deribit.com/api-reference/account-management/private-get_subaccounts.md)