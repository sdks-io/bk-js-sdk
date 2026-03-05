
# Check Eligibility Request

'check-eligibility' Request - General Parameters

## Structure

`CheckEligibilityRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Required | Boku-assigned merchant ID. |
| `country` | `string \| undefined` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` |
| `merchantOptinId` | `string \| undefined` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` |
| `optinId` | `string \| undefined` | Optional | Boku-assigned consumer opt-in ID. |

## Example (as XML)

```xml
<check-eligibility-request>
  <merchant-id>merchant-id4</merchant-id>
  <country>country2</country>
  <merchant-optin-id>merchant-optin-id4</merchant-optin-id>
  <optin-id>optin-id0</optin-id>
</check-eligibility-request>
```

