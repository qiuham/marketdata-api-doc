---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/new-crypto-loan/fixed/borrow
api_type: REST
updated_at: 2026-12-25 18:56:45.101680
---

# Create Borrow Order

> Permission: "Spot trade"  
>  UID rate limit: 1 req / second

info

  * The loan funds are released to the Funding wallet.
  * The collateral funds are deducted from the Funding wallet, so make sure you have enough collateral amount in the Funding wallet.



### HTTP Request

POST`/v5/crypto-loan-fixed/borrow`

### Request Parameters

Parameter| Required| Type| Comments  
---|---|---|---  
positionId| false| string| Position ID. Omit or pass an empty string to use the default normal position (`1`).  
orderCurrency| **true**|  string| Currency to borrow  
orderAmount| **true**|  string| Amount to borrow  
annualRate| **true**|  string| Customizable annual interest rate, e.g., `0.02` means 2%  
term| **true**|  string| Fixed term `7`: 7 days; `14`: 14 days; `30`: 30 days; `90`: 90 days; `180`: 180 days  
autoRepay| false| string| Deprecated. Enable Auto-Repay to have assets in your Funding Account automatically repay your loan upon Borrowing order expiration, preventing overdue penalties. Ensure your Funding Account maintains sufficient amount for repayment to avoid automatic repayment failures.  
`"true"`: enable, default; `"false"`: disable  
repayType| false| string| `1`:Auto Repayment (default); Enable "Auto Repayment" to automatically repay your loan using assets in your funding account when it dues, avoiding overdue penalties. `2`:Transfer to flexible loan  
strategyType| false| string| `PARTIAL`: Allow partial fill (default); `FULL`: Full fill only  
collateralList| false| array<object>| Collateral coin list, supports putting up to 100 currency in the array  
> currency| false| string| Currency used to mortgage  
> amount| false| string| Amount to mortgage  
  
### Response Parameters

Parameter| Type| Comments  
---|---|---  
orderId| string| Loan order ID  
  
### Error Codes

Code| Description  
---|---  
148052| Account site does not match request site.  
148053| This collateral asset is already used in another loan position.  
  
### Request Example

  * HTTP
  * Python
  * Node.js


    
    
    POST /v5/crypto-loan-fixed/borrow HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-SIGN: XXXXXX  
    X-BAPI-API-KEY: XXXXXX  
    X-BAPI-TIMESTAMP: 1752633649752  
    X-BAPI-RECV-WINDOW: 5000  
    Content-Type: application/json  
    Content-Length: 231  
      
    {  
        "positionId": "1",  
        "orderCurrency": "ETH",  
        "orderAmount": "1.5",  
        "annualRate": "0.022",  
        "term": "30",  
        "autoRepay": "true",  
        "collateralList": {  
            "currency": "BTC",  
            "amount": "0.1"  
        }  
    }  
    
    
    
    from pybit.unified_trading import HTTP  
    session = HTTP(  
        testnet=True,  
        api_key="xxxxxxxxxxxxxxxxxx",  
        api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",  
    )  
    print(session.borrow_fixed_crypto_loan(  
        positionId="1",  
        loanCurrency="ETH",  
        loanAmount="1.5",  
        annualRate="0.022",  
        term="30",  
        autoRepay="true",  
        collateralList={  
            "currency": "BTC",  
            "amount": "0.1",  
        },  
    ))  
    
    
    
      
    

### Response Example
    
    
    {  
        "retCode": 0,  
        "retMsg": "ok",  
        "result": {  
            "orderId": "13007"  
        },  
        "retExtInfo": {},  
        "time": 1752633650147  
    }

---

# 創建借款單

> 權限: "現貨"  
>  頻率: 1次/秒

信息

  * 借款發放到資金帳戶
  * 質押金將從資金帳戶扣減, 因此確保資金帳戶有足額質押幣種



### HTTP 請求

POST`/v5/crypto-loan-fixed/borrow`

### 請求參數

參數| 是否必需| 類型| 說明  
---|---|---|---  
positionId| false| string| 倉位 ID。不傳或傳空字串時，使用默認普通倉位（`1`）。  
orderCurrency| **true**|  string| 借入幣種  
orderAmount| **true**|  string| 借入金額  
annualRate| **true**|  string| 可自訂年利率，例如 `0.02` 表示 2%  
term| **true**|  string| 固定期限 `7`: 7 天；`14`: 14 天；`30`: 30 天；`90`: 90 天；`180`: 180 天  
autoRepay| false| string| 已廢棄。啟用「自動還款」可在借款訂單到期時，自動使用資金帳戶中的資產還款，以避免逾期罰款。請確保資金帳戶中有足夠金額，以避免自動還款失敗。  
`"true"`：啟用，預設值；`"false"`：停用  
repayType| false| string| `1`:自動還款. (默认值); 啟用「自動還款」可在藉款訂單到期時，自動使用資金帳戶中的資產還款，以避免逾期罰款; `2`:轉活期;  
strategyType| false| string| `PARTIAL`: 允許部分成交（預設）；`FULL`: 僅允許全部成交  
collateralList| false| array<object>| 抵押幣種清單，最多支持陣列中放入 100 種幣種  
> currency| false| string| 用於抵押的幣種  
> amount| false| string| 抵押金額  
  
### 響應參數

參數| 類型| 說明  
---|---|---  
orderId| string| 借款單ID  
  
### 錯誤碼

錯誤碼| 描述  
---|---  
148052| 帳戶站點與請求站點不匹配。  
148053| 此抵押資產已用於另一個借貸倉位。  
  
### 請求示例

  * HTTP
  * Python
  * Node.js


    
    
    POST /v5/crypto-loan-fixed/borrow HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-SIGN: XXXXXX  
    X-BAPI-API-KEY: XXXXXX  
    X-BAPI-TIMESTAMP: 1752633649752  
    X-BAPI-RECV-WINDOW: 5000  
    Content-Type: application/json  
    Content-Length: 231  
      
    {  
        "positionId": "1",  
        "orderCurrency": "ETH",  
        "orderAmount": "1.5",  
        "annualRate": "0.022",  
        "term": "30",  
        "autoRepay": "true",  
        "collateralList": {  
            "currency": "BTC",  
            "amount": "0.1"  
        }  
    }  
    
    
    
    from pybit.unified_trading import HTTP  
    session = HTTP(  
        testnet=True,  
        api_key="xxxxxxxxxxxxxxxxxx",  
        api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",  
    )  
    print(session.borrow_fixed_crypto_loan(  
        positionId="1",  
        loanCurrency="ETH",  
        loanAmount="1.5",  
        annualRate="0.022",  
        term="30",  
        autoRepay="true",  
        collateralList={  
            "currency": "BTC",  
            "amount": "0.1",  
        },  
    ))  
    
    
    
      
    

### 響應示例
    
    
    {  
        "retCode": 0,  
        "retMsg": "ok",  
        "result": {  
            "orderId": "13007"  
        },  
        "retExtInfo": {},  
        "time": 1752633650147  
    }