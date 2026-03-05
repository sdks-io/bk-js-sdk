
# Register Seller of Record Request

## Structure

`RegisterSellerOfRecordRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `businessDetails` | [`BusinessDetails`](../../doc/models/business-details.md) | Required | Container element for business details |
| `country` | `string` | Required | ISO 3166-1 alpha-2 country code where the seller of record is incorporated<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |
| `merchantRequestId` | `string` | Required | Merchant-assigned unique request ID.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` |

## Example (as XML)

```xml
<register-seller-of-record-request>
  <business-details>
    <business-address>business-address0</business-address>
    <business-contact-number>business-contact-number4</business-contact-number>
    <business-contact-person>business-contact-person4</business-contact-person>
    <business-legal-name>business-legal-name6</business-legal-name>
    <business-registration-number>business-registration-number2</business-registration-number>
    <doing-business-as>doing-business-as6</doing-business-as>
    <merchant-category-code>merchant-category-code8</merchant-category-code>
    <business-category>business-category8</business-category>
    <business-url>business-url2</business-url>
  </business-details>
  <country>country4</country>
  <merchant-id>merchant-id2</merchant-id>
  <merchant-request-id>merchant-request-id2</merchant-request-id>
</register-seller-of-record-request>
```

