
# Confirm Verify Device Response

'confirm-verify-device' Response - General Elements

## Structure

`ConfirmVerifyDeviceResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. |
| `merchantId` | `string \| undefined` | Optional | Boku-assigned merchant ID. Provided if result.status == OK. |
| `merchantRequestId` | `string \| undefined` | Optional | Merchant-assigned request ID. |
| `optinId` | `string \| undefined` | Optional | Boku-assigned consumer opt-in ID. Provided if result.status == OK. |
| `verifySessionId` | `bigint \| undefined` | Optional | Boku-assigned device verification session ID. Provided if result.status == OK. |

## Example (as XML)

```xml
<confirm-verify-device-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <merchant-id>merchant-id8</merchant-id>
  <merchant-request-id>merchant-request-id4</merchant-request-id>
  <optin-id>optin-id6</optin-id>
  <verify-session-id>22</verify-session-id>
</confirm-verify-device-response>
```

