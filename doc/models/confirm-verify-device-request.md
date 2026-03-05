
# Confirm Verify Device Request

'confirm-verify-device' Request - General Parameters

## Structure

`ConfirmVerifyDeviceRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `merchantRequestId` | `string` | Required | Merchant-assigned request ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `otp` | `string` | Required | One-time PIN entered by the consumer. Minimum 4 characters.<br><br>**Constraints**: *Minimum Length*: `4`, *Maximum Length*: `10` |
| `verifySessionId` | `bigint` | Required | Boku-assigned device verification session ID.<br><br>**Constraints**: `>= 1`, `<= 9.223372036854776E+18` |
| `country` | `string \| undefined` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` |
| `merchantOptinId` | `string \| undefined` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` |
| `optinId` | `string \| undefined` | Optional | Boku-assigned consumer opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |

## Example (as XML)

```xml
<confirm-verify-device-request>
  <merchant-id>merchant-id6</merchant-id>
  <merchant-request-id>merchant-request-id8</merchant-request-id>
  <otp>otp4</otp>
  <verify-session-id>58</verify-session-id>
  <country>country0</country>
  <merchant-optin-id>merchant-optin-id2</merchant-optin-id>
  <optin-id>optin-id8</optin-id>
</confirm-verify-device-request>
```

