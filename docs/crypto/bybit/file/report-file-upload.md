---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/file/report-file-upload
api_type: REST
updated_at: 2026-12-07 18:53:47.270909
---

# Report File Upload

Notify the server that the file for the given `resourceId` has been successfully PUT to S3. This is **step 3** of the three-step file upload flow. **Up to 10 requests per second**

Important

  * Only call this endpoint after the S3 PUT upload succeeds.
  * A `resourceId` that has not been reported is treated as an invalid resource by [Commit Appeal](/docs/v5/tm-onchain/appeal-commit).
  * For the full flow, see [Get File Upload Sign](/docs/v5/file/file-upload-sign).



### HTTP Request

POST`/v5/file/report-file-upload`

### Request Parameters

Parameter| Required| Type| Comments  
---|---|---|---  
resourceId| **true**|  string| Resource ID returned by [Get File Upload Sign](/docs/v5/file/file-upload-sign)  
  
### Response Parameters

Parameter| Type| Comments  
---|---|---  
shortTimeUrl| string| Short-lived access URL for previewing / downloading the uploaded file; must be used together with `sign`  
sign| string| Signature for the short-lived URL (contains `exp=` expiry timestamp and `hmac=`); append as query parameters to `shortTimeUrl` to access the file  
encryptedContentMd5| string| Server-side MD5 computed after encrypting the file (**not equal to the local MD5**); used for server-side integrity tracking  
  
* * *

### Request Example
    
    
    POST /v5/file/report-file-upload HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-API-KEY: xxxxxxxxxxxxxxxxxx  
    X-BAPI-TIMESTAMP: 1787053595000  
    X-BAPI-RECV-WINDOW: 5000  
    X-BAPI-SIGN: XXXXX  
    Content-Type: application/json  
      
    {  
        "resourceId": "f1e8a33e-67cb-4683-803f-bb61238e435c"  
    }  
    

### Response Example
    
    
    {  
        "retCode": 0,  
        "retMsg": "success",  
        "result": {  
            "shortTimeUrl": "https://fiat-ua-testnet.bycsi.com/user/appeal/2026-09-07f1e8a33e-67cb-4683-803f-bb61238e435c.png",  
            "sign": "exp=1788771243~hmac=a78b4bf589406d115a75a020f771870072023cbc30f651fe603d69711a437e22",  
            "encryptedContentMd5": "LcTyh50nY2jm/tBnZWpKug=="  
        },  
        "retExtInfo": {},  
        "time": 1787053595200  
    }

---

# 上報文件上傳完成

通知服務端指定 `resourceId` 對應的文件已成功 PUT 到 S3。這是文件上傳三步流程的第 **3** 步。**每秒最多 10 次請求**

重要

  * 必須在 S3 PUT 上傳成功後才能調用本接口。
  * 未調用本接口的 `resourceId` 在 [提交工單](/docs/zh-TW/v5/tm-onchain/appeal-commit) 時將視為無效資源。
  * 完整流程請參見 [獲取文件上傳簽名](/docs/zh-TW/v5/file/file-upload-sign)。



### HTTP請求

POST`/v5/file/report-file-upload`

### 請求參數

參數| 是否必需| 類型| 說明  
---|---|---|---  
resourceId| **true**|  string| [獲取文件上傳簽名](/docs/zh-TW/v5/file/file-upload-sign) 返回的資源 ID  
  
### 響應參數

參數| 類型| 說明  
---|---|---  
shortTimeUrl| string| 文件的短時訪問 URL，用於接入方後續預覽 / 下載已上傳的文件；需與 `sign` 拼接使用  
sign| string| 短時訪問 URL 的簽名（含 `exp=` 過期時間戳與 `hmac=`），需附加到 `shortTimeUrl` 上作為 query 參數才能訪問  
encryptedContentMd5| string| 服務端對文件加密後計算的 MD5（非原文 MD5），**與本地計算的 MD5 不相等** ，用於服務端側完整性追蹤  
  
* * *

### 請求示例
    
    
    POST /v5/file/report-file-upload HTTP/1.1  
    Host: api-testnet.bybit.com  
    X-BAPI-API-KEY: xxxxxxxxxxxxxxxxxx  
    X-BAPI-TIMESTAMP: 1787053595000  
    X-BAPI-RECV-WINDOW: 5000  
    X-BAPI-SIGN: XXXXX  
    Content-Type: application/json  
      
    {  
        "resourceId": "f1e8a33e-67cb-4683-803f-bb61238e435c"  
    }  
    

### 響應示例
    
    
    {  
        "retCode": 0,  
        "retMsg": "success",  
        "result": {  
            "shortTimeUrl": "https://fiat-ua-testnet.bycsi.com/user/appeal/2026-09-07f1e8a33e-67cb-4683-803f-bb61238e435c.png",  
            "sign": "exp=1788771243~hmac=a78b4bf589406d115a75a020f771870072023cbc30f651fe603d69711a437e22",  
            "encryptedContentMd5": "LcTyh50nY2jm/tBnZWpKug=="  
        },  
        "retExtInfo": {},  
        "time": 1787053595200  
    }