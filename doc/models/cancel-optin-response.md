
# Cancel Optin Response

'cancel-optin' Response - General Elements

## Structure

`CancelOptinResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` |
| `merchantRequestId` | `string` | Required | Merchant-assigned request ID.<br><br>**Constraints**: *Maximum Length*: `50` |
| `optinId` | `string` | Required | Boku-assigned unique opt-in ID for the consumer.<br><br>**Constraints**: *Maximum Length*: `24` |
| `result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. |
| `optinState` | [`OptinState \| undefined`](../../doc/models/optin-state.md) | Optional | Gives the state of the opt-in at the time this response was returned |
| `optinType` | [`OptinTypeEnum \| undefined`](../../doc/models/optin-type-enum.md) | Optional | Specifies which method to use to perform the opt-in. |

## Example (as XML)

```xml
<cancel-optin-response>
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
  <merchant-request-id>1002006</merchant-request-id>
  <optin-id>IVXecDoa2f6Y3oOqp1f7</optin-id>
  <optin-state>
    <optin-status>closed</optin-status>
    <country>GB</country>
    <network-id>gb-super</network-id>
    <account-identifier>account-identifier2</account-identifier>
    <issuer-unique-user-id>issuer-unique-user-id4</issuer-unique-user-id>
    <msisdn>msisdn8</msisdn>
    <msisdn-tail>msisdn-tail4</msisdn-tail>
  </optin-state>
  <optin-type>hosted</optin-type>
</cancel-optin-response>
```

