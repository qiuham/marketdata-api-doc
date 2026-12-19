---
exchange: okx
source_url: https://www.okx.com/docs-v5/en/#affiliate-rest-api-get-performance-summary
anchor_id: affiliate-rest-api-get-performance-summary
api_type: REST
updated_at: 2026-12-19 18:59:54.629789
---

# Get performance summary

Aggregated affiliate performance metrics for a specified time period.  
  
#### Rate Limit: 3 requests per second

#### Rate limit rule: User ID

#### HTTP Request

`GET /api/v5/affiliate/performance/summary`

> Request Example
    
    
    GET /api/v5/affiliate/performance/summary?periodType=total
    

#### Request Parameters

**Parameter** | **Type** | **Required** | **Description**  
---|---|---|---  
periodType | String | No | Stats window for all summary fields except `uTime`.  
`last_7d`  
`last_30d`  
`this_month`  
`last_month`  
`total`  
`today`  
`this_week`  
`custom`: pass `begin` and `end` to define a custom window.  
When omitted, defaults to `custom` if both `begin` and `end` are supplied, otherwise `total` if neither is supplied.  
begin | String | Conditional | Custom statistics start date, supplied as a Unix timestamp in milliseconds. The server extracts its UTC calendar date; the time of day is not used for statistics. The extracted start date is included. Required when `periodType=custom`, together with `end`.  
end | String | Conditional | Custom statistics end date, supplied as a Unix timestamp in milliseconds. The server extracts its UTC calendar date; the time of day is not used for statistics. The extracted end date is included, even if the timestamp is midnight. Required when `periodType=custom`, together with `begin`.  
  
When `periodType=custom`, supply both `begin` and `end`. Supplying only one returns `50014`.  
For all other `periodType` values, server-defined windows are used; passing `begin` or `end` together with an explicit non-`custom` `periodType` is rejected as a parameter error.  
`periodType` / `begin` / `end` filter the statistics window for all summary fields (`inviteeCnt`, `depAmt`, `details.*`). `uTime` always reflects the latest data snapshot regardless of the window.

Custom statistics are date-based, not an intraday timestamp-range query. UTC date extraction does not change the underlying UTC+8 business-day aggregation. See CPS statistics date granularity for examples and inclusive-end behavior.

Query parameters not listed above are rejected as a parameter error.

> Response Example
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "uTime": "1777541513000",
                "inviteeCnt": "102",
                "depAmt": "1756.287846940199989393",
                "details": [
                    {
                        "commissionCategory": "SPOT",
                        "firstTraderCnt": "17",
                        "traderCnt": "17",
                        "vol": "21548.6417826825604",
                        "commission": "3.322319946747010328"
                    },
                    {
                        "commissionCategory": "DERIVATIVE",
                        "firstTraderCnt": "9",
                        "traderCnt": "9",
                        "vol": "94531.94802",
                        "commission": "3.25142568535855"
                    },
                    {
                        "commissionCategory": "BSC",
                        "firstTraderCnt": "0",
                        "traderCnt": "0",
                        "vol": "0",
                        "commission": "0"
                    }
                ]
            }
        ]
    }
    

#### Response Parameters

**Parameter** | **Type** | **Description**  
---|---|---  
uTime | String | Last data update timestamp, Unix timestamp in millisecond format.  
inviteeCnt | String | Total number of invitees.  
depAmt | String | Total deposit amount, unit in `USDT`.  
details | Array of objects | One entry per instrument bucket.  
> commissionCategory | String | Commission calculation category.  
`SPOT`  
`DERIVATIVE`  
`BSC`  
> firstTraderCnt | String | Count of invitees whose lifetime-first trade occurred within the selected window, scoped to this `commissionCategory`. Each invitee can contribute at most once in their lifetime.  
> traderCnt | String | Number of invitees who traded in this `commissionCategory` bucket within the selected window. Period-scoped.  
> vol | String | Trading volume in this `commissionCategory` bucket within the selected statistics window, unit in `USDT`.  
> commission | String | Commission earned in this `commissionCategory` bucket within the selected statistics window, unit in `USDT`.

---

# 获取节点业绩概览

获取指定时间窗口内节点的业绩聚合指标。  
  
#### 限速：3次/s

#### 限速规则：User ID

#### HTTP请求

`GET /api/v5/affiliate/performance/summary`

> 请求示例
    
    
    GET /api/v5/affiliate/performance/summary?periodType=total
    

#### 请求参数

**参数名** | **类型** | **是否必须** | **描述**  
---|---|---|---  
periodType | String | 否 | 统计窗口（仅 `uTime` 不受影响）。  
`last_7d`  
`last_30d`  
`this_month`  
`last_month`  
`total`  
`today`  
`this_week`  
`custom`：自定义窗口，需配合 `begin` 与 `end` 使用。  
省略时，若同时传入 `begin` 与 `end` 则按 `custom` 处理；若两者都不传则按 `total` 处理。  
begin | String | 条件必填 | 自定义统计起始日期，以 Unix 毫秒时间戳传入。服务端按 UTC 提取日历日期，日内时间部分不参与统计筛选，包含提取后的起始日期。当 `periodType=custom` 时必填，需与 `end` 同时传入。  
end | String | 条件必填 | 自定义统计结束日期，以 Unix 毫秒时间戳传入。服务端按 UTC 提取日历日期，日内时间部分不参与统计筛选；即使传入零点，也包含提取后的结束日期。当 `periodType=custom` 时必填，需与 `begin` 同时传入。  
  
当 `periodType=custom` 时，需同时传 `begin` 和 `end`，仅传一个会返回 `50014`。  
其他 `periodType` 值使用服务端预设窗口；显式传入非 `custom` 的 `periodType` 时若同时传入 `begin` 或 `end`，将作为参数错误被拒绝。  
`periodType` / `begin` / `end` 仅作用于 `inviteeCnt`、`depAmt`、`details.*` 等汇总字段，`uTime` 始终返回最新数据快照时间，与窗口无关。

自定义统计按日期查询，不支持按日内时间戳区间统计。按 UTC 提取日期不会改变底层 UTC+8 业务日聚合口径，日期示例及结束日期包含规则见 CPS 统计日期粒度。

传入上表未列出的请求参数将作为参数错误被拒绝。

> 返回结果
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "uTime": "1777541513000",
                "inviteeCnt": "102",
                "depAmt": "1756.287846940199989393",
                "details": [
                    {
                        "commissionCategory": "SPOT",
                        "firstTraderCnt": "17",
                        "traderCnt": "17",
                        "vol": "21548.6417826825604",
                        "commission": "3.322319946747010328"
                    },
                    {
                        "commissionCategory": "DERIVATIVE",
                        "firstTraderCnt": "9",
                        "traderCnt": "9",
                        "vol": "94531.94802",
                        "commission": "3.25142568535855"
                    },
                    {
                        "commissionCategory": "BSC",
                        "firstTraderCnt": "0",
                        "traderCnt": "0",
                        "vol": "0",
                        "commission": "0"
                    }
                ]
            }
        ]
    }
    

#### 返回参数

**参数名** | **类型** | **描述**  
---|---|---  
uTime | String | 数据最近更新时间，Unix时间戳的毫秒数格式。  
inviteeCnt | String | 直客总数。  
depAmt | String | 累计充值金额，单位为 `USDT`。  
details | Array of objects | 按业务类别拆分的明细，每个类别一条。  
> commissionCategory | String | 返佣计算类别。  
`SPOT`：现货  
`DERIVATIVE`：衍生品  
`BSC`：返佣业务  
> firstTraderCnt | String | 在选定窗口内首次交易的直客数（按 `commissionCategory` 维度）。每个直客在生命周期内最多统计一次。  
> traderCnt | String | 选定窗口内在该 `commissionCategory` 下产生交易的直客数。按窗口统计。  
> vol | String | 选定统计窗口内该 `commissionCategory` 下的交易量，单位为 `USDT`。  
> commission | String | 选定统计窗口内该 `commissionCategory` 下的返佣，单位为 `USDT`。