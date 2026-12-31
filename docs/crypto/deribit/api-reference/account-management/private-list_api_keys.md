---
exchange: deribit
source_url: https://docs.deribit.com/api-reference/account-management/private-list_api_keys
api_type: JSON-RPC
updated_at: 2026-12-31 19:06:21.906068
---

# private/list_api_keys

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.deribit.com/llms.txt
> Use this file to discover all available pages before exploring further.


> Lists the API keys associated with the authenticated account, including their IDs, names, scopes, creation timestamps, and status.

**Secret visibility:** Access tokens with `account:read` do not receive `client_secret`. If you authenticate with an API key and your access token has `account:read_write`, the response includes `client_secret` only for listed keys whose `max_scope` does not exceed your allowed scope. For asymmetric keys, this field contains a public-key fingerprint, not the private key.

**Two-factor authentication (TFA):** For password-token calls with `account:read_write`, this method returns secrets after any required [account security-key check](https://docs.deribit.com/articles/security-keys). The check applies when account TFA is configured. This method does not prompt for TFA when you authenticate with an API key.

**📖 Related Article:** [Creating new API key on Deribit](https://docs.deribit.com/articles/creating-api-key)

**Scope:** `account:read`

[Try in API console](https://test.deribit.com/api_console?method=%2Fprivate%2Flist_api_keys)


## OpenAPI

````yaml /specifications/deribit_openapi.json get /private/list_api_keys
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
  /private/list_api_keys:
    get:
      tags:
        - Account Management
        - Private
      description: >+
        Lists the API keys associated with the authenticated account, including
        their IDs, names, scopes, creation timestamps, and status.


        **Secret visibility:** Access tokens with `account:read` do not receive
        `client_secret`. If you authenticate with an API key and your access
        token has `account:read_write`, the response includes `client_secret`
        only for listed keys whose `max_scope` does not exceed your allowed
        scope. For asymmetric keys, this field contains a public-key
        fingerprint, not the private key.


        **Two-factor authentication (TFA):** For password-token calls with
        `account:read_write`, this method returns secrets after any required
        [account security-key
        check](https://docs.deribit.com/articles/security-keys). The check
        applies when account TFA is configured. This method does not prompt for
        TFA when you authenticate with an API key.


        **📖 Related Article:** [Creating new API key on
        Deribit](https://docs.deribit.com/articles/creating-api-key)


        **Scope:** `account:read`


        [Try in API
        console](https://test.deribit.com/api_console?method=%2Fprivate%2Flist_api_keys)

      parameters: []
      requestBody:
        content:
          application/json:
            examples:
              request:
                summary: JSON-RPC Request Example
                value:
                  jsonrpc: '2.0'
                  id: 2553
                  method: private/list_api_keys
                  params: {}
        description: JSON-RPC request body
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PublicListApiKeysResponse'
              examples:
                response:
                  summary: Response example
                  value:
                    jsonrpc: '2.0'
                    id: 2553
                    result:
                      - timestamp: 1560236001108
                        max_scope: >-
                          account:read block_trade:read trade:read_write
                          wallet:read
                        id: 1
                        enabled: false
                        default: false
                        client_secret: SjM57m1T2CfXZ4vZ76X1APjqRlJdtzHI8IwVXoQnfoM
                        client_id: TiA4AyLPq3
                        name: ''
                        enabled_features: []
                      - timestamp: 1560236287708
                        max_scope: >-
                          account:read_write block_trade:read_write
                          trade:read_write wallet:read_write
                        id: 2
                        enabled: true
                        default: true
                        client_secret: mwNOvbUVyQczytQ5IVM8CbzmgqNJ81WvLKfu6MXcJPs
                        client_id: aD-KFx-H
                        name: ''
                        enabled_features: []
          description: Success response
      x-codeSamples:
        - lang: bash
          label: cURL
          source: |-
            curl --request POST \
              --url https://test.deribit.com/api/v2/private/list_api_keys \
              --header 'Authorization: Bearer <ACCESS_TOKEN>' \
              --header 'Content-Type: application/json' \
              --data '{
              "jsonrpc": "2.0",
              "id": 2553,
              "method": "private/list_api_keys",
              "params": {}
            }'
components:
  schemas:
    PublicListApiKeysResponse:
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
            $ref: '#/components/schemas/listed_api_key'
      required:
        - result
        - jsonrpc
      type: object
    listed_api_key:
      properties:
        id:
          $ref: '#/components/schemas/key_id'
        timestamp:
          $ref: '#/components/schemas/timestamp'
        client_id:
          $ref: '#/components/schemas/client_id'
        client_secret:
          $ref: '#/components/schemas/client_secret'
        public_key:
          $ref: '#/components/schemas/public_key'
        max_scope:
          type: string
          description: Maximum access scope of the key, as a space-separated string.
        enabled:
          $ref: '#/components/schemas/api_key_enabled'
        default:
          $ref: '#/components/schemas/api_key_default'
        name:
          $ref: '#/components/schemas/api_key_name'
        enabled_features:
          $ref: '#/components/schemas/api_key_features'
        ip_whitelist:
          type: array
          items:
            type: string
          description: List of IP addresses or ranges allowed to use the key.
      required:
        - id
        - timestamp
        - client_id
        - max_scope
        - default
      type: object
    key_id:
      example: 1
      type: integer
      description: Key identifier
    timestamp:
      example: 1536569522277
      type: integer
      description: The timestamp (milliseconds since the Unix epoch)
    client_id:
      example: IY2D68DS
      type: string
      description: Client identifier used for authentication
    client_secret:
      example: P9Z_c73KaBPwpoTVfsXzehAhjhdJn5kM7Zlz_hhDhE8
      type: string
      description: Client secret or MD5 fingerprint of public key used for authentication
    public_key:
      example: >-
        -----BEGIN PUBLIC KEY-----
        MCowBQYDK2VwAyEApajFN0CSwIaaiIRPiFbiYYvpsLQLSccSLLsKPe984sc= -----END
        PUBLIC KEY-----
      type: string
      description: >-
        PEM encoded public key (Ed25519/RSA) used for asymmetric signatures
        (optional)
    api_key_enabled:
      example: true
      type: boolean
      description: Informs whether api key is enabled and can be used for authentication
    api_key_default:
      example: false
      type: boolean
      description: >-
        Informs whether this api key is default (field is deprecated and will be
        removed in the future)
    api_key_name:
      example: TestName
      type: string
      description: Api key name that can be displayed in transaction log
    api_key_features:
      items:
        type: string
      type: array
      description: >-
        List of enabled advanced on-key features.<br><br><b>Available
        options:</b><br>- <code>restricted_block_trades</code>: Limit the
        block_trade read scope of the API key to Block Trades that have been
        made using this specific API key<br>- <code>block_trade_approval</code>:
        Block Trades created using this API key require additional user
        approval. Methods that use <code>block_rfq</code> scope are not affected
        by Block Trade approval feature

````

## Related topics

- [private/reset_api_key](https://docs.deribit.com/api-reference/account-management/private-reset_api_key.md)
- [private/create_api_key](https://docs.deribit.com/api-reference/account-management/private-create_api_key.md)
- [Security Keys](https://docs.deribit.com/articles/security-keys.md)
- [private/edit_api_key](https://docs.deribit.com/api-reference/account-management/private-edit_api_key.md)
- [private/change_api_key_name](https://docs.deribit.com/api-reference/account-management/private-change_api_key_name.md)