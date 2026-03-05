
# Resend Otp Response

'resend-otp' Response

## Structure

`ResendOtpResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Required | Boku-assigned merchant ID. |
| `result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. |
| `merchantRequestId` | `string \| undefined` | Optional | Merchant-assigned unique request id. Required if provided in request. |
| `optinId` | `string \| undefined` | Optional | Boku-assigned unique opt-in id. Required if the opt-in exists. |

## Example (as XML)

```xml
<resend-otp-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <merchant-id>my-merchant</merchant-id>
  <merchant-request-id>ktl54fd96534</merchant-request-id>
  <optin-id>543798789</optin-id>
</resend-otp-response>
```

