---
exchange: okx
source_url: https://www.okx.com/docs-v5/en/#trading-account-rest-api-get-auto-earn-info
anchor_id: trading-account-rest-api-get-auto-earn-info
api_type: REST
updated_at: 2026-12-03 19:08:20.028368
---

# Get auto earn info

Retrieve the currencies that support auto earn, with the current auto earn APR and the auto earn quota of each currency. The APR is returned whether or not auto earn is turned on for the currency.  
  
#### Rate limit: 5 requests per 2 seconds

#### Rate limit rule: User ID

#### HTTP Request

`GET /api/v5/account/auto-earn-info`

> Request example
    
    
    GET /api/v5/account/auto-earn-info?ccy=USDT
    

#### Request parameters

**Parameter** | **Type** | **Required** | **Description**  
---|---|---|---  
ccy | String | No | Currency, e.g. `BTC`  
Returns all currencies that support auto earn if not specified  
earnType | String | No | Auto earn type  
`0`: auto earn (auto lend, auto staking)   
`1`: auto earn (USDG earn)  
The default value is `0`  
  
> Response example
    
    
    {
       "code":"0",
       "msg":"",
       "data":[
          {
             "ccy":"USDT",
             "earnType":"0",
             "earnApr":"0.0227",
             "earnQuota":"5000000"
          }
       ]
    }
    
    

#### Response parameters

**Parameter** | **Type** | **Description**  
---|---|---  
ccy | String | Currency, e.g. `BTC`  
earnType | String | Auto earn type  
`0`: auto earn (auto lend, auto staking)   
`1`: auto earn (USDG earn)  
earnApr | String | Current auto earn APR, e.g. `0.0315` represents `3.15%`  
earnQuota | String | Auto earn quota of the master account, in `ccy`  
The master account and sub-accounts share the same quota.  
`""` if no upper limit  
If the specified `ccy` does not support the specified `earnType`, an empty array is returned.

---

# 获取自动赚币信息

获取支持自动赚币的币种，以及各币种当前的自动赚币年化收益率和自动赚币额度。无论该币种是否已开启自动赚币，都会返回年化收益率。  
  
#### 限速：5次/2s

#### 限速规则：User ID

#### HTTP请求

`GET /api/v5/account/auto-earn-info`

> 请求示例
    
    
    GET /api/v5/account/auto-earn-info?ccy=USDT
    

#### 请求参数

**参数名** | **类型** | **是否必须** | **描述**  
---|---|---|---  
ccy | String | 否 | 币种，如 `BTC`  
不填写时，返回所有支持自动赚币的币种  
earnType | String | 否 | 自动赚币类型  
`0`: 自动赚币 (自动出借、自动质押)   
`1`: 自动赚币（USDG 赚币）  
默认值为 `0`  
  
> 返回结果
    
    
    {
       "code":"0",
       "msg":"",
       "data":[
          {
             "ccy":"USDT",
             "earnType":"0",
             "earnApr":"0.0227",
             "earnQuota":"5000000"
          }
       ]
    }
    
    

#### 返回参数

**参数名** | **类型** | **描述**  
---|---|---  
ccy | String | 币种，如 `BTC`  
earnType | String | 自动赚币类型  
`0`: 自动赚币 (自动出借、自动质押)   
`1`: 自动赚币（USDG 赚币）  
earnApr | String | 当前自动赚币年化收益率，如 `0.0315` 代表 `3.15%`  
earnQuota | String | 母账户的自动赚币额度，单位为 `ccy`  
母账户与子账户共享同一额度。  
无上限时返回 `""`  
如果指定的 `ccy` 不支持指定的 `earnType`，返回空数组。