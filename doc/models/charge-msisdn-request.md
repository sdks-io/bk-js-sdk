
# Charge Msisdn Request

## Structure

`ChargeMsisdnRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country` | `string` | Required | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` |
| `currency` | `string` | Required | ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `merchantItemDescription` | `string` | Required | A short purchase description that appears on the consumer bill. A string longer than 20 characters will be truncated.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` |
| `merchantRequestId` | `string` | Required | Merchant-assigned unique request ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `merchantTransactionId` | `string` | Required | Merchant-assigned transaction ID.<br><br>_***Boku recommends merchants send this ID for future reference**_<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `msisdn` | `string` | Required | Consumer's mobile phone number.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `25` |
| `network` | `string` | Required | Alphanumeric code for the Carrier's Network ID. Any alphabetical characters must be in lower case (i.e. a-z)<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `10` |
| `totalAmount` | `number` | Required | Total amount to charge, including tax.<br><br>**Constraints**: `>= 0.001` |
| `merchantData` | `string \| undefined` | Optional | Merchant-supplied metadata. This metadata is returned in the 'charge' response and can be available in merchant reports.<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `255` |
| `notificationUrl` | `string \| undefined` | Optional | - |
| `timeout` | [`Timeout \| undefined`](../../doc/models/timeout.md) | Optional | Specifies how long to block waiting for a response |

## Example (as XML)

```xml
<charge-msisdn-request>
  <country>country8</country>
  <currency>currency4</currency>
  <merchant-id>merchant-id8</merchant-id>
  <merchant-item-description>merchant-item-description8</merchant-item-description>
  <merchant-request-id>merchant-request-id6</merchant-request-id>
  <merchant-transaction-id>merchant-transaction-id8</merchant-transaction-id>
  <msisdn>msisdn4</msisdn>
  <network>network0</network>
  <total-amount>48.16</total-amount>
  <timeout after="10000"></timeout>
  <merchant-data>merchant-data8</merchant-data>
  <notification-url>notification-url0</notification-url>
</charge-msisdn-request>
```

