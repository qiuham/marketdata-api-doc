---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/institution/liquidity/performance
api_type: REST
updated_at: 2026-12-26 18:53:06.081766
---

# Get Hourly Liquidity Performance

tip

This endpoint requires API key authentication and signature. It returns only data the institution is authorized to access.

Depth values are returned as strings to preserve precision. If no data is available for the requested hour, the API returns `retCode: 180002` (`Hourly data unconfirmed`) and an empty `result` object.

### HTTP Request

GET`/v5/ins/liquidity/performance`

### Request Parameters

Parameter| Required| Type| Comments  
---|---|---|---  
targetId| true| string| Assessment target ID. Each request queries one target.  
dateHour| true| string| UTC hour in `YYYY-MM-DDTHH:00:00` format, without `Z` or a time zone offset. The rolling 30-day window includes the current hour.  
  
### Response Parameters

Parameter| Type| Comments  
---|---|---  
list| array| Liquidity records for the requested target and hour  
> targetId| string| Assessment target ID  
> date| string| UTC date in `YYYY-MM-DD` format  
> hour| integer| UTC hour, from 0 to 23  
> tradingSession| string| Trading session (e.g. `RTH` or `NRTH`); can be `null`  
> symbol| string| Trading symbol  
> bizType| string| Business type  
> symbolGroup| string| Symbol group  
> baseCoin| string| Base coin  
> completedSnapshots| integer| Number of completed snapshots  
> totalSnapshots| integer| Total number of snapshots (unsigned 32-bit integer)  
> bestBidAskSpreadRequired| string| Required spread between the best bid and ask  
> bestBidAskSpreadAverage| string| Average spread between the best bid and ask  
> depthMetrics| array| Depth metrics for the configured bands; can be empty  
>> bps| integer| Depth band in basis points  
>> combinedDepthRequired| string| Required combined bid and ask depth  
>> combinedDepthAverage| string| Average combined bid and ask depth  
>> bidDepthRequired| string| Required bid depth  
>> bidDepthAverage| string| Average bid depth  
>> askDepthRequired| string| Required ask depth  
>> askDepthAverage| string| Average ask depth  
>> depthAverage| string| Average depth  
  
### Request Example

  * HTTP


    
    
    GET /v5/ins/liquidity/performance?targetId=lr261216a-core&dateHour=2026-12-15T00%3A00%3A00 HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-API-KEY: XXXXX  
    X-BAPI-TIMESTAMP: 1765756800000  
    X-BAPI-RECV-WINDOW: 5000  
    X-BAPI-SIGN: XXXXX  
    

### Response Example
    
    
    {  
        "retCode": 0,  
        "retMsg": "OK",  
        "result": {  
            "list": [  
                {  
                    "targetId": "lr261216a-core",  
                    "date": "2026-12-15",  
                    "hour": 0,  
                    "tradingSession": null,  
                    "symbol": "BTCUSDT",  
                    "bizType": "crypto",  
                    "symbolGroup": "CORE",  
                    "baseCoin": "BTC",  
                    "completedSnapshots": null,  
                    "totalSnapshots": 60,  
                    "bestBidAskSpreadRequired": null,  
                    "bestBidAskSpreadAverage": null,  
                    "depthMetrics": [  
                        {  
                            "bps": 5,  
                            "combinedDepthRequired": "100000.00000000",  
                            "combinedDepthAverage": "123456.7800",  
                            "bidDepthRequired": null,  
                            "bidDepthAverage": "0",  
                            "askDepthRequired": null,  
                            "askDepthAverage": "0",  
                            "depthAverage": null  
                        }  
                    ]  
                }  
            ]  
        },  
        "retExtInfo": {},  
        "time": 1765756800000  
    }

---

# 查詢小時流動性表現

提示

此接口需要 API Key 簽名驗證，僅返回該機構獲授權查詢的數據。

深度值以字串返回以保留精度。若指定小時尚無資料，則返回 `retCode: 180002`（`Hourly data unconfirmed`），且 `result` 為 `{}`。

### HTTP 請求

GET`/v5/ins/liquidity/performance`

### 請求參數

參數| 是否必須| 類型| 說明  
---|---|---|---  
targetId| true| string| 考核目標 ID。每次請求查詢一個目標。  
dateHour| true| string| UTC 整點，格式為 `YYYY-MM-DDTHH:00:00`，不帶 `Z` 或時區偏移。可查詢過去 30 天（滾動窗口）及當前小時。  
  
### 返回參數

參數| 類型| 說明  
---|---|---  
list| array| 指定目標在該小時的流動性記錄  
> targetId| string| 考核目標 ID  
> date| string| UTC 日期，格式為 `YYYY-MM-DD`  
> hour| integer| UTC 小時，範圍為 0 至 23  
> tradingSession| string| 交易時段（例如 `RTH` 或 `NRTH`），可為 `null`  
> symbol| string| 交易對  
> bizType| string| 業務類型  
> symbolGroup| string| 交易對分組  
> baseCoin| string| 基礎幣種  
> completedSnapshots| integer| 已完成的快照數  
> totalSnapshots| integer| 快照總數（32 位元無符號整數）  
> bestBidAskSpreadRequired| string| 最佳買賣價差要求  
> bestBidAskSpreadAverage| string| 最佳買賣平均價差  
> depthMetrics| array| 按配置檔位返回的深度指標，可為空陣列  
>> bps| integer| 深度檔位，單位為基點  
>> combinedDepthRequired| string| 買賣雙邊合計深度要求  
>> combinedDepthAverage| string| 買賣雙邊合計平均深度  
>> bidDepthRequired| string| 買盤深度要求  
>> bidDepthAverage| string| 買盤平均深度  
>> askDepthRequired| string| 賣盤深度要求  
>> askDepthAverage| string| 賣盤平均深度  
>> depthAverage| string| 平均深度  
  
### 請求示例

  * HTTP


    
    
    GET /v5/ins/liquidity/performance?targetId=lr261216a-core&dateHour=2026-12-15T00%3A00%3A00 HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-API-KEY: XXXXX  
    X-BAPI-TIMESTAMP: 1765756800000  
    X-BAPI-RECV-WINDOW: 5000  
    X-BAPI-SIGN: XXXXX  
    

### 返回示例
    
    
    {  
        "retCode": 0,  
        "retMsg": "OK",  
        "result": {  
            "list": [  
                {  
                    "targetId": "lr261216a-core",  
                    "date": "2026-12-15",  
                    "hour": 0,  
                    "tradingSession": null,  
                    "symbol": "BTCUSDT",  
                    "bizType": "crypto",  
                    "symbolGroup": "CORE",  
                    "baseCoin": "BTC",  
                    "completedSnapshots": null,  
                    "totalSnapshots": 60,  
                    "bestBidAskSpreadRequired": null,  
                    "bestBidAskSpreadAverage": null,  
                    "depthMetrics": [  
                        {  
                            "bps": 5,  
                            "combinedDepthRequired": "100000.00000000",  
                            "combinedDepthAverage": "123456.7800",  
                            "bidDepthRequired": null,  
                            "bidDepthAverage": "0",  
                            "askDepthRequired": null,  
                            "askDepthAverage": "0",  
                            "depthAverage": null  
                        }  
                    ]  
                }  
            ]  
        },  
        "retExtInfo": {},  
        "time": 1765756800000  
    }