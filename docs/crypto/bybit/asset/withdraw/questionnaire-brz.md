---
exchange: bybit
source_url: https://bybit-exchange.github.io/docs/v5/asset/withdraw/questionnaire-brz
api_type: REST
updated_at: 2026-12-10 18:54:00.795080
---

# Questionnaire - Brazil

The `questionnaire` field carries Travel Rule information for Brazil users (Brazil International Account & Bybit global Brazil kyc users). For deposits, submit it through [Submit Deposit Originator Info](/docs/v5/asset/deposit/submit-info). For withdrawals, submit it through [Withdraw](/docs/v5/asset/withdraw).

The required information depends on whether the transaction is an **internal transfer** or an **on-chain transaction** , its USD equivalent amount, and the counterparty's wallet type.

info

  * Submit `questionnaire` as a **serialized JSON string** , not an object or a Base64-encoded value.
  * Max length: **16384** bytes
  * Field names use **lowerCamelCase**. Submit the exact enum values listed below.
  * Country codes follow **ISO 3166-1 alpha-3** , e.g. `BRA`.
  * The amount tier is determined automatically from the transaction's USD equivalent: **below 50,000 USD** or **50,000 USD and above**.
  * Include only the fields applicable to your transaction.



### Internal Transfers

Internal incoming and outgoing transfers use the same questionnaire. Provide the relationship between the parties and the transaction purpose.

Field| Type| Required| Comments  
---|---|---|---  
sameEconomicGroup| string| **true**|  Whether both parties belong to the same economic group. `yes` or `no`; do not use a boolean  
transactionPurposeCategory| string| **true**|  Select a category available for the transaction's amount tier. See Purpose Categories  
transactionPurposeDetail| string| Conditional| Required when the category is `servicesOrSalary`, `familyTransfers`, or `investmentOrProperty`. Select a matching value from Purpose Details  
transactionPurposeText| string| Conditional| Required when the category is `other`. Describe the purpose in at least **15 characters** after trimming leading and trailing whitespace  
  
### On-Chain Deposits and Withdrawals

For an on-chain **deposit** , provide the **sender's** information. For an on-chain **withdrawal** , provide the **recipient's** information.

#### Wallet and Counterparty Fields

Field| Type| Required| Comments  
---|---|---|---  
walletType| integer| **true**| `0`: custodial wallet held with an exchange or VASP. `1`: non-custodial wallet  
vaspCode| string| Conditional| Required when `walletType=0`. Retrieve the code from [Get available VASPs](/docs/v5/asset/withdraw/vasp-list). Omit when `walletType=1`  
isSelfWallet| boolean| Conditional| Required for **deposits** when `walletType=1`. `true`: your own wallet. `false`: someone else's wallet  
unhostWalletType| integer| Conditional| Required for **withdrawals** when `walletType=1`. `0`: your own wallet. `1`: someone else's wallet  
legalType| string| Conditional| Required for a custodial wallet or someone else's non-custodial wallet. `individual`: person. `company`: company or institution  
firstName| string| Conditional| Required when `legalType=individual`. Counterparty's first name  
lastName| string| Conditional| Required when `legalType=individual`. Counterparty's last name  
companyName| string| Conditional| Required when `legalType=company`. Full company or institution name  
country| string| Conditional| Counterparty's country of residence, e.g. `BRA`. For individuals: **required below 50,000 USD** , optional at 50,000 USD and above. For companies: **required in both tiers**  
poiType| string| Conditional| Required for a custodial wallet or someone else's non-custodial wallet. See Identity Document Types  
poiNumber| string| Conditional| Required whenever `poiType` is required. Send the document number as a **string** to preserve leading zeros. Document information is required regardless of the counterparty's country  
  
note

For **your own non-custodial wallet** , provide only `walletType`, the ownership field for the endpoint (`isSelfWallet` for deposits or `unhostWalletType` for withdrawals), and the applicable transaction purpose fields below. At 50,000 USD and above, also provide `sameEconomicGroup`.

Omit `legalType`, name, country, and identity document fields for this wallet type.

#### Identity Document Types

Applies to| Accepted `poiType` values  
---|---  
Individuals and companies| `ID_CARD`, `PASSPORT`, `DRIVERS`, `RESIDENCE_PERMIT`  
Individuals only| `CPF` is also available  
Companies only| `COMPANY_DOC`, `CNPJ` are also available  
Custodial wallets at 50,000 USD and above; someone else's non-custodial wallet in either tier| `PAN` is also available for individuals and companies. It is not available for custodial wallets below 50,000 USD  
Other document types| Enter the specific document type directly in `poiType`. Do not add a separate field for it  
  
#### Transaction Purpose Fields

These rules apply to all on-chain wallet types, including your own non-custodial wallet.

Field| Type| Below 50,000 USD| 50,000 USD and above  
---|---|---|---  
sameEconomicGroup| string| Omit| **Required**. Whether both parties belong to the same economic group. `yes` or `no`; do not use a boolean  
transactionPurposeCategory| string| **Required**|  Optional for a company with a custodial wallet; **required** in all other cases  
transactionPurposeDetail| string| Omit| **Required** when the category is `servicesOrSalary`, `familyTransfers`, or `investmentOrProperty`. Select a matching detail below  
transactionPurposeText| string| **Required** when the category is `other`. Minimum **5 characters** for an individual with a custodial wallet; **15 characters** in all other cases| **Required** when the category is `other`. Minimum **15 characters**  
  
Text length is measured after trimming leading and trailing whitespace. At 50,000 USD and above, a company with a custodial wallet may omit the purpose category; in that case, also omit the purpose detail and text.

Use these structured purpose fields instead of the legacy `transactionPurpose` field. The Brazil on-chain questionnaire does not collect company representative information, document issuing country or expiry date, detailed address, or birth information.

### Purpose Categories

The following categories apply to both internal transfers and on-chain transactions, except for the low-amount `servicesOrSalary` option described below.

`transactionPurposeCategory`| Meaning| Below 50,000 USD| 50,000 USD and above  
---|---|---|---  
ownAccountTransfer| Transfer between your own accounts| Available| Available  
cryptoTrade| Cryptocurrency trading| Available| Available  
internationalTravel| International travel| Available| Unavailable  
informationServices| Information services| Available| Unavailable  
businessServices| Business services| Available| Unavailable  
otherServicePayment| Other service payments| Available| Unavailable  
giftDonation| Gift or donation| Available| Unavailable as a category; use `familyTransfers` with detail `giftDonation`  
servicesOrSalary| Services or salary| Available **only for on-chain transactions involving your own non-custodial wallet**. Omit `transactionPurposeDetail`| Available; a purpose detail is required  
familyTransfers| Family transfers| Unavailable| Available; a purpose detail is required  
investmentOrProperty| Investment or property| Unavailable| Available; a purpose detail is required  
other| Other purpose| Available; purpose text is required| Available; purpose text is required  
  
### Purpose Details

For transactions of **50,000 USD and above** , select one `transactionPurposeDetail` that matches the chosen category. For all other categories, omit this field.

`transactionPurposeCategory`| `transactionPurposeDetail`| Meaning  
---|---|---  
servicesOrSalary| technologySoftware| Technology or software services  
servicesOrSalary| consultingManagementLegal| Consulting, management, or legal services  
servicesOrSalary| engineeringServices| Engineering services  
servicesOrSalary| salary| Salary  
servicesOrSalary| otherServices| Other services  
familyTransfers| familyAid| Family financial support  
familyTransfers| giftDonation| Gift or donation  
investmentOrProperty| stocks| Stocks  
investmentOrProperty| investmentFunds| Investment funds  
investmentOrProperty| companyEquity| Company equity  
investmentOrProperty| realEstateTrade| Real estate transactions  
  
### Examples

The first five examples show the questionnaire object **before serialization**. Replace placeholder VASP codes and document numbers with the actual counterparty information. The final example shows the serialized request field.

#### Internal Transfer — Below 50,000 USD, Gift or Donation
    
    
    {  
      "sameEconomicGroup": "no",  
      "transactionPurposeCategory": "giftDonation"  
    }  
    

#### On-Chain Deposit — Below 50,000 USD, Individual + Custodial Wallet
    
    
    {  
      "walletType": 0,  
      "vaspCode": "EXAMPLE_VASP",  
      "legalType": "individual",  
      "firstName": "Ana",  
      "lastName": "Silva",  
      "country": "BRA",  
      "poiType": "CPF",  
      "poiNumber": "00000000000",  
      "transactionPurposeCategory": "other",  
      "transactionPurposeText": "Event fee"  
    }  
    

#### On-Chain Withdrawal — Below 50,000 USD, Your Own Non-Custodial Wallet
    
    
    {  
      "walletType": 1,  
      "unhostWalletType": 0,  
      "transactionPurposeCategory": "servicesOrSalary"  
    }  
    

#### On-Chain Withdrawal — 50,000 USD and Above, Company + Custodial Wallet

The transaction purpose is optional in this case.
    
    
    {  
      "walletType": 0,  
      "vaspCode": "EXAMPLE_VASP",  
      "legalType": "company",  
      "companyName": "Example Ltda.",  
      "country": "BRA",  
      "poiType": "CNPJ",  
      "poiNumber": "00000000000000",  
      "sameEconomicGroup": "no"  
    }  
    

#### On-Chain Withdrawal — 50,000 USD and Above, Someone Else's Non-Custodial Wallet
    
    
    {  
      "walletType": 1,  
      "unhostWalletType": 1,  
      "legalType": "individual",  
      "firstName": "Ana",  
      "lastName": "Silva",  
      "poiType": "CPF",  
      "poiNumber": "00000000000",  
      "sameEconomicGroup": "no",  
      "transactionPurposeCategory": "familyTransfers",  
      "transactionPurposeDetail": "giftDonation"  
    }  
    

#### Serialized Questionnaire Field

This request fragment shows how to submit `questionnaire` as a JSON string. Include the other required endpoint parameters in the actual request.
    
    
    {  
      "questionnaire": "{\"walletType\":1,\"unhostWalletType\":0,\"transactionPurposeCategory\":\"servicesOrSalary\"}"  
    }

---

# 問卷說明 - 巴西

`questionnaire` 字段是一個 JSON 字符串，用於為巴西用戶（巴西國際帳戶及 Bybit 全球站巴西 KYC 的用戶）傳遞 Travel Rule 合規信息。入金時，通過[提交入金發起人信息](/docs/zh-TW/v5/asset/deposit/submit-info)接口提交；出金時，通過[提現](/docs/zh-TW/v5/asset/withdraw)接口提交。

所需信息取決於交易是**內部轉帳** 還是**鏈上交易** 、交易金額折算後的美元等值，以及對手方的錢包類型。

信息

  * 將 `questionnaire` 作為**序列化後的 JSON 字符串** 提交，不要直接傳入對象或經 Base64 編碼的值。
  * 最大長度：**16384 字節** 。
  * 字段名統一使用 **lowerCamelCase** 。請提交下方列出的準確枚舉值。
  * 國家碼遵循 **ISO 3166-1 alpha-3** ，如 `BRA`。
  * 系統根據交易金額折算後的美元等值，自動判定金額檔位：**低於 50,000 USD** 或 **50,000 USD 及以上** 。
  * 僅填寫適用於本筆交易的字段。



### 內部轉帳

內部轉入和轉出使用相同的問卷，需提供交易雙方的關係及交易目的。

字段| 類型| 是否必需| 說明  
---|---|---|---  
sameEconomicGroup| string| **必填**|  交易雙方是否屬於同一經濟集團。填 `yes` 或 `no`，不要使用布爾值  
transactionPurposeCategory| string| **必填**|  選擇本筆交易金額檔位可用的目的類別，參見交易目的類別  
transactionPurposeDetail| string| 條件必填| 當類別為 `servicesOrSalary`、`familyTransfers` 或 `investmentOrProperty` 時必填。從交易目的明細中選擇對應的值  
transactionPurposeText| string| 條件必填| 當類別為 `other` 時必填。去掉首尾空白後，目的說明至少需 **15 個字符**  
  
### 鏈上入金和出金

鏈上**入金** 需提供**付款方** 信息；鏈上**出金** 需提供**收款方** 信息。

#### 錢包及對手方字段

