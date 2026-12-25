---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/new-crypto-loan/flexible/unpaid-loan-order
api_type: REST
updated_at: 2026-12-25 18:56:52.973939
---

# Get Flexible Loans

Query for your ongoing loans

> Permission: "Spot trade"  
>  UID rate limit: 5 req / second

### HTTP Request

GET`/v5/crypto-loan-flexible/ongoing-coin`

### Request Parameters

Pass these parameters in the URL query string.

Parameter| Required| Type| Comments  
---|---|---|---  
positionId| false| string| Position ID. Omit or pass an empty string to query all positions, including normal and E-Mode positions.  
loanCurrency| false| string| Loan coin name  
  
### Response Parameters

Parameter| Type| Comments  
---|---|---  
list| array| Object  
> positionId| string| Position ID saved on this record. Each item reports its own position when querying all positions.  
> hourlyInterestRate| string| Latest hourly flexible interest rate  
> loanCurrency| string| Loan coin  
> totalDebt| string| Unpaid principal and interest  
> unpaidAmount| string| Unpaid principal  
> unpaidInterest| string| Unpaid interest  
  
### Request Example

  * HTTP
  * Python
  * Node.js


    
    
    GET /v5/crypto-loan-flexible/ongoing-coin?loanCurrency=BTC&positionId=1 HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-SIGN: XXXXXX  
    X-BAPI-API-KEY: XXXXXX  
    X-BAPI-TIMESTAMP: 1752570124973  
    X-BAPI-RECV-WINDOW: 5000  
    
    
    
    from pybit.unified_trading import HTTP  
    session = HTTP(  
        testnet=True,  
        api_key="xxxxxxxxxxxxxxxxxx",  
        api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",  
    )  
    print(session.get_flexible_loans_flexible_crypto_loan(  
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
                    "hourlyInterestRate": "0.0000018847396",  
                    "loanCurrency": "ETH",  
                    "totalDebt": "0.10000019",  
                    "unpaidAmount": "0.1",  
                    "unpaidInterest": "0.00000019",  
                    "positionId": "1"  
                }  
            ]  
        },  
        "retExtInfo": {},  
        "time": 1760452029499  
    }

---

# 查詢借款中信息

> 權限: "現貨"  
>  頻率: 5次/秒

### HTTP 請求

GET`/v5/crypto-loan-flexible/ongoing-coin`

### 請求參數

透過 URL 查詢參數傳遞。

參數| 是否必需| 類型| 說明  
---|---|---|---  
positionId| false| string| 倉位 ID。不傳或傳空字串時，查詢所有倉位，包括普通倉位和 E-Mode 倉位。  
loanCurrency| false| string| 借款幣種  
  
### 響應參數

參數| 類型| 說明  
---|---|---  
list| array| Object  
> positionId| string| 此記錄所屬的倉位 ID。查詢所有倉位時，每筆記錄返回其自身的倉位 ID。  
> hourlyInterestRate| string| 最新每小時彈性利率  
> loanCurrency| string| 借款幣種  
> totalDebt| string| 未償還本金與利息總額  
> unpaidAmount| string| 未償還本金  
> unpaidInterest| string| 未償還利息  
  
### 請求示例

  * HTTP
  * Python
  * Node.js


    
    
    GET /v5/crypto-loan-flexible/ongoing-coin?loanCurrency=BTC&positionId=1 HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-SIGN: XXXXXX  
    X-BAPI-API-KEY: XXXXXX  
    X-BAPI-TIMESTAMP: 1752570124973  
    X-BAPI-RECV-WINDOW: 5000  
    
    
    
    from pybit.unified_trading import HTTP  
    session = HTTP(  
        testnet=True,  
        api_key="xxxxxxxxxxxxxxxxxx",  
        api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",  
    )  
    print(session.get_flexible_loans_flexible_crypto_loan(  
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
                    "hourlyInterestRate": "0.0000018847396",  
                    "loanCurrency": "ETH",  
                    "totalDebt": "0.10000019",  
                    "unpaidAmount": "0.1",  
                    "unpaidInterest": "0.00000019",  
                    "positionId": "1"  
                }  
            ]  
        },  
        "retExtInfo": {},  
        "time": 1760452029499  
    }