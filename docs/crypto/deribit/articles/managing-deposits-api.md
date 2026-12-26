---
exchange: deribit
source_url: https://docs.deribit.com/articles/managing-deposits-api
api_type: Guide
updated_at: 2026-12-26 19:04:03.238627
---

# Managing Deposits

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.deribit.com/llms.txt
> Use this file to discover all available pages before exploring further.


> Generate deposit addresses, check deposit status and history, and submit Travel Rule originator information using the Deribit deposit API endpoints.

This section explains how to generate deposit addresses, check deposit history and submit originator information for the Travel Rule using the API. Before calling any private method you must authenticate.

> [!NOTE]
>
> Please refer to the [API Authentication Guide](https://docs.deribit.com/articles/authentication.md) for more information regarding authentication.

> [!WARNING]
>
> **Sanctions restrictions.** Do not send deposits from addresses associated with HTX, KuCoin, or other sanctioned entities. Deribit will freeze deposits from these sources and may restrict your account.
>
> Submitting Travel Rule originator information does not remove sanctions restrictions. See [Deposits](https://support.deribit.com/hc/en-us/articles/25944616988957-Deposits) for more information.

## Creating a deposit address

In order to generate a new on-chain deposit address for a selected currency use the [`private/create_deposit_address`](https://docs.deribit.com/api-reference/wallet/private-create_deposit_address) method. Each subaccount has its own deposit address. Only [verified](https://support.deribit.com/hc/en-us/articles/25944487291549-Know-Your-Customer-KYC) accounts can generate deposit addresses.

> [!WARNING]
>
> **ETH and ERC-20 deposits: Ethereum mainnet only.** Layer 2 networks and other EVM-compatible chains (for example Base, Arbitrum, Optimism, Polygon, BNB Smart Chain) are not supported, even though they use the same address format and their tokens follow the ERC-20 standard. Funds sent to a Deribit ETH or ERC-20 deposit address over any network other than Ethereum mainnet are not credited, and recovery is not guaranteed.
>
> This applies to standard Deribit wallets. Coinbase wallet type accounts choose the network explicitly; see [Coinbase Wallet API](https://docs.deribit.com/articles/coinbase-wallet-api.md).

### Example Request

```json theme={null}
{
  "jsonrpc": "2.0",
  "method": "private/create_deposit_address",
  "params": {
    "currency": "BTC"
  },
  "id": 1
}
```

### Response

On success the API returns an object with:

* `address` - The generated deposit address
* `creation_timestamp` - Timestamp when the address was created
* `currency` - The currency for which the address was generated
* `type` - The address type (e.g., "deposit")

If you already generated an address and only want to retrieve it, use [`private/get_current_deposit_address`](https://docs.deribit.com/api-reference/wallet/private-get_current_deposit_address) with the same currency parameter. This returns the existing address and its status.

## Retrieving deposit history

In order to obtain a list of completed or pending deposits for a selected currency, use the [`private/get_deposits`](https://docs.deribit.com/api-reference/wallet/private-get_deposits) method. This method returns information about past deposits, including the deposit address, amount, status, and transaction ID.

### Example Request

```json theme={null}
{
  "jsonrpc": "2.0",
  "method": "private/get_deposits",
  "params": {
    "currency": "BTC",
    "count": 10
  },
  "id": 1
}
```

### Response

The result has the fields `count` and `data`. Each entry in `data` includes:

* `address` - The deposit address used
* `amount` - The deposit amount
* `currency` - The currency of the deposit
* `state` - The state of the deposit (e.g., "completed", "pending")
* `received_timestamp` - When the deposit was received
* `updated_timestamp` - When the deposit was last updated
* `transaction_id` - The on-chain transaction ID (transaction hash)

If you receive an empty list, the deposit may not have enough confirmations. Eligible deposits are credited a few minutes after the required number of confirmations. Ensure that you are using the correct network and that the transaction has sufficient confirmations.

## Submitting originator information

For deposits exceeding AED 3,500 (about USD 953), Deribit must collect and exchange originator data with the sending VASP. If the required information is not received, an otherwise eligible deposit will still be credited but may be subject to withdrawal restrictions until the information is provided.

The methods and request fields below apply to standard Deribit wallets. Coinbase wallet type accounts use a different flow; see [Coinbase Wallet API](https://docs.deribit.com/articles/coinbase-wallet-api.md).

In order to provide the originator's details for deposits that require Travel Rule compliance, you can either:

1. Use the [`private/add_to_address_book`](https://docs.deribit.com/api-reference/wallet/private-add_to_address_book) method with `deposit_source` type to register a deposit source address for future use, or
2. Use the [`private/set_clearance_originator`](https://docs.deribit.com/api-reference/wallet/private-set_clearance_originator) method to provide details for a single, exact deposit.

In the web interface, deposits arriving from a new blockchain address are marked with a "Missing Info" label, prompting you to submit the originator's information.

### Information to provide

For `private/set_clearance_originator`, send two objects in the JSON-RPC `params`:

* `deposit_id` identifies the deposit. Include `currency`, `user_id` (the ID of the authenticated user who owns the deposit), `address` (the deposit address), and `tx_hash` (the `transaction_id` from `private/get_deposits`).
* `originator` contains `is_personal` (a boolean that defaults to `false`), `first_name`, `last_name`, `company_name`, and `address` (the originator's address, not the deposit address). When `is_personal` is `false`, provide `address` and either `company_name` or both `first_name` and `last_name`.

You can submit these details only when the deposit's `clearance_state` is `pending_user_input`.

### Example Request

```json theme={null}
{
  "jsonrpc": "2.0",
  "method": "private/set_clearance_originator",
  "params": {
    "deposit_id": {
      "currency": "BTC",
      "user_id": 123,
      "address": "2NBqqD5GRJ8wHy1PYyCXTe9ke5226FhavBz",
      "tx_hash": "230669110fdaf0a0dbcdc079b6b8b43d5af29cc73683835b9bc6b3406c065fda"
    },
    "originator": {
      "is_personal": false,
      "first_name": "Jane",
      "last_name": "Doe",
      "address": "123 Main St, Amsterdam, NL"
    }
  },
  "id": 1
}
```

### Response

On success, `result` contains the deposit object, including its `clearance_state`.

```json theme={null}
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "currency": "BTC",
    "address": "2NBqqD5GRJ8wHy1PYyCXTe9ke5226FhavBz",
    "amount": 0.4,
    "state": "completed",
    "transaction_id": "230669110fdaf0a0dbcdc079b6b8b43d5af29cc73683835b9bc6b3406c065fda",
    "received_timestamp": 1550574558607,
    "updated_timestamp": 1550574558807,
    "clearance_state": "in_progress"
  }
}
```

## Notes and best practices

* **Supported protocols and confirmations**: Check the supported networks and the number of confirmations required for each asset on the deposit page.
* **Always use correct chain**: Depositing via unsupported chains or wrapped tokens may result in [unrecoverable funds](https://support.deribit.com/hc/en-us/articles/360000123169). For ETH and ERC-20 tokens, "ERC-20" means Ethereum mainnet only: Layer 2 networks such as Base, Arbitrum and Optimism are not supported.
* **Verification required**: You must complete account [verification](https://support.deribit.com/hc/en-us/articles/360000123169) before you can generate deposit addresses.
* **Multiple deposits in one transaction**: Sending multiple deposits in a single transaction may delay crediting.
* **Travel Rule compliance**: Provide accurate originator details when prompted. Incomplete or incorrect information can lead to withdrawal locks.


## Related topics

- [private/get_deposits](https://docs.deribit.com/api-reference/wallet/private-get_deposits.md)
- [private/get_current_deposit_address](https://docs.deribit.com/api-reference/wallet/private-get_current_deposit_address.md)
- [private/create_deposit_address](https://docs.deribit.com/api-reference/wallet/private-create_deposit_address.md)
- [private/get_address_book](https://docs.deribit.com/api-reference/wallet/private-get_address_book.md)
- [Managing Subaccounts](https://docs.deribit.com/articles/managing-subaccounts-api.md)