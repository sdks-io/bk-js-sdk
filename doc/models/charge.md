
# Charge

## Structure

`Charge`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chargeId` | `string` | Required | Boku-generated unique ID for the charge.<br><br>**Constraints**: *Maximum Length*: `24` |
| `chargeStatus` | [`ChargeStatusEnum`](../../doc/models/charge-status-enum.md) | Required | Status of the charge at the time this response was returned.<br><br>If 'in-progress' is returned, the charge call should be re-issued with the same request ID until a final status is reached.<br>If null, no charge was created (e.g., because the request was rejected). |
| `country` | `string` | Required | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` |
| `currency` | `string` | Required | ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` |
| `merchantItemDescription` | `string` | Required | A short purchase description that appears on the consumer bill.<br><br>**Constraints**: *Maximum Length*: `255` |
| `merchantTransactionId` | `string` | Required | Merchant-assigned transaction ID.<br><br>_***Boku recommends merchants send this ID for future reference**_<br><br>**Constraints**: *Maximum Length*: `128` |
| `networkId` | `string` | Required | Issuer's Network ID.<br><br>**Constraints**: *Maximum Length*: `10` |
| `result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. |
| `timestamp` | `string` | Required | Time original charge request was received ("YYYY-MM-DD hh:mm:ss").<br><br>All timestamps are in UTC.<br><br>**Constraints**: *Pattern*: `^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}$` |
| `totalAmount` | `number` | Required | Total amount charged or attempted to charge, including tax.<br><br>**Constraints**: `>= 0.001` |
| `issuerTransactionReference` | `string \| undefined` | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Issuer Transaction Reference |
| `issuerUniqueUserId` | `string \| undefined` | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Unique user ID provided by the payment provider. This value could be an ID that is not recognizable to the user.<br><br>**Constraints**: *Maximum Length*: `255` |
| `merchantData` | `string \| undefined` | Optional | Merchant-supplied metadata |
| `reversal` | [`Reversal \| undefined`](../../doc/models/reversal.md) | Optional | Contains information about the reversal status of this transaction.<br>If present, charge may be considered reversed. If not present, no reversal request has been received. |

## Example (as XML)

```xml
<charge>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation successful</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <charge-status>success</charge-status>
  <charge-id>b368363a00bbddbf794eba33</charge-id>
  <timestamp>2015-02-40 04:44:16</timestamp>
  <merchant-id>gatewaymerchant</merchant-id>
  <merchant-transaction-id>9002005</merchant-transaction-id>
  <country>GB</country>
  <network-id>gb-super</network-id>
  <currency>GBP</currency>
  <total-amount>12.34</total-amount>
  <merchant-item-description>Puzzle game</merchant-item-description>
  <issuer-transaction-reference>issuer-transaction-reference0</issuer-transaction-reference>
  <issuer-unique-user-id>issuer-unique-user-id0</issuer-unique-user-id>
  <merchant-data>merchant-data6</merchant-data>
  <reversal></reversal>
</charge>
```

