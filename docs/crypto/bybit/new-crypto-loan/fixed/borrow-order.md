---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/new-crypto-loan/fixed/borrow-order
api_type: REST
updated_at: 2026-12-21 18:52:14.174088
---

# Get Borrow Order Info

> Permission: "Spot trade"  
>  UID rate limit: 5 req / second

### HTTP Request

GET`/v5/crypto-loan-fixed/borrow-order-info`

### Request Parameters

Pass these parameters in the URL query string.

Parameter| Required| Type| Comments  
---|---|---|---  
positionId| false| string| Position ID. Omit or pass an empty string to query all positions, including normal and E-Mode positions.  
orderId| false| string| Loan order ID  
orderCurrency| false| string| Loan coin name  
state| false| string| Borrow order status, `1`: matching; `2`: partially filled and cancelled; `3`: Fully filled; `4`: Cancelled  
term| false| string| Fixed term `7`: 7 days; `14`: 14 days; `30`: 30 days; `90`: 90 days; `180`: 180 days  
limit| false| integer| Limit for data size per page. [`1`, `100`]. Default: `10`  
cursor| false| long| Cursor. Use the `nextPageCursor` token from the response to retrieve the next page of the result set  
  
### Response Parameters

Parameter| Type| Comments  
---|---|---  
list| array| Object  
> positionId| string| Position ID saved on this record. Each item reports its own position when querying all positions.  
> annualRate| string| Annual rate for the borrowing  
> orderId| long| Loan order ID  
> orderTime| string| Order created time  
> filledQty| string| Filled qty  
> orderQty| string| Order qty  
> orderCurrency| string| Coin name  
> state| integer| Borrow order status, `1`: matching; `2`: partially filled and cancelled; `3`: Fully filled; `4`: Cancelled; `5`: fail  
> term| integer| Fixed term `7`: 7 days; `14`: 14 days; `30`: 30 days; `90`: 90 days; `180`: 180 days  
> repayType| string| `1`:Auto Repayment; `2`:Transfer to flexible loan; `0`: No Automatic Repayment. Compatible with existing orders;  
> strategyType| string| `PARTIAL`: Allow partial fill; `FULL`: Full fill only. Default: `"PARTIAL"`  
nextPageCursor| string| Refer to the `cursor` request parameter  
  
### Request Example

  * HTTP
  * Python
  * Node.js


    
    
    GET /v5/crypto-loan-fixed/borrow-order-info?orderId=13010&positionId=1 HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-SIGN: XXXXXX  
    X-BAPI-API-KEY: XXXXXX  
    X-BAPI-TIMESTAMP: 1752655239825  
    X-BAPI-RECV-WINDOW: 5000  
    
    
    
    from pybit.unified_trading import HTTP  
    session = HTTP(  
        testnet=True,  
        api_key="xxxxxxxxxxxxxxxxxx",  
        api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",  
    )  
    print(session.get_borrowing_orders_fixed_crypto_loan(  
        positionId="1",  
        orderId="13010"  
    ))  
    
    
    
      
    

### Response Example
    
    
    {  
        "retCode": 0,  
        "retMsg": "ok",  
        "result": {  
            "list": [  
                {  
                    "annualRate": "0.01",  
                    "filledQty": "0",  
                    "orderCurrency": "MANA",  
                    "orderId": 13010,  
                    "orderQty": "2000",  
                    "orderTime": "1752654035179",  
                    "repayType": "2",  
                    "state": 1,  
                    "term": 30,  
                    "positionId": "1"  
                }  
            ],  
            "nextPageCursor": ""  
        },  
        "retExtInfo": {},  
        "time": 1752655241090  
    }

---

# 查詢個人借款訂單

> 權限: "現貨"  
>  頻率: 5次/秒

### HTTP 請求

GET`/v5/crypto-loan-fixed/borrow-order-info`

### 請求參數

透過 URL 查詢參數傳遞。

參數| 是否必需| 類型| 說明  
---|---|---|---  
positionId| false| string| 倉位 ID。不傳或傳空字串時，查詢所有倉位，包括普通倉位和 E-Mode 倉位。  
orderId| false| string| 借款訂單 ID  
orderCurrency| false| string| 借款幣種名稱  
state| false| string| 借款訂單狀態，`1`: 等待匹配; `2`: 部分成交並已取消；`3`: 全部成交；`4`: 已取消  
term| false| string| 固定期限 `7`: 7 天；`14`: 14 天；`30`: 30 天；`90`: 90 天；`180`: 180 天  
limit| false| integer| 每頁數量限制. [`1`, `100`]. 默認: `10`  
cursor| false| long| 游標，用於分頁  
  
### 響應參數

參數| 類型| 說明  
---|---|---  
list| array| Object  
> positionId| string| 此記錄所屬的倉位 ID。查詢所有倉位時，每筆記錄返回其自身的倉位 ID。  
> annualRate| string| 借款年化利率  
> orderId| long| 借款訂單 ID  
> orderTime| string| 訂單建立時間  
> filledQty| string| 成交數量  
> orderQty| string| 訂單數量  
> orderCurrency| string| 幣種名稱  
> state| integer| 借款訂單狀態，`1`: 等待匹配；`2`: 部分成交並已取消；`3`: 全部成交；`4`: 已取消；`5`: 失敗  
> term| integer| 固定期限 `7`: 7 天；`14`: 14 天；`30`: 30 天；`90`: 90 天；`180`: 180 天  
> repayType| string| `1`:自動還款; `2`:轉活期; `0`: 不自動還款. 兼容存量訂單;  
> strategyType| string| `PARTIAL`: 允許部分成交（預設）；`FULL`: 僅允許全部成交  
nextPageCursor| string| 下一頁游標  
  
### 請求示例

  * HTTP
  * Python
  * Node.js


    
    
    GET /v5/crypto-loan-fixed/borrow-order-info?orderId=13010&positionId=1 HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-SIGN: XXXXXX  
    X-BAPI-API-KEY: XXXXXX  
    X-BAPI-TIMESTAMP: 1752655239825  
    X-BAPI-RECV-WINDOW: 5000  
    
    
    
      
    
    
    
      
    

### 響應示例
    
    
    {  
        "retCode": 0,  
        "retMsg": "ok",  
        "result": {  
            "list": [  
                {  
                    "annualRate": "0.01",  
                    "filledQty": "0",  
                    "orderCurrency": "MANA",  
                    "orderId": 13010,  
                    "orderQty": "2000",  
                    "orderTime": "1752654035179",  
                    "repayType": "2",  
                    "state": 1,  
                    "term": 30,  
                    "positionId": "1"  
                }  
            ],  
            "nextPageCursor": ""  
        },  
        "retExtInfo": {},  
        "time": 1752655241090  
    }