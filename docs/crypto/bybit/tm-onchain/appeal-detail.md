---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/tm-onchain/appeal-detail
api_type: REST
updated_at: 2026-12-10 18:56:09.856514
---

# Get Appeal Detail

Get the list of materials that need to be submitted for a specific appeal. **Up to 10 requests per second**

### HTTP Request

GET`/v5/compliance/appeal/detail`

### Request Parameters

Parameter| Required| Type| Comments  
---|---|---|---  
appealId| **true**|  string| Appeal ID, obtained from the [list endpoint](/docs/v5/tm-onchain/appeal-list) or the [WebSocket push](/docs/v5/tm-onchain/ws-appeal)  
  
### Response Parameters

Parameter| Type| Comments  
---|---|---  
appealId| string| Unique appeal ID  
[appealType](/docs/v5/enum#tm-onchain-appealtype)| string| Appeal type: `TM_Onchain` / `TM_Onchain_KYB`  
[status](/docs/v5/enum#tm-onchain-resultstatus)| string| Appeal status enum  
createdAt| string| Appeal creation time (Unix seconds)  
documents| array<object>| List of materials to submit, in the suggested filling order  
> documentCode| string| Unique material code, echoed as-is on submit  
> [styleBox](/docs/v5/enum#tm-onchain-stylebox)| string| Form type enum, determines which field to use on submit  
> title| string| Material title (English)  
relatedOrder| array<object>| Related order info  
> orderId| string| Order ID  
> amount| string| Order amount with currency  
> bizType| string| Business type  
> paymentMethod| string| Payment method  
> date| string| Order creation time (UTC)  
> merchantName| string| Merchant name  
> goodsName| string| Goods name  
> requestId| string| requestId  
  
* * *

### Request Example
    
    
    GET /v5/compliance/appeal/detail?appealId=01K599X8PGM0HYJCWFR6CSN3ZD HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-API-KEY: xxxxxxxxxxxxxxxxxx  
    X-BAPI-TIMESTAMP: 1787053595000  
    X-BAPI-RECV-WINDOW: 5000  
    X-BAPI-SIGN: XXXXX  
    

### Response Example
    
    
    {  
        "retCode": 0,  
        "retMsg": "",  
        "result": {  
            "appealId": "01K599X8PGM0HYJCWFR6CSN3ZD",  
            "appealType": "TM_Onchain",  
            "status": "PENDING",  
            "createdAt": "1787053595",  
            "documents": [  
                {  
                    "documentCode": "OnchainAttachScreenshot",  
                    "styleBox": "UPLOAD",  
                    "title": "Please upload screenshots of your withdrawal transaction"  
                },  
                {  
                    "documentCode": "OnchainTransactionPurpose",  
                    "styleBox": "SELECT",  
                    "title": "Purpose of the transaction"  
                }  
            ],  
            "relatedOrder": []  
        },  
        "retExtInfo": {},  
        "time": 1787053595200  
    }

---

# 獲取工單詳情

獲取指定工單需要提交的材料清單。**每秒最多 10 次請求**

### HTTP請求

GET`/v5/compliance/appeal/detail`

### 請求參數

參數| 是否必需| 類型| 說明  
---|---|---|---  
appealId| **true**|  string| 工單 ID，取自 [列表接口](/docs/zh-TW/v5/tm-onchain/appeal-list) 或 [WebSocket 推送](/docs/zh-TW/v5/tm-onchain/ws-appeal)  
  
### 響應參數

參數| 類型| 說明  
---|---|---  
appealId| string| 工單唯一 ID  
[appealType](/docs/zh-TW/v5/enum#tm-onchain-appealtype)| string| 工單類型：`TM_Onchain` / `TM_Onchain_KYB`  
[status](/docs/zh-TW/v5/enum#tm-onchain-resultstatus)| string| 工單狀態枚舉  
createdAt| string| 工單創建時間（Unix 秒）  
documents| array<object>| 待提交材料列表，順序即建議的填寫順序  
> documentCode| string| 材料唯一編碼，提交時原樣回傳  
> [styleBox](/docs/zh-TW/v5/enum#tm-onchain-stylebox)| string| 表單類型枚舉，決定提交時使用哪個字段  
> title| string| 材料標題（英文）  
relatedOrder| array<object>| 關聯訂單信息  
> orderId| string| 訂單號  
> amount| string| 訂單金額，含幣種  
> bizType| string| 業務類型  
> paymentMethod| string| 支付方式  
> date| string| 訂單創建時間（UTC）  
> merchantName| string| 商戶名稱  
> goodsName| string| 商品名稱  
> requestId| string| requestId  
  
* * *

### 請求示例
    
    
    GET /v5/compliance/appeal/detail?appealId=01K599X8PGM0HYJCWFR6CSN3ZD HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-API-KEY: xxxxxxxxxxxxxxxxxx  
    X-BAPI-TIMESTAMP: 1787053595000  
    X-BAPI-RECV-WINDOW: 5000  
    X-BAPI-SIGN: XXXXX  
    

### 響應示例
    
    
    {  
        "retCode": 0,  
        "retMsg": "",  
        "result": {  
            "appealId": "01K599X8PGM0HYJCWFR6CSN3ZD",  
            "appealType": "TM_Onchain",  
            "status": "PENDING",  
            "createdAt": "1787053595",  
            "documents": [  
                {  
                    "documentCode": "OnchainAttachScreenshot",  
                    "styleBox": "UPLOAD",  
                    "title": "Please upload screenshots of your withdrawal transaction"  
                },  
                {  
                    "documentCode": "OnchainTransactionPurpose",  
                    "styleBox": "SELECT",  
                    "title": "Purpose of the transaction"  
                }  
            ],  
            "relatedOrder": []  
        },  
        "retExtInfo": {},  
        "time": 1787053595200  
    }