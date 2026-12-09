---
exchange: okx
source_url: https://www.okx.com/docs-v5/en/#affiliate-rest-api-get-invitee-relation
anchor_id: affiliate-rest-api-get-invitee-relation
api_type: REST
updated_at: 2026-12-09 19:04:42.216936
---

# Get invitee relation

Checks in real time whether a UID is currently your direct invitee. Only the current, valid direct invite relationship is checked; no invitee metrics are returned.  
  
#### Rate Limit: 3 requests per second

#### Rate limit rule: User ID

#### HTTP Request

`GET /api/v5/affiliate/invitee/relation`

> Request Example
    
    
    GET /api/v5/affiliate/invitee/relation?uid=855082962927686909
    

#### Request Parameters

**Parameter** | **Type** | **Required** | **Description**  
---|---|---|---  
uid | String | Yes | The public UID to check. One UID per request.  
  
A `uid` that is empty, malformed or does not belong to any user returns `isInvitedByMe` as `false`; it is not rejected as a parameter error.  
If the UID or relation lookup fails, an error is returned; a lookup failure is never reported as `isInvitedByMe` = `false`.  
If this endpoint is not enabled for your account, a permission error is returned.  
This endpoint is not subject to the parameter allowlist or the incentive model check of the other Affiliate endpoints.

> Response Example
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "isInvitedByMe": true
            }
        ]
    }
    

#### Response Parameters

**Parameter** | **Type** | **Description**  
---|---|---  
isInvitedByMe | Boolean | Whether the UID currently has a valid direct invite relationship with you.  
`true`  
`false`

---

# 查询邀请关系

实时查询某 UID 当前是否为您的直接被邀请人。仅校验当前有效的直接邀请关系，不返回被邀请人指标数据。  
  
#### 限速：3次/s

#### 限速规则：User ID

#### HTTP请求

`GET /api/v5/affiliate/invitee/relation`

> 请求示例
    
    
    GET /api/v5/affiliate/invitee/relation?uid=855082962927686909
    

#### 请求参数

**参数名** | **类型** | **是否必须** | **描述**  
---|---|---|---  
uid | String | 是 | 待查询的公开 UID。每次请求仅支持一个 UID。  
  
`uid` 为空、格式不合法或不对应任何用户时，返回 `isInvitedByMe` 为 `false`，不会作为参数错误被拒绝。  
UID 或邀请关系查询失败时返回错误；查询失败不会被表示为 `isInvitedByMe` = `false`。  
若您的账户未开通本接口，将返回权限错误。  
本接口不适用其他节点接口的参数白名单与激励模式校验。

> 返回结果
    
    
    {
        "code": "0",
        "msg": "",
        "data": [
            {
                "isInvitedByMe": true
            }
        ]
    }
    

#### 返回参数

**参数名** | **类型** | **描述**  
---|---|---  
isInvitedByMe | Boolean | 该 UID 当前是否与您存在有效的直接邀请关系。  
`true`  
`false`