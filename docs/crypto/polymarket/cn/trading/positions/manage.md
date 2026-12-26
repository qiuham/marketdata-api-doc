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
source_url: 'https://docs.polymarket.com/cn/trading/positions/manage'
updated_at: 2026-12-26
---

# 管理持仓

> 拆分抵押品、合并完整持仓，以及赎回已结算持仓。

在订单簿之外管理持仓。你可以将 pUSD 拆分为完整持仓，将完整持仓合并回 pUSD，或在结算后赎回持仓。

| 操作 | 结果 |
| - | - |
| 拆分 | pUSD 变为数量相等的 YES 和 NO 余额 |
| 合并 | 数量相等的 YES 和 NO 余额变为 pUSD |
| 赎回 | 已结算持仓按支付比例返还 pUSD |
| 返还抵押品 | 定向事件中相互关联的持仓在结算前返还 pUSD |

## 持仓路径

持仓系统决定代币账本、调用目标和授权。SDK 工作流会根据市场 condition 选择路径。直接调用者必须根据市场响应选择路径。

| 持仓系统 | ERC-1155 账本 | 持仓调用目标 | 所需授权 |
| - | - | - | - |
| Polymarket V2 | PositionManager | Router | 拆分时授权 pUSD，合并和赎回时授权 PositionManager |
| CTF | Conditional Tokens | 标准或负风险抵押品适配器 | 拆分时授权 pUSD，合并和赎回时授权 Conditional Tokens |

SDK 示例所需的授权设置请参阅[钱包与身份验证](https://docs.polymarket.com/cn/trading/wallets-auth.md#设置交易授权)。

> [tab] TypeScript
>
> 示例使用已经配置的 `SecureClient`。客户端设置请参阅[连接账户](https://docs.polymarket.com/cn/trading/wallets-auth.md#连接你的账户)。

> [tab] Python
>
> 示例使用已经配置的 `AsyncSecureClient`。同步 `SecureClient`
> 提供相同的持仓方法。客户端设置请参阅[连接账户](https://docs.polymarket.com/cn/trading/wallets-auth.md#连接你的账户)。

> [tab] API
>
> 示例构建可以直接提交或放入 Deposit Wallet 调用批次的合约调用。完整签名和提交工作流请参阅[执行免 Gas 交易](https://docs.polymarket.com/cn/trading/wallets-auth.md#执行免-gas-交易)。

## 拆分持仓

拆分 1 pUSD 会创建 1 个 YES 持仓和 1 个 NO 持仓。数量使用六位小数，因此 `1_000_000` 表示 1 pUSD 和每个结果的 1 份持仓。

> [tab] TypeScript
>
> 使用市场 condition ID 调用 `splitPosition()`。客户端会选择正确路径。
>
> ```ts theme={null}
> const transaction = await client.splitPosition({
>   conditionId: "<condition_id>",
>   amount: 1_000_000n,
> });
>
> const outcome = await transaction.wait();
>
> // outcome.transactionHash: TxHash
> // outcome.transactionId: TransactionId | null
> ```

> [tab] Python
>
> 使用市场 condition ID 调用 `split_position()`。客户端会选择正确路径。
>
> ```python theme={null}
> transaction = await client.split_position(
>     condition_id="<condition_id>",
>     amount=1_000_000,
> )
>
> outcome = await transaction.wait()
>
> # outcome.transaction_hash: TransactionHash
> # outcome.transaction_id: str | None
> ```

> [tab] API
>
> 使用 Gamma 市场响应中的 `version` 和 `negRisk` 选择目标，并授权该目标使用要拆分的 pUSD 数量。
>
> | `version` | `negRisk` | 目标 | 地址 |
> | - | - | - | - |
> | `"v1"` | `false` | `CtfCollateralAdapter` | `0xAdA100Db00Ca00073811820692005400218FcE1f` |
> | `"v1"` | `true` | `NegRiskCtfCollateralAdapter` | `0xadA2005600Dec949baf300f4C6120000bDB6eAab` |
> | `"v2"` | 忽略 | Router | `0x12121212006e4CD160D18e3f00711DA5c3372600` |
>
> ```solidity theme={null}
> function approve(address spender, uint256 amount) returns (bool);
> ```
>
> 为选定路径编码对应函数。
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
> Gnosis CTF 路径使用 pUSD 地址 `0xC011a7E12a19f7B1f670d46F03B03f3342E82DFB`、零值 `parentCollectionId` 和 partition `[1, 2]`。Polymarket Protocol V2 使用 Gamma 返回的 31 字节 condition ID。
>
> ```json theme={null}
> {
>   "target": "<selected_target_address>",
>   "value": "0",
>   "data": "<encoded_split_calldata>"
> }
> ```

## 合并持仓

合并数量相等的 YES 和 NO 余额，会返还相同数量的 pUSD。直接调用者不能合并超过较小一边余额的数量。

> [tab] TypeScript
>
> 调用 `mergePositions()`。传入 `"max"` 可合并账户中最大的完整持仓。
>
> ```ts theme={null}
> const transaction = await client.mergePositions({
>   conditionId: "<condition_id>",
>   amount: "max",
> });
>
> const outcome = await transaction.wait();
> ```

> [tab] Python
>
> 调用 `merge_positions()`。传入 `"max"` 可合并账户中最大的完整持仓。
>
> ```python theme={null}
> transaction = await client.merge_positions(
>     condition_id="<condition_id>",
>     amount="max",
> )
>
> outcome = await transaction.wait()
> ```
>
> `merge_multiple_positions()` 会在一个钱包交易中提交多个市场合并。每个市场独立选择路径。不要在同一批次中混合市场和 Combo 请求。
>
> ```python theme={null}
> transaction = await client.merge_multiple_positions(
>     positions=[
>         {"condition_id": "<first_condition_id>", "amount": 1_000_000},
>         {"condition_id": "<second_condition_id>", "amount": "max"},
>     ],
> )
>
> outcome = await transaction.wait()
> ```

> [tab] API
>
> 使用 Gamma 市场响应中的 `version` 和 `negRisk` 选择目标。
>
> | `version` | `negRisk` | 目标 | 地址 |
> | - | - | - | - |
> | `"v1"` | `false` | `CtfCollateralAdapter` | `0xAdA100Db00Ca00073811820692005400218FcE1f` |
> | `"v1"` | `true` | `NegRiskCtfCollateralAdapter` | `0xadA2005600Dec949baf300f4C6120000bDB6eAab` |
> | `"v2"` | 忽略 | Router | `0x12121212006e4CD160D18e3f00711DA5c3372600` |
>
> 对于 CTF，在 Conditional Tokens 上通过 `setApprovalForAll()` 授权选定适配器。对于 Polymarket Protocol V2，在 PositionManager 上通过 `setApprovalForAll()` 授权 Router。
>
> | 合约 | 地址 |
> | - | - |
> | Conditional Tokens | `0x4D97DCd97eC945f40cF65F87097ACe5EA0476045` |
> | PositionManager | `0x006F54F7f9A22e0000CC2AB60031000000ae9fEF` |
>
> ```solidity theme={null}
> function setApprovalForAll(address operator, bool approved);
> ```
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
> Gnosis CTF 路径使用零值 `parentCollectionId` 和 partition `[1, 2]`。对于两条路径，`amount` 都表示每个待合并结果持仓的基础单位数量。
>
> ```json theme={null}
> {
>   "target": "<selected_target_address>",
>   "value": "0",
>   "data": "<encoded_merge_calldata>"
> }
> ```

## 赎回已结算持仓

赎回会销毁已结算持仓，并按支付比例返还 pUSD。赎回没有截止日期。

> [tab] TypeScript
>
> 使用 condition ID 或市场 ID 调用 `redeemPositions()`。对于 Gnosis CTF 持仓，客户端会赎回两个结果余额。对于 Polymarket Protocol V2 持仓，客户端会为每个非零结果余额提交一次 Router 调用。
>
> ```ts theme={null}
> const transaction = await client.redeemPositions({
>   conditionId: "<condition_id>",
> });
>
> const outcome = await transaction.wait();
> ```

> [tab] Python
>
> 使用 condition ID 或市场 ID 调用 `redeem_positions()`。客户端会赎回该市场的所有非零余额。
>
> ```python theme={null}
> transaction = await client.redeem_positions(
>     condition_id="<condition_id>",
> )
>
> outcome = await transaction.wait()
> ```

> [tab] API
>
> 使用 Gamma 市场响应中的 `version` 和 `negRisk` 选择目标。
>
> | `version` | `negRisk` | 目标 | 地址 |
> | - | - | - | - |
> | `"v1"` | `false` | `CtfCollateralAdapter` | `0xAdA100Db00Ca00073811820692005400218FcE1f` |
> | `"v1"` | `true` | `NegRiskCtfCollateralAdapter` | `0xadA2005600Dec949baf300f4C6120000bDB6eAab` |
> | `"v2"` | 忽略 | Router | `0x12121212006e4CD160D18e3f00711DA5c3372600` |
>
> Gnosis CTF 路径使用选定的抵押品适配器并赎回两个 index set。Polymarket Protocol V2 路径使用 Router，并要求为每个要赎回的结果余额分别调用。赎回前，请授权合并工作流中说明的同一 ERC-1155 operator。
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
> Gnosis CTF 调用使用零值 `parentCollectionId` 和 index set `[1, 2]`。Polymarket Protocol V2 使用结果索引 `0` 表示 YES，`1` 表示 NO。`amount` 必须明确指定，且不能超过对应的 PositionManager 余额。
>
> ```json theme={null}
> {
>   "target": "<selected_target_address>",
>   "value": "0",
>   "data": "<encoded_redeem_calldata>"
> }
> ```

## 自动赎回

AutoRedeemer 可以代表已授权账户赎回已结算持仓。operator 提交赎回，用户只需授予 ERC-1155 授权。

| 持仓系统 | 授权代币 | Operator |
| - | - | - |
| Polymarket V2 | PositionManager | AutoRedeemer |
| CTF | Conditional Tokens | AutoRedeemer |

AutoRedeemer 支持标准 CTF 持仓、负风险 CTF 持仓，以及来自所有已注册模块的 PositionManager 持仓。标准交易授权设置包含这两项授权。

| 合约 | 地址 |
| - | - |
| AutoRedeemer | `0xa1200000d0002264C9a1698e001292D00E1b00af` |
| Conditional Tokens | `0x4D97DCd97eC945f40cF65F87097ACe5EA0476045` |
| PositionManager | `0x006F54F7f9A22e0000CC2AB60031000000ae9fEF` |

## 迁移已注册 CTF 持仓

迁移是可选操作。它会将符合条件的 Gnosis CTF 持仓移动到等价的 PositionManager 持仓。正常交易、拆分、合并或赎回不需要迁移。

> [!WARNING]
>
> 只能迁移 Polymarket 已注册的 condition 或事件。未注册的迁移调用会回滚。

该路径使用直接合约调用。先在 Conditional Tokens 上通过 `setApprovalForAll()` 授权目标模块，再使用已排序的旧 condition ID 调用该模块。

| 旧持仓类型 | 目标模块 | 地址 |
| - | - | - |
| Binary CTF | BinaryModule | `0x1000008dD9001B968442c1000017eaE6E0dA00Ba` |
| 负风险 CTF | NegRiskModule | `0x200000900045e3B6259600682756002200028933` |

```solidity theme={null}
function migratePositions(
    bytes32[] legacyConditionIds,
    uint256[] outcomeIndices,
    uint256[] amounts
);
```

三个数组的长度必须相同。每个结果索引使用 `0` 表示 YES，`1` 表示 NO。按旧 condition ID 升序排列条目。模块会转移已授权的 CTF 余额，并在 PositionManager 中铸造相同数量。

## 返还抵押品

返还抵押品可以在[定向事件](https://docs.polymarket.com/cn/concepts/directional-markets.md)结算前，从相互关联的持仓中取回 pUSD。每合并一对持仓会返还 1 pUSD，并为两条线之间的每个桶留下一个 YES 代币。

```text theme={null}
100 YES on line 1 + 100 NO on line 3 → 100 pUSD + 100 YES in each bucket between line 1 and line 3
```

返还抵押品之前，请确保：

1. 钱包是 Deposit Wallet、Safe Wallet 或 Proxy Wallet。抵押品返还不支持 EOA 账户。
2. 钱包已完成[交易授权](https://docs.polymarket.com/cn/trading/wallets-auth.md#设置交易授权)。

请求计划、检查计划，然后执行计划。

> [tab] TypeScript
>
> 在 `SecureClient` 上调用 `planCollateralReturn()` 并传入 `scope: "directional"`，然后将计划传给 `executePlan()`。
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
> `netPusdOut` 是钱包收到的 pUSD。没有调用的计划没有可返还的内容。如果在你请求计划之后钱包余额发生了变化，提交会失败。请重新请求计划并执行新的计划。
>
> > [accordion] 输出：DirectionalCollateralReturnPlanResponse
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
> 在 `AsyncSecureClient` 上调用 `plan_collateral_return()` 并传入 `scope="directional"`，然后将计划传给 `execute_plan()`。同步 `SecureClient` 提供相同的方法。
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
> `net_pusd_out` 是钱包收到的 pUSD。没有调用的计划没有可返还的内容。如果在你请求计划之后钱包余额发生了变化，提交会失败。请重新请求计划并执行新的计划。
>
> > [accordion] 输出：DirectionalCollateralReturnPlanResponse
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
> > 以下步骤展示 Deposit Wallet 路径。Safe Wallet 或 Proxy Wallet 流程请使用 SDK。
>
> 请求计划，将计划返回的每个调用作为一个 Deposit Wallet 批次签名，然后将签名后的批次与计划一起提交。
>
> **1. 请求计划**
>
> 为持有这些持仓的 Deposit Wallet 请求抵押品返还计划：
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
> 计划按必须执行的顺序列出持仓变化，并为每个变化提供一个 Router 调用。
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
> `net_pusd_out` 是钱包收到的 pUSD。`operations`、`required_positions` 和 `position_summary` 中的数量使用六位小数的基础单位，因此 `1000000` 表示一份。`router_calls` 为空时，没有可返还的抵押品。
>
> **2. 构建钱包调用**
>
> 签名之前，请检查计划并应用你自己的限制。然后为 `router_calls` 的每一项在钱包调用列表中添加一项。保持顺序，原样复制 `to` 和 `data`，并将每个 value 设为 `0`：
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
> 将此列表用作钱包批次中的 `calls`。
>
> **3. 提交计划**
>
> 签署 Deposit Wallet 批次，然后将签名后的 envelope 与 `plan_hash` 以及计划的 `scope` 一起发送：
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
> Nonce 创建、钱包批次签名和确认请参阅[执行免 Gas 交易](https://docs.polymarket.com/cn/trading/wallets-auth.md#执行免-gas-交易)。请等待 `STATE_CONFIRMED` 后再使用新的余额。
>
> 如果在你请求计划之后钱包余额发生变化，提交会返回 HTTP `409`。请请求新的计划并签署该计划。

要从 Combo 持仓返还抵押品，请参阅[抵押品返还](https://docs.polymarket.com/trading/combos/collateral-return.md)。

### 处理被截断的计划

一笔交易可容纳的合并数量有限。计划被截断时，表示仍有合并尚未完成。请等待每个计划确认后，再请求下一个计划。

> [tab] TypeScript
>
> 当 `plan.truncated` 为 `true` 时，重复该流程。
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
> 当 `plan.truncated` 为 `True` 时，重复该流程。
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
> 提交的交易确认后，读取生成该交易的计划中的 `truncated`。当它为 `true` 时，请求新的计划、签署其调用、提交，并再次等待确认。直到已确认的计划为 `truncated: false` 时停止。

### 合并一对持仓

要从你选定的一对持仓返还抵押品，请直接合并这一对持仓。

> [tab] TypeScript
>
> 在 `SecureClient` 上调用 `mergePositions()`，并传入两个 Position ID。`abovePositionId` 取自较低线市场的 `outcomes.yes.positionId`，`belowPositionId` 取自较高线市场的 `outcomes.no.positionId`。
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
> 不传 `amount` 时，客户端会合并两个余额中较小的一方。传入以基础单位计的 `bigint` 可合并指定数量的持仓对。

> [tab] Python
>
> 在 `AsyncSecureClient` 上调用 `merge_positions()`，并传入两个 Position ID。同步 `SecureClient` 提供相同的方法。`above_position_id` 取自较低线市场的 `outcomes.yes.position_id`，`below_position_id` 取自较高线市场的 `outcomes.no.position_id`。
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
> 不传 `amount` 时，客户端会合并两个余额中较小的一方。传入以基础单位计的 `int` 可合并指定数量的持仓对。

> [tab] API
>
> 编码定向合并调用，然后将其作为 Deposit Wallet 批次签名并通过 Relayer 提交。此路径不请求计划。
>
> **1. 构建持仓调用**
>
> 从这一对持仓的两个市场读取参数。两个市场属于同一个定向事件，并且 `instrumentKind` 为 `"threshold"`。
>
> | 参数 | 值 |
> | - | - |
> | `eventId` | 任一市场 `conditionId` 的前 29 个字节 |
> | `lowLine` | 较低线市场的 `instrumentIndex` |
> | `highLine` | 较高线市场的 `instrumentIndex` |
> | `amount` | 要合并的对数，使用六位小数的基础单位 |
>
> 使用这些参数对 Router 函数进行 ABI 编码：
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
> 将生成的 calldata 放入钱包调用列表。目标是 Router：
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
> 将此列表用作钱包批次中的 `calls`。
>
> **2. 提交批次**
>
> 将编码后的调用放入已签名的 Deposit Wallet 批次，并使用 Relayer API key 提交：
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
> Nonce 创建、钱包批次签名和确认请参阅[执行免 Gas 交易](https://docs.polymarket.com/cn/trading/wallets-auth.md#执行免-gas-交易)。请等待 `STATE_CONFIRMED` 后再使用新的余额。

## 重建阈值持仓

拆分是抵押品返还的反向操作。它会支出 pUSD 和桶代币，并把阈值持仓对还给你：较低线上的 YES 和较高线上的 NO。

```text theme={null}
100 pUSD + 100 YES in each bucket between line 1 and line 3 → 100 YES on line 1 + 100 NO on line 3
```

拆分之前，请确保：

1. 钱包持有足够的 pUSD，并且在两条线之间的每个桶都持有 YES 代币。
2. 由钱包的所有者签署拆分。[Session Key](https://docs.polymarket.com/trading/session-keys.md) 无法支出 pUSD。
3. 钱包已完成[交易授权](https://docs.polymarket.com/cn/trading/wallets-auth.md#设置交易授权)。

### 按预算规划拆分

计划会找出钱包可以执行的拆分，并将支出的 pUSD 控制在你的预算之内。该计划支持 Deposit Wallet、Safe Wallet 和 Proxy Wallet 账户。

> [tab] TypeScript
>
> 在 `SecureClient` 上调用 `planDirectionalSplit()`，并传入计划最多可以支出的 pUSD。从事件的任意市场读取 `conditionId`，可将计划限定在该事件内。然后使用 `executePlan()` 执行计划。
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
> `maxSpend` 是 pUSD 金额，最多六位小数。`plan.requiredPusdInput` 是计划支出的 pUSD。不传 `conditionId` 时，计划涵盖所有定向事件。
>
> 如果 `plan.truncated` 为 `true`，请等待交易确认，然后用剩余预算请求新的计划。

> [tab] Python
>
> 在 `AsyncSecureClient` 上调用 `plan_directional_split()`，并传入计划最多可以支出的 pUSD。同步 `SecureClient` 提供相同的方法。从事件的任意市场读取 `condition_id`，可将计划限定在该事件内。然后使用 `execute_plan()` 执行计划。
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
> `max_spend` 是 pUSD 金额，最多六位小数。`plan.required_pusd_input` 是计划支出的 pUSD。不传 `condition_id` 时，计划涵盖所有定向事件。
>
> 如果 `plan.truncated` 为 `True`，请等待交易确认，然后用剩余预算请求新的计划。

> [tab] API
>
> > [!NOTE]
> >
> > 以下步骤展示 Deposit Wallet 路径。Safe Wallet 或 Proxy Wallet 流程请使用 SDK。
>
> 请求拆分计划，将计划返回的每个调用作为一个 Deposit Wallet 批次签名，然后将签名后的批次与计划一起提交。
>
> **1. 请求计划**
>
> 为 Deposit Wallet 请求拆分计划，并传入计划最多可以支出的 pUSD：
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
> `max_pusd_input` 是 pUSD 数量，最多六位小数。不传时，计划可以支出钱包中的全部 pUSD。`event_id` 将计划限定在一个事件内。取该事件任意市场 `conditionId` 的前 29 个字节，并在其后补三个零字节。不传 `event_id` 时，计划覆盖所有定向事件。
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
> `required_pusd_input` 是计划支出的 pUSD，`net_pusd_out` 是同一数量的负数。计划会先恢复钱包之前合并过的持仓对，从最新的合并到最早的合并。恢复某次合并的操作带有 `source_merge`，用于标识那笔合并交易。`router_calls` 为空时，没有可拆分的持仓。
>
> **2. 构建钱包调用**
>
> 签名之前，请检查计划及其支出的 pUSD。然后为 `router_calls` 的每一项在钱包调用列表中添加一项。保持顺序，原样复制 `to` 和 `data`，并将每个 value 设为 `0`：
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
> 将此列表用作钱包批次中的 `calls`。
>
> **3. 提交计划**
>
> 由钱包的所有者签署 Deposit Wallet 批次，然后将签名后的 envelope 与 `plan_hash` 以及计划的 `scope` 一起发送：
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
> Nonce 创建、钱包批次签名和确认请参阅[执行免 Gas 交易](https://docs.polymarket.com/cn/trading/wallets-auth.md#执行免-gas-交易)。请等待 `STATE_CONFIRMED` 后再使用新的余额。
>
> 钱包尚未授权 Router 时，提交会返回 HTTP `422` 和 `code: "approval_required"`。如果在你请求计划之后钱包余额发生变化，提交会返回 HTTP `409`。此时请请求新的计划并签署该计划。
>
> 如果 `truncated` 为 `true`，请等待交易确认。然后使用剩余的预算请求新的计划。

### 拆分一对持仓

要重建你选定的一对持仓，请直接拆分这一对持仓。使用与[合并一对持仓](#合并一对持仓)相同的两个 Position ID。

> [tab] TypeScript
>
> 在 `SecureClient` 上调用 `splitPosition()`，并传入两个 Position ID 和持仓对的数量。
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
> `amount` 是以基础单位计的 `bigint`，为必填项。`1_000_000n` 会拆分一对持仓并支出 1 pUSD。

> [tab] Python
>
> 在 `AsyncSecureClient` 上调用 `split_position()`，并传入两个 Position ID 和持仓对的数量。同步 `SecureClient` 提供相同的方法。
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
> `amount` 是以基础单位计的 `int`，为必填项。`1_000_000` 会拆分一对持仓并支出 1 pUSD。

> [tab] API
>
> 编码定向拆分调用，然后将其作为 Deposit Wallet 批次签名并通过 Relayer 提交。此路径不请求计划。
>
> **1. 构建持仓调用**
>
> 从这一对持仓的两个市场读取参数。两个市场属于同一个定向事件，并且 `instrumentKind` 为 `"threshold"`。
>
> | 参数 | 值 |
> | - | - |
> | `eventId` | 任一市场 `conditionId` 的前 29 个字节 |
> | `lowLine` | 较低线市场的 `instrumentIndex` |
> | `highLine` | 较高线市场的 `instrumentIndex` |
> | `amount` | 要拆分的对数，使用六位小数的基础单位。每对支出 1 pUSD |
>
> 使用这些参数对 Router 函数进行 ABI 编码：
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
> 将生成的 calldata 放入钱包调用列表。目标是 Router：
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
> 将此列表用作钱包批次中的 `calls`。
>
> **2. 提交批次**
>
> 将编码后的调用放入已签名的 Deposit Wallet 批次，并使用 Relayer API key 提交：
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
> Nonce 创建、钱包批次签名和确认请参阅[执行免 Gas 交易](https://docs.polymarket.com/cn/trading/wallets-auth.md#执行免-gas-交易)。请等待 `STATE_CONFIRMED` 后再使用新的余额。

## 后续步骤

> [card] [持仓运作方式](https://docs.polymarket.com/cn/trading/positions/how-positions-work.md)
>
> 比较两种持仓账本和标识符。

> [card] [组合持仓](https://docs.polymarket.com/cn/trading/positions/combinatorial.md)
>
> 了解 Combo 持仓如何使用 CombinatorialModule。


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
