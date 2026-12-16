---
api_type: reference
source_type: llms_txt
version: ''
scope: crypto
asset_class: prediction_market
domain: exchanges
provider: polymarket
provider_name: Polymarket
product: api
product_id: polymarket
source_url: 'https://docs.polymarket.com/trading/positions/manage'
updated_at: 2026-12-16
---

# Manage Positions

> Learn how to manage outcome-token inventory from creation through redemption.

Manage positions outside the order book by splitting collateral into complete
sets of outcome tokens, merging balanced tokens back into collateral, or
redeeming winning tokens after resolution.

Choose an operation based on how you want to change your position:

| Operation | Use it when |
| - | - |
| Split | You need to convert collateral into a complete set of outcome tokens. |
| Merge | You hold balanced outcome tokens and want to convert them back to collateral. |
| Redeem | A market has resolved and you want to claim collateral for winning positions. |
| Return collateral | You hold linked positions in a directional event and want pUSD back before it resolves. |

Choose the integration surface you will use to submit position operations.

> [tab] TypeScript
>
> The examples on this page assume you have a `SecureClient` configured with
> either a Relayer API key or a Builder API key.
>
> ```ts Relayer API Key theme={null}
> import { createSecureClient, relayerApiKey } from "@polymarket/client";
> import { privateKey } from "@polymarket/client/viem";
>
> const client = await createSecureClient({
>   signer: privateKey(process.env.SIGNER_PRIVATE_KEY),
>   wallet: process.env.POLYMARKET_WALLET_ADDRESS,
>   apiKey: relayerApiKey({
>     key: process.env.POLYMARKET_RELAYER_API_KEY!,
>     address: process.env.POLYMARKET_RELAYER_API_KEY_ADDRESS!,
>   }),
> });
> ```
>
> ```ts Builder API Key theme={null}
> import { createSecureClient } from "@polymarket/client";
> import { builderApiKey } from "@polymarket/client/node";
> import { privateKey } from "@polymarket/client/viem";
>
> const client = await createSecureClient({
>   signer: privateKey(process.env.SIGNER_PRIVATE_KEY),
>   wallet: process.env.POLYMARKET_WALLET_ADDRESS,
>   apiKey: builderApiKey({
>     key: process.env.POLYMARKET_BUILDER_API_KEY!,
>     secret: process.env.POLYMARKET_BUILDER_SECRET!,
>     passphrase: process.env.POLYMARKET_BUILDER_PASSPHRASE!,
>   }),
> });
> ```
>
> See [Wallets and
> Authentication](https://docs.polymarket.com/trading/wallets-auth.md#execute-gasless-transactions) for the
> complete wallet setup and Relayer authorization flow.

> [tab] Python
>
> The examples on this page assume you have an `AsyncSecureClient` configured
> with either a Relayer API key or a Builder API key.
>
> ```python Relayer API Key theme={null}
> import os
>
> from polymarket import AsyncSecureClient, RelayerApiKey
>
> client = await AsyncSecureClient.create(
>     private_key=os.environ["SIGNER_PRIVATE_KEY"],
>     wallet=os.environ["POLYMARKET_WALLET_ADDRESS"],
>     api_key=RelayerApiKey(
>         key=os.environ["POLYMARKET_RELAYER_API_KEY"],
>         address=os.environ["POLYMARKET_RELAYER_API_KEY_ADDRESS"],
>     ),
> )
> ```
>
> ```python Builder API Key theme={null}
> import os
>
> from polymarket import AsyncSecureClient, BuilderApiKey
>
> client = await AsyncSecureClient.create(
>     private_key=os.environ["SIGNER_PRIVATE_KEY"],
>     wallet=os.environ["POLYMARKET_WALLET_ADDRESS"],
>     api_key=BuilderApiKey(
>         key=os.environ["POLYMARKET_BUILDER_API_KEY"],
>         secret=os.environ["POLYMARKET_BUILDER_SECRET"],
>         passphrase=os.environ["POLYMARKET_BUILDER_PASSPHRASE"],
>     ),
> )
> ```
>
> The synchronous `SecureClient` provides the same methods and supports both
> API key types.
>
> See [Wallets and
> Authentication](https://docs.polymarket.com/trading/wallets-auth.md#execute-gasless-transactions) for the
> complete wallet setup and Relayer authorization flow.

> [tab] API
>
> Use a deployed Deposit Wallet and its owner signer to submit position calls through the Relayer. Complete [wallet setup and Relayer authorization](https://docs.polymarket.com/trading/wallets-auth.md#execute-gasless-transactions), then set the request credentials:
>
> ```bash theme={null}
> RELAYER_API_KEY="<relayer_api_key>"
> RELAYER_API_KEY_ADDRESS="<signer_address>"
> ```
>
> Use the target for the market's position system:
>
> | Position system | Market type | Target contract | Address |
> | - | - | - | - |
> | Polymarket V2 | Standard or negative risk | Router | `0x12121212006e4CD160D18e3f00711DA5c3372600` |
> | CTF | Standard | CtfCollateralAdapter | `0xAdA100Db00Ca00073811820692005400218FcE1f` |
> | CTF | Negative risk | NegRiskCtfCollateralAdapter | `0xadA2005600Dec949baf300f4C6120000bDB6eAab` |
>
> Replace `<position_target_address>` with the selected address in both the signed call list and submission. For CTF, choose the adapter using the market's `negRisk` value. A market whose `version` is `"v2"` uses the Router.

> [tab] Solidity
>
> Call the position contract directly from the address holding the collateral or outcome tokens. Select the target for the market's position system:
>
> | Position system | Market type | Target contract | Address |
> | - | - | - | - |
> | Polymarket V2 | Standard or negative risk | Router | `0x12121212006e4CD160D18e3f00711DA5c3372600` |
> | CTF | Standard | CtfCollateralAdapter | `0xAdA100Db00Ca00073811820692005400218FcE1f` |
> | CTF | Negative risk | NegRiskCtfCollateralAdapter | `0xadA2005600Dec949baf300f4C6120000bDB6eAab` |
>
> Use these token contracts when granting approvals:
>
> | Asset | Contract | Address |
> | - | - | - |
> | Collateral | pUSD | `0xC011a7E12a19f7B1f670d46F03B03f3342E82DFB` |
> | Polymarket V2 outcome tokens | PositionManager | `0x006F54F7f9A22e0000CC2AB60031000000ae9fEF` |
> | CTF outcome tokens | Conditional Tokens | `0x4D97DCd97eC945f40cF65F87097ACe5EA0476045` |

## Split a Position

Splitting converts pUSD into a complete set of outcome tokens. Every 1 pUSD
produces 1 YES token and 1 NO token.

```text theme={null}
100 pUSD → 100 YES tokens + 100 NO tokens
```

Before splitting, ensure you have:

1. Enough pUSD in the wallet for the amount you want to split.
2. Approved the position call target for the market's position system to spend
   the wallet's pUSD.

> [tab] TypeScript
>
> Call `splitPosition()` on a `SecureClient`. The client identifies the
> position system from the condition ID and selects the correct route.
>
> ```ts theme={null}
> const transaction = await client.splitPosition({
>   conditionId: market.conditionId,
>   amount: 1_000_000n,
> });
>
> const outcome = await transaction.wait();
>
> // outcome.transactionHash: TxHash
> // outcome.transactionId: TransactionId | null
> ```
>
> `amount` is denominated in pUSD base units, so `1_000_000n` splits 1 pUSD
> into 1 YES token and 1 NO token. `wait()` returns a `TransactionOutcome`
> after the transaction settles.

> [tab] Python
>
> Call `split_position()` on an `AsyncSecureClient`. The synchronous
> `SecureClient` provides the same method. Both clients identify the position
> system from the condition ID and select the correct route.
>
> ```python theme={null}
> transaction = await client.split_position(
>     condition_id=market.condition_id,
>     amount=1_000_000,
> )
>
> outcome = await transaction.wait()
>
> # outcome.transaction_hash: TransactionHash
> # outcome.transaction_id: str | None
> ```
>
> `amount` is denominated in pUSD base units, so `1_000_000` splits 1 pUSD
> into 1 YES token and 1 NO token. `wait()` returns a `TransactionOutcome`
> after the transaction settles.

> [tab] API
>
> Encode the split call, then sign and submit it as a Deposit Wallet batch.
>
> **1. Build the Position Call**
>
> Use the target from the API table in the setup above and the arguments for your position system:
>
> | Argument | Polymarket V2 | CTF |
> | - | - | - |
> | `conditionId` | 31-byte Polymarket V2 condition ID | Original 32-byte CTF condition ID |
> | `collateralToken` | — | pUSD: `0xC011a7E12a19f7B1f670d46F03B03f3342E82DFB` |
> | `parentCollectionId` | — | 32 zero bytes |
> | `partition` | — | `[1, 2]` |
> | `amount` | Amount in six-decimal base units | Amount in six-decimal base units |
>
> ABI-encode the function for your market's protocol using the arguments above:
>
> ```solidity Polymarket V2 theme={null}
> function split(bytes31 conditionId, uint256 amount);
> ```
>
> ```solidity CTF theme={null}
> function splitPosition(
>     address collateralToken,
>     bytes32 parentCollectionId,
>     bytes32 conditionId,
>     uint256[] partition,
>     uint256 amount
> );
> ```
>
> Place the resulting calldata in the wallet call list:
>
> ```json theme={null}
> [
>   {
>     "target": "<position_target_address>",
>     "value": "0",
>     "data": "<operation_calldata>"
>   }
> ]
> ```
>
> Use this list as `calls` in the wallet batch.
>
> **2. Submit the Batch**
>
> Include the encoded call in a signed Deposit Wallet batch and submit it with the Relayer API key:
>
> ```bash theme={null}
> curl -X POST "https://relayer-v2.polymarket.com/submit" \
>   -H "Content-Type: application/json" \
>   -H "RELAYER_API_KEY: $RELAYER_API_KEY" \
>   -H "RELAYER_API_KEY_ADDRESS: $RELAYER_API_KEY_ADDRESS" \
>   --data '{
>   "type": "WALLET",
>   "from": "<signer_address>",
>   "to": "0x00000000000Fb5C9ADea0298D729A0CB3823Cc07",
>   "nonce": "<wallet_nonce>",
>   "signature": "<wallet_batch_signature>",
>   "metadata": "Split position",
>   "depositWalletParams": {
>     "depositWallet": "<deposit_wallet_address>",
>     "deadline": "<unix_seconds>",
>     "calls": [
>       {
>         "target": "<position_target_address>",
>         "value": "0",
>         "data": "<operation_calldata>"
>       }
>     ]
>   }
> }'
> ```
>
> See [Execute Gasless Transactions](https://docs.polymarket.com/trading/wallets-auth.md#execute-gasless-transactions) for nonce creation, wallet-batch signing, and confirmation. Wait for `STATE_CONFIRMED` before using the new balances.

> [tab] Solidity
>
> Approve the selected position contract, then execute the split from the same address.
>
> **1. Approve pUSD**
>
> Call `approve` on pUSD from the address holding the collateral. Use the selected adapter or Router as `spender` and the split amount as `amount`:
>
> ```solidity theme={null}
> function approve(address spender, uint256 amount) external returns (bool);
> ```
>
> An existing allowance covering the amount is sufficient.
>
> **2. Split the Position**
>
> Use the approved target from the Solidity table in the setup above. Call the function for your position system:
>
> ```solidity Polymarket V2 theme={null}
> function split(bytes31 conditionId, uint256 amount);
> ```
>
> ```solidity CTF theme={null}
> function splitPosition(
>     address collateralToken,
>     bytes32 parentCollectionId,
>     bytes32 conditionId,
>     uint256[] partition,
>     uint256 amount
> );
> ```
>
> | Argument | Polymarket V2 | CTF |
> | - | - | - |
> | `conditionId` | 31-byte Polymarket V2 condition ID | Original 32-byte CTF condition ID |
> | `collateralToken` | — | pUSD: `0xC011a7E12a19f7B1f670d46F03B03f3342E82DFB` |
> | `parentCollectionId` | — | 32 zero bytes |
> | `partition` | — | `[1, 2]` |
> | `amount` | Amount in six-decimal base units | Amount in six-decimal base units |

## Merge Positions

Merging converts a complete set of outcome tokens back into pUSD. Every 1 YES
token and 1 NO token returns 1 pUSD.

```text theme={null}
100 YES tokens + 100 NO tokens → 100 pUSD
```

Before merging, ensure you have:

1. Equal amounts of YES and NO tokens.
2. Approved the position call target for the market's position system to
   transfer the wallet's outcome tokens.

> [tab] TypeScript
>
> Call `mergePositions()` on a `SecureClient`. The client identifies the
> position system, selects the correct route, and checks the
> wallet's mergeable balance.
>
> ```ts theme={null}
> const transaction = await client.mergePositions({
>   conditionId: market.conditionId,
>   amount: "max",
> });
>
> const outcome = await transaction.wait();
>
> // outcome.transactionHash: TxHash
> // outcome.transactionId: TransactionId | null
> ```
>
> Pass a base-unit `bigint` to merge a specific amount. `"max"` merges the
> smaller of the wallet's YES and NO balances. `wait()` returns a
> `TransactionOutcome` after the transaction settles.

> [tab] Python
>
> Call `merge_positions()` on an `AsyncSecureClient`. The synchronous
> `SecureClient` provides the same method. Both clients identify the
> position system, select the correct route, and check the wallet's
> mergeable balance.
>
> ```python theme={null}
> transaction = await client.merge_positions(
>     condition_id=market.condition_id,
>     amount="max",
> )
>
> outcome = await transaction.wait()
>
> # outcome.transaction_hash: TransactionHash
> # outcome.transaction_id: str | None
> ```
>
> Pass a base-unit `int` to merge a specific amount. `"max"` merges the
> smaller of the wallet's YES and NO balances. `wait()` returns a
> `TransactionOutcome` after the transaction settles.

> [tab] API
>
> Encode the merge call, then sign and submit it as a Deposit Wallet batch.
>
> **1. Build the Position Call**
>
> Use the target from the API table in the setup above and the arguments for your position system:
>
> | Argument | Polymarket V2 | CTF |
> | - | - | - |
> | `conditionId` | 31-byte Polymarket V2 condition ID | Original 32-byte CTF condition ID |
> | `collateralToken` | — | pUSD: `0xC011a7E12a19f7B1f670d46F03B03f3342E82DFB` |
> | `parentCollectionId` | — | 32 zero bytes |
> | `partition` | — | `[1, 2]` |
> | `amount` | Amount in six-decimal base units | Amount in six-decimal base units |
>
> ABI-encode the function for your market's protocol using the arguments above:
>
> ```solidity Polymarket V2 theme={null}
> function merge(bytes31 conditionId, uint256 amount);
> ```
>
> ```solidity CTF theme={null}
> function mergePositions(
>     address collateralToken,
>     bytes32 parentCollectionId,
>     bytes32 conditionId,
>     uint256[] partition,
>     uint256 amount
> );
> ```
>
> Place the resulting calldata in the wallet call list:
>
> ```json theme={null}
> [
>   {
>     "target": "<position_target_address>",
>     "value": "0",
>     "data": "<operation_calldata>"
>   }
> ]
> ```
>
> Use this list as `calls` in the wallet batch.
>
> **2. Submit the Batch**
>
> Include the encoded call in a signed Deposit Wallet batch and submit it with the Relayer API key:
>
> ```bash theme={null}
> curl -X POST "https://relayer-v2.polymarket.com/submit" \
>   -H "Content-Type: application/json" \
>   -H "RELAYER_API_KEY: $RELAYER_API_KEY" \
>   -H "RELAYER_API_KEY_ADDRESS: $RELAYER_API_KEY_ADDRESS" \
>   --data '{
>   "type": "WALLET",
>   "from": "<signer_address>",
>   "to": "0x00000000000Fb5C9ADea0298D729A0CB3823Cc07",
>   "nonce": "<wallet_nonce>",
>   "signature": "<wallet_batch_signature>",
>   "metadata": "Merge position",
>   "depositWalletParams": {
>     "depositWallet": "<deposit_wallet_address>",
>     "deadline": "<unix_seconds>",
>     "calls": [
>       {
>         "target": "<position_target_address>",
>         "value": "0",
>         "data": "<operation_calldata>"
>       }
>     ]
>   }
> }'
> ```
>
> See [Execute Gasless Transactions](https://docs.polymarket.com/trading/wallets-auth.md#execute-gasless-transactions) for nonce creation, wallet-batch signing, and confirmation. Wait for `STATE_CONFIRMED` before using the new balances.

> [tab] Solidity
>
> Approve the selected position contract, then execute the merge from the same address.
>
> **1. Approve Outcome Transfers**
>
> Call `setApprovalForAll` on the outcome-token ledger from the address holding the positions:
>
> ```solidity theme={null}
> function setApprovalForAll(address operator, bool approved) external;
> ```
>
> | Position system | Token ledger | Operator | Approved |
> | - | - | - | - |
> | Polymarket V2 | PositionManager | Router | `true` |
> | CTF | Conditional Tokens | Selected collateral adapter | `true` |
>
> Use the addresses in the Solidity setup above. An existing operator approval is sufficient.
>
> **2. Merge the Positions**
>
> Use the approved target from the Solidity table in the setup above. Call the function for your position system:
>
> ```solidity Polymarket V2 theme={null}
> function merge(bytes31 conditionId, uint256 amount);
> ```
>
> ```solidity CTF theme={null}
> function mergePositions(
>     address collateralToken,
>     bytes32 parentCollectionId,
>     bytes32 conditionId,
>     uint256[] partition,
>     uint256 amount
> );
> ```
>
> | Argument | Polymarket V2 | CTF |
> | - | - | - |
> | `conditionId` | 31-byte Polymarket V2 condition ID | Original 32-byte CTF condition ID |
> | `collateralToken` | — | pUSD: `0xC011a7E12a19f7B1f670d46F03B03f3342E82DFB` |
> | `parentCollectionId` | — | 32 zero bytes |
> | `partition` | — | `[1, 2]` |
> | `amount` | Amount in six-decimal base units | Amount in six-decimal base units |

## Redeem Resolved Positions

Redeeming converts outcome tokens into pUSD after a market resolves. Each
winning token returns 1 pUSD, while losing tokens return 0.

```text theme={null}
Market resolves YES:
100 YES tokens → 100 pUSD
100 NO tokens  → 0 pUSD
```

> [!NOTE]
>
> There is no redemption deadline. Winning tokens remain redeemable at any time
> after resolution.

Before redeeming, ensure you have:

1. A resolved market.
2. Outcome tokens for the market.
3. Approved the position call target for the market's position system to
   transfer the wallet's outcome tokens.

> [tab] TypeScript
>
> Call `redeemPositions()` on a `SecureClient`. The client uses the condition
> ID to select the correct route for the market's position system.
>
> ```ts theme={null}
> const transaction = await client.redeemPositions({
>   conditionId: market.conditionId,
> });
>
> const outcome = await transaction.wait();
>
> // outcome.transactionHash: TxHash
> // outcome.transactionId: TransactionId | null
> ```
>
> Redemption has no amount parameter: it redeems the wallet's balances for
> both outcomes. `wait()` returns a `TransactionOutcome` after the transaction
> settles.

> [tab] Python
>
> Call `redeem_positions()` on an `AsyncSecureClient`. The synchronous
> `SecureClient` provides the same method. Both clients use the condition ID
> to select the correct route for the market's position system.
>
> ```python theme={null}
> transaction = await client.redeem_positions(
>     condition_id=market.condition_id,
> )
>
> outcome = await transaction.wait()
>
> # outcome.transaction_hash: TransactionHash
> # outcome.transaction_id: str | None
> ```
>
> Redemption has no amount parameter: it redeems the wallet's balances for
> both outcomes. `wait()` returns a `TransactionOutcome` after the transaction
> settles.

> [tab] API
>
> Encode the redeem call, then sign and submit it as a Deposit Wallet batch.
>
> **1. Build the Position Call**
>
> Use the target from the API table in the setup above and the arguments for your position system:
>
> | Argument | Polymarket V2 | CTF |
> | - | - | - |
> | `conditionId` | 31-byte Polymarket V2 condition ID | Original 32-byte CTF condition ID |
> | `collateralToken` | — | pUSD: `0xC011a7E12a19f7B1f670d46F03B03f3342E82DFB` |
> | `parentCollectionId` | — | 32 zero bytes |
> | `indexSets` | — | `[1, 2]` to redeem both outcomes |
> | `outcomeIndex` | `0` for YES or `1` for NO | — |
> | `amount` | Amount to redeem for the selected outcome, in base units | Redeems the selected outcome balances in full |
>
> ABI-encode the function for your market's protocol using the arguments above:
>
> ```solidity Polymarket V2 theme={null}
> function redeem(bytes31 conditionId, uint256 outcomeIndex, uint256 amount);
> ```
>
> ```solidity CTF theme={null}
> function redeemPositions(
>     address collateralToken,
>     bytes32 parentCollectionId,
>     bytes32 conditionId,
>     uint256[] indexSets
> );
> ```
>
> Build the call list for the outcomes you want to redeem. Polymarket Protocol V2 uses one call per outcome. CTF can redeem both in one call. Include the calls in the same wallet batch.
>
> ```json Polymarket V2 theme={null}
> [
>   {
>     "target": "<position_target_address>",
>     "value": "0",
>     "data": "<yes_operation_calldata>"
>   },
>   {
>     "target": "<position_target_address>",
>     "value": "0",
>     "data": "<no_operation_calldata>"
>   }
> ]
> ```
>
> ```json CTF theme={null}
> [
>   {
>     "target": "<position_target_address>",
>     "value": "0",
>     "data": "<operation_calldata>"
>   }
> ]
> ```
>
> Use this list as `calls` in the wallet batch.
>
> > [accordion] Derive V2 Inputs From a Position ID
> >
> > If you start with a Polymarket Protocol V2 Position ID, derive the condition and outcome locally, retaining all 256 bits:
> >
> > ```text Pseudocode theme={null}
> > positionId = parseUnsigned256("<position_id>")
> > conditionId = encodeBytes31(positionId >> 8)
> > outcomeIndex = positionId & 255
> > ```
> >
> > `encodeBytes31` writes exactly 31 big-endian bytes, preserving leading zeros. For a YES/NO position, the outcome index is `0` or `1`.
>
> **2. Submit the Batch**
>
> Include the selected call list in the signed Deposit Wallet batch and submit it with the Relayer API key. This example redeems both Polymarket Protocol V2 outcomes:
>
> ```bash theme={null}
> curl -X POST "https://relayer-v2.polymarket.com/submit" \
>   -H "Content-Type: application/json" \
>   -H "RELAYER_API_KEY: $RELAYER_API_KEY" \
>   -H "RELAYER_API_KEY_ADDRESS: $RELAYER_API_KEY_ADDRESS" \
>   --data '{
>   "type": "WALLET",
>   "from": "<signer_address>",
>   "to": "0x00000000000Fb5C9ADea0298D729A0CB3823Cc07",
>   "nonce": "<wallet_nonce>",
>   "signature": "<wallet_batch_signature>",
>   "metadata": "Redeem position",
>   "depositWalletParams": {
>     "depositWallet": "<deposit_wallet_address>",
>     "deadline": "<unix_seconds>",
>     "calls": [
>       {
>         "target": "<position_target_address>",
>         "value": "0",
>         "data": "<yes_operation_calldata>"
>       },
>       {
>         "target": "<position_target_address>",
>         "value": "0",
>         "data": "<no_operation_calldata>"
>       }
>     ]
>   }
> }'
> ```
>
> See [Execute Gasless Transactions](https://docs.polymarket.com/trading/wallets-auth.md#execute-gasless-transactions) for nonce creation, wallet-batch signing, and confirmation. Wait for `STATE_CONFIRMED` before using the new balances.

> [tab] Solidity
>
> Approve the selected position contract, then execute the redeem from the same address.
>
> **1. Approve Outcome Transfers**
>
> Call `setApprovalForAll` on the outcome-token ledger from the address holding the positions:
>
> ```solidity theme={null}
> function setApprovalForAll(address operator, bool approved) external;
> ```
>
> | Position system | Token ledger | Operator | Approved |
> | - | - | - | - |
> | Polymarket V2 | PositionManager | Router | `true` |
> | CTF | Conditional Tokens | Selected collateral adapter | `true` |
>
> Use the addresses in the Solidity setup above. An existing operator approval is sufficient.
>
> **2. Redeem the Positions**
>
> Use the approved target from the Solidity table in the setup above. Call the function for your position system:
>
> ```solidity Polymarket V2 theme={null}
> function redeem(bytes31 conditionId, uint256 outcomeIndex, uint256 amount);
> ```
>
> ```solidity CTF theme={null}
> function redeemPositions(
>     address collateralToken,
>     bytes32 parentCollectionId,
>     bytes32 conditionId,
>     uint256[] indexSets
> );
> ```
>
> | Argument | Polymarket V2 | CTF |
> | - | - | - |
> | `conditionId` | 31-byte Polymarket V2 condition ID | Original 32-byte CTF condition ID |
> | `collateralToken` | — | pUSD: `0xC011a7E12a19f7B1f670d46F03B03f3342E82DFB` |
> | `parentCollectionId` | — | 32 zero bytes |
> | `indexSets` | — | `[1, 2]` to redeem both outcomes |
> | `outcomeIndex` | `0` for YES or `1` for NO | — |
> | `amount` | Amount to redeem for the selected outcome, in base units | Redeems the selected outcome balances in full |
>
> Polymarket Protocol V2 redeems one outcome and an explicit amount per call. Both calls can execute in one transaction. CTF redeems both selected outcome balances in one call.
>
> > [accordion] Derive V2 Inputs From a Position ID
> >
> > If you start with a Polymarket Protocol V2 Position ID, derive the condition and outcome locally, retaining all 256 bits:
> >
> > ```text Pseudocode theme={null}
> > positionId = parseUnsigned256("<position_id>")
> > conditionId = encodeBytes31(positionId >> 8)
> > outcomeIndex = positionId & 255
> > ```
> >
> > `encodeBytes31` writes exactly 31 big-endian bytes, preserving leading zeros. For a YES/NO position, the outcome index is `0` or `1`.

## Return Collateral

Return collateral to get pUSD back from linked positions in a [directional
event](https://docs.polymarket.com/concepts/directional-markets.md) before the event resolves.
Each merged pair returns 1 pUSD and leaves a YES token for each bucket between
its two lines.

```text theme={null}
100 YES on line 1 + 100 NO on line 3 → 100 pUSD + 100 YES in each bucket between line 1 and line 3
```

Before you return collateral, make sure that:

1. The wallet is a Deposit Wallet, a Safe Wallet, or a Proxy Wallet. Collateral
   return does not support EOA accounts.
2. The wallet has its [trading
   approvals](https://docs.polymarket.com/trading/wallets-auth.md#set-up-trading-approvals).

Request a plan, review it, and execute it.

> [tab] TypeScript
>
> Call `planCollateralReturn()` with `scope: "directional"` on a
> `SecureClient`, then pass the plan to `executePlan()`.
>
> ```ts theme={null}
> const plan = await client.planCollateralReturn({ scope: "directional" });
>
> // Review the plan and apply your own limits before you sign.
> console.log(plan.netPusdOut, plan.operations);
>
> if (plan.routerCalls.length > 0) {
>   const transaction = await client.executePlan({ plan });
>   await transaction.wait();
> }
> ```
>
> `netPusdOut` is the pUSD that the wallet receives. A plan without calls has
> nothing to return. If the balances of the wallet changed after you requested
> the plan, the submission fails. Request a new plan and execute that plan.
>
> > [accordion] Output: DirectionalCollateralReturnPlanResponse
> >
> > ```ts DirectionalCollateralReturnPlanResponse Type theme={null}
> > enum CollateralReturnScope {
> >   Directional = "directional",
> >   DirectionalSplit = "directional_split",
> > }
> >
> > type DirectionalMergeSource = {
> >   transactionHash: TxHash;
> >   logIndex: number;
> >   originalAmount: DecimalString;
> >   outstandingAmount: DecimalString;
> > };
> >
> > type DirectionalCollateralReturnOperation = {
> >   kind: CollateralReturnOperationKind;
> >   eventId: DirectionalEventId;
> >   conditionId?: ConditionId;
> >   lowLine?: number;
> >   highLine?: number;
> >   outcome?: 0 | 1;
> >   amount: DecimalString;
> >   pusdOut: DecimalString;
> >   pusdIn?: DecimalString;
> >   sourceMerge?: DirectionalMergeSource;
> > };
> >
> > type DirectionalCollateralReturnPlanResponse = {
> >   planHash: HexString;
> >   chainId: number;
> >   wallet: EvmAddress;
> >   scope: CollateralReturnScope;
> >   blockNumber: bigint;
> >   startingPusd: DecimalString;
> >   netPusdOut: DecimalString;
> >   finalPusd: DecimalString;
> >   operations: DirectionalCollateralReturnOperation[];
> >   operationCount: number;
> >   truncated: boolean;
> >   estimatedCost: number;
> >   requiredPusdInput: DecimalString;
> >   requiredPositions: CollateralReturnPositionAmount[];
> >   positionSummary: CollateralReturnPositionSummary;
> >   candidatePositionIds: PositionId[];
> >   routerCalls: CollateralReturnRouterCall[];
> > };
> > ```

> [tab] Python
>
> Call `plan_collateral_return()` with `scope="directional"` on an
> `AsyncSecureClient`, then pass the plan to `execute_plan()`. The synchronous
> `SecureClient` provides the same methods.
>
> ```python theme={null}
> plan = await client.plan_collateral_return(scope="directional")
>
> # Review the plan and apply your own limits before you sign.
> print(plan.net_pusd_out, plan.operations)
>
> if plan.router_calls:
>     transaction = await client.execute_plan(plan=plan)
>     await transaction.wait()
> ```
>
> `net_pusd_out` is the pUSD that the wallet receives. A plan without calls
> has nothing to return. If the balances of the wallet changed after you
> requested the plan, the submission fails. Request a new plan and execute
> that plan.
>
> > [accordion] Output: DirectionalCollateralReturnPlanResponse
> >
> > ```python DirectionalCollateralReturnPlanResponse Type theme={null}
> > class CollateralReturnScope(StrEnum):
> >     DIRECTIONAL = "directional"
> >     DIRECTIONAL_SPLIT = "directional_split"
> >
> >
> > class DirectionalMergeSource(BaseModel):
> >     transaction_hash: TransactionHash
> >     log_index: int
> >     original_amount: Decimal
> >     outstanding_amount: Decimal
> >
> >
> > class DirectionalCollateralReturnOperation(BaseModel):
> >     kind: CollateralReturnOperationKind | str
> >     event_id: DirectionalEventId
> >     condition_id: ConditionId | None
> >     low_line: int | None
> >     high_line: int | None
> >     outcome: Literal[0, 1] | None
> >     amount: Decimal
> >     pusd_out: Decimal
> >     pusd_in: Decimal | None
> >     source_merge: DirectionalMergeSource | None
> >
> >
> > class DirectionalCollateralReturnPlanResponse(BaseModel):
> >     plan_hash: HexString
> >     chain_id: int
> >     wallet: EvmAddress
> >     scope: CollateralReturnScope
> >     block_number: int
> >     starting_pusd: Decimal
> >     net_pusd_out: Decimal
> >     final_pusd: Decimal
> >     operations: tuple[DirectionalCollateralReturnOperation, ...]
> >     operation_count: int
> >     truncated: bool
> >     estimated_cost: float
> >     required_pusd_input: Decimal
> >     required_positions: tuple[CollateralReturnPositionAmount, ...]
> >     position_summary: CollateralReturnPositionSummary
> >     candidate_position_ids: tuple[PositionId, ...]
> >     router_calls: tuple[CollateralReturnRouterCall, ...]
> > ```

> [tab] API
>
> > [!NOTE]
> >
> > The following steps show the Deposit Wallet path. For Safe or Proxy Wallet
> > flows, use an SDK.
>
> Request a plan, sign every call it returns as one Deposit Wallet batch, and
> submit the signed batch with the plan.
>
> **1. Request a Plan**
>
> Request a collateral return plan for the Deposit Wallet that holds the positions:
>
> ```bash theme={null}
> curl -X POST "https://combos-rfq-collateral-return.polymarket.com/v1/positions/plan" \
>   -H "Content-Type: application/json" \
>   --data '{
>     "wallet": "<deposit_wallet_address>",
>     "operation": "collateral_return",
>     "scope": "directional"
>   }'
> ```
>
> The plan lists the position changes and one Router call for each of them, in
> the order they must run.
>
> > [accordion] Directional Collateral Return Plan
> >
> > ```json theme={null}
> > {
> >   "plan_hash": "<plan_hash>",
> >   "chain_id": 137,
> >   "wallet": "<deposit_wallet_address>",
> >   "scope": "directional",
> >   "block_number": "74281963",
> >   "starting_pusd": "5.000000",
> >   "net_pusd_out": "1.000000",
> >   "final_pusd": "6.000000",
> >   "operations": [
> >     {
> >       "kind": "merge_directional",
> >       "event_id": "<event_id>",
> >       "low_line": 1,
> >       "high_line": 3,
> >       "amount": "1000000",
> >       "pusd_out": "1000000"
> >     }
> >   ],
> >   "operation_count": 1,
> >   "truncated": false,
> >   "estimated_cost": 200000,
> >   "required_pusd_input": "0.000000",
> >   "required_positions": [
> >     {
> >       "position_id": "<above_position_id>",
> >       "amount": "1000000"
> >     },
> >     {
> >       "position_id": "<below_position_id>",
> >       "amount": "1000000"
> >     }
> >   ],
> >   "position_summary": {
> >     "consumed": [
> >       {
> >         "position_id": "<above_position_id>",
> >         "amount": "1000000"
> >       },
> >       {
> >         "position_id": "<below_position_id>",
> >         "amount": "1000000"
> >       }
> >     ],
> >     "created": [
> >       {
> >         "position_id": "<bucket_1_yes_position_id>",
> >         "amount": "1000000"
> >       },
> >       {
> >         "position_id": "<bucket_2_yes_position_id>",
> >         "amount": "1000000"
> >       }
> >     ]
> >   },
> >   "candidate_position_ids": ["<above_position_id>", "<below_position_id>"],
> >   "router_calls": [
> >     {
> >       "to": "0x12121212006e4CD160D18e3f00711DA5c3372600",
> >       "data": "<calldata>"
> >     }
> >   ]
> > }
> > ```
>
> `net_pusd_out` is the pUSD that the wallet receives. Amounts inside
> `operations`, `required_positions`, and `position_summary` use six-decimal base
> units, so `1000000` is one share. When `router_calls` is empty, there is nothing
> to return.
>
> **2. Build the Wallet Calls**
>
> Review the plan and apply your own limits before you sign. Then add one entry to
> the wallet call list for each entry of `router_calls`. Keep the order, copy `to`
> and `data` without changes, and use `0` for each value:
>
> ```json theme={null}
> [
>   {
>     "target": "<router_calls[0].to>",
>     "value": "0",
>     "data": "<router_calls[0].data>"
>   }
> ]
> ```
>
> Use this list as `calls` in the wallet batch.
>
> **3. Submit the Plan**
>
> Sign the Deposit Wallet batch, then send the signed envelope with `plan_hash`
> and the `scope` of the plan:
>
> ```bash theme={null}
> curl -X POST "https://combos-rfq-collateral-return.polymarket.com/v1/positions/plan/submit" \
>   -H "Content-Type: application/json" \
>   -H "RELAYER_API_KEY: $RELAYER_API_KEY" \
>   -H "RELAYER_API_KEY_ADDRESS: $RELAYER_API_KEY_ADDRESS" \
>   --data '{
>     "plan_hash": "<plan_hash>",
>     "scope": "directional",
>     "envelope": {
>       "type": "WALLET",
>       "from": "<signer_address>",
>       "to": "0x00000000000Fb5C9ADea0298D729A0CB3823Cc07",
>       "nonce": "<wallet_nonce>",
>       "signature": "<wallet_batch_signature>",
>       "metadata": "Return directional collateral",
>       "depositWalletParams": {
>         "depositWallet": "<deposit_wallet_address>",
>         "deadline": "<unix_seconds>",
>         "calls": [
>           {
>             "target": "<router_calls[0].to>",
>             "value": "0",
>             "data": "<router_calls[0].data>"
>           }
>         ]
>       }
>     }
>   }'
> ```
>
> See [Execute Gasless Transactions](https://docs.polymarket.com/trading/wallets-auth.md#execute-gasless-transactions) for nonce creation, wallet-batch signing, and confirmation. Wait for `STATE_CONFIRMED` before using the new balances.
>
> If the balances of the wallet changed after you requested the plan, the
> submission returns HTTP `409`. Request a new plan and sign that plan.

To return collateral from Combo positions, see [Collateral
Return](https://docs.polymarket.com/trading/combos/collateral-return.md).

### Handle a Truncated Plan

One transaction can hold a limited number of merges. When a plan is truncated,
more merges remain. Wait for each plan to confirm before you request the next
plan.

> [tab] TypeScript
>
> Repeat the workflow while `plan.truncated` is `true`.
>
> ```ts theme={null}
> import type { DirectionalCollateralReturnPlanResponse } from "@polymarket/client";
>
> let plan: DirectionalCollateralReturnPlanResponse;
>
> do {
>   plan = await client.planCollateralReturn({ scope: "directional" });
>   if (plan.routerCalls.length === 0) break;
>
>   const transaction = await client.executePlan({ plan });
>   await transaction.wait();
> } while (plan.truncated);
> ```

> [tab] Python
>
> Repeat the workflow while `plan.truncated` is `True`.
>
> ```python theme={null}
> while True:
>     plan = await client.plan_collateral_return(scope="directional")
>     if not plan.router_calls:
>         break
>
>     transaction = await client.execute_plan(plan=plan)
>     await transaction.wait()
>
>     if not plan.truncated:
>         break
> ```

> [tab] API
>
> After the submitted transaction confirms, read `truncated` from the plan that
> produced it. When it is `true`, request a new plan, sign its calls, submit it,
> and wait for confirmation again. Stop when a confirmed plan has
> `truncated: false`.

### Merge One Pair

To return collateral from one pair that you select, merge that pair directly.

> [tab] TypeScript
>
> Call `mergePositions()` on a `SecureClient` with the two position IDs. Read
> `abovePositionId` from `outcomes.yes.positionId` of the lower-line market.
> Read `belowPositionId` from `outcomes.no.positionId` of the higher-line
> market.
>
> ```ts theme={null}
> const transaction = await client.mergePositions({
>   abovePositionId,
>   belowPositionId,
> });
>
> await transaction.wait();
> ```
>
> Without `amount`, the client merges the smaller of the two balances. Pass a
> base-unit `bigint` to merge a specific number of pairs.

> [tab] Python
>
> Call `merge_positions()` on an `AsyncSecureClient` with the two position
> IDs. The synchronous `SecureClient` provides the same method. Read
> `above_position_id` from `outcomes.yes.position_id` of the lower-line
> market. Read `below_position_id` from `outcomes.no.position_id` of the
> higher-line market.
>
> ```python theme={null}
> transaction = await client.merge_positions(
>     above_position_id=above_position_id,
>     below_position_id=below_position_id,
> )
>
> await transaction.wait()
> ```
>
> Without `amount`, the client merges the smaller of the two balances. Pass a
> base-unit `int` to merge a specific number of pairs.

> [tab] API
>
> Encode the directional merge call, then sign and submit it as a Deposit Wallet
> batch through the Relayer. This path does not request a plan.
>
> **1. Build the Position Call**
>
> Read the arguments from the two markets of the pair. Both markets belong to the
> same directional event and have `instrumentKind: "threshold"`.
>
> | Argument | Value |
> | - | - |
> | `eventId` | The first 29 bytes of the `conditionId` of either market |
> | `lowLine` | `instrumentIndex` of the lower-line market |
> | `highLine` | `instrumentIndex` of the higher-line market |
> | `amount` | Number of pairs to merge, in six-decimal base units |
>
> ABI-encode the Router function with these arguments:
>
> ```solidity theme={null}
> function mergeDirectional(
>     bytes29 eventId,
>     uint256 lowLine,
>     uint256 highLine,
>     uint256 amount
> );
> ```
>
> Place the resulting calldata in the wallet call list. The target is the Router:
>
> ```json theme={null}
> [
>   {
>     "target": "0x12121212006e4CD160D18e3f00711DA5c3372600",
>     "value": "0",
>     "data": "<operation_calldata>"
>   }
> ]
> ```
>
> Use this list as `calls` in the wallet batch.
>
> **2. Submit the Batch**
>
> Include the encoded call in a signed Deposit Wallet batch and submit it with the Relayer API key:
>
> ```bash theme={null}
> curl -X POST "https://relayer-v2.polymarket.com/submit" \
>   -H "Content-Type: application/json" \
>   -H "RELAYER_API_KEY: $RELAYER_API_KEY" \
>   -H "RELAYER_API_KEY_ADDRESS: $RELAYER_API_KEY_ADDRESS" \
>   --data '{
>   "type": "WALLET",
>   "from": "<signer_address>",
>   "to": "0x00000000000Fb5C9ADea0298D729A0CB3823Cc07",
>   "nonce": "<wallet_nonce>",
>   "signature": "<wallet_batch_signature>",
>   "metadata": "Merge directional pair",
>   "depositWalletParams": {
>     "depositWallet": "<deposit_wallet_address>",
>     "deadline": "<unix_seconds>",
>     "calls": [
>       {
>         "target": "0x12121212006e4CD160D18e3f00711DA5c3372600",
>         "value": "0",
>         "data": "<operation_calldata>"
>       }
>     ]
>   }
> }'
> ```
>
> See [Execute Gasless Transactions](https://docs.polymarket.com/trading/wallets-auth.md#execute-gasless-transactions) for nonce creation, wallet-batch signing, and confirmation. Wait for `STATE_CONFIRMED` before using the new balances.

## Rebuild Threshold Positions

A split reverses a collateral return. It spends pUSD and bucket tokens, and it
gives you the threshold pair back: YES on the lower line and NO on the higher
line.

```text theme={null}
100 pUSD + 100 YES in each bucket between line 1 and line 3 → 100 YES on line 1 + 100 NO on line 3
```

Before you split, make sure that:

1. The wallet holds enough pUSD and a YES token for each bucket between the two
   lines.
2. The owner of the wallet signs the split. A [session
   key](https://docs.polymarket.com/trading/session-keys.md) cannot spend pUSD.
3. The wallet has its [trading
   approvals](https://docs.polymarket.com/trading/wallets-auth.md#set-up-trading-approvals).

### Plan a Split with a Budget

A plan finds the splits that the wallet can make and keeps the pUSD that it
spends under your budget. The plan supports Deposit Wallet, Safe Wallet, and
Proxy Wallet accounts.

> [tab] TypeScript
>
> Call `planDirectionalSplit()` on a `SecureClient` with the most pUSD that
> the plan can spend. Read `conditionId` from any market of the event to limit
> the plan to that event. Then execute the plan with `executePlan()`.
>
> ```ts theme={null}
> const plan = await client.planDirectionalSplit({
>   maxSpend: 25,
>   conditionId,
> });
>
> if (plan.routerCalls.length > 0) {
>   const transaction = await client.executePlan({ plan });
>   await transaction.wait();
> }
> ```
>
> `maxSpend` is an amount of pUSD with at most six decimal places.
> `plan.requiredPusdInput` is the pUSD that the plan spends. Without
> `conditionId`, the plan covers all directional events.
>
> If `plan.truncated` is `true`, wait for the transaction to confirm. Then
> request a new plan with the budget that remains.

> [tab] Python
>
> Call `plan_directional_split()` on an `AsyncSecureClient` with the most pUSD
> that the plan can spend. The synchronous `SecureClient` provides the same
> methods. Read `condition_id` from any market of the event to limit the plan
> to that event. Then execute the plan with `execute_plan()`.
>
> ```python theme={null}
> plan = await client.plan_directional_split(
>     max_spend="25",
>     condition_id=condition_id,
> )
>
> if plan.router_calls:
>     transaction = await client.execute_plan(plan=plan)
>     await transaction.wait()
> ```
>
> `max_spend` is an amount of pUSD with at most six decimal places.
> `plan.required_pusd_input` is the pUSD that the plan spends. Without
> `condition_id`, the plan covers all directional events.
>
> If `plan.truncated` is `True`, wait for the transaction to confirm. Then
> request a new plan with the budget that remains.

> [tab] API
>
> > [!NOTE]
> >
> > The following steps show the Deposit Wallet path. For Safe or Proxy Wallet
> > flows, use an SDK.
>
> Request a split plan, sign every call it returns as one Deposit Wallet batch,
> and submit the signed batch with the plan.
>
> **1. Request a Plan**
>
> Request a split plan for the Deposit Wallet with the most pUSD that the plan can
> spend:
>
> ```bash theme={null}
> curl -X POST "https://combos-rfq-collateral-return.polymarket.com/v1/positions/plan" \
>   -H "Content-Type: application/json" \
>   --data '{
>     "wallet": "<deposit_wallet_address>",
>     "operation": "split",
>     "scope": "directional",
>     "max_pusd_input": "25",
>     "event_id": "<event_id>"
>   }'
> ```
>
> `max_pusd_input` is an amount of pUSD with at most six decimal places. Without
> it, the plan can spend all the pUSD in the wallet. `event_id` limits the plan to
> one event. Build it from the first 29 bytes of the `conditionId` of any market
> of the event, followed by three zero bytes. Without `event_id`, the plan covers
> all directional events.
>
> > [accordion] Directional Split Plan
> >
> > ```json theme={null}
> > {
> >   "plan_hash": "<plan_hash>",
> >   "chain_id": 137,
> >   "wallet": "<deposit_wallet_address>",
> >   "scope": "directional_split",
> >   "block_number": "74281963",
> >   "starting_pusd": "30.000000",
> >   "net_pusd_out": "-1.000000",
> >   "final_pusd": "29.000000",
> >   "operations": [
> >     {
> >       "source_merge": {
> >         "transaction_hash": "<merge_transaction_hash>",
> >         "log_index": 12,
> >         "original_amount": "1000000",
> >         "outstanding_amount": "1000000"
> >       },
> >       "kind": "split_directional",
> >       "event_id": "<event_id>",
> >       "low_line": 1,
> >       "high_line": 3,
> >       "amount": "1000000",
> >       "pusd_out": "0",
> >       "pusd_in": "1000000"
> >     }
> >   ],
> >   "operation_count": 1,
> >   "truncated": false,
> >   "estimated_cost": 200000,
> >   "required_pusd_input": "1.000000",
> >   "required_positions": [
> >     {
> >       "position_id": "<bucket_1_yes_position_id>",
> >       "amount": "1000000"
> >     },
> >     {
> >       "position_id": "<bucket_2_yes_position_id>",
> >       "amount": "1000000"
> >     }
> >   ],
> >   "position_summary": {
> >     "consumed": [
> >       {
> >         "position_id": "<bucket_1_yes_position_id>",
> >         "amount": "1000000"
> >       },
> >       {
> >         "position_id": "<bucket_2_yes_position_id>",
> >         "amount": "1000000"
> >       }
> >     ],
> >     "created": [
> >       {
> >         "position_id": "<above_position_id>",
> >         "amount": "1000000"
> >       },
> >       {
> >         "position_id": "<below_position_id>",
> >         "amount": "1000000"
> >       }
> >     ]
> >   },
> >   "candidate_position_ids": [
> >     "<bucket_1_yes_position_id>",
> >     "<bucket_2_yes_position_id>"
> >   ],
> >   "router_calls": [
> >     {
> >       "to": "0x12121212006e4CD160D18e3f00711DA5c3372600",
> >       "data": "<calldata>"
> >     }
> >   ]
> > }
> > ```
>
> `required_pusd_input` is the pUSD that the plan spends, and `net_pusd_out` is
> the same amount as a negative number. The plan first restores the pairs that the
> wallet merged before, from the newest merge to the oldest. An operation that
> restores a merge has `source_merge`, which identifies the merge transaction.
> When `router_calls` is empty, there is nothing to split.
>
> **2. Build the Wallet Calls**
>
> Review the plan and the pUSD that it spends before you sign. Then add one entry
> to the wallet call list for each entry of `router_calls`. Keep the order, copy
> `to` and `data` without changes, and use `0` for each value:
>
> ```json theme={null}
> [
>   {
>     "target": "<router_calls[0].to>",
>     "value": "0",
>     "data": "<router_calls[0].data>"
>   }
> ]
> ```
>
> Use this list as `calls` in the wallet batch.
>
> **3. Submit the Plan**
>
> Sign the Deposit Wallet batch with the owner of the wallet, then send the signed
> envelope with `plan_hash` and the `scope` of the plan:
>
> ```bash theme={null}
> curl -X POST "https://combos-rfq-collateral-return.polymarket.com/v1/positions/plan/submit" \
>   -H "Content-Type: application/json" \
>   -H "RELAYER_API_KEY: $RELAYER_API_KEY" \
>   -H "RELAYER_API_KEY_ADDRESS: $RELAYER_API_KEY_ADDRESS" \
>   --data '{
>     "plan_hash": "<plan_hash>",
>     "scope": "directional_split",
>     "envelope": {
>       "type": "WALLET",
>       "from": "<signer_address>",
>       "to": "0x00000000000Fb5C9ADea0298D729A0CB3823Cc07",
>       "nonce": "<wallet_nonce>",
>       "signature": "<wallet_batch_signature>",
>       "metadata": "Split directional positions",
>       "depositWalletParams": {
>         "depositWallet": "<deposit_wallet_address>",
>         "deadline": "<unix_seconds>",
>         "calls": [
>           {
>             "target": "<router_calls[0].to>",
>             "value": "0",
>             "data": "<router_calls[0].data>"
>           }
>         ]
>       }
>     }
>   }'
> ```
>
> See [Execute Gasless Transactions](https://docs.polymarket.com/trading/wallets-auth.md#execute-gasless-transactions) for nonce creation, wallet-batch signing, and confirmation. Wait for `STATE_CONFIRMED` before using the new balances.
>
> The submission returns HTTP `422` with `code: "approval_required"` when the
> wallet has not approved the Router. It returns HTTP `409` when the balances of
> the wallet changed after you requested the plan. In that case, request a new
> plan and sign that plan.
>
> If `truncated` is `true`, wait for the transaction to confirm. Then request a
> new plan with the budget that remains.

### Split One Pair

To rebuild one pair that you select, split that pair directly. Use the same two
position IDs as in [Merge One Pair](#merge-one-pair).

> [tab] TypeScript
>
> Call `splitPosition()` on a `SecureClient` with the two position IDs and
> the number of pairs.
>
> ```ts theme={null}
> const transaction = await client.splitPosition({
>   abovePositionId,
>   belowPositionId,
>   amount: 1_000_000n,
> });
>
> const outcome = await transaction.wait();
> ```
>
> `amount` is a base-unit `bigint` and is required. `1_000_000n` splits one
> pair and spends 1 pUSD.

> [tab] Python
>
> Call `split_position()` on an `AsyncSecureClient` with the two position IDs
> and the number of pairs. The synchronous `SecureClient` provides the same
> method.
>
> ```python theme={null}
> transaction = await client.split_position(
>     above_position_id=above_position_id,
>     below_position_id=below_position_id,
>     amount=1_000_000,
> )
>
> outcome = await transaction.wait()
> ```
>
> `amount` is a base-unit `int` and is required. `1_000_000` splits one pair
> and spends 1 pUSD.

> [tab] API
>
> Encode the directional split call, then sign and submit it as a Deposit Wallet
> batch through the Relayer. This path does not request a plan.
>
> **1. Build the Position Call**
>
> Read the arguments from the two markets of the pair. Both markets belong to the
> same directional event and have `instrumentKind: "threshold"`.
>
> | Argument | Value |
> | - | - |
> | `eventId` | The first 29 bytes of the `conditionId` of either market |
> | `lowLine` | `instrumentIndex` of the lower-line market |
> | `highLine` | `instrumentIndex` of the higher-line market |
> | `amount` | Number of pairs to split, in six-decimal base units. Each pair spends 1 pUSD |
>
> ABI-encode the Router function with these arguments:
>
> ```solidity theme={null}
> function splitDirectional(
>     bytes29 eventId,
>     uint256 lowLine,
>     uint256 highLine,
>     uint256 amount
> );
> ```
>
> Place the resulting calldata in the wallet call list. The target is the Router:
>
> ```json theme={null}
> [
>   {
>     "target": "0x12121212006e4CD160D18e3f00711DA5c3372600",
>     "value": "0",
>     "data": "<operation_calldata>"
>   }
> ]
> ```
>
> Use this list as `calls` in the wallet batch.
>
> **2. Submit the Batch**
>
> Include the encoded call in a signed Deposit Wallet batch and submit it with the Relayer API key:
>
> ```bash theme={null}
> curl -X POST "https://relayer-v2.polymarket.com/submit" \
>   -H "Content-Type: application/json" \
>   -H "RELAYER_API_KEY: $RELAYER_API_KEY" \
>   -H "RELAYER_API_KEY_ADDRESS: $RELAYER_API_KEY_ADDRESS" \
>   --data '{
>   "type": "WALLET",
>   "from": "<signer_address>",
>   "to": "0x00000000000Fb5C9ADea0298D729A0CB3823Cc07",
>   "nonce": "<wallet_nonce>",
>   "signature": "<wallet_batch_signature>",
>   "metadata": "Split directional pair",
>   "depositWalletParams": {
>     "depositWallet": "<deposit_wallet_address>",
>     "deadline": "<unix_seconds>",
>     "calls": [
>       {
>         "target": "0x12121212006e4CD160D18e3f00711DA5c3372600",
>         "value": "0",
>         "data": "<operation_calldata>"
>       }
>     ]
>   }
> }'
> ```
>
> See [Execute Gasless Transactions](https://docs.polymarket.com/trading/wallets-auth.md#execute-gasless-transactions) for nonce creation, wallet-batch signing, and confirmation. Wait for `STATE_CONFIRMED` before using the new balances.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
