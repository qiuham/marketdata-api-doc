---
exchange: okx
source_url: https://www.okx.com/docs-v5/en/#trading-account-rest-api-get-liquidity-booster-budget
anchor_id: trading-account-rest-api-get-liquidity-booster-budget
api_type: REST
updated_at: 2026-12-03 19:08:20.068278
---

# Get Liquidity Booster budget

Retrieve the budget of the current month for each Liquidity Booster program the master account is enrolled in. Each program has its own budget pool shared by all enrolled accounts; `budgetRemaining` is the pool balance, not an amount reserved for the requesting account.  
  
Only programs whose enrollment has taken effect are returned. If the account has no effective enrollment, an empty array is returned. Only master account API keys are supported.

#### Rate limit: 10 requests per 2 seconds

#### Rate limit rule: User ID

#### HTTP Request

`GET /api/v5/account/liquidity-booster-budget`

> Request example
    
    
    GET /api/v5/account/liquidity-booster-budget
    

#### Request parameters

None

> Response example
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "programId": "x_perps_spot",
                "programName": "X-Perps & Spot Booster",
                "month": "2026-12",
                "ccy": "USDT",
                "budgetTotal": "500000",
                "budgetRemaining": "300000",
                "uTime": "1796054400000"
            },
            {
                "programId": "tradfi",
                "programName": "TradFi Booster",
                "month": "2026-12",
                "ccy": "USDT",
                "budgetTotal": "500000",
                "budgetRemaining": "450000",
                "uTime": "1796054400000"
            }
        ]
    }
    

#### Response parameters

**Parameter** | **Type** | **Description**  
---|---|---  
programId | String | Program ID  
`x_perps_spot`: X-Perps & Spot Booster  
`tradfi`: TradFi Booster  
programName | String | Program name, for display only. Use `programId` to identify the program.  
month | String | The month the budget applies to, in `YYYY-MM` format, UTC+8  
ccy | String | Budget currency, e.g. `USDT`  
budgetTotal | String | Total budget of the program for the month  
budgetRemaining | String | Remaining budget of the program for the month, shared by all enrolled accounts  
`0` means the budget is used up  
uTime | String | The time the budget data was last calculated, Unix timestamp format in milliseconds, e.g. `1597026383085`  
The budget data is updated hourly. Use `uTime` to check when it was last calculated.  
Sub-account API keys return error code `50030`.

---

# 获取 Liquidity Booster 预算

获取母账户已报名的各个 Liquidity Booster 子计划的本月预算。每个子计划有独立的预算池，由所有已报名账户共用；`budgetRemaining` 为预算池余额，不是为请求账户预留的额度。  
  
仅返回报名已生效的子计划。账户无已生效报名时，返回空数组。仅支持母账户 API key。

#### 限速：10次/2s

#### 限速规则：User ID

#### HTTP请求

`GET /api/v5/account/liquidity-booster-budget`

> 请求示例
    
    
    GET /api/v5/account/liquidity-booster-budget
    

#### 请求参数

无

> 返回结果
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "programId": "x_perps_spot",
                "programName": "X-Perps & Spot Booster",
                "month": "2026-12",
                "ccy": "USDT",
                "budgetTotal": "500000",
                "budgetRemaining": "300000",
                "uTime": "1796054400000"
            },
            {
                "programId": "tradfi",
                "programName": "TradFi Booster",
                "month": "2026-12",
                "ccy": "USDT",
                "budgetTotal": "500000",
                "budgetRemaining": "450000",
                "uTime": "1796054400000"
            }
        ]
    }
    

#### 返回参数

**参数名** | **类型** | **描述**  
---|---|---  
programId | String | 子计划 ID  
`x_perps_spot`：X-Perps & Spot Booster  
`tradfi`：TradFi Booster  
programName | String | 子计划名称，仅用于展示。请使用 `programId` 识别子计划。  
month | String | 预算所属月份，格式为 `YYYY-MM`，以 UTC+8 为准  
ccy | String | 预算币种，如 `USDT`  
budgetTotal | String | 该子计划当月预算总额  
budgetRemaining | String | 该子计划当月剩余预算，由所有已报名账户共用  
`0` 表示预算已用完  
uTime | String | 预算数据的最近核算时间，Unix时间戳的毫秒数格式，如 `1597026383085`  
预算数据每小时更新一次，可通过 `uTime` 查看最近核算时间。  
使用子账户 API key 请求时，返回错误码 `50030`。