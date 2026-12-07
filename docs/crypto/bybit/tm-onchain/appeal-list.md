---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/tm-onchain/appeal-list
api_type: REST
updated_at: 2026-12-07 18:55:36.310240
---

# Get Appeal List

Query the compliance appeal list under the master account that owns the current API Key. Results are sorted by creation time in descending order, and only appeals created within the last 180 days are returned. **Up to 10 requests per second**

### HTTP Request

GET`/v5/compliance/appeal/list`

### Request Parameters

Parameter| Required| Type| Comments  
---|---|---|---  
[appealTypes](/docs/v5/enum#tm-onchain-appealtype)| false| array<string>| Filter by appeal type: `TM_Onchain` / `TM_Onchain_KYB`. Returns all when omitted  
page| false| long| Page number, starts from `1`, default `1`  
pageSize| false| long| Page size, default `20`, max `100`  
  
### Response Parameters

Parameter| Type| Comments  
---|---|---  
total| string| Total number of matching appeals  
page| string| Current page number  
pageSize| string| Current page size  
cases| array<object>| Appeal list  
> appealId| string| Unique appeal ID, used by subsequent detail / commit calls  
> [appealType](/docs/v5/enum#tm-onchain-appealtype)| string| Appeal type: `TM_Onchain` / `TM_Onchain_KYB`  
> [triggerType](/docs/v5/enum#tm-onchain-triggertype)| string| Trigger type: `Auto-approve` / `Auto-create-Initial` / `Manual`  
> uid| string| Master account UID  
> triggerUid| string| UID of the sub-account that triggered this appeal  
> createdAt| string| Appeal creation time (Unix seconds)  
> [direction](/docs/v5/enum#tm-onchain-direction)| string| Transaction direction enum  
> accountRestriction| object| Account restriction info  
>> [ban](/docs/v5/enum#tm-onchain-bandescription)| array<string>| List of ban descriptions in English  
>> [unban](/docs/v5/enum#tm-onchain-bandescription)| array<string>| List of unban descriptions in English  
> [fundStatus](/docs/v5/enum#tm-onchain-fundstatus)| string| Fund action status enum; empty string when no fund action  
> [resultStatus](/docs/v5/enum#tm-onchain-resultstatus)| string| Appeal status enum  
  
* * *

### Request Example
    
    
    GET /v5/compliance/appeal/list?appealTypes=TM_Onchain&page=1&pageSize=20 HTTP/1.1  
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
            "total": "1",  
            "page": "1",  
            "pageSize": "20",  
            "cases": [  
                {  
                    "appealId": "01K599X8PGM0HYJCWFR6CSN3ZD",  
                    "appealType": "TM_Onchain",  
                    "triggerType": "Auto-create-Initial",  
                    "uid": "305461592",  
                    "triggerUid": "100669644",  
                    "createdAt": "1787053595",  
                    "direction": "withdraw",  
                    "accountRestriction": {  
                        "ban": ["Withdraw Ban", "Trading Ban (Allow to Close Position)"],  
                        "unban": []  
                    },  
                    "fundStatus": "Deposit Intercepted",  
                    "resultStatus": "PENDING"  
                }  
            ]  
        },  
        "retExtInfo": {},  
        "time": 1787053595200  
    }

---

# 獲取工單列表

查詢當前 API Key 所屬母帳戶下的合規工單列表，按工單創建時間倒序返回，僅返回近 180 天內創建的工單。**每秒最多 10 次請求**

### HTTP請求

GET`/v5/compliance/appeal/list`

### 請求參數

參數| 是否必需| 類型| 說明  
---|---|---|---  
[appealTypes](/docs/zh-TW/v5/enum#tm-onchain-appealtype)| false| array<string>| 工單類型過濾：`TM_Onchain` / `TM_Onchain_KYB`；不填返回全部  
page| false| long| 頁碼，從 `1` 開始，默認 `1`  
pageSize| false| long| 每頁條數，默認 `20`，最大 `100`  
  
### 響應參數

參數| 類型| 說明  
---|---|---  
total| string| 符合條件的工單總數  
page| string| 當前頁碼  
pageSize| string| 當前每頁條數  
cases| array<object>| 工單列表  
> appealId| string| 工單唯一 ID，後續詳情 / 提交接口使用  
> [appealType](/docs/zh-TW/v5/enum#tm-onchain-appealtype)| string| 工單類型：`TM_Onchain` / `TM_Onchain_KYB`  
> [triggerType](/docs/zh-TW/v5/enum#tm-onchain-triggertype)| string| 觸發類型：`Auto-approve` / `Auto-create-Initial` / `Manual`  
> uid| string| 母帳戶 UID  
> triggerUid| string| 觸發工單的子帳戶 UID  
> createdAt| string| 工單創建時間（Unix 秒）  
> [direction](/docs/zh-TW/v5/enum#tm-onchain-direction)| string| 交易方向枚舉  
> accountRestriction| object| 帳戶封禁信息  
>> [ban](/docs/zh-TW/v5/enum#tm-onchain-bandescription)| array<string>| 封禁項英文描述列表  
>> [unban](/docs/zh-TW/v5/enum#tm-onchain-bandescription)| array<string>| 解封項英文描述列表  
> [fundStatus](/docs/zh-TW/v5/enum#tm-onchain-fundstatus)| string| 資金處置狀態枚舉；無資金處置時為空字符串  
> [resultStatus](/docs/zh-TW/v5/enum#tm-onchain-resultstatus)| string| 工單狀態枚舉  
  
* * *

### 請求示例
    
    
    GET /v5/compliance/appeal/list?appealTypes=TM_Onchain&page=1&pageSize=20 HTTP/1.1  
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
            "total": "1",  
            "page": "1",  
            "pageSize": "20",  
            "cases": [  
                {  
                    "appealId": "01K599X8PGM0HYJCWFR6CSN3ZD",  
                    "appealType": "TM_Onchain",  
                    "triggerType": "Auto-create-Initial",  
                    "uid": "305461592",  
                    "triggerUid": "100669644",  
                    "createdAt": "1787053595",  
                    "direction": "withdraw",  
                    "accountRestriction": {  
                        "ban": ["Withdraw Ban", "Trading Ban (Allow to Close Position)"],  
                        "unban": []  
                    },  
                    "fundStatus": "Deposit Intercepted",  
                    "resultStatus": "PENDING"  
                }  
            ]  
        },  
        "retExtInfo": {},  
        "time": 1787053595200  
    }