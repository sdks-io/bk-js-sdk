
# Confirm Optin Request

'confirm-optin' Request - General Parameters

## Structure

`ConfirmOptinRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `merchantRequestId` | `string` | Required | Merchant-assigned unique request ID.<br><br>Multiple requests received with the same merchant-request-id will be handled idempotently within the idempotency window.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `merchantOptinId` | `string \| undefined` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` |
| `optinId` | `string \| undefined` | Optional | Boku-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `optinRequestId` | `string \| undefined` | Optional | The merchant-assigned ID used as 'merchant-request-id' in the original opt-in call.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |

## Example (as XML)

```xml
<confirm-optin-request>
  <merchant-id>gatewaymerchant</merchant-id>
  <merchant-request-id>1002004</merchant-request-id>
  <optin-id>IVXecDoa2f6Y3oOqp1f7</optin-id>
  <merchant-optin-id>merchant-optin-id2</merchant-optin-id>
  <optin-request-id>optin-request-id2</optin-request-id>
</confirm-optin-request>
```

