---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/tm-onchain/appeal-commit
api_type: REST
updated_at: 2026-12-09 18:56:19.768753
---

# Commit Appeal

Submit the required materials for an appeal. The same appeal can be committed while in `PENDING` / `REJECTED` status; after a successful commit it moves to `COMMITTED` (under review) and **cannot be re-committed**. File materials must first go through the [file upload flow](/docs/v5/file/file-upload-sign) to obtain a `resourceId`. **Up to 10 requests per second**

### HTTP Request

POST`/v5/compliance/appeal/commit`

### Request Parameters

Parameter| Required| Type| Comments  
---|---|---|---  
appealId| **true**|  string| Appeal ID  
decisionType| false| integer| `0` = normal submit (default); `1` = refuse submit, appeal will be disused  
itemsData| **true**|  array<object>| Submission content per material, one element per material  
> documentCode| **true**|  string| Material code, must match the `documentCode` returned by the detail endpoint  
> resources| Conditional| array<object>| File resource list, used when `styleBox` is `UPLOAD` / `MIXUPLOAD`  
>> resourceId| **true**|  string| Resource ID returned after a successful file upload  
>> [fileType](/docs/v5/enum#tm-onchain-filetype)| **true**|  string| File type: `fiat-image` / `fiat-pdf` / `fiat-video`  
> content| Conditional| string| Text or single-selection value, used when `styleBox` is `INPUT` / `SINGLEINPUT` / `SELECT` / `RADIO` / `DATEPICKER` / `COUNTRYNAME`  
> mulContent| Conditional| array<string>| Multi-selection values, used when `styleBox` is `CHECKBOX`  
> detailContent| Conditional| string| Additional explanation for the selected option; required when the chosen option asks for supplementary details  
  
### Response Parameters

Parameter| Type| Comments  
---|---|---  
result| object| Always an empty object `{}`  
  
* * *

### Request Example
    
    
    POST /v5/compliance/appeal/commit HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-API-KEY: xxxxxxxxxxxxxxxxxx  
    X-BAPI-TIMESTAMP: 1787053595000  
    X-BAPI-RECV-WINDOW: 5000  
    X-BAPI-SIGN: XXXXX  
    Content-Type: application/json  
      
    {  
        "appealId": "01K599X8PGM0HYJCWFR6CSN3ZD",  
        "decisionType": 0,  
        "itemsData": [  
            {  
                "documentCode": "OnchainAttachScreenshot",  
                "resources": [  
                    {  
                        "resourceId": "1234567890",  
                        "fileType": "fiat-image"  
                    }  
                ]  
            },  
            {  
                "documentCode": "OnchainWithdrawPurpose",  
                "content": "investment"  
            },  
            {  
                "documentCode": "OnchainTransactionDescription",  
                "content": "Regular withdrawal to my personal cold wallet for long-term holding."  
            }  
        ]  
    }  
    

### Response Example
    
    
    {  
        "retCode": 0,  
        "retMsg": "",  
        "result": {},  
        "retExtInfo": {},  
        "time": 1787053595200  
    }

---

# 提交工單

提交工單所需材料。同一工單在 `PENDING` / `REJECTED` 狀態下可提交，提交成功後進入 `COMMITTED`（審核中）狀態，**不可重複提交** 。文件類材料需先通過 [文件上傳](/docs/zh-TW/v5/file/file-upload-sign) 拿到 `resourceId`。**每秒最多 10 次請求**

### HTTP請求

POST`/v5/compliance/appeal/commit`

### 請求參數

參數| 是否必需| 類型| 說明  
---|---|---|---  
appealId| **true**|  string| 工單 ID  
decisionType| false| integer| `0` = 正常提交（默認）；`1` = 拒絕提交，工單將被廢棄  
itemsData| **true**|  array<object>| 各材料的提交內容，每個材料一個元素  
> documentCode| **true**|  string| 材料編碼，與詳情接口返回的 `documentCode` 一致  
> resources| 條件| array<object>| 文件資源列表，`styleBox` 為 `UPLOAD` / `MIXUPLOAD` 時使用  
>> resourceId| **true**|  string| 文件上傳成功後返回的資源 ID  
>> [fileType](/docs/zh-TW/v5/enum#tm-onchain-filetype)| **true**|  string| 文件類型：`fiat-image` / `fiat-pdf` / `fiat-video`  
> content| 條件| string| 文本內容或單選值，`styleBox` 為 `INPUT` / `SINGLEINPUT` / `SELECT` / `RADIO` / `DATEPICKER` / `COUNTRYNAME` 時使用  
> mulContent| 條件| array<string>| 多選值列表，`styleBox` 為 `CHECKBOX` 時使用  
> detailContent| 條件| string| 選項的附加說明，所選選項要求補充說明時必填  
  
### 響應參數

參數| 類型| 說明  
---|---|---  
result| object| 固定為空對象 `{}`  
  
* * *

### 請求示例
    
    
    POST /v5/compliance/appeal/commit HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-API-KEY: xxxxxxxxxxxxxxxxxx  
    X-BAPI-TIMESTAMP: 1787053595000  
    X-BAPI-RECV-WINDOW: 5000  
    X-BAPI-SIGN: XXXXX  
    Content-Type: application/json  
      
    {  
        "appealId": "01K599X8PGM0HYJCWFR6CSN3ZD",  
        "decisionType": 0,  
        "itemsData": [  
            {  
                "documentCode": "OnchainAttachScreenshot",  
                "resources": [  
                    {  
                        "resourceId": "1234567890",  
                        "fileType": "fiat-image"  
                    }  
                ]  
            },  
            {  
                "documentCode": "OnchainWithdrawPurpose",  
                "content": "investment"  
            },  
            {  
                "documentCode": "OnchainTransactionDescription",  
                "content": "Regular withdrawal to my personal cold wallet for long-term holding."  
            }  
        ]  
    }  
    

### 響應示例
    
    
    {  
        "retCode": 0,  
        "retMsg": "",  
        "result": {},  
        "retExtInfo": {},  
        "time": 1787053595200  
    }