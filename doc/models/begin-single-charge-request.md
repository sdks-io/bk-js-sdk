
# Begin Single Charge Request

'begin-single-charge' Request - General Parameters

## Structure

`BeginSingleChargeRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chargeType` | `string` | Required, Constant | Type of charge.<br><br>**Value**: `'hosted'` |
| `country` | `string` | Required | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` |
| `currency` | `string` | Required | ISO 4217 three-letter currency code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{3}$` |
| `hosted` | [`BeginSingleChargeRequestHosted`](../../doc/models/begin-single-charge-request-hosted.md) | Required | - |
| `merchantConsumerId` | `string` | Required | Unique identifier for the consumer, assigned by the merchant.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `64` |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `merchantItemDescription` | `string` | Required | A description of the purchased item.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` |
| `merchantRequestId` | `string` | Required | Merchant-assigned unique request ID.<br><br>Multiple requests received with the same merchant-request-id will be handled idempotently within the idempotency window.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `merchantTransactionId` | `string` | Required | Merchant-assigned transaction ID.<br><br>_***Boku recommends merchants send this ID for future reference.**_<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `paymentMethod` | `string` | Required | The payment method selected by the consumer.<br><br>Each wallet provider will be its own payment method. A list of available values will be provided on demand.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `totalAmount` | `number` | Required | Total amount to charge, including tax.<br><br>**Constraints**: `>= 0.001` |
| `consumerIpAddress` | `string \| undefined` | Optional | The IP address of the consumer. Helps improve fraud detection by supporting internal risk checks and partner decisions. Supports IPv4 and IPv6 formats.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `39` |
| `consumerTransactionData` | `Record<string, string> \| undefined` | Optional | - |
| `merchantData` | `string \| undefined` | Optional | Merchant-supplied metadata. This metadata is returned in the 'begin-single-charge' response and can be available in merchant reports.<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `255` |
| `notificationUrl` | `string \| undefined` | Optional | Supplies the URL for Boku to send a notification once the charge is complete.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` |
| `sellerOfRecord` | [`SellerOfRecord \| undefined`](../../doc/models/seller-of-record.md) | Optional | Optin and Charge Request API can be made for specific Seller of Record previously registered with Boku. |
| `settlement` | [`Settlement \| undefined`](../../doc/models/settlement.md) | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Element containing settlement information about the original charge. |
| `sourceCountry` | `string \| undefined` | Optional | ISO 3166-1 alpha-2 country code where this operation is occurring (e.g., which storefront).<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` |
| `timeout` | [`Timeout \| undefined`](../../doc/models/timeout.md) | Optional | Specifies how long to block waiting for a response |

## Example (as XML)

```xml
<begin-single-charge-request>
  <charge-type>hosted</charge-type>
  <country>country0</country>
  <currency>currency6</currency>
  <hosted>
    <forward-url>https://www.boku.com/forward</forward-url>
    <qr-info>
      <type>qr-content</type>
    </qr-info>
    <use-mobile-flow>false</use-mobile-flow>
  </hosted>
  <merchant-consumer-id>merchant-consumer-id0</merchant-consumer-id>
  <merchant-id>merchant-id6</merchant-id>
  <merchant-item-description>merchant-item-description0</merchant-item-description>
  <merchant-request-id>merchant-request-id2</merchant-request-id>
  <merchant-transaction-id>merchant-transaction-id0</merchant-transaction-id>
  <payment-method>payment-method6</payment-method>
  <total-amount>33.42</total-amount>
  <seller-of-record>
    <id>73tdolramou0m6jnqyb6pkk3</id>
  </seller-of-record>
  <timeout after="10000"></timeout>
  <consumer-ip-address>consumer-ip-address4</consumer-ip-address>
  <consumer-transaction-data>
    <key0>consumer-transaction-data7</key0>
    <key1>consumer-transaction-data8</key1>
  </consumer-transaction-data>
  <merchant-data>merchant-data0</merchant-data>
  <notification-url>notification-url2</notification-url>
</begin-single-charge-request>
```

