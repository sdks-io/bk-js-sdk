
# Validate Optin Response

'validate-optin' Response - General Elements

## Structure

`ValidateOptinResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` |
| `merchantRequestId` | `string` | Required | Merchant-assigned unique request ID.<br><br>**Constraints**: *Maximum Length*: `50` |
| `result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. |
| `optinId` | `string \| undefined` | Optional | Boku-assigned unique opt-in ID.<br><br>**Constraints**: *Maximum Length*: `24` |
| `optinRequestId` | `string \| undefined` | Optional | The merchant-assigned ID used as `merchant-request-id` in the original opt-in call.<br><br>**Constraints**: *Maximum Length*: `50` |
| `optinState` | [`OptinState \| undefined`](../../doc/models/optin-state.md) | Optional | Gives the state of the opt-in at the time this response was returned |
| `optinType` | [`OptinTypeEnum \| undefined`](../../doc/models/optin-type-enum.md) | Optional | Specifies which method to use to perform the opt-in. |
| `paymentMethod` | `string \| undefined` | Optional | The payment method selected<br><br>**Constraints**: *Maximum Length*: `50` |
| `priorOptin` | `boolean \| undefined` | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Indicates whether the user associated with the optinId has completed an optin within the past 3 months. Returned only when the merchant feature is enabled. When enabled, issuer-user-unique-identifier is omitted from the response. |

## Example (as XML)

```xml
<validate-optin-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <merchant-id>gatewaymerchant</merchant-id>
  <merchant-request-id>2032405</merchant-request-id>
  <optin-id>IVXecDoa2f6Y3oOqp1f7</optin-id>
  <optin-state>
    <optin-status>pending-confirm</optin-status>
    <country>GB</country>
    <network-id>gb-super</network-id>
    <account-identifier>te****st@boku.com</account-identifier>
    <issuer-unique-user-id>cc1c4f3</issuer-unique-user-id>
    <msisdn>msisdn8</msisdn>
    <msisdn-tail>msisdn-tail4</msisdn-tail>
  </optin-state>
  <optin-type>hosted</optin-type>
  <payment-method>superwallet</payment-method>
  <optin-request-id>optin-request-id4</optin-request-id>
</validate-optin-response>
```

