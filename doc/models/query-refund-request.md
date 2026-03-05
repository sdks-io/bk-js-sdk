
# Query Refund Request

'query-refund' Request

## Structure

`QueryRefundRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country` | `string` | Required | ISO 3166-1 alpha-2 country code within which to search for refunds.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `merchantRefundId` | `string \| undefined` | Optional | The merchant-refund-id of the original refund-charge-request.<br><br>Can match multiple transactions<br><br>Required if refund-id is not provided.  Do not include if refund-id is provided.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `128` |
| `refundId` | `string \| undefined` | Optional | The refund-id returned from the original refund-charge-response.<br><br>Will match only a single transaction.<br><br>Required if merchant-refund-id is not provided.  Do not include if merchant-refund-id is provided.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `24` |

## Example (as XML)

```xml
<query-refund-request>
  <country>GB</country>
  <merchant-id>gatewaymerchant</merchant-id>
  <refund-id>875661634570289152</refund-id>
  <merchant-refund-id>merchant-refund-id0</merchant-refund-id>
</query-refund-request>
```

