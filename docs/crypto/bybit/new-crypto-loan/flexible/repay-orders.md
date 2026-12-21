---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/new-crypto-loan/flexible/repay-orders
api_type: REST
updated_at: 2026-12-21 18:52:19.956796
---

# Get Repayment History

> Permission: "Spot trade"  
>  UID rate limit: 5 req / second

### HTTP Request

GET`/v5/crypto-loan-flexible/repayment-history`

### Request Parameters

Pass these parameters in the URL query string.

Parameter| Required| Type| Comments  
---|---|---|---  
positionId| false| string| Position ID. Omit or pass an empty string to query all positions, including normal and E-Mode positions.  
repayId| false| string| Repayment tranaction ID  
loanCurrency| false| string| Loan coin name  
limit| false| integer| Page size. Default: `20`.  
cursor| false| long| Cursor. Use the `nextPageCursor` token from the response to retrieve the next page of the result set  
  
### Response Parameters

Parameter| Type| Comments  
---|---|---  
list| array| Object  
> positionId| string| Position ID saved on this record. Each item reports its own position when querying all positions.  
> loanCurrency| string| Loan coin  
> repayAmount| string| Repayment amount  
> repayId| string| Repayment transaction ID  
> repayStatus| integer| Repayment status, `1`: success; `2`: processing; `3`: fail  
> repayTime| long| Repay timestamp  
> repayType| integer| Repayment type, `1`: repay by user; `2`: repay by liquidation; `5`: repay by delisting; `6`: repay by delay liquidation; `7`: repay by currency  
nextPageCursor| string| Refer to the `cursor` request parameter  
  
### Request Example

  * HTTP
  * Python
  * Node.js


    
    
    GET /v5/crypto-loan-flexible/repayment-history?loanCurrency=BTC&positionId=1 HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-SIGN: XXXXXX  
    X-BAPI-API-KEY: XXXXXX  
    X-BAPI-TIMESTAMP: 1752570746227  
    X-BAPI-RECV-WINDOW: 5000  
    
    
    
    from pybit.unified_trading import HTTP  
    session = HTTP(  
        testnet=True,  
        api_key="xxxxxxxxxxxxxxxxxx",  
        api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",  
    )  
    print(session.get_repayment_history_flexible_crypto_loan(  
        positionId="1",  
        loanCurrency="BTC",  
    ))  
    
    
    
      
    

### Response Example
    
    
    {  
        "retCode": 0,  
        "retMsg": "ok",  
        "result": {  
            "list": [  
                {  
                    "loanCurrency": "BTC",  
                    "repayAmount": "0.007",  
                    "repayId": "1773",  
                    "repayStatus": 1,  
                    "repayTime": 1752570731274,  
                    "repayType": 1,  
                    "positionId": "1"  
                },  
                {  
                    "loanCurrency": "BTC",  
                    "repayAmount": "0.006",  
                    "repayId": "1772",  
                    "repayStatus": 1,  
                    "repayTime": 1752570726038,  
                    "repayType": 1,  
                    "positionId": "1"  
                },  
                {  
                    "loanCurrency": "BTC",  
                    "repayAmount": "0.005",  
                    "repayId": "1771",  
                    "repayStatus": 1,  
                    "repayTime": 1752569614528,  
                    "repayType": 1,  
                    "positionId": "1"  
                }  
            ],  
            "nextPageCursor": "1769"  
        },  
        "retExtInfo": {},  
        "time": 1752570745493  
    }

---

# 查詢還款歷史

> 權限: "現貨"  
>  頻率: 5次/秒

### HTTP 請求

GET`/v5/crypto-loan-flexible/repayment-history`

### 請求參數

透過 URL 查詢參數傳遞。

參數| 是否必需| 類型| 說明  
---|---|---|---  
positionId| false| string| 倉位 ID。不傳或傳空字串時，查詢所有倉位，包括普通倉位和 E-Mode 倉位。  
repayId| false| string| 還款訂單ID  
loanCurrency| false| string| 借款幣種  
limit| false| integer| 每頁數量。默認：`20`。  
cursor| false| long| 游標，用於分頁  
  
### 響應參數

參數| 類型| 說明  
---|---|---  
list| array| Object  
> positionId| string| 此記錄所屬的倉位 ID。查詢所有倉位時，每筆記錄返回其自身的倉位 ID。  
> loanCurrency| string| 借款幣種  
> repayAmount| string| 還款金額  
> repayId| string| 還款交易 ID  
> repayStatus| integer| 還款狀態，`1`: 成功；`2`: 處理中；`3`: 失敗  
> repayTime| long| 還款時間戳  
> repayType| integer| 還款類型，`1`: 用戶還款；`2`: 強制平倉還款；`5`: 下架還款；`6`: 延期強平還款；`7`: 兌幣還款  
nextPageCursor| string| 下一頁游標  
  
### 請求示例

  * HTTP
  * Python
  * Node.js


    
    
    GET /v5/crypto-loan-flexible/repayment-history?loanCurrency=BTC&positionId=1 HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-SIGN: XXXXXX  
    X-BAPI-API-KEY: XXXXXX  
    X-BAPI-TIMESTAMP: 1752570746227  
    X-BAPI-RECV-WINDOW: 5000  
    
    
    
    from pybit.unified_trading import HTTP  
    session = HTTP(  
        testnet=True,  
        api_key="xxxxxxxxxxxxxxxxxx",  
        api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",  
    )  
    print(session.get_repayment_history_flexible_crypto_loan(  
        positionId="1",  
        loanCurrency="BTC",  
    ))  
    
    
    
      
    

### 響應示例
    
    
    {  
        "retCode": 0,  
        "retMsg": "ok",  
        "result": {  
            "list": [  
                {  
                    "loanCurrency": "BTC",  
                    "repayAmount": "0.007",  
                    "repayId": "1773",  
                    "repayStatus": 1,  
                    "repayTime": 1752570731274,  
                    "repayType": 1,  
                    "positionId": "1"  
                },  
                {  
                    "loanCurrency": "BTC",  
                    "repayAmount": "0.006",  
                    "repayId": "1772",  
                    "repayStatus": 1,  
                    "repayTime": 1752570726038,  
                    "repayType": 1,  
                    "positionId": "1"  
                },  
                {  
                    "loanCurrency": "BTC",  
                    "repayAmount": "0.005",  
                    "repayId": "1771",  
                    "repayStatus": 1,  
                    "repayTime": 1752569614528,  
                    "repayType": 1,  
                    "positionId": "1"  
                }  
            ],  
            "nextPageCursor": "1769"  
        },  
        "retExtInfo": {},  
        "time": 1752570745493  
    }