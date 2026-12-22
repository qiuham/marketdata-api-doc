---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/new-crypto-loan/loan-position
api_type: REST
updated_at: 2026-12-22 18:51:53.808708
---

# Create or Update Normal Loan Position

Omit `positionId` and provide `mode: 0` to create a normal loan position. Provide an existing normal `positionId` to update its alias. An empty `positionId` is invalid.

> Permission: "Spot trade"  
>  UID rate limit: 1 req / second

### HTTP Request

POST`/v5/crypto-loan-common/loan-position`

### Request Parameters

Parameter| Required| Type| Comments  
---|---|---|---  
positionId| false| string| Omit to create a position. Provide an existing normal position ID to update its alias. An empty string is invalid.  
mode| Conditional| integer| Required for creation and must be `0`. Optional for an update, but must be `0` when provided.  
alias| false| string| Optional alias. An empty string clears the alias; omitting it during an update preserves the current alias.  
  
### Response Parameters

Parameter| Type| Comments  
---|---|---  
positionId| string| Created or updated normal position ID.  
mode| integer| Saved position mode; currently `0` for normal positions.  
alias| string| Saved position alias.  
  
### Error Codes

Code| Description  
---|---  
148050| Maximum number of normal loan positions reached.  
148051| Creating an additional loan position is not available for this account.  
148052| Account site does not match request site.  
  
### Request Example

  * HTTP


    
    
    POST /v5/crypto-loan-common/loan-position HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-SIGN: XXXXXX  
    X-BAPI-API-KEY: XXXXXX  
    X-BAPI-TIMESTAMP: 1678886400000  
    X-BAPI-RECV-WINDOW: 5000  
    Content-Type: application/json  
    Content-Length: 46  
      
    {  
        "mode": 0,  
        "alias": "BTC position"  
    }  
    

To update an alias, use the following request body. Pass `"alias": ""` to clear it.
    
    
    {  
        "positionId": "1",  
        "alias": "Long-term position"  
    }  
    

### Response Example
    
    
    {  
        "retCode": 0,  
        "retMsg": "OK",  
        "result": {  
            "positionId": "1",  
            "mode": 0,  
            "alias": "BTC position"  
        },  
        "retExtInfo": {},  
        "time": 1678886400000  
    }

---

# 建立或更新普通借貸倉位

不傳 `positionId` 並提供 `mode: 0` 時，建立普通借貸倉位。傳入現有普通倉位的 `positionId` 時，更新其別名。`positionId` 不可為空字串。

> 權限: "現貨"  
>  UID 頻率: 1次/秒

### HTTP 請求

POST`/v5/crypto-loan-common/loan-position`

### 請求參數

參數| 是否必需| 類型| 說明  
---|---|---|---  
positionId| false| string| 建立倉位時不傳。更新別名時傳入現有普通倉位 ID，不可傳空字串。  
mode| 條件必填| integer| 建立時必填且必須為 `0`。更新時可不傳，若傳入則必須為 `0`。  
alias| false| string| 可選別名。傳空字串可清除別名；更新時不傳則保留目前別名。  
  
### 響應參數

參數| 類型| 說明  
---|---|---  
positionId| string| 建立或更新的普通倉位 ID。  
mode| integer| 已儲存的倉位模式，目前普通倉位為 `0`。  
alias| string| 已儲存的倉位別名。  
  
### 錯誤碼

錯誤碼| 描述  
---|---  
148050| 已達普通借貸倉位數量上限。  
148051| 此帳戶不支援建立額外借貸倉位。  
148052| 帳戶站點與請求站點不匹配。  
  
### 請求示例

  * HTTP


    
    
    POST /v5/crypto-loan-common/loan-position HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-SIGN: XXXXXX  
    X-BAPI-API-KEY: XXXXXX  
    X-BAPI-TIMESTAMP: 1678886400000  
    X-BAPI-RECV-WINDOW: 5000  
    Content-Type: application/json  
    Content-Length: 46  
      
    {  
        "mode": 0,  
        "alias": "BTC position"  
    }  
    

更新別名時，請求內容如下；傳入 `"alias": ""` 可清除別名。
    
    
    {  
        "positionId": "1",  
        "alias": "Long-term position"  
    }  
    

### 響應示例
    
    
    {  
        "retCode": 0,  
        "retMsg": "OK",  
        "result": {  
            "positionId": "1",  
            "mode": 0,  
            "alias": "BTC position"  
        },  
        "retExtInfo": {},  
        "time": 1678886400000  
    }