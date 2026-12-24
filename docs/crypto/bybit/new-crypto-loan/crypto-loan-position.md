---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/new-crypto-loan/crypto-loan-position
api_type: REST
updated_at: 2026-12-24 18:57:31.723821
---

# Get Crypto Loan Position

> Permission: "Spot trade"  
>  UID rate limit: 5 req / second

### HTTP Request

GET`/v5/crypto-loan-common/position`

### Request Parameters

Pass these parameters in the URL query string.

Parameter| Required| Type| Comments  
---|---|---|---  
positionId| false| string| Position ID. Omit or pass an empty string to use the default normal position (`1`).  
  
### Response Parameters

Parameter| Type| Comments  
---|---|---  
alias| string| Saved alias for the selected position; empty when unset or cleared.  
marginCallLTV| string| Margin call LTV threshold for the selected position.  
delayedLiqLTV| string| Delayed liquidation LTV threshold for the selected position.  
liqLTV| string| Immediate liquidation LTV threshold for the selected position.  
delayedLiqTime| string| Configured delayed liquidation grace period.  
eMode| string| Position mode: `0`: normal; `1`: E-Mode.  
borrowList| array| Object  
> fixedTotalDebt| string| Total debt of fixed loan (coin)  
> fixedTotalDebtUSD| string| Total debt of fixed loan (USD)  
> flexibleHourlyInterestRate| string| Flebible loan hourly interest rate  
> flexibleTotalDebt| string| Total debt of flexible loan (coin)  
> flexibleTotalDebtUSD| string| Total debt of flexible loan (USD)  
> loanCurrency| string| Loan coin  
collateralList| array| Object  
> amount| string| Collateral amount in coin  
> amountUSD| string| Collateral amount in USD (after tierd collateral ratio calculation)  
> currency| string| Collateral coin  
ltv| string| LTV  
supplyList| array| Object  
> amount| string| Supply amount in coin  
> amountUSD| string| Supply amount in USD  
> currency| string| Supply coin  
totalCollateral| string| Total collateral amount (USD)  
totalDebt| string| Total debt (fixed + flexible, in USD)  
totalSupply| string| Total supply amount (USD)  
colRes| string| Platform level collateral restriction status. `-1`: Unknown. `0`: The restriction is not enabled. `1`: The restriction is not enabled. But the crypto is close to the platform's collateral limit. `2`: The restriction is enabled. Adding collateral, enabling the collateral switch, and switching margin mode will all be rejected. Refer to the [announcement](https://announcements.bybit.com/en/article/platform-collateral-limits-launching-june-2-2026-blt7794f992398fa15f/?category=maintenance_updates) for more details.  
  
### Request Example

  * HTTP
  * Python
  * Node.js


    
    
    GET /v5/crypto-loan-common/position?positionId=1 HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-SIGN: XXXXXX  
    X-BAPI-API-KEY: XXXXXX  
    X-BAPI-TIMESTAMP: 1752628288472  
    X-BAPI-RECV-WINDOW: 5000  
    
    
    
    from pybit.unified_trading import HTTP  
    session = HTTP(  
        testnet=True,  
        api_key="xxxxxxxxxxxxxxxxxx",  
        api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",  
    )  
    print(session.get_position_new_crypto_loan(positionId="1"))  
    
    
    
      
    

### Response Example
    
    
    {  
        "retCode": 0,  
        "retMsg": "ok",  
        "result": {  
            "borrowList": [  
                {  
                    "fixedTotalDebt": "0",  
                    "fixedTotalDebtUSD": "0",  
                    "flexibleHourlyInterestRate": "0.0000001361462",  
                    "flexibleTotalDebt": "0.08800022",  
                    "flexibleTotalDebtUSD": "9355.37",  
                    "loanCurrency": "BTC"  
                },  
                {  
                    "fixedTotalDebt": "0.1",  
                    "fixedTotalDebtUSD": "282.8",  
                    "flexibleHourlyInterestRate": "0.00000188498892",  
                    "flexibleTotalDebt": "0",  
                    "flexibleTotalDebtUSD": "0",  
                    "loanCurrency": "ETH"  
                }  
            ],  
            "collateralList": [  
                {  
                    "amount": "0.12",  
                    "amountUSD": "9930.11",  
                    "currency": "BTC"  
                },  
                {  
                    "amount": "2",  
                    "amountUSD": "4524.81",  
                    "currency": "ETH"  
                },  
                {  
                    "amount": "4002.12",  
                    "amountUSD": "3201.69",  
                    "currency": "USDT"  
                },  
                {  
                    "amount": "1000",  
                    "amountUSD": "724.8",  
                    "currency": "USDC"  
                }  
            ],  
            "ltv": "0.524344",  
            "supplyList": [  
                {  
                    "amount": "800.13041095890410959",  
                    "amountUSD": "800.13",  
                    "currency": "USDT"  
                }  
            ],  
            "totalCollateral": "18381.41",  
            "totalDebt": "9638.17",  
            "totalSupply": "800.13",  
            "colRes": "0",  
            "alias": "BTC position",  
            "marginCallLTV": "0.85",  
            "delayedLiqLTV": "0.90",  
            "liqLTV": "0.95",  
            "delayedLiqTime": "0",  
            "eMode": "0"  
        },  
        "retExtInfo": {},  
        "time": 1752627962000  
    }

