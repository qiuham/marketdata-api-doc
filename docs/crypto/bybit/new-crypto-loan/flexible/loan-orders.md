---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/new-crypto-loan/flexible/loan-orders
api_type: REST
updated_at: 2026-12-25 18:56:50.934709
---

# Get Borrowing History

> Permission: "Spot trade"  
>  UID rate limit: 5 req / second

### HTTP Request

GET`/v5/crypto-loan-flexible/borrow-history`

### Request Parameters

Pass these parameters in the URL query string.

Parameter| Required| Type| Comments  
---|---|---|---  
positionId| false| string| Position ID. Omit or pass an empty string to query all positions, including normal and E-Mode positions.  
orderId| false| string| Loan order ID  
loanCurrency| false| string| Loan coin name  
limit| false| integer| Page size. Default: `20`.  
cursor| false| long| Cursor. Use the `nextPageCursor` token from the response to retrieve the next page of the result set  
  
### Response Parameters

Parameter| Type| Comments  
---|---|---  
list| array| Object  
> positionId| string| Position ID saved on this record. Each item reports its own position when querying all positions.  
> borrowTime| long| The timestamp to borrow  
> initialLoanAmount| string| Loan amount  
> loanCurrency| string| Loan coin  
> orderId| string| Loan order ID  
> status| integer| Loan order status `1`: success; `2`: processing; `3`: fail  
nextPageCursor| string| Refer to the `cursor` request parameter  
  
### Request Example

  * HTTP
  * Python
  * Node.js


    
    
    GET /v5/crypto-loan-flexible/borrow-history?limit=2&positionId=1 HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-SIGN: XXXXXX  
    X-BAPI-API-KEY: XXXXXX  
    X-BAPI-TIMESTAMP: 1752570519918  
    X-BAPI-RECV-WINDOW: 5000  
    
    
    
    from pybit.unified_trading import HTTP  
    session = HTTP(  
        testnet=True,  
        api_key="xxxxxxxxxxxxxxxxxx",  
        api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",  
    )  
    print(session.get_borrowing_history_flexible_crypto_loan(  
        positionId="1",  
        limit=2,  
    ))  
    
    
    
      
    

### Response Example
    
    
    {  
        "retCode": 0,  
        "retMsg": "ok",  
        "result": {  
            "list": [  
                {  
                    "borrowTime": 1752569950643,  
                    "initialLoanAmount": "0.006",  
                    "loanCurrency": "BTC",  
                    "orderId": "1364",  
                    "status": 1,  
                    "positionId": "1"  
                },  
                {  
                    "borrowTime": 1752569209643,  
                    "initialLoanAmount": "0.1",  
                    "loanCurrency": "BTC",  
                    "orderId": "1363",  
                    "status": 1,  
                    "positionId": "1"  
                }  
            ],  
            "nextPageCursor": "1363"  
        },  
        "retExtInfo": {},  
        "time": 1752570519414  
    }

---

# 查詢借款歷史

> 權限: "現貨"  
>  頻率: 5次/秒

### HTTP 請求

GET`/v5/crypto-loan-flexible/borrow-history`

### 請求參數

透過 URL 查詢參數傳遞。

參數| 是否必需| 類型| 說明  
---|---|---|---  
positionId| false| string| 倉位 ID。不傳或傳空字串時，查詢所有倉位，包括普通倉位和 E-Mode 倉位。  
orderId| false| string| 借款單ID  
loanCurrency| false| string| 借款幣種  
limit| false| integer| 每頁數量。默認：`20`。  
cursor| false| long| 游標，用於分頁  
  
### 響應參數

參數| 類型| 說明  
---|---|---  
list| array| Object  
> positionId| string| 此記錄所屬的倉位 ID。查詢所有倉位時，每筆記錄返回其自身的倉位 ID。  
> borrowTime| long| 借款時間戳  
> initialLoanAmount| string| 借款金額  
> loanCurrency| string| 借款幣種  
> orderId| string| 借款訂單ID  
> status| integer| 借款訂單狀態 `1`: 成功；`2`: 處理中；`3`: 失敗  
nextPageCursor| string| 下一頁游標  
  
### 請求示例

  * HTTP
  * Python
  * Node.js


    
    
    GET /v5/crypto-loan-flexible/borrow-history?limit=2&positionId=1 HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-SIGN: XXXXXX  
    X-BAPI-API-KEY: XXXXXX  
    X-BAPI-TIMESTAMP: 1752570519918  
    X-BAPI-RECV-WINDOW: 5000  
    
    
    
    from pybit.unified_trading import HTTP  
    session = HTTP(  
        testnet=True,  
        api_key="xxxxxxxxxxxxxxxxxx",  
        api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",  
    )  
    print(session.get_borrowing_history_flexible_crypto_loan(  
        positionId="1",  
        limit=2,  
    ))  
    
    
    
      
    

### 響應示例
    
    
    {  
        "retCode": 0,  
        "retMsg": "ok",  
        "result": {  
            "list": [  
                {  
                    "borrowTime": 1752569950643,  
                    "initialLoanAmount": "0.006",  
                    "loanCurrency": "BTC",  
                    "orderId": "1364",  
                    "status": 1,  
                    "positionId": "1"  
                },  
                {  
                    "borrowTime": 1752569209643,  
                    "initialLoanAmount": "0.1",  
                    "loanCurrency": "BTC",  
                    "orderId": "1363",  
                    "status": 1,  
                    "positionId": "1"  
                }  
            ],  
            "nextPageCursor": "1363"  
        },  
        "retExtInfo": {},  
        "time": 1752570519414  
    }