
# Account Profile Selector

Account Profile Selector - General elements

## Structure

`AccountProfileSelector`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acr` | `string \| undefined` | Optional | Issuer's charge token. |
| `merchantOptinId` | `string \| undefined` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` |
| `msisdn` | `string \| undefined` | Optional | Consumer's mobile phone number normalized into international MSISDN format: country code + mobile phone number |
| `networkId` | `string \| undefined` | Optional | Carrier payment method's Network ID. |
| `optinId` | `string \| undefined` | Optional | Boku-assigned unique opt-in ID. |

## Example (as XML)

```xml
<AccountProfileSelector optin-id="FAHVkwAAABNDTgAAAAAAAA" msisdn="15555551212" acr="" network-id="my-network">
  <merchant-optin-id>merchant-optin-id8</merchant-optin-id>
</AccountProfileSelector>
```

