---
exchange: okx
source_url: https://www.okx.com/docs-v5/en/#public-data-rest-api-get-corporate-actions
anchor_id: public-data-rest-api-get-corporate-actions
api_type: REST
updated_at: 2026-12-11 19:01:37.528077
---

# Get corporate actions

Retrieve corporate action events of underlying stocks, including planned execution time, processing status, and the trading status of related OKX instruments.  
  
#### Rate Limit: 1 request per 2 seconds

#### Rate limit rule: IP

#### HTTP Request

`GET /api/v5/public/corporate-actions`

> Request Example
    
    
    GET /api/v5/public/corporate-actions?ticker=ZM&limit=20
    

#### Request Parameters

Parameter | Type | Required | Description  
---|---|---|---  
ticker | String | No | Underlying stock ticker, e.g. `AAPL`. Mutually exclusive with `instId`.  
instId | String | No | Instrument ID, e.g. `AAPL-USDT-SWAP`. The system resolves the underlying stock of the instrument and returns its CA events, so `instruments` may include other related instruments. Mutually exclusive with `ticker`.  
limit | String | No | Number of results per request. Maximum is `100`. Default is `20`.  
after | String | No | Pagination of data to return records with `caEventId` earlier than the requested value, exclusive of the value.  
before | String | No | Pagination of data to return records with `caEventId` newer than the requested value, exclusive of the value.  
  
> Response Example
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "dataStatus": "SUCCESS",
                "dataAsOf": "2026-12-02T04:14:46.984Z",
                "nextAfter": null,
                "events": [
                    {
                        "caEventId": "7630bcb79336fdaba79261a25d0bb2e2",
                        "eventVersion": 1,
                        "underlying": "ZM",
                        "bbGlobalId": "BBG0042V6JM8",
                        "exchange": "XNGS",
                        "actionType": "CASH_DIVIDEND",
                        "caClass": "DIVIDEND",
                        "dividendSize": "SMALL",
                        "cashDividend": "USD 0.25 / share",
                        "status": "SCHEDULED",
                        "plannedCutoverAt": "2026-12-03T01:00:00Z",
                        "instruments": [
                            {
                                "instId": "ZM-USDT-SWAP",
                                "state": "live"
                            },
                            {
                                "instId": "XZM-USDT",
                                "state": "live"
                            }
                        ]
                    }
                ]
            }
        ]
    }
    

#### Response Parameters

Parameter | Type | Description  
---|---|---  
dataStatus | String | Data status.  
`SUCCESS`: Query succeeded.  
`PARTIAL_DATA`: Some data is incomplete, or available stale cached data was used.  
dataAsOf | String | Data collection reference time for this result, in UTC ISO 8601 format ending in `Z`, e.g. `2026-11-11T12:25:48.730Z`. The number of fractional-second digits may vary.  
nextAfter | String | Pagination cursor for the next page. `null` indicates that there is no next page.  
events | Array of objects | List of corporate action events  
> caEventId | String | Corporate action event ID  
> eventVersion | Integer | Event version number, e.g. `1`. Incremented when event details are updated.  
> underlying | String | Underlying stock ticker, e.g. `AAPL`  
> bbGlobalId | String | Bloomberg Global Identifier  
> exchange | String | Exchange MIC code where the stock is listed, e.g. `XNAS`  
> actionType | String | Corporate action type.  
`CASH_DIVIDEND`: Cash dividend  
`STOCK_SPLIT`: Stock split  
`REVERSE_STOCK_SPLIT`: Reverse stock split  
`STOCK_DIVIDEND`: Stock dividend  
`SPINOFF`: Spinoff  
> caClass | String | Corporate action classification.  
`DIVIDEND`  
`SPLIT`  
`RENAME`  
> dividendSize | String | Dividend size classification. Only applicable when `actionType` is `CASH_DIVIDEND`.  
`PENDING`  
`SMALL`  
`LARGE`  
> cashDividend | String | Cash dividend description, e.g. `USD 0.25 / share`. Only present when `actionType` is `CASH_DIVIDEND`.  
> ratioFrom | String | Source ratio for stock splits. Only applicable when `actionType` involves splits. Empty string `""` otherwise.  
> ratioTo | String | Target ratio for stock splits. Only applicable when `actionType` involves splits. Empty string `""` otherwise.  
> status | String | Event processing status.  
`UPCOMING`  
`SCHEDULED`  
`PREPARING`  
`PRE_PAUSE`  
`PROGRESSING`  
`COMPLETED`  
> plannedCutoverAt | String | Planned execution time in UTC ISO 8601 format, e.g. `2026-12-03T01:00:00Z`.  
> instruments | Array of objects | Affected OKX instruments and their trading states  
>> instId | String | Instrument ID, e.g. `AAPL-USDT-SWAP`  
>> state | String | Instrument trading state.  
`live`  
`rebase`  
`post_only`  
`suspend`

---

# 获取公司行动

查询底层股票的公司行动事件、计划执行时间、处理状态及关联产品的交易状态。  
  
#### 限速：1次/2s

#### 限速规则：IP

#### HTTP请求

`GET /api/v5/public/corporate-actions`

> 请求示例
    
    
    GET /api/v5/public/corporate-actions?ticker=ZM&limit=20
    

#### 请求参数

参数名 | 类型 | 是否必须 | 描述  
---|---|---|---  
ticker | String | 否 | 底层股票代码，如 `AAPL`。与 `instId` 互斥。  
instId | String | 否 | 产品 ID，如 `AAPL-USDT-SWAP`。系统会先解析其对应的底层股票，再返回该股票的 CA 事件，因此 `instruments` 中可能包含其他关联产品。与 `ticker` 互斥。  
limit | String | 否 | 每次请求返回的结果数。最大 `100`，默认 `20`。  
after | String | 否 | 请求此 `caEventId` 之前（更旧）的数据，不包含该值。  
before | String | 否 | 请求此 `caEventId` 之后（更新）的数据，不包含该值。  
  
> 返回示例
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "dataStatus": "SUCCESS",
                "dataAsOf": "2026-12-02T04:14:46.984Z",
                "nextAfter": null,
                "events": [
                    {
                        "caEventId": "7630bcb79336fdaba79261a25d0bb2e2",
                        "eventVersion": 1,
                        "underlying": "ZM",
                        "bbGlobalId": "BBG0042V6JM8",
                        "exchange": "XNGS",
                        "actionType": "CASH_DIVIDEND",
                        "caClass": "DIVIDEND",
                        "dividendSize": "SMALL",
                        "cashDividend": "USD 0.25 / share",
                        "status": "SCHEDULED",
                        "plannedCutoverAt": "2026-12-03T01:00:00Z",
                        "instruments": [
                            {
                                "instId": "ZM-USDT-SWAP",
                                "state": "live"
                            },
                            {
                                "instId": "XZM-USDT",
                                "state": "live"
                            }
                        ]
                    }
                ]
            }
        ]
    }
    

#### 返回参数

参数名 | 类型 | 描述  
---|---|---  
dataStatus | String | 数据状态。  
`SUCCESS`：查询成功  
`PARTIAL_DATA`：部分数据不完整，或使用了可用的旧缓存。  
dataAsOf | String | 本次结果的采集基准时间，UTC ISO 8601 格式，以 `Z` 结尾，如 `2026-11-11T12:25:48.730Z`。小数秒位数不固定。  
nextAfter | String | 下一页的分页游标。`null` 表示没有下一页。  
events | Array of objects | 公司行动事件列表  
> caEventId | String | 公司行动事件 ID  
> eventVersion | Integer | 事件版本号，如 `1`。当事件详情更新时递增。  
> underlying | String | 底层股票代码，如 `AAPL`  
> bbGlobalId | String | Bloomberg 全球标识符  
> exchange | String | 股票上市交易所的 MIC 代码，如 `XNAS`  
> actionType | String | 公司行动类型。  
`CASH_DIVIDEND`：现金分红  
`STOCK_SPLIT`：股票拆分  
`REVERSE_STOCK_SPLIT`：反向股票拆分  
`STOCK_DIVIDEND`：股票分红  
`SPINOFF`：分拆上市  
> caClass | String | 公司行动分类。  
`DIVIDEND`：分红  
`SPLIT`：拆股  
`RENAME`：更名  
> dividendSize | String | 分红规模分类。仅当 `actionType` 为 `CASH_DIVIDEND` 时适用。  
`PENDING`：待定  
`SMALL`：小额  
`LARGE`：大额  
> cashDividend | String | 现金分红描述，如 `USD 0.25 / share`。仅当 `actionType` 为 `CASH_DIVIDEND` 时返回。  
> ratioFrom | String | 股票拆分源比例。仅当 `actionType` 涉及拆分时适用。否则返回空字符串 `""`。  
> ratioTo | String | 股票拆分目标比例。仅当 `actionType` 涉及拆分时适用。否则返回空字符串 `""`。  
> status | String | 事件处理状态。  
`UPCOMING`：即将发生  
`SCHEDULED`：已计划  
`PREPARING`：准备中  
`PRE_PAUSE`：暂停前  
`PROGRESSING`：进行中  
`COMPLETED`：已完成  
> plannedCutoverAt | String | 计划执行时间，UTC ISO 8601 格式，如 `2026-12-03T01:00:00Z`。  
> instruments | Array of objects | 受影响的 OKX 产品及其交易状态  
>> instId | String | 产品 ID，如 `AAPL-USDT-SWAP`  
>> state | String | 产品交易状态。  
`live`：交易中  
`rebase`：重新定基  
`post_only`：只可挂单  
`suspend`：暂停交易