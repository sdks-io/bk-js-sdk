
# Optin Response

'optin' Response - General Parameters

## Structure

`OptinResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` |
| `merchantRequestId` | `string` | Required | Merchant-assigned unique request ID.<br><br>**Constraints**: *Maximum Length*: `50` |
| `result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. |
| `hosted` | [`OptinResponseHosted \| undefined`](../../doc/models/optin-response-hosted.md) | Optional | Provides information for proceeding with a hosted opt-in. |
| `merchantOptinId` | `string \| undefined` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` |
| `optinId` | `string \| undefined` | Optional | Boku-assigned unique opt-in ID.<br><br>**Constraints**: *Maximum Length*: `24` |
| `optinState` | [`OptinState \| undefined`](../../doc/models/optin-state.md) | Optional | Gives the state of the opt-in at the time this response was returned |
| `optinType` | [`OptinTypeEnum \| undefined`](../../doc/models/optin-type-enum.md) | Optional | Specifies which method to use to perform the opt-in. |
| `paymentMethod` | `string \| undefined` | Optional | The payment method selected.<br><br>**Constraints**: *Maximum Length*: `50` |
| `sellerOfRecord` | [`SellerOfRecord \| undefined`](../../doc/models/seller-of-record.md) | Optional | Optin and Charge Request API can be made for specific Seller of Record previously registered with Boku. |
| `timestamp` | `string \| undefined` | Optional | Time request was received ("YYYY-MM-DD hh:mm:ss").<br><br>All timestamps are in UTC.<br><br>**Constraints**: *Pattern*: `^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}$` |

## Example (as XML)

```xml
<optin-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <timestamp>2015-02-40 04:44:16</timestamp>
  <merchant-id>gatewaymerchant</merchant-id>
  <merchant-request-id>2032405</merchant-request-id>
  <optin-id>IVXecDoa2f6Y3oOqp1f7</optin-id>
  <optin-state>
    <optin-status>pending-validate</optin-status>
    <country>GB</country>
    <network-id>gb-super</network-id>
    <account-identifier>te****st@boku.com</account-identifier>
    <issuer-unique-user-id>cc1c4f3</issuer-unique-user-id>
    <msisdn>msisdn8</msisdn>
    <msisdn-tail>msisdn-tail4</msisdn-tail>
  </optin-state>
  <optin-type>hosted</optin-type>
  <hosted>
    <optin-url>https://www.issuer.com/optin/2032405</optin-url>
    <qr-info>
      <source>source2</source>
      <type>qr-content</type>
    </qr-info>
  </hosted>
  <payment-method>superwallet</payment-method>
  <merchant-optin-id>merchant-optin-id8</merchant-optin-id>
</optin-response>
```

