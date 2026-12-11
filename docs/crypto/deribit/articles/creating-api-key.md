---
exchange: deribit
source_url: https://docs.deribit.com/articles/creating-api-key
api_type: Guide
updated_at: 2026-12-11 19:02:39.296714
---

# Creating new API key

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.deribit.com/llms.txt
> Use this file to discover all available pages before exploring further.


> Generate a new Deribit API key from the web interface or programmatically, including choosing scopes, IP restrictions, and secret handling tips.

If you want to use the API, please head to [the Creating the API key using the API section](#creating-the-api-key-using-the-api).

> [!WARNING]
>
> Please note your first API key has to be created using the front-end interface.

## Front-end interface

**1. Navigate to API Section**

Please head to the [API section](https://www.deribit.com/account/BTC/api) inside top right Account Panel.

![API Section](https://mintcdn.com/deribit/1J2u3Nyx-eajwxvd/images/api/api-access-menu.png?fit=max\&auto=format\&n=1J2u3Nyx-eajwxvd\&q=85\&s=57c7d4a05545611526f55d97fea3ca4c)

**2. Add New Key**

Press **'Add new key'** on the right side of the interface.

![Add New Key](https://mintcdn.com/deribit/1J2u3Nyx-eajwxvd/images/api/add-api-key-button.png?fit=max\&auto=format\&n=1J2u3Nyx-eajwxvd\&q=85\&s=a9cfb16cc3933da13c951eed439d76f4)

**3. Select Key Type**

Select between Deribit-generated key and Self-generated key. Please refer to [Asymmetric API keys](https://docs.deribit.com/articles/asymmetric-api-keys.md) for more details on Self-generated keys.

![Deribit Generated Key](https://mintcdn.com/deribit/1J2u3Nyx-eajwxvd/images/api/key-type-selection.png?fit=max\&auto=format\&n=1J2u3Nyx-eajwxvd\&q=85\&s=fda8475f22cb36504c7687fee1550224)

> [card] [Asymmetric API Keys](https://docs.deribit.com/articles/asymmetric-api-keys.md)
>
> Learn about self-generated keys for enhanced security

**4. Configure API Key**

Declare scopes and other API key details:

### Configuration Options

* **Scopes**: Describes maximal access for authorization with given key. For more information about access scopes, refer to the section [Scopes and Access Control](#scopes-and-access-control) below and consult [official API documentation](https://docs.deribit.com/articles/access-scope.md).
* **Name field**: This is a custom input you can enter to use as an identifier for the key.
* **Features field**: Additional optional features related to this API key. They may be expanded in future releases.

#### Restricted Block Trades feature

The Restricted Block Trades feature limits the `block_trade:read` scope of the API key to block trades that have been made using this specific API key. This method can be employed to restrict the visibility of user private block trades with third parties to whom the user has provided their API key.

#### Block Trade Approval Feature

Block Trade approval introduces an additional layer to the Deribit Block Trade verification process. When activated, it necessitates an additional approval from the user from a different API key before a Block Trade can be executed with the specified API key. This functionality provides users with enhanced oversight, particularly when a registered partner possessing an API key intends to carry out a Block Trade on their behalf.

* **IP Whitelisting**: An additional security feature, this field restricts which IPs can connect using this API key.

  ![API Scopes Configuration](https://mintcdn.com/deribit/1J2u3Nyx-eajwxvd/images/api/api-scope-configuration.png?fit=max\&auto=format\&n=1J2u3Nyx-eajwxvd\&q=85\&s=602541e2af938981eb8755264f5fca28)

Once created you will receive **Client ID** and **Client Secret**.

![API Key Created](https://mintcdn.com/deribit/1J2u3Nyx-eajwxvd/images/api/key-created.png?fit=max\&auto=format\&n=1J2u3Nyx-eajwxvd\&q=85\&s=9be6691a24bd49591bebfcf8acfc165c)

### Client ID

The Client ID is a public identifier of the API key. It's not a secret. It can be exposed in web browsers, source code, or wherever else without immediate security concerns. It's mainly used to identify the key and is not used on its own for authentication.

### Client Secret

The Client Secret is a confidential piece of information. Think of it as a password. It should be kept secret and never exposed to the public. Exposing the Client Secret can lead to serious security risks. It's used, in combination with the Client ID, to authenticate.

> [!WARNING]
>
> The Client Secret is only shown once when the key is created. Store it securely - you cannot retrieve it later.

## Scopes and Access Control

Each API key on Deribit is assigned a default access scope, which defines the maximum permissions that can be granted when authenticating. These scopes determine what operations can be performed using the authenticated session.

When calling the `public/auth` endpoint, you can request one or more access scopes by including them in the scope parameter, separated by spaces:

```
scope: account:none custody:read block_trade:read
```

However, keep in mind:

* The requested scope cannot exceed the default scope of the API key.

For example, if your API key's default scope is `account:read` and you request `account:read_write`, the resulting token will still only have `account:read` access.

* The effective scope of the authenticated session is a merge of:
  * the API key's default scope, and
  * the requested scope, limited by the key's permissions.

The assigned scope for the token is returned in the `scope` field of the `public/auth` response.

> [card] [Access Scopes](https://docs.deribit.com/articles/access-scope.md)
>
> Learn more about access scopes and permissions

## Creating the API key using the API

To create an API key via the Deribit API, use the `private/create_api_key` endpoint. Please note that this is a private endpoint and requires prior authentication through the `public/auth` method.

> [!NOTE]
>
> The expiration behavior below applies to environments that support API key expiration.

API keys expire after six months by default. To set an earlier expiration, pass `expiration_timestamp` as a Unix timestamp in milliseconds. It must be in the future and no more than six months ahead.

To create a key that never expires, set `expiration_timestamp` to `0` and provide a non-empty `ip_whitelist` containing only public IP addresses or networks, with no network wider than `/16`. Otherwise the API returns `14070` (`indefinite_key_requires_nontrivial_ip_whitelist`).

### Request

If you run this example, replace `expiration_timestamp` with a valid future timestamp.

```json theme={null}
{
  "method": "private/create_api_key",
  "params": {
    "name": "test_key",
    "max_scope": "account:read trade:read_write wallet:read",
    "expiration_timestamp": 1798761600000
  },
  "jsonrpc": "2.0",
  "id": 1
}
```

### Response

```json theme={null}
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "max_scope": "trade:read_write wallet:read account:read",
    "ip_whitelist": [],
    "client_secret": "example-client-secret",
    "client_id": "GgUXjYUj",
    "enabled_features": [],
    "timestamp": 1796857265000,
    "name": "test_key",
    "id": 11,
    "enabled": true,
    "default": false,
    "expiration_timestamp": 1798761600000,
    "expired": false
  }
}
```

The response reports `expiration_timestamp` (`0` means the key never expires) and `expired`. An expired key can no longer authenticate. If the credentials are otherwise valid, `public/auth` returns `14071` (`api_key_expired`).

Use `private/reset_api_key` to renew an expired key within 14 days of expiration. After that window, expired keys are automatically deleted. The reset starts a new six-month lifetime unless you supply `expiration_timestamp`. For Deribit-generated keys, it also replaces the client secret, so update any clients that use it. `private/edit_api_key` cannot change expiration.

## Creating read-only access for non‑trading stuff

For use cases like internal dashboards, monitoring tools, or finance reporting, where trading actions are not required, you can create a secure read-only API key. This setup ensures that the key can only retrieve data without being able to execute any orders or initiate withdrawals, which significantly reduces risk in case the key is ever exposed.

When configuring your new API key, make sure to only assign read-only scopes. These typically include:

* `block_rfq:read` – view Block RFQs
* `block_trade:read` – view existing Block Trades and Block RFQ trades, and trade history
* `account:read` – access account details
* `wallet:read` – check balances and transaction history
* `trade:read` – review past trades and open positions
* `custody:read` – used by third-party custodians when enabled by the client

Avoid selecting any scopes that end with `:write`. This ensures that the key cannot be used to place orders, transfer funds, or perform any actions that could impact your portfolio.

You may also consider enabling IP whitelisting to further restrict the usage of the key to trusted systems. This is particularly helpful for automation scripts or monitoring dashboards operating from static server locations.

This approach follows the principle of least privilege and is strongly recommended when API keys are used for integrations that do not require active trading functionality.

## Authentication

You can authenticate using your API credentials in two ways:

1. Directly in the Deribit login web-page using **"Log In with API credentials"** option
2. Using Deribit API by calling the `public/auth` method and passing your `client_id`, `client_secret`, and the desired read-only scopes

Make sure that the scopes requested in the auth call match the permissions assigned to the key.

For step-by-step guidance on authentication, visit [Authentication](https://docs.deribit.com/articles/authentication.md).

## Testing out your new API key

You can test your new API key in the [Deribit API console](https://www.deribit.com/api_console/?key_id=). Simply click the link to be redirected to the console, where you will already be authenticated with your new API key.

![API Console Link](https://mintcdn.com/deribit/1J2u3Nyx-eajwxvd/images/api/open-in-api-console.png?fit=max\&auto=format\&n=1J2u3Nyx-eajwxvd\&q=85\&s=2350e5e8c800f817b3a4b90f9d222c31)

![API Console Authentication](https://mintcdn.com/deribit/1J2u3Nyx-eajwxvd/images/api/api-console-auth.png?fit=max\&auto=format\&n=1J2u3Nyx-eajwxvd\&q=85\&s=1877feeb0198eb8cfe6868ef4f2913e3)


## Related topics

- [Creating a Starbase API Key](https://docs.deribit.com/starbase/creating-api-key.md)
- [private/reset_api_key](https://docs.deribit.com/api-reference/account-management/private-reset_api_key.md)
- [private/create_api_key](https://docs.deribit.com/api-reference/account-management/private-create_api_key.md)
- [private/enable_api_key](https://docs.deribit.com/api-reference/account-management/private-enable_api_key.md)
- [private/change_scope_in_api_key](https://docs.deribit.com/api-reference/account-management/private-change_scope_in_api_key.md)