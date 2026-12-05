---
api_type: reference
source_type: llms_txt
version: ''
scope: crypto
asset_class: digital_asset
domain: exchanges
provider: kraken
provider_name: Kraken
product: api
product_id: kraken
source_url: 'https://docs.kraken.com/institutional/api-reference/prime-fix/logon'
updated_at: 2026-12-05
---

# Logon

> Authenticate and establish a FIX session using HMAC SHA-256 signature-based authentication.

The Logon message is used to authenticate and establish a FIX session. It includes signature-based authentication using HMAC SHA-256.

> [tab] FIX Specification
>
> **header** *required*
>
> MsgType `A`
>
> **98 - EncryptMethod** `integer` *required*
>
> Must be `0` (none).
>
> **108 - HeartBtInt** `integer` *required*
>
> Heartbeat interval in seconds. Both sides use the same value.
>
> **141 - ResetSeqNumFlag** `boolean`
>
> Indicates both sides of a FIX session should reset sequence numbers.
>
> **95 - RawDataLength** `integer` *required*
>
> Length of RawData(96), the signature.
>
> **96 - RawData** `string` *required*
>
> Contains the signature. See [Creating a Signature](#creating-a-signature).
>
> **554 - Password** `string` *required*
>
> Contains the API Key for the Prime API user.
>
> **trailer** *required*

> [tab] Example
>
> **Logon Request:**
>
> ```text theme={null}
> 8=FIX.4.4|9=143|35=A|34=1|49=CLIENT_COMPID|52=20220915-18:29:58.756|56=KRAKEN_COMPID|95=44|96=ZduZiNxyxS7_4UPDesOryd9KVEecg9LAqqTRR79Pp20=|98=0|108=60|141=Y|554=PMsU9ypImeJ0ad9X39ngzPYRA|10=248|
> ```
>
> **Logon Response:**
>
> ```text theme={null}
> 8=FIX.4.4|9=78|35=A|34=1|49=KRAKEN_COMPID|52=20220915-18:29:58.765|56=CLIENT_COMPID|98=0|108=60|141=Y|10=255|
> ```

## Creating a Signature

The signature is created by concatenating:

* SendingTime (52), exactly as sent in the Logon message
* ASCII 01 value
* MsgSeqNum (34) as a string
* ASCII 01 value
* SenderCompID (49)
* ASCII 01 value
* TargetCompID (56)

This string is then signed using the HMAC SHA-256 algorithm and the API Secret for the API Key. Encode the result as URL-safe base64 (RFC 4648 section 5, with `=` padding) and send it in RawData(96), with its length in RawDataLength(95). Send the API Key in Password(554).

### Sample Java Code

```java theme={null}
/**
 * Takes a Message, an apiKey and apiSecret and uses the HMAC-SHA256 algorithm to
 * sign a FIX message by appending the sending-time sequenceNumber, SenderCompID 
 * and TargetCompID with \u0001 separator and signing using the secret, putting it 
 * into RawData in URL-safe Base64 encoding.
 */
private static void signLogon(final Message message,
                              final SessionID sessionId,
                              final String apiKey,
                              final String apiSecret) throws FieldNotFound {
    final var senderCompId = sessionId.getSenderCompID();
    final var targetCompId = sessionId.getTargetCompID();
    final var sendingTime = message.getString(SendingTime.FIELD);
    final var seqNum = message.getInt(MsgSeqNum.FIELD);
    final var sep = "\u0001";
    
    final var hmac = sign(apiSecret, sendingTime + sep + seqNum + sep + 
                         senderCompId + sep + targetCompId);
    
    message.setString(Password.FIELD, apiKey);
    message.setInt(RawDataLength.FIELD, hmac.length());
    message.setString(RawData.FIELD, hmac);
}

private static String sign(final String apiSecret, final String data) {
    final var mac = HmacUtils.getInitializedMac(HmacAlgorithms.HMAC_SHA_256,
                                               apiSecret.getBytes());
    final var encodedBytes = mac.doFinal(data.getBytes());
    final var encoder = Base64.getUrlEncoder(); //URL Safe Base64
    return encoder.encodeToString(encodedBytes);
}
```

> [!NOTE]
>
> **Dependencies**
>
> This sample relies on Apache Commons-Codec and QuickFIX for Java.
