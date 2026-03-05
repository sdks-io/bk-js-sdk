
# Settlement

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

Element containing settlement information about the original charge.

## Structure

`Settlement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `string \| undefined` | Optional | Merchant-supplied identifier used to route funds to the appropriate settlement bank account for the transaction. |
| `currency` | `string \| undefined` | Optional | ISO 4217 three-letter settlement currency code. |
| `exchangeRate` | `number \| undefined` | Optional | This is the exchange rate that is used to calculate the gross merchant amount.<br>gross merchant amount = local currency (charge amount) * exchange rate |
| `grossMerchantAmount` | `number \| undefined` | Optional | Gross transaction amount converted to desired settlement currency<br><br>**Constraints**: `>= 0.001` |

## Example (as XML)

```xml
<Settlement>
  <account-id>account-id4</account-id>
  <currency>currency6</currency>
  <exchange-rate>225.9</exchange-rate>
  <gross-merchant-amount>164.94</gross-merchant-amount>
</Settlement>
```

