---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/new-crypto-loan/loan-position-list
api_type: REST
updated_at: 2026-12-24 18:57:41.628692
---

# Get Normal Loan Position List

Returns active normal positions, including positions with zero LTV, ordered by position ID. Omit `positionId` to return all active normal positions.

> Permission: "Spot trade"  
>  UID rate limit: 5 req / second

### HTTP Request

GET`/v5/crypto-loan-common/loan-position-list`

### Request Parameters

Pass these parameters in the URL query string.

Parameter| Required| Type| Comments  
---|---|---|---  
positionId| false| string| Optional normal position ID. Omit or pass an empty string to query all active normal positions.  
  
### Response Parameters

Parameter| Type| Comments  
---|---|---  
list| array| Active normal positions ordered by position ID.  
> positionId| string| Normal position ID.  
> alias| string| Saved position alias; empty when unset or cleared.  
> ltv| string| Current position LTV.  
> marginCallLTV| string| Margin call LTV threshold.  
> delayedLiqLTV| string| Delayed liquidation LTV threshold.  
> liqLTV| string| Immediate liquidation LTV threshold.  
> delayedLiqTime| string| Configured delayed liquidation grace period.  
> eMode| string| Position mode; always `0` in this normal position list.  
> totalCollateral| string| Collateral value in USD for this position.  
> totalDebt| string| Fixed and flexible debt value in USD for this position.  
> borrowList| array| Borrowed currencies in this position.  
>> loanCurrency| string| Borrowed currency.  
>> flexibleTotalDebt| string| Total flexible debt in the borrowed currency.  
>> flexibleTotalDebtUSD| string| Total flexible debt in USD.  
>> flexibleHourlyInterestRate| string| Flexible hourly interest rate.  
>> fixedTotalDebt| string| Total fixed debt in the borrowed currency.  
>> fixedTotalDebtUSD| string| Total fixed debt in USD.  
> collateralList| array| Collateral currencies in this position.  
>> currency| string| Collateral currency.  
>> amount| string| Collateral amount in the currency.  
>> amountUSD| string| Collateral value in USD.  
>> colRes| string| Platform collateral restriction status for this currency.  
  
### Request Example

  * HTTP


    
    
    GET /v5/crypto-loan-common/loan-position-list?positionId=1 HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-SIGN: XXXXXX  
    X-BAPI-API-KEY: XXXXXX  
    X-BAPI-TIMESTAMP: 1678886400000  
    X-BAPI-RECV-WINDOW: 5000  
    

### Response Example
    
    
    {  
        "retCode": 0,  
        "retMsg": "OK",  
        "result": {  
            "list": [  
                {  
                    "positionId": "1",  
                    "alias": "BTC position",  
                    "ltv": "0",  
                    "marginCallLTV": "0.85",  
                    "delayedLiqLTV": "0.90",  
                    "liqLTV": "0.95",  
                    "delayedLiqTime": "0",  
                    "eMode": "0",  
                    "totalCollateral": "0",  
                    "totalDebt": "0",  
                    "borrowList": [],  
                    "collateralList": []  
                }  
            ]  
        },  
        "retExtInfo": {},  
        "time": 1678886400000  
    }

---

# 查詢普通借貸倉位列表

返回有效的普通倉位，包括 LTV 為零的倉位，按倉位 ID 排序。不傳 `positionId` 時返回所有有效普通倉位。

> 權限: "現貨"  
>  UID 頻率: 5次/秒

### HTTP 請求

GET`/v5/crypto-loan-common/loan-position-list`

### 請求參數

透過 URL 查詢參數傳遞。

參數| 是否必需| 類型| 說明  
---|---|---|---  
positionId| false| string| 可選普通倉位 ID。不傳或傳空字串時，查詢所有有效普通倉位。  
  
### 響應參數

參數| 類型| 說明  
---|---|---  
list| array| 有效普通倉位，按倉位 ID 排序。  
> positionId| string| 普通倉位 ID。  
> alias| string| 已儲存的倉位別名，未設定或已清除時為空字串。  
> ltv| string| 目前倉位 LTV。  
> marginCallLTV| string| 追加抵押品 LTV 閾值。  
> delayedLiqLTV| string| 延遲強平 LTV 閾值。  
> liqLTV| string| 立即強平 LTV 閾值。  
> delayedLiqTime| string| 配置的延遲強平寬限期。  
> eMode| string| 倉位模式，此普通倉位列表中始終為 `0`。  
> totalCollateral| string| 此倉位的抵押品美元價值。  
> totalDebt| string| 此倉位的定期及活期負債美元價值。  
> borrowList| array| 此倉位的借款幣種。  
>> loanCurrency| string| 借款幣種。  
>> flexibleTotalDebt| string| 活期總負債，以借款幣種計價。  
>> flexibleTotalDebtUSD| string| 活期總負債，美元價值。  
>> flexibleHourlyInterestRate| string| 活期每小時利率。  
>> fixedTotalDebt| string| 定期總負債，以借款幣種計價。  
>> fixedTotalDebtUSD| string| 定期總負債，美元價值。  
> collateralList| array| 此倉位的抵押幣種。  
>> currency| string| 抵押幣種。  
>> amount| string| 抵押數量，以抵押幣種計價。  
>> amountUSD| string| 抵押品美元價值。  
>> colRes| string| 此幣種的平台抵押品限制狀態。  
  
### 請求示例

  * HTTP


    
    
    GET /v5/crypto-loan-common/loan-position-list?positionId=1 HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-SIGN: XXXXXX  
    X-BAPI-API-KEY: XXXXXX  
    X-BAPI-TIMESTAMP: 1678886400000  
    X-BAPI-RECV-WINDOW: 5000  
    

### 響應示例
    
    
    {  
        "retCode": 0,  
        "retMsg": "OK",  
        "result": {  
            "list": [  
                {  
                    "positionId": "1",  
                    "alias": "BTC position",  
                    "ltv": "0",  
                    "marginCallLTV": "0.85",  
                    "delayedLiqLTV": "0.90",  
                    "liqLTV": "0.95",  
                    "delayedLiqTime": "0",  
                    "eMode": "0",  
                    "totalCollateral": "0",  
                    "totalDebt": "0",  
                    "borrowList": [],  
                    "collateralList": []  
                }  
            ]  
        },  
        "retExtInfo": {},  
        "time": 1678886400000  
    }