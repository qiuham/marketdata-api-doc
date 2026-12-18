---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/new-crypto-loan/fixed/borrow-contract
api_type: REST
updated_at: 2026-12-18 18:52:04.850026
---

# Get Borrow Contract Info

> Permission: "Spot trade"  
>  UID rate limit: 5 req / second

### HTTP Request

GET`/v5/crypto-loan-fixed/borrow-contract-info`

### Request Parameters

Pass these parameters in the URL query string.

Parameter| Required| Type| Comments  
---|---|---|---  
positionId| false| string| Position ID. Omit or pass an empty string to query all positions, including normal and E-Mode positions.  
orderId| false| string| Loan order ID  
loanId| false| string| Loan ID  
orderCurrency| false| string| Loan coin name  
term| false| string| Fixed term `7`: 7 days; `14`: 14 days; `30`: 30 days; `90`: 90 days; `180`: 180 days  
limit| false| integer| Limit for data size per page. [`1`, `100`]. Default: `10`  
cursor| false| long| Cursor. Use the `nextPageCursor` token from the response to retrieve the next page of the result set  
  
### Response Parameters

Parameter| Type| Comments  
---|---|---  
list| array| Object  
> positionId| string| Position ID saved on this record. Each item reports its own position when querying all positions.  
> annualRate| string| Annual interest rate as a decimal string.  
> autoRepay| string| Deprecated. `"true"` when repayType is `1`; `"false"` otherwise.  
> borrowCurrency| string| Loan coin  
> borrowTime| string| Contract creation time in Unix milliseconds, encoded as a string.  
> interestPaid| string| Interest amount recorded on the contract, in the borrowed currency.  
> loanId| string| Loan contract ID  
> orderId| string| Loan order ID  
> repaymentTime| string| Contract due time in Unix milliseconds, encoded as a string.  
> residualPenaltyInterest| string| Remaining unpaid penalty interest in the borrowed currency.  
> residualPrincipal| string| Remaining unpaid principal in the borrowed currency.  
> status| integer| Contract status: `0`: other; `1`: borrowing; `2`: repaid or liquidated; `3`: overdue.  
> term| string| Fixed term `7`: 7 days; `14`: 14 days; `30`: 30 days; `90`: 90 days; `180`: 180 days  
> repayType| string| Repayment setting: `0`: none; `1`: automatic repayment; `2`: transfer to flexible loan.  
nextPageCursor| string| Cursor for the next request. Empty for an exact orderId query or an empty result.  
  
### Request Example

  * HTTP
  * Python
  * Node.js


    
    
    GET /v5/crypto-loan-fixed/borrow-contract-info?orderCurrency=ETH&positionId=1 HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-SIGN: XXXXXX  
    X-BAPI-API-KEY: XXXXXX  
    X-BAPI-TIMESTAMP: 1752652691909  
    X-BAPI-RECV-WINDOW: 5000  
    
    
    
    from pybit.unified_trading import HTTP  
    session = HTTP(  
        testnet=True,  
        api_key="xxxxxxxxxxxxxxxxxx",  
        api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",  
    )  
    print(session.get_borrowing_contract_info_fixed_crypto_loan(  
        positionId="1",  
        orderCurrency="ETH",  
    ))  
    
    
    
      
    

### Response Example
    
    
    {  
        "retCode": 0,  
        "retMsg": "ok",  
        "result": {  
            "list": [  
                {  
                    "annualRate": "0.022",  
                    "autoRepay": "true",  
                    "borrowCurrency": "ETH",  
                    "borrowTime": "1752633756068",  
                    "interestPaid": "0.002531506849315069",  
                    "loanId": "571",  
                    "orderId": "13007",  
                    "repayType": "1",  
                    "repaymentTime": "1755225756068",  
                    "residualPenaltyInterest": "0",  
                    "residualPrincipal": "1.4",  
                    "status": 1,  
                    "term": "30",  
                    "positionId": "1"  
                },  
                {  
                    "annualRate": "0.022",  
                    "autoRepay": "true",  
                    "borrowCurrency": "ETH",  
                    "borrowTime": "1752633696068",  
                    "interestPaid": "0.00018082191780822",  
                    "loanId": "570",  
                    "orderId": "13007",  
                    "repayType": "1",  
                    "repaymentTime": "1755225696068",  
                    "residualPenaltyInterest": "0",  
                    "residualPrincipal": "0.1",  
                    "status": 1,  
                    "term": "30",  
                    "positionId": "1"  
                }  
            ],  
            "nextPageCursor": "568"  
        },  
        "retExtInfo": {},  
        "time": 1752652692603  
    }

---

# 查詢借款合同

> 權限: "現貨"  
>  頻率: 5次/秒

### HTTP 請求

GET`/v5/crypto-loan-fixed/borrow-contract-info`

### 請求參數

透過 URL 查詢參數傳遞。

參數| 是否必需| 類型| 說明  
---|---|---|---  
positionId| false| string| 倉位 ID。不傳或傳空字串時，查詢所有倉位，包括普通倉位和 E-Mode 倉位。  
orderId| false| string| 借款訂單ID  
loanId| false| string| 借款合同ID  
orderCurrency| false| string| 借款幣種  
term| false| string| 借款期限 `7`: 7天; `14`: 14天; `30`: 30天; `90`: 90天; `180`: 180天  
limit| false| integer| 每頁數量限制. [`1`, `100`]. 默認: `10`  
cursor| false| long| 游標，用於分頁  
  
### 響應參數

參數| 類型| 說明  
---|---|---  
list| array| Object  
> positionId| string| 此記錄所屬的倉位 ID。查詢所有倉位時，每筆記錄返回其自身的倉位 ID。  
> annualRate| string| 年化利率，以十進位字串表示。  
> autoRepay| string| 已廢棄。repayType 為 `1` 時為 `"true"`，否則為 `"false"`。  
> borrowCurrency| string| 借款幣種  
> borrowTime| string| 合同建立時間，Unix 毫秒時間戳，以字串表示。  
> interestPaid| string| 合同記錄的利息金額，以借款幣種計價。  
> loanId| string| 借款合同ID  
> orderId| string| 借款訂單ID  
> repaymentTime| string| 合同到期時間，Unix 毫秒時間戳，以字串表示。  
> residualPenaltyInterest| string| 剩餘未付罰息，以借款幣種計價。  
> residualPrincipal| string| 剩餘未付本金，以借款幣種計價。  
> status| integer| 合同狀態：`0`: 其他；`1`: 借款中；`2`: 已還款或已強平；`3`: 逾期。  
> term| string| 固定期限 `7`: 7 天；`14`: 14 天；`30`: 30 天；`90`: 90 天；`180`: 180 天  
> repayType| string| 還款設定：`0`: 不自動還款；`1`: 自動還款；`2`: 轉活期借款。  
nextPageCursor| string| 下一次請求的游標。精確查詢 orderId 或結果為空時返回空字串。  
  
### 請求示例

  * HTTP
  * Python
  * Node.js


    
    
    GET /v5/crypto-loan-fixed/borrow-contract-info?orderCurrency=ETH&positionId=1 HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-SIGN: XXXXXX  
    X-BAPI-API-KEY: XXXXXX  
    X-BAPI-TIMESTAMP: 1752652691909  
    X-BAPI-RECV-WINDOW: 5000  
    
    
    
    from pybit.unified_trading import HTTP  
    session = HTTP(  
        testnet=True,  
        api_key="xxxxxxxxxxxxxxxxxx",  
        api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",  
    )  
    print(session.get_borrowing_contract_info_fixed_crypto_loan(  
        positionId="1",  
        orderCurrency="ETH",  
    ))  
    
    
    
      
    

### 響應示例
    
    
    {  
        "retCode": 0,  
        "retMsg": "ok",  
        "result": {  
            "list": [  
                {  
                    "annualRate": "0.022",  
                    "autoRepay": "true",  
                    "borrowCurrency": "ETH",  
                    "borrowTime": "1752633756068",  
                    "interestPaid": "0.002531506849315069",  
                    "loanId": "571",  
                    "orderId": "13007",  
                    "repayType": "1",  
                    "repaymentTime": "1755225756068",  
                    "residualPenaltyInterest": "0",  
                    "residualPrincipal": "1.4",  
                    "status": 1,  
                    "term": "30",  
                    "positionId": "1"  
                },  
                {  
                    "annualRate": "0.022",  
                    "autoRepay": "true",  
                    "borrowCurrency": "ETH",  
                    "borrowTime": "1752633696068",  
                    "interestPaid": "0.00018082191780822",  
                    "loanId": "570",  
                    "orderId": "13007",  
                    "repayType": "1",  
                    "repaymentTime": "1755225696068",  
                    "residualPenaltyInterest": "0",  
                    "residualPrincipal": "0.1",  
                    "status": 1,  
                    "term": "30",  
                    "positionId": "1"  
                }  
            ],  
            "nextPageCursor": "568"  
        },  
        "retExtInfo": {},  
        "time": 1752652692603  
    }