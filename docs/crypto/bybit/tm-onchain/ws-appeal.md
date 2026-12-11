---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/tm-onchain/ws-appeal
api_type: REST
updated_at: 2026-12-11 18:56:28.140930
---

# WebSocket Appeal Status Push

When an appeal status changes, the server actively pushes the update to the master account.

info

  * This is a **private channel** push. Authentication is required before subscribing.
  * For the general authentication and subscription flow, refer to [WebSocket Subscribe](/docs/v5/ws/connect#authentication).



### Connection

Item| Value  
---|---  
URL| `wss://stream.bybit.com/v5/private`  
Subscribe| `{"op": "subscribe", "args": ["fiat.compliance.appeal"]}`  
Topic| `fiat.compliance.appeal`  
  
### Push Trigger

Scenario| Push Status| Description  
---|---|---  
Appeal created| `PENDING`| Materials need to be submitted  
Materials rejected| `REJECTED`| Resubmit with corrections  
Approved| `PASS`| Terminal  
Refused| `REFUSE`| Terminal  
Appeal disused| `DISUSED`| Terminal  
  
info

`COMMITTED` (under review) status is **not pushed**. No action needed while waiting for the review result.

### Response Parameters

Parameter| Type| Comments  
---|---|---  
topic| string| Topic name, always `fiat.compliance.appeal`  
data| Object| Push payload  
> appealId| string| Unique appeal ID  
> [appealType](/docs/v5/enum#tm-onchain-appealtype)| string| Appeal type: `TM_Onchain` / `TM_Onchain_KYB`  
> uid| long| Master account UID  
> triggerUid| long| UID of the sub-account that triggered this appeal  
> createdAt| long| Appeal creation time (Unix seconds)  
> [direction](/docs/v5/enum#tm-onchain-direction)| string| Transaction direction enum  
> [resultStatus](/docs/v5/enum#tm-onchain-resultstatus)| string| Appeal status enum  
> accountRestriction| object| Account restriction info  
>> [ban](/docs/v5/enum#tm-onchain-bandescription)| array| List of ban descriptions in English; empty array when no ban  
>> [unban](/docs/v5/enum#tm-onchain-bandescription)| array| List of unban descriptions in English; empty array when no unban  
> [fundStatus](/docs/v5/enum#tm-onchain-fundstatus)| string| Fund action status enum; empty string when no fund action  
  
### Push Example
    
    
    {  
        "topic": "fiat.compliance.appeal",  
        "data": {  
            "appealId": "01K599X8PGM0HYJCWFR6CSN3ZD",  
            "appealType": "TM_Onchain",  
            "uid": 10001234,  
            "triggerUid": 574968702,  
            "createdAt": 1783937150,  
            "direction": "withdraw",  
            "resultStatus": "PENDING",  
            "accountRestriction": {  
                "ban": ["Withdraw Ban", "Trading Ban (Allow to Close Position)"],  
                "unban": []  
            },  
            "fundStatus": "Deposit Intercepted"  
        }  
    }

---

# WebSocket 工單狀態推送

當工單狀態發生變更時，服務端主動推送給母帳戶。

信息

  * 本推送為**私有頻道** 推送，需要先認證後訂閱。
  * 認證與訂閱的通用流程請參考 [訂閱 WebSocket](/docs/zh-TW/v5/ws/connect#%E9%91%92%E6%AC%8A)。



### 接入方式

項| 值  
---|---  
連接地址| `wss://stream.bybit.com/v5/private`  
訂閱| `{"op": "subscribe", "args": ["fiat.compliance.appeal"]}`  
Topic| `fiat.compliance.appeal`  
  
### 推送時機

場景| 推送狀態| 說明  
---|---|---  
工單創建| `PENDING`| 需要提交材料  
材料被駁回| `REJECTED`| 需補充材料重新提交  
審核通過| `PASS`| 終態  
審核拒絕| `REFUSE`| 終態  
工單廢棄| `DISUSED`| 終態  
  
信息

`COMMITTED`（審核中）狀態**不推送** 。此時無需操作，等待審核結果推送即可。

### 響應參數

參數| 類型| 說明  
---|---|---  
topic| string| Topic 名，固定為 `fiat.compliance.appeal`  
data| Object| 推送業務內容  
> appealId| string| 工單唯一 ID  
> [appealType](/docs/zh-TW/v5/enum#tm-onchain-appealtype)| string| 工單類型：`TM_Onchain` / `TM_Onchain_KYB`  
> uid| long| 母帳戶 UID  
> triggerUid| long| 觸發工單的子帳戶 UID  
> createdAt| long| 工單創建時間（Unix 秒）  
> [direction](/docs/zh-TW/v5/enum#tm-onchain-direction)| string| 交易方向枚舉  
> [resultStatus](/docs/zh-TW/v5/enum#tm-onchain-resultstatus)| string| 工單狀態枚舉  
> accountRestriction| object| 帳戶封禁信息  
>> [ban](/docs/zh-TW/v5/enum#tm-onchain-bandescription)| array| 封禁項英文描述列表；無封禁時為空數組  
>> [unban](/docs/zh-TW/v5/enum#tm-onchain-bandescription)| array| 解封項英文描述列表；無解封時為空數組  
> [fundStatus](/docs/zh-TW/v5/enum#tm-onchain-fundstatus)| string| 資金處置狀態枚舉；無資金處置時為空字符串  
  
### 推送示例
    
    
    {  
        "topic": "fiat.compliance.appeal",  
        "data": {  
            "appealId": "01K599X8PGM0HYJCWFR6CSN3ZD",  
            "appealType": "TM_Onchain",  
            "uid": 10001234,  
            "triggerUid": 574968702,  
            "createdAt": 1783937150,  
            "direction": "withdraw",  
            "resultStatus": "PENDING",  
            "accountRestriction": {  
                "ban": ["Withdraw Ban", "Trading Ban (Allow to Close Position)"],  
                "unban": []  
            },  
            "fundStatus": "Deposit Intercepted"  
        }  
    }