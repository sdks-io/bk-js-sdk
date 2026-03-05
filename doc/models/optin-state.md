
# Optin State

Gives the state of the opt-in at the time this response was returned

## Structure

`OptinState`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country` | `string` | Required | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` |
| `optinStatus` | [`OptinStatusEnum`](../../doc/models/optin-status-enum.md) | Required | Gives the status of the opt-in at the time this response was returned |
| `accountIdentifier` | `string \| undefined` | Optional | Free-text consumer account identifier provided by the payment provider. This value will be recognizable to the user and might not be unique.<br><br>**Constraints**: *Maximum Length*: `100` |
| `issuerUniqueUserId` | `string \| undefined` | Optional | Unique user ID provided by the payment provider. This value could be an ID that is not recognizable to the user.<br><br>**Constraints**: *Maximum Length*: `255` |
| `msisdn` | `string \| undefined` | Optional | Consumer's mobile phone number. |
| `msisdnTail` | `string \| undefined` | Optional | Trailing digits of the consumer's mobile phone number. Useful if carrier does not allow storage of full MSISDN |
| `networkId` | `string \| undefined` | Optional | The internal network ID of the user, as declared in `network-info` -> `network[id]`<br><br>**Constraints**: *Maximum Length*: `10` |

## Example (as XML)

```xml
<optin-state>
  <optin-status>pending-validate</optin-status>
  <country>GB</country>
  <network-id>gb-super</network-id>
  <account-identifier>te****st@boku.com</account-identifier>
  <issuer-unique-user-id>cc1c4f3</issuer-unique-user-id>
  <msisdn>msisdn0</msisdn>
  <msisdn-tail>msisdn-tail2</msisdn-tail>
</optin-state>
```