字段| 類型| 是否必需| 說明  
---|---|---|---  
walletType| integer| **必填**| `0`：由交易所或 VASP 托管的錢包。`1`：非托管錢包  
vaspCode| string| 條件必填| 當 `walletType=0` 時必填。通過[查詢可用 VASP](/docs/zh-TW/v5/asset/withdraw/vasp-list)接口獲取代碼。當 `walletType=1` 時不填  
isSelfWallet| boolean| 條件必填| **入金** 且 `walletType=1` 時必填。`true`：本人錢包。`false`：他人錢包  
unhostWalletType| integer| 條件必填| **出金** 且 `walletType=1` 時必填。`0`：本人錢包。`1`：他人錢包  
legalType| string| 條件必填| 托管錢包或他人的非托管錢包必填。`individual`：自然人。`company`：法人/機構  
firstName| string| 條件必填| 當 `legalType=individual` 時必填。對手方的名（First Name）  
lastName| string| 條件必填| 當 `legalType=individual` 時必填。對手方的姓（Last Name）  
companyName| string| 條件必填| 當 `legalType=company` 時必填。法人/機構的完整名稱  
country| string| 條件必填| 對手方的居住國家，如 `BRA`。自然人：**低於 50,000 USD 時必填** ，50,000 USD 及以上時選填。法人/機構：**兩個金額檔位均必填**  
poiType| string| 條件必填| 托管錢包或他人的非托管錢包必填，參見證件類型  
poiNumber| string| 條件必填| 需要填寫 `poiType` 時，此字段也必填。證件號碼按**字符串** 傳入，以保留前導零。無論對手方居住在哪個國家，均需提供證件信息  
  
備註

對於**本人的非托管錢包** ，僅填寫 `walletType`、對應接口的錢包歸屬字段（入金使用 `isSelfWallet`，出金使用 `unhostWalletType`），以及下方適用的交易目的字段。交易金額為 50,000 USD 及以上時，還需填寫 `sameEconomicGroup`。

此類錢包不填寫 `legalType`、姓名、國家及證件字段。

#### 證件類型

適用範圍| 可用的 `poiType` 值  
---|---  
自然人和法人/機構| `ID_CARD`、`PASSPORT`、`DRIVERS`、`RESIDENCE_PERMIT`  
僅自然人| 還可選擇 `CPF`  
僅法人/機構| 還可選擇 `COMPANY_DOC`、`CNPJ`  
50,000 USD 及以上的托管錢包；任一金額檔位的他人非托管錢包| 自然人和法人/機構還可選擇 `PAN`。低於 50,000 USD 的托管錢包不可選擇此類型  
其他證件類型| 在 `poiType` 中直接填寫具體證件類型，不要新增其他字段  
  
#### 交易目的字段

以下規則適用於所有鏈上錢包類型，包括本人的非托管錢包。

字段| 類型| 低於 50,000 USD| 50,000 USD 及以上  
---|---|---|---  
sameEconomicGroup| string| 不填| **必填** 。交易雙方是否屬於同一經濟集團。填 `yes` 或 `no`，不要使用布爾值  
transactionPurposeCategory| string| **必填**|  法人/機構的托管錢包選填；其他情況均**必填**  
transactionPurposeDetail| string| 不填| 當類別為 `servicesOrSalary`、`familyTransfers` 或 `investmentOrProperty` 時**必填** 。選擇下方對應的明細  
transactionPurposeText| string| 當類別為 `other` 時**必填** 。自然人的托管錢包至少需 **5 個字符** ；其他情況至少需 **15 個字符**|  當類別為 `other` 時**必填** ，至少需 **15 個字符**  
  
字符長度按去掉首尾空白後的內容計算。交易金額為 50,000 USD 及以上時，法人/機構的托管錢包可不填交易目的類別；此時也不填目的明細和文字說明。

請使用上述結構化交易目的字段，替代舊版 `transactionPurpose` 字段。巴西鏈上問卷不收集公司代表人信息、證件簽發國家或有效期、詳細地址及出生信息。

### 交易目的類別

以下類別適用於內部轉帳和鏈上交易，但低金額檔位的 `servicesOrSalary` 選項除外，具體見下表。

