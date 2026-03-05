
# Msisdn Network Request

## Structure

`MsisdnNetworkRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country` | `string` | Required | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `msisdn` | `string` | Required | Consumer's mobile phone number.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `25` |

## Example (as XML)

```xml
<msisdn-network-request>
  <country>country2</country>
  <merchant-id>merchant-id4</merchant-id>
  <msisdn>msisdn8</msisdn>
</msisdn-network-request>
```