---

# 查詢質押借幣持倉

> 權限: "現貨"  
>  頻率: 5次/秒

### HTTP 請求

GET`/v5/crypto-loan-common/position`

### 請求參數

透過 URL 查詢參數傳遞。

參數| 是否必需| 類型| 說明  
---|---|---|---  
positionId| false| string| 倉位 ID。不傳或傳空字串時，使用默認普通倉位（`1`）。  
  
### 響應參數

參數| 類型| 說明  
---|---|---  
alias| string| 所選倉位的別名，未設定或已清除時為空字串。  
marginCallLTV| string| 所選倉位的追加抵押品 LTV 閾值。  
delayedLiqLTV| string| 所選倉位的延遲強平 LTV 閾值。  
liqLTV| string| 所選倉位的立即強平 LTV 閾值。  
delayedLiqTime| string| 配置的延遲強平寬限期。  
eMode| string| 倉位模式：`0`: 普通；`1`: E-Mode。  
borrowList| array| Object  
> fixedTotalDebt| string| 定期借款總負債（幣）  
> fixedTotalDebtUSD| string| 定期借款總負債（美元）  
> flexibleHourlyInterestRate| string| 活期借款每小時利率  
> flexibleTotalDebt| string| 活期借款總負債（幣）  
> flexibleTotalDebtUSD| string| 活期借款總負債（美元）  
> loanCurrency| string| 借款幣種  
collateralList| array| Object  
> amount| string| 抵押金額（幣）  
> amountUSD| string| 抵押金額（USD，經分層抵押率計算後）  
> currency| string| 抵押幣種  
ltv| string| 質押率（LTV）  
supplyList| array| Object  
> amount| string| 出借金額（幣）  
> amountUSD| string| 出借金額（USD）  
> currency| string| 出借幣種  
totalCollateral| string| 抵押總金額（USD）  
totalDebt| string| 總負債金額（定期 + 活期，USD）  
totalSupply| string| 出借總金額（USD）  
colRes| string| 平台層面的抵押品限制狀態。`-1`: 未知。`0`: 未啟用限制。`1`: 未啟用限制，但該幣種已接近平台抵押上限。`2`: 已啟用限制，增加抵押品、開啟抵押開關及切換保證金模式的操作均將被拒絕。詳見[公告](https://announcements.bybit.com/en/article/platform-collateral-limits-launching-june-2-2026-blt7794f992398fa15f/?category=maintenance_updates)。  
  
### 請求示例

  * HTTP
  * Python
  * Node.js


    
    
    GET /v5/crypto-loan-common/position?positionId=1 HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-SIGN: XXXXXX  
    X-BAPI-API-KEY: XXXXXX  
    X-BAPI-TIMESTAMP: 1752628288472  
    X-BAPI-RECV-WINDOW: 5000  
    
    
    
    from pybit.unified_trading import HTTP  
    session = HTTP(  
        testnet=True,  
        api_key="xxxxxxxxxxxxxxxxxx",  
        api_secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",  
    )  
    print(session.get_position_new_crypto_loan(positionId="1"))  
    
    
    
      
    

### 響應示例
    
    
    {  
        "retCode": 0,  
        "retMsg": "ok",  
        "result": {  
            "borrowList": [  
                {  
                    "fixedTotalDebt": "0",  
                    "fixedTotalDebtUSD": "0",  
                    "flexibleHourlyInterestRate": "0.0000001361462",  
                    "flexibleTotalDebt": "0.08800022",  
                    "flexibleTotalDebtUSD": "9355.37",  
                    "loanCurrency": "BTC"  
                },  
                {  
                    "fixedTotalDebt": "0.1",  
                    "fixedTotalDebtUSD": "282.8",  
                    "flexibleHourlyInterestRate": "0.00000188498892",  
                    "flexibleTotalDebt": "0",  
                    "flexibleTotalDebtUSD": "0",  
                    "loanCurrency": "ETH"  
                }  
            ],  
            "collateralList": [  
                {  
                    "amount": "0.12",  
                    "amountUSD": "9930.11",  
                    "currency": "BTC"  
                },  
                {  
                    "amount": "2",  
                    "amountUSD": "4524.81",  
                    "currency": "ETH"  
                },  
                {  
                    "amount": "4002.12",  
                    "amountUSD": "3201.69",  
                    "currency": "USDT"  
                },  
                {  
                    "amount": "1000",  
                    "amountUSD": "724.8",  
                    "currency": "USDC"  
                }  
            ],  
            "ltv": "0.524344",  
            "supplyList": [  
                {  
                    "amount": "800.13041095890410959",  
                    "amountUSD": "800.13",  
                    "currency": "USDT"  
                }  
            ],  
            "totalCollateral": "18381.41",  
            "totalDebt": "9638.17",  
            "totalSupply": "800.13",  
            "colRes": "0",  
            "alias": "BTC position",  
            "marginCallLTV": "0.85",  
            "delayedLiqLTV": "0.90",  
            "liqLTV": "0.95",  
            "delayedLiqTime": "0",  
            "eMode": "0"  
        },  
        "retExtInfo": {},  
        "time": 1752627962000  
    }