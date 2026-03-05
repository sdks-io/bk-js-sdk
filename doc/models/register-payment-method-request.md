
# Register Payment Method Request

## Structure

`RegisterPaymentMethodRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country` | `string` | Required | ISO 3166-1 alpha-2 country code where the payment method should be registered<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `merchantRequestId` | `string` | Required | Merchant-assigned unique request ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `sellerOfRecord` | [`SellerOfRecord`](../../doc/models/seller-of-record.md) | Required | Optin and Charge Request API can be made for specific Seller of Record previously registered with Boku. |
| `networkId` | `string \| undefined` | Optional | Issuer's network ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `10` |
| `paymentMethod` | `string \| undefined` | Optional | The payment method to be registered. Each Local Payment Method provider will be its own payment method. A list of available values will be provided on demand.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `100` |

## Example (as XML)

```xml
<register-payment-method-request>
  <country>country8</country>
  <merchant-id>merchant-id2</merchant-id>
  <merchant-request-id>merchant-request-id6</merchant-request-id>
  <seller-of-record>
    <id>73tdolramou0m6jnqyb6pkk3</id>
  </seller-of-record>
  <network-id>network-id6</network-id>
  <payment-method>payment-method2</payment-method>
</register-payment-method-request>
```

