
# Account Profile Request

'account-profile-request' Request general elements

## Structure

`AccountProfileRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country` | `string` | Required | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `selectors` | [`AccountProfileSelector[]`](../../doc/models/account-profile-selector.md) | Required | Container element for a list of account profile selectors.<br><br>**Constraints**: *Minimum Items*: `1`, *Maximum Items*: `30` |
| `includeCarrierData` | `boolean \| undefined` | Optional | true (default) to include carrier profile data in the response; false only include data local to Boku |

## Example (as XML)

```xml
<account-profile-request>
  <merchant-id>gatewaymerchant</merchant-id>
  <country>GB</country>
  <include-carrier-data>true</include-carrier-data>
  <selectors>
    <selectors optin-id="535763050955802561:US" acr="acr0" msisdn="msisdn2" network-id="network-id4">
      <merchant-optin-id>merchant-optin-id8</merchant-optin-id>
    </selectors>
    <selectors optin-id="535763059545737153:US" acr="acr0" msisdn="msisdn2" network-id="network-id4">
      <merchant-optin-id>merchant-optin-id8</merchant-optin-id>
    </selectors>
  </selectors>
</account-profile-request>
```

