
# Charge Request

'charge' Request - General Parameters

## Structure

`ChargeRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currency` | `string` | Required | ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `merchantItemDescription` | `string` | Required | A short purchase description that appears on the consumer bill. A string longer than 20 characters will be truncated.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` |
| `merchantRequestId` | `string` | Required | Merchant-assigned unique request ID.<br><br>Multiple requests received with the same merchant-request-id will be handled idempotently within the idempotency window.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `merchantTransactionId` | `string` | Required | Merchant-assigned transaction ID.<br><br>_***Boku recommends merchants send this ID for future reference**_<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `totalAmount` | `number` | Required | Total amount to charge, including tax.<br><br>**Constraints**: `>= 0.001` |
| `consumerIpAddress` | `string \| undefined` | Optional | The IP address of the consumer. Helps improve fraud detection by supporting internal risk checks and partner decisions. Supports IPv4 and IPv6 formats.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `39` |
| `merchantData` | `string \| undefined` | Optional | Merchant-supplied metadata. This metadata is returned in the 'charge' response and can be available in merchant reports.<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `255` |
| `merchantOptinId` | `string \| undefined` | Optional | Merchant-assigned unique opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` |
| `notificationUrl` | `string \| undefined` | Optional | Supplies the URL for Boku to send a notification once the charge is complete.<br><br>_***Required only for transactions open longer than 24 hours, such as direct debits. Consult your Integration Manager to confirm if this is needed for your integration.**_<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` |
| `optinId` | `string \| undefined` | Optional | Boku-assigned consumer opt-in ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `productSku` | `string \| undefined` | Optional | A merchant-defined identifier for the subscription product. Required only when the opt-in purpose is 'subscription-mandate'. The SKU used in the charge request must match the one provided during opt-in. |
| `sellerOfRecord` | [`SellerOfRecord \| undefined`](../../doc/models/seller-of-record.md) | Optional | Optin and Charge Request API can be made for specific Seller of Record previously registered with Boku. |
| `settlement` | [`Settlement \| undefined`](../../doc/models/settlement.md) | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Element containing settlement information about the original charge. |
| `sourceCountry` | `string \| undefined` | Optional | ISO 3166-1 alpha-2 country code where this operation is occurring (e.g., which storefront).<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` |
| `subscription` | [`Subscription \| undefined`](../../doc/models/subscription.md) | Optional | - |
| `timeout` | [`Timeout \| undefined`](../../doc/models/timeout.md) | Optional | Specifies how long to block waiting for a response |

## Example (as XML)

```xml
<charge-request>
  <currency>GBP</currency>
  <merchant-data>TY235g897qWs</merchant-data>
  <merchant-id>gatewaymerchant</merchant-id>
  <merchant-item-description>Puzzle game</merchant-item-description>
  <merchant-request-id>1002008</merchant-request-id>
  <merchant-transaction-id>9002005</merchant-transaction-id>
  <optin-id>IVXecDoa2f6Y3oOqp1f7</optin-id>
  <total-amount>12.34</total-amount>
  <timeout after="10000"></timeout>
  <consumer-ip-address>24.196.237.108</consumer-ip-address>
  <merchant-optin-id>merchant-optin-id8</merchant-optin-id>
  <notification-url>notification-url8</notification-url>
</charge-request>
```