`transactionPurposeCategory`| 含義| 低於 50,000 USD| 50,000 USD 及以上  
---|---|---|---  
ownAccountTransfer| 本人帳戶之間的轉帳| 可選| 可選  
cryptoTrade| 加密貨幣交易| 可選| 可選  
internationalTravel| 國際旅行| 可選| 不可選  
informationServices| 信息服務| 可選| 不可選  
businessServices| 商業服務| 可選| 不可選  
otherServicePayment| 其他服務付款| 可選| 不可選  
giftDonation| 贈禮或捐贈| 可選| 不可作為類別；需選擇 `familyTransfers`，並將明細填為 `giftDonation`  
servicesOrSalary| 服務或薪資| **僅涉及本人非托管錢包的鏈上交易可選** ，不填 `transactionPurposeDetail`| 可選；需填寫目的明細  
familyTransfers| 家庭轉帳| 不可選| 可選；需填寫目的明細  
investmentOrProperty| 投資或房產| 不可選| 可選；需填寫目的明細  
other| 其他目的| 可選；需填寫目的文字說明| 可選；需填寫目的文字說明  
  
### 交易目的明細

交易金額為 **50,000 USD 及以上** 時，為需要明細的類別選擇一個對應的 `transactionPurposeDetail` 值。其他類別不填寫此字段。

`transactionPurposeCategory`| `transactionPurposeDetail`| 含義  
---|---|---  
servicesOrSalary| technologySoftware| 技術或軟件服務  
servicesOrSalary| consultingManagementLegal| 諮詢、管理或法律服務  
servicesOrSalary| engineeringServices| 工程服務  
servicesOrSalary| salary| 薪資  
servicesOrSalary| otherServices| 其他服務  
familyTransfers| familyAid| 家庭經濟援助  
familyTransfers| giftDonation| 贈禮或捐贈  
investmentOrProperty| stocks| 股票  
investmentOrProperty| investmentFunds| 投資基金  
investmentOrProperty| companyEquity| 公司股權  
investmentOrProperty| realEstateTrade| 房地產交易  
  
### 示例

前五個示例展示**序列化前** 的問卷對象。請將 VASP 代碼和證件號碼佔位值替換為對手方的實際信息。最後一個示例展示序列化後的請求字段。

#### 內部轉帳 — 低於 50,000 USD，贈禮或捐贈
    
    
    {  
      "sameEconomicGroup": "no",  
      "transactionPurposeCategory": "giftDonation"  
    }  
    

#### 鏈上入金 — 低於 50,000 USD，自然人 + 托管錢包
    
    
    {  
      "walletType": 0,  
      "vaspCode": "EXAMPLE_VASP",  
      "legalType": "individual",  
      "firstName": "Ana",  
      "lastName": "Silva",  
      "country": "BRA",  
      "poiType": "CPF",  
      "poiNumber": "00000000000",  
      "transactionPurposeCategory": "other",  
      "transactionPurposeText": "Event fee"  
    }  
    

#### 鏈上出金 — 低於 50,000 USD，本人非托管錢包
    
    
    {  
      "walletType": 1,  
      "unhostWalletType": 0,  
      "transactionPurposeCategory": "servicesOrSalary"  
    }  
    

#### 鏈上出金 — 50,000 USD 及以上，法人 + 托管錢包

此情況下，交易目的為選填。
    
    
    {  
      "walletType": 0,  
      "vaspCode": "EXAMPLE_VASP",  
      "legalType": "company",  
      "companyName": "Example Ltda.",  
      "country": "BRA",  
      "poiType": "CNPJ",  
      "poiNumber": "00000000000000",  
      "sameEconomicGroup": "no"  
    }  
    

#### 鏈上出金 — 50,000 USD 及以上，他人非托管錢包
    
    
    {  
      "walletType": 1,  
      "unhostWalletType": 1,  
      "legalType": "individual",  
      "firstName": "Ana",  
      "lastName": "Silva",  
      "poiType": "CPF",  
      "poiNumber": "00000000000",  
      "sameEconomicGroup": "no",  
      "transactionPurposeCategory": "familyTransfers",  
      "transactionPurposeDetail": "giftDonation"  
    }  
    

#### 序列化後的問卷字段

以下請求片段展示如何將 `questionnaire` 作為 JSON 字符串提交。實際請求中，還需包含接口要求的其他必填參數。
    
    
    {  
      "questionnaire": "{\"walletType\":1,\"unhostWalletType\":0,\"transactionPurposeCategory\":\"servicesOrSalary\"}"  
    }