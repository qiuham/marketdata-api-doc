---
exchange: bitget
source_url: https://www.bitget.com/docs/catalog/custody
api_type: REST
updated_at: 2026-12-11 19:04:47.787923
---

# Custody

Custody APIs: query custody channel binding, delegated deposit/withdrawal records, settlements and mapped/collateral assets, and create custody sub-accounts and their API Keys.

版本: 1.0.0

## 服务地址

- `https://api.bitget.com`

## 接口列表

- `GET /api/v3/custody/binding-info` — Get Custody Binding Info
- `GET /api/v3/custody/delegated-records` — Get Delegated Deposit/Withdrawal Records
- `GET /api/v3/custody/settlement-records` — Get Settlement Records
- `GET /api/v3/custody/assets` — Get Mapped and Collateral Assets
- `POST /api/v3/user/create-custody-sub` — Create Custody Sub-account
- `POST /api/v3/user/create-custody-sub-api` — Create Custody Sub-account API Key

## Get Custody Binding Info

`GET /api/v3/custody/binding-info`

Rate limit: 10/sec/UID

Query the binding details of custody channels.

- Main account configuration: returns the binding status and binding time of the currently bound channel
- Sub-account configuration: returns, per channel, the binding status, binding time and member list of the custody sub-account group
- When called with the API Key of a custody management sub-account, only the information of its own channel is returned
- Returns the channels that have been configured and not unbound (including unbound-yet channels)

Unified account management read permissions are required

- Caller accounts:
  - Main account: can query all configured channels
  - Custody management sub-account: can only query the channel of its own sub-account group
  - Other sub-accounts in the custody group, non-custody sub-accounts, and main accounts without custody identity: an error is returned
- Data update: real-time

Operation ID: `custodyGetBindingInfo`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| custodyChannel | query | string | 是 | Custody channel<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`fireblocks` Fireblocks<br><br>`osl` OSL |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.configType | string |  | Custody configuration type<br><br>`master` Main account configuration<br><br>`sub` Sub-account configuration |
| data.channelList | object[] |  | Channel list |
| data.channelList[].custodyChannel | string |  | Custody channel<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`fireblocks` Fireblocks<br><br>`osl` OSL |
| data.channelList[].bindStatus | string |  | Binding status<br><br>`unbound` Not bound<br><br>`bound` Bound |
| data.channelList[].subAccountList | object[] |  | Member list of the custody sub-account group. Returned only for sub-account configuration |
| data.channelList[].subAccountList[].subUid | string |  | Sub-account UID |
| data.channelList[].subAccountList[].accountType | string |  | Account type<br><br>`normal` Regular sub-account<br><br>`virtual` Virtual sub-account<br><br>`custodian` Custodial trading sub-account |
| data.channelList[].subAccountList[].isCustodyManaged | string |  | Whether it is the management sub-account<br><br>`yes` / `no`<br><br>The management sub-account is also included in the list |
| data.channelList[].bindTime | string |  | Binding time, Unix millisecond timestamp<br><br>The time of the current successful binding; if bound multiple times, the latest binding time is returned |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1761980000000.0,
  "data": {
    "configType": "sub",
    "channelList": [
      {
        "custodyChannel": "copper",
        "bindStatus": "bound",
        "subAccountList": [
          {
            "subUid": "19845521",
            "accountType": "virtual",
            "isCustodyManaged": "yes"
          },
          {
            "subUid": "19845530",
            "accountType": "virtual",
            "isCustodyManaged": "no"
          }
        ],
        "bindTime": "1736908200000"
      },
      {
        "custodyChannel": "oasis",
        "bindStatus": "unbound",
        "subAccountList": [],
        "bindTime": ""
      }
    ]
  }
}
```

## Get Delegated Deposit/Withdrawal Records

`GET /api/v3/custody/delegated-records`

Rate limit: 10/sec/UID

Query the delegated deposit and delegated withdrawal records initiated by the custody platform. Only successfully processed records are returned.

- `startTime` and `endTime` must be set together or both omitted; if both are omitted, the last 30 days are returned by default
- Data within the last 6 months can be queried; the span of a single query is up to 90 days
- Returned in descending order of completion time

Unified account management read permissions are required

- Caller accounts:
  - Main account: can query all configured channels
  - Custody management sub-account: can only query the channel of its own sub-account group
  - Sub-accounts in the custody group and other sub-accounts: no data
- Accounts without custody identity get no data

Operation ID: `custodyGetDelegatedRecords`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| custodyChannel | query | string | 是 | Custody channel<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`fireblocks` Fireblocks<br><br>`osl` OSL |
| type | query | string |  | Type. If not passed, all types are returned<br><br>`in` Delegated deposit<br><br>`out` Delegated withdrawal |
| coin | query | string |  | Coin, e.g. `USDT` |
| startTime | query | string |  | Start time, Unix millisecond timestamp<br><br>`startTime` and `endTime` must be passed together or both omitted; if both are omitted, the last 30 days are queried by default<br><br>Data within the last 6 months can be queried, and the span of a single query cannot exceed 90 days |
| endTime | query | string |  | End time, Unix millisecond timestamp. Same rules as `startTime` |
| limit | query | string |  | Items per page<br><br>The default value is 100, and the maximum value is 100 |
| cursor | query | string |  | Cursor ID<br><br>Used for pagination. Do not pass it for the first query; for subsequent queries, pass the `cursor` returned by the previous query |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.list | object[] |  | Record list |
| data.list[].custodyChannel | string |  | Custody channel<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`fireblocks` Fireblocks<br><br>`osl` OSL |
| data.list[].uid | string |  | Corresponding account UID<br><br>Main account configuration: main account UID<br><br>Sub-account configuration: management sub-account UID |
| data.list[].type | string |  | Type<br><br>`in` Delegated deposit<br><br>`out` Delegated withdrawal |
| data.list[].coin | string |  | Coin |
| data.list[].amount | string |  | Amount |
| data.list[].ts | string |  | Completion time, Unix millisecond timestamp |
| data.hasNext | boolean |  | Whether there is more data on the next page |
| data.cursor | string |  | Cursor ID |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1761980000000.0,
  "data": {
    "list": [
      {
        "custodyChannel": "copper",
        "uid": "19845521",
        "type": "in",
        "coin": "USDT",
        "amount": "200000",
        "ts": "1761959553000"
      }
    ],
    "hasNext": false,
    "cursor": "1029384"
  }
}
```

## Get Settlement Records

`GET /api/v3/custody/settlement-records`

Rate limit: 10/sec/UID

Query settlement records. The settlement list and details are returned together, each settlement carrying its per-coin details. Only successfully settled records are returned.

- Settlement scope: main account configuration is settled at the main account level; sub-account configuration is settled at the sub-account group level, so a main account may have settlements under multiple channels
- `startTime` and `endTime` filter by settlement time and must be set together or both omitted; if both are omitted, the last 30 days are returned by default
- Data within the last 6 months can be queried; the span of a single query is up to 90 days. Returned in descending order of settlement time

Unified account management read permissions are required

- Caller accounts:
  - Main account: can query all configured channels
  - Custody management sub-account: can only query the channel of its own sub-account group
  - Sub-accounts in the custody group and other sub-accounts: not allowed to call
- Accounts without custody identity get an error
- Data update: real-time

Operation ID: `custodyGetSettlementRecords`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| custodyChannel | query | string | 是 | Custody channel<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`fireblocks` Fireblocks<br><br>`osl` OSL |
| startTime | query | string |  | Start time, Unix millisecond timestamp<br><br>`startTime` and `endTime` must be passed together or both omitted; if both are omitted, the last 30 days are queried by default<br><br>Data within the last 6 months can be queried, and the span of a single query cannot exceed 90 days |
| endTime | query | string |  | End time, Unix millisecond timestamp. Same rules as `startTime` |
| limit | query | string |  | Items per page<br><br>The default value is 20, and the maximum value is 20 |
| cursor | query | string |  | Cursor ID<br><br>Used for pagination. Do not pass it for the first query; for subsequent queries, pass the `cursor` returned by the previous query |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.list | object[] |  | Settlement list |
| data.list[].settlementId | string |  | Settlement ID |
| data.list[].custodyChannel | string |  | Custody channel<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`fireblocks` Fireblocks<br><br>`osl` OSL |
| data.list[].assetList | object[] |  | Per-coin details |
| data.list[].assetList[].coin | string |  | Settlement coin |
| data.list[].assetList[].amount | string |  | Settlement amount (absolute value) |
| data.list[].assetList[].direction | string |  | Settlement direction<br><br>`exchange_to_custody` Exchange settles to the custodian (user profit)<br><br>`custody_to_exchange` Custodian settles to the exchange (user loss) |
| data.list[].assetList[].exchangeBalance | string |  | Exchange assets<br><br>Balance of this coin within the mapped account scope at settlement time |
| data.list[].assetList[].custodyBalance | string |  | Custodian assets<br><br>Balance of this coin locked by the custodian at settlement time |
| data.list[].periodStartTime | string |  | Settlement period start time, Unix millisecond timestamp |
| data.list[].periodEndTime | string |  | Settlement period end time, Unix millisecond timestamp |
| data.list[].ts | string |  | Settlement time, Unix millisecond timestamp |
| data.hasNext | boolean |  | Whether there is more data on the next page |
| data.cursor | string |  | Cursor ID |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1761980000000.0,
  "data": {
    "list": [
      {
        "settlementId": "STL20261027001",
        "custodyChannel": "copper",
        "assetList": [
          {
            "coin": "USDT",
            "amount": "500",
            "direction": "custody_to_exchange",
            "exchangeBalance": "99500",
            "custodyBalance": "100000"
          },
          {
            "coin": "BTC",
            "amount": "0.005",
            "direction": "exchange_to_custody",
            "exchangeBalance": "0.02",
            "custodyBalance": "0.02"
          }
        ],
        "periodStartTime": "1761444000000",
        "periodEndTime": "1761530400000",
        "ts": "1761530483000"
      }
    ],
    "hasNext": false,
    "cursor": "88213"
  }
}
```

## Get Mapped and Collateral Assets

`GET /api/v3/custody/assets`

Rate limit: 10/sec/UID

Query, per channel, the total mapped assets and total collateral assets (in USDT), per-coin details, and the data update time.

- Unbound channel: amount fields return `null`, and the coin detail list is empty
- Coins whose mapped amount or collateral amount is non-zero are returned

Unified account management read permissions are required

- Caller accounts:
  - Main account: can query all configured channels
  - Custody management sub-account: can only query the channel of its own sub-account group
  - Sub-accounts in the custody group and other sub-accounts: not allowed to call
- Accounts without custody identity get an error
- Data: the latest snapshot is returned; snapshots are taken hourly

Operation ID: `custodyGetAssets`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| custodyChannel | query | string | 是 | Custody channel<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`fireblocks` Fireblocks<br><br>`osl` OSL |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.list | object[] |  | Channel list |
| data.list[].custodyChannel | string |  | Custody channel<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`fireblocks` Fireblocks<br><br>`osl` OSL |
| data.list[].mappedTotalUsdt | string |  | Total mapped assets, in USDT; `null` if not bound |
| data.list[].collateralTotalUsdt | string |  | Total collateral assets, in USDT; `null` if not bound |
| data.list[].assetList | object[] |  | Per-coin details |
| data.list[].assetList[].coin | string |  | Coin |
| data.list[].assetList[].mappedAmount | string |  | Mapped amount |
| data.list[].assetList[].collateralAmount | string |  | Collateral amount |
| data.list[].assetList[].usdtValue | string |  | Mapped amount converted to USDT |
| data.list[].updateTime | string |  | Data update time (snapshot time), Unix millisecond timestamp; `null` if not bound |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1761980000000.0,
  "data": {
    "list": [
      {
        "custodyChannel": "copper",
        "mappedTotalUsdt": "101500",
        "collateralTotalUsdt": "101500",
        "assetList": [
          {
            "coin": "USDT",
            "mappedAmount": "100000",
            "collateralAmount": "100000",
            "usdtValue": "100000"
          },
          {
            "coin": "BTC",
            "mappedAmount": "0.02",
            "collateralAmount": "0.02",
            "usdtValue": "1500"
          }
        ],
        "updateTime": "1761976800000"
      },
      {
        "custodyChannel": "oasis",
        "mappedTotalUsdt": null,
        "collateralTotalUsdt": null,
        "assetList": [],
        "updateTime": null
      }
    ]
  }
}
```

## Create Custody Sub-account

`POST /api/v3/user/create-custody-sub`

Rate limit: 1/sec/UID

The main account creates a **virtual sub-account** in the custody sub-account group of the specified channel. Creating management sub-accounts, regular sub-accounts or custodial trading sub-accounts is not supported.

- The account mode is fixed to unified account; the `accountMode` parameter is not available
- After creation, the sub-account is tagged as a custody sub-account of the corresponding channel, and its permissions follow the rules for in-group sub-accounts of that channel (e.g. Copper/Oasis/SINOHOPE sub-accounts cannot deposit, withdraw or use Earn)
- Fireblocks only supports main account configuration and does not apply to this API

Unified account management read and write permissions are required

Only the main account can call this API

Restrictions:

- The main account's custody configuration type must be sub-account configuration
- `custodyChannel` must be a channel configured for this main account
- A custody management sub-account must already exist for this channel, **and the management sub-account must be bound to the custody platform**
- The number of sub-accounts shares the main account's sub-account limit with regular and virtual sub-accounts

Operation ID: `custodyCreateCustodySub`

### 请求体（application/json）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| custodyChannel | string | 是 | Custody channel<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`osl` OSL |
| username | string | 是 | Username used to generate the virtual email address. Lowercase letters only, no more than 20 characters |
| note | string |  | Note, no more than 50 characters |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.subUid | string |  | Sub-account UID |
| data.username | string |  | Virtual email address |
| data.custodyChannel | string |  | Custody channel<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`osl` OSL |
| data.status | string |  | Account status<br><br>`normal` Normal |
| data.note | string |  | Note |
| data.createdTime | string |  | Creation time, Unix millisecond timestamp |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1761980000000.0,
  "data": {
    "subUid": "19845530",
    "username": "abc****@virtual-bitget.com",
    "custodyChannel": "copper",
    "status": "normal",
    "note": "trading-01",
    "createdTime": "1761980000123"
  }
}
```

## Create Custody Sub-account API Key

`POST /api/v3/user/create-custody-sub-api`

Rate limit: 1/sec/UID

The main account creates an API Key for a virtual sub-account in the custody sub-account group of the specified channel, used by the sub-account to call unified account APIs.

- Permission values are still `uta_mgt` / `uta_trade`, and the signature method is the same as existing sub-account API Keys
- Apart from the restrictions below, the behavior is the same as the existing Create Sub-account API Key API. Fireblocks only supports main account configuration and does not apply to this API

Unified account management read and write permissions are required

Only the main account can call this API

Restrictions:

- Only supports creating API Keys for **virtual sub-accounts** in the custody sub-account group; creating for the custody management sub-account is not supported (the fund management API Key of the management sub-account is still created on the Web; calling returns an error)
- The channel must be configured for this main account, a custody management sub-account must already exist for this channel and be bound to the custody platform
- The maximum number of valid API Keys per sub-account is the same as the existing Create Sub-account API Key API

<div style="background:#fffbeb;border-left:4px solid #f59e0b;padding:10px 14px;margin:12px 0;border-radius:4px;"><b>Note:</b> <code>secretKey</code> is returned only once upon successful creation and is not stored by the system. Keep it safe; if lost, the key can only be revoked and recreated.</div>

Operation ID: `custodyCreateCustodySubApi`

### 请求体（application/json）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| subUid | string | 是 | UID of the virtual sub-account in the custody sub-account group |
| permissions | string[] | 是 | Permissions<br><br>`uta_mgt` Unified account management<br><br>`uta_trade` Unified account trading<br><br>Multiple permissions are separated by commas |
| permissionType | string | 是 | Permission type<br><br>`read_only` Read-only<br><br>`read_write` Read/Write |
| passphrase | string | 是 | Passphrase<br><br>Same rules as the existing Create Sub-account API Key API |
| note | string |  | Note, no more than 50 characters |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.subUid | string |  | Sub-account UID |
| data.custodyChannel | string |  | Custody channel<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`osl` OSL |
| data.apiKey | string |  | API Key |
| data.secretKey | string |  | Secret key<br><br>Returned only once upon creation |
| data.passphrase | string |  | Passphrase |
| data.permissions | string[] |  | Permission list |
| data.permissionType | string |  | Permission type<br><br>`read_only` Read-only<br><br>`read_write` Read/Write |
| data.createdTime | string |  | Creation time, Unix millisecond timestamp |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1761980000000.0,
  "data": {
    "subUid": "19845530",
    "custodyChannel": "copper",
    "apiKey": "***********************************",
    "secretKey": "*****************************************",
    "passphrase": "***************",
    "permissions": [
      "uta_trade"
    ],
    "permissionType": "read_write",
    "createdTime": "1761980000123"
  }
}
```


---

资金托管接口合集：查询托管渠道绑定、委托出入金流水、结算单与映射/抵押品资金，创建资金托管子账户及其 API Key。

版本: 1.0.0

## 服务地址

- `https://api.bitget.com`

## 接口列表

- `GET /api/v3/custody/binding-info` — 获取托管渠道绑定详情
- `GET /api/v3/custody/delegated-records` — 获取委托出入金流水
- `GET /api/v3/custody/settlement-records` — 获取结算单信息
- `GET /api/v3/custody/assets` — 获取映射资金和抵押品资金
- `POST /api/v3/user/create-custody-sub` — 创建资金托管子账户
- `POST /api/v3/user/create-custody-sub-api` — 创建资金托管子账户API Key

## 获取托管渠道绑定详情

`GET /api/v3/custody/binding-info`

限频规则: 10次/秒/UID

查询资金托管渠道的绑定详情。

- 母账户配置：返回当前绑定渠道的绑定情况与绑定时间
- 子账户配置：按渠道返回绑定情况、绑定时间及资金托管子账户组成员列表
- 使用管理子账户 API Key 调用时，仅返回本渠道信息
- 返回已配置且未解绑的渠道（含未绑定渠道）

需要统一账户管理读取权限

- 调用账户：
  - 母账户：可查询全部已配置渠道
  - 资金托管管理子账户：仅可查询本子账户组对应渠道
  - 资金托管组内其他子账户、非资金托管子账户、非资金托管身份的母账户：报错
- 数据更新：实时

Operation ID: `custodyGetBindingInfo`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| custodyChannel | query | string | 是 | 资金托管渠道<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`fireblocks` Fireblocks<br><br>`osl` OSL |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.configType | string |  | 资金托管配置类型<br><br>`master` 母账户配置<br><br>`sub` 子账户配置 |
| data.channelList | object[] |  | 渠道列表 |
| data.channelList[].custodyChannel | string |  | 资金托管渠道<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`fireblocks` Fireblocks<br><br>`osl` OSL |
| data.channelList[].bindStatus | string |  | 绑定情况<br><br>`unbound` 未绑定<br><br>`bound` 绑定中 |
| data.channelList[].subAccountList | object[] |  | 资金托管子账户组成员列表，仅子账户配置返回 |
| data.channelList[].subAccountList[].subUid | string |  | 子账户 UID |
| data.channelList[].subAccountList[].accountType | string |  | 账户类型<br><br>`normal` 普通子账户<br><br>`virtual` 虚拟子账户<br><br>`custodian` 交易托管子账户 |
| data.channelList[].subAccountList[].isCustodyManaged | string |  | 是否为管理子账户<br><br>`yes` / `no`<br><br>管理子账户也包含在列表中 |
| data.channelList[].bindTime | string |  | 绑定时间，Unix 毫秒时间戳<br><br>本次绑定成功的时间；多次绑定返回最新绑定时间 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1761980000000.0,
  "data": {
    "configType": "sub",
    "channelList": [
      {
        "custodyChannel": "copper",
        "bindStatus": "bound",
        "subAccountList": [
          {
            "subUid": "19845521",
            "accountType": "virtual",
            "isCustodyManaged": "yes"
          },
          {
            "subUid": "19845530",
            "accountType": "virtual",
            "isCustodyManaged": "no"
          }
        ],
        "bindTime": "1736908200000"
      },
      {
        "custodyChannel": "oasis",
        "bindStatus": "unbound",
        "subAccountList": [],
        "bindTime": ""
      }
    ]
  }
}
```

## 获取委托出入金流水

`GET /api/v3/custody/delegated-records`

限频规则: 10次/秒/UID

查询托管平台发起的委托入金、委托出金记录，仅返回处理成功的记录。

- `startTime` 和 `endTime` 需同时设置或同时不设置；均不设置时默认返回最近 30 天
- 支持查询 6 个月内数据，单次查询跨度最长 90 天
- 按完成时间倒序返回

需要统一账户管理读取权限

- 调用账户：
  - 母账户：可查询全部已配置渠道
  - 资金托管管理子账户：仅可查询本子账户组对应渠道
  - 资金托管组内子账户、其他子账户：无数据
- 未配置资金托管身份的账户调用时查不到数据

Operation ID: `custodyGetDelegatedRecords`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| custodyChannel | query | string | 是 | 资金托管渠道<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`fireblocks` Fireblocks<br><br>`osl` OSL |
| type | query | string |  | 类型，不传返回全部<br><br>`in` 委托入金<br><br>`out` 委托出金 |
| coin | query | string |  | 币种，如 `USDT` |
| startTime | query | string |  | 开始时间，Unix 毫秒时间戳<br><br>`startTime` 与 `endTime` 需同时传入或同时不传；均不传时默认查询最近 30 天<br><br>可查询 6 个月内的数据，单次查询跨度不超过 90 天 |
| endTime | query | string |  | 结束时间，Unix 毫秒时间戳，规则同 `startTime` |
| limit | query | string |  | 每页条目数<br><br>默认值 100，最大值 100 |
| cursor | query | string |  | 游标 ID<br><br>用于翻页。首次查询不传，后续传上一次返回的 `cursor` |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.list | object[] |  | 流水列表 |
| data.list[].custodyChannel | string |  | 资金托管渠道<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`fireblocks` Fireblocks<br><br>`osl` OSL |
| data.list[].uid | string |  | 对应账户 UID<br><br>母账户配置：母账户 UID<br><br>子账户配置：管理子账户 UID |
| data.list[].type | string |  | 类型<br><br>`in` 委托入金<br><br>`out` 委托出金 |
| data.list[].coin | string |  | 币种 |
| data.list[].amount | string |  | 金额 |
| data.list[].ts | string |  | 完成时间，Unix 毫秒时间戳 |
| data.hasNext | boolean |  | 是否还有下一页数据 |
| data.cursor | string |  | 游标 ID |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1761980000000.0,
  "data": {
    "list": [
      {
        "custodyChannel": "copper",
        "uid": "19845521",
        "type": "in",
        "coin": "USDT",
        "amount": "200000",
        "ts": "1761959553000"
      }
    ],
    "hasNext": false,
    "cursor": "1029384"
  }
}
```

## 获取结算单信息

`GET /api/v3/custody/settlement-records`

限频规则: 10次/秒/UID

查询结算单信息。结算单列表与详情合并返回，每张结算单带币种明细；仅返回结算成功的结算单。

- 结算归属：母账户配置为母账户维度；子账户配置为子账户组维度，一个母账户可在多个渠道下分别产生结算单
- `startTime` 和 `endTime` 按结算时间筛选，需同时设置或同时不设置；均不设置时默认返回最近 30 天
- 支持查询 6 个月内数据，单次查询跨度最长 90 天；按结算时间倒序返回

需要统一账户管理读取权限

- 调用账户：
  - 母账户：可查询全部已配置渠道
  - 资金托管管理子账户：仅可查询本子账户组对应渠道
  - 资金托管组内子账户、其他子账户：不可调用
- 未配置资金托管身份的账户调用时报错
- 数据更新：实时

Operation ID: `custodyGetSettlementRecords`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| custodyChannel | query | string | 是 | 资金托管渠道<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`fireblocks` Fireblocks<br><br>`osl` OSL |
| startTime | query | string |  | 开始时间，Unix 毫秒时间戳<br><br>`startTime` 与 `endTime` 需同时传入或同时不传；均不传时默认查询最近 30 天<br><br>可查询 6 个月内的数据，单次查询跨度不超过 90 天 |
| endTime | query | string |  | 结束时间，Unix 毫秒时间戳，规则同 `startTime` |
| limit | query | string |  | 每页条目数<br><br>默认值 20，最大值 20 |
| cursor | query | string |  | 游标 ID<br><br>用于翻页。首次查询不传，后续传上一次返回的 `cursor` |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.list | object[] |  | 结算单列表 |
| data.list[].settlementId | string |  | 结算单 ID |
| data.list[].custodyChannel | string |  | 资金托管渠道<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`fireblocks` Fireblocks<br><br>`osl` OSL |
| data.list[].assetList | object[] |  | 币种明细 |
| data.list[].assetList[].coin | string |  | 结算币种 |
| data.list[].assetList[].amount | string |  | 结算金额，取绝对值 |
| data.list[].assetList[].direction | string |  | 结算方向<br><br>`exchange_to_custody` 交易所结算给托管方（用户盈利）<br><br>`custody_to_exchange` 托管方结算给交易所（用户亏损） |
| data.list[].assetList[].exchangeBalance | string |  | 交易所资产<br><br>结算时刻映射账户统计范围内该币种余额 |
| data.list[].assetList[].custodyBalance | string |  | 托管方资产<br><br>结算时刻托管方锁定该币种余额 |
| data.list[].periodStartTime | string |  | 结算周期开始时间，Unix 毫秒时间戳 |
| data.list[].periodEndTime | string |  | 结算周期结束时间，Unix 毫秒时间戳 |
| data.list[].ts | string |  | 结算时间，Unix 毫秒时间戳 |
| data.hasNext | boolean |  | 是否还有下一页数据 |
| data.cursor | string |  | 游标 ID |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1761980000000.0,
  "data": {
    "list": [
      {
        "settlementId": "STL20261027001",
        "custodyChannel": "copper",
        "assetList": [
          {
            "coin": "USDT",
            "amount": "500",
            "direction": "custody_to_exchange",
            "exchangeBalance": "99500",
            "custodyBalance": "100000"
          },
          {
            "coin": "BTC",
            "amount": "0.005",
            "direction": "exchange_to_custody",
            "exchangeBalance": "0.02",
            "custodyBalance": "0.02"
          }
        ],
        "periodStartTime": "1761444000000",
        "periodEndTime": "1761530400000",
        "ts": "1761530483000"
      }
    ],
    "hasNext": false,
    "cursor": "88213"
  }
}
```

## 获取映射资金和抵押品资金

`GET /api/v3/custody/assets`

限频规则: 10次/秒/UID

按渠道返回映射资金、抵押品资金的总额（折 USDT）、币种明细及数据更新时间。

- 未绑定渠道：金额字段返回 `null`，币种明细返回空列表
- 映射数量与抵押品数量任一不为 0 的币种均返回

需要统一账户管理读取权限

- 调用账户：
  - 母账户：可查询全部已配置渠道
  - 资金托管管理子账户：仅可查询本子账户组对应渠道
  - 资金托管组内子账户、其他子账户：不可调用
- 未配置资金托管身份的账户调用时报错
- 数据：返回最近一次快照数据，每小时快照一次

Operation ID: `custodyGetAssets`

### 参数

| 名称 | 位置 | 类型 | 必填 | 说明 |
|---|---|---|---|---|
| custodyChannel | query | string | 是 | 资金托管渠道<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`fireblocks` Fireblocks<br><br>`osl` OSL |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.list | object[] |  | 渠道列表 |
| data.list[].custodyChannel | string |  | 资金托管渠道<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`fireblocks` Fireblocks<br><br>`osl` OSL |
| data.list[].mappedTotalUsdt | string |  | 映射资金总额，折 USDT；未绑定时为 `null` |
| data.list[].collateralTotalUsdt | string |  | 抵押品资金总额，折 USDT；未绑定时为 `null` |
| data.list[].assetList | object[] |  | 币种明细 |
| data.list[].assetList[].coin | string |  | 币种 |
| data.list[].assetList[].mappedAmount | string |  | 映射数量 |
| data.list[].assetList[].collateralAmount | string |  | 抵押品数量 |
| data.list[].assetList[].usdtValue | string |  | 映射数量折合 USDT |
| data.list[].updateTime | string |  | 数据更新时间（快照时间），Unix 毫秒时间戳；未绑定时为 `null` |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1761980000000.0,
  "data": {
    "list": [
      {
        "custodyChannel": "copper",
        "mappedTotalUsdt": "101500",
        "collateralTotalUsdt": "101500",
        "assetList": [
          {
            "coin": "USDT",
            "mappedAmount": "100000",
            "collateralAmount": "100000",
            "usdtValue": "100000"
          },
          {
            "coin": "BTC",
            "mappedAmount": "0.02",
            "collateralAmount": "0.02",
            "usdtValue": "1500"
          }
        ],
        "updateTime": "1761976800000"
      },
      {
        "custodyChannel": "oasis",
        "mappedTotalUsdt": null,
        "collateralTotalUsdt": null,
        "assetList": [],
        "updateTime": null
      }
    ]
  }
}
```

## 创建资金托管子账户

`POST /api/v3/user/create-custody-sub`

限频规则: 1次/秒/UID

母账户在指定渠道的资金托管子账户组内创建**虚拟子账户**，不支持创建管理子账户、普通子账户、交易托管子账户。

- 账户模式固定为统一账户，不开放 `accountMode` 参数
- 创建成功后，子账户打上对应渠道的资金托管子账户标签，账户权限遵循该渠道组内子账户规则（如 Copper/Oasis/SINOHOPE 不可充值、提币、理财）
- Fireblocks 仅支持母账户配置，不适用本接口

需要统一账户管理读写权限

仅母账户才能调用此接口

校验限制：

- 母账户资金托管配置类型须为「子账户配置」
- `custodyChannel` 须为该母账户已配置的渠道
- 该渠道须已存在资金托管管理子账户，**且管理子账户已绑定托管平台**
- 子账户数量与普通子账户、虚拟子账户共用母账户子账户上限

Operation ID: `custodyCreateCustodySub`

### 请求体（application/json）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| custodyChannel | string | 是 | 资金托管渠道<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`osl` OSL |
| username | string | 是 | 生成虚拟邮箱地址的用户名，只能是小写字母且不能超过 20 个字符 |
| note | string |  | 备注，不能超过 50 个字符 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.subUid | string |  | 子账户 UID |
| data.username | string |  | 虚拟邮箱地址 |
| data.custodyChannel | string |  | 资金托管渠道<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`osl` OSL |
| data.status | string |  | 账户状态<br><br>`normal` 正常 |
| data.note | string |  | 备注 |
| data.createdTime | string |  | 创建时间，Unix 毫秒时间戳 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1761980000000.0,
  "data": {
    "subUid": "19845530",
    "username": "abc****@virtual-bitget.com",
    "custodyChannel": "copper",
    "status": "normal",
    "note": "trading-01",
    "createdTime": "1761980000123"
  }
}
```

## 创建资金托管子账户API Key

`POST /api/v3/user/create-custody-sub-api`

限频规则: 1次/秒/UID

母账户为指定渠道资金托管子账户组内的虚拟子账户创建 API Key，用于子账户调用统一账户相关接口。

- 权限值仍为 `uta_mgt` / `uta_trade`，签名方式与现有子账户 API Key 一致
- 除下述校验限制外，行为与现有「新建子账户 API Key」接口保持一致；Fireblocks 仅支持母账户配置，不适用本接口

需要统一账户管理读写权限

仅母账户才能调用此接口

校验限制：

- 仅支持为资金托管子账户组内的**虚拟子账户**创建 API Key；不支持为资金托管管理子账户创建（管理子账户的资金管理 API Key 仍通过 Web 端创建，调用时报错）
- 渠道须为该母账户已配置的渠道，且该渠道须已存在资金托管管理子账户并已绑定托管平台
- 每个子账户的有效 API Key 数量上限与现有「新建子账户 API Key」接口一致

<div style="background:#fffbeb;border-left:4px solid #f59e0b;padding:10px 14px;margin:12px 0;border-radius:4px;"><b>注意：</b><code>secretKey</code> 仅在创建成功时返回一次，系统不保存，请妥善保管；遗失后仅能作废重建。</div>

Operation ID: `custodyCreateCustodySubApi`

### 请求体（application/json）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| subUid | string | 是 | 资金托管子账户组内的虚拟子账户 UID |
| permissions | string[] | 是 | 权限<br><br>`uta_mgt` 统一账户管理<br><br>`uta_trade` 统一账户交易<br><br>多个权限用逗号分隔 |
| permissionType | string | 是 | 读写类型<br><br>`read_only` 只读<br><br>`read_write` 读写 |
| passphrase | string | 是 | 密钥<br><br>规则与现有「新建子账户 API Key」接口一致 |
| note | string |  | 备注，不能超过 50 个字符 |

### 响应 200：Successful response

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| code | string |  |  |
| msg | string |  |  |
| requestTime | integer |  |  |
| data | object |  |  |
| data.subUid | string |  | 子账户 UID |
| data.custodyChannel | string |  | 资金托管渠道<br><br>`copper` Copper<br><br>`oasis` Oasis<br><br>`sinohope` SINOHOPE<br><br>`osl` OSL |
| data.apiKey | string |  | API Key |
| data.secretKey | string |  | 私钥<br><br>仅创建时返回一次 |
| data.passphrase | string |  | 密钥 |
| data.permissions | string[] |  | 权限列表 |
| data.permissionType | string |  | 读写类型<br><br>`read_only` 只读<br><br>`read_write` 读写 |
| data.createdTime | string |  | 创建时间，Unix 毫秒时间戳 |

```json
{
  "code": "00000",
  "msg": "success",
  "requestTime": 1761980000000.0,
  "data": {
    "subUid": "19845530",
    "custodyChannel": "copper",
    "apiKey": "***********************************",
    "secretKey": "*****************************************",
    "passphrase": "***************",
    "permissions": [
      "uta_trade"
    ],
    "permissionType": "read_write",
    "createdTime": "1761980000123"
  }
}
```