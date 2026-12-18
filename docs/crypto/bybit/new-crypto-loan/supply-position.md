---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/new-crypto-loan/supply-position
api_type: REST
updated_at: 2026-12-18 18:52:11.925275
---

# Get Supply Position

Returns supply assets aggregated by currency for the current user. When no supply assets exist, returns an empty `supplyList` and `totalSupply` of `"0"`.

> Permission: "Spot trade"  
>  UID rate limit: 5 req / second

### HTTP Request

GET`/v5/crypto-loan-common/supply-position`

### Request Parameters

None

### Response Parameters

Parameter| Type| Comments  
---|---|---  
supplyList| array| Supplied currencies for this user.  
> currency| string| Supplied currency.  
> amount| string| Supplied amount in the currency.  
> amountUSD| string| Supplied amount converted to USD.  
totalSupply| string| Total supply value in USD.  
  
### Request Example

  * HTTP


    
    
    GET /v5/crypto-loan-common/supply-position HTTP/1.1  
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
            "supplyList": [],  
            "totalSupply": "0"  
        },  
        "retExtInfo": {},  
        "time": 1678886400000  
    }

---

# 查詢出借資產持倉

查詢目前用戶按幣種彙總的出借資產。沒有出借資產時，返回空的 `supplyList` 和 `totalSupply: "0"`。

> 權限: "現貨"  
>  UID 頻率: 5次/秒

### HTTP 請求

GET`/v5/crypto-loan-common/supply-position`

### 請求參數

無。

### 響應參數

參數| 類型| 說明  
---|---|---  
supplyList| array| 此用戶的出借資產幣種。  
> currency| string| 出借資產幣種。  
> amount| string| 出借資產數量，以該幣種計價。  
> amountUSD| string| 出借資產美元價值。  
totalSupply| string| 出借資產總美元價值。  
  
### 請求示例

  * HTTP


    
    
    GET /v5/crypto-loan-common/supply-position HTTP/1.1  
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
            "supplyList": [],  
            "totalSupply": "0"  
        },  
        "retExtInfo": {},  
        "time": 1678886400000  
    }