
# Network Info Network

## Structure

`NetworkInfoNetwork`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country` | `string` | Required | - |
| `id` | `string` | Required | - |
| `name` | `string` | Required | - |
| `logo` | `string \| undefined` | Optional | - |
| `mccMncMappings` | [`MccMncMapping[] \| undefined`](../../doc/models/mcc-mnc-mapping.md) | Optional | - |
| `paymentMethod` | `string \| undefined` | Optional | - |
| `status` | [`StatusEnum \| undefined`](../../doc/models/status-enum.md) | Optional | - |

## Example (as XML)

```xml
<NetworkInfoNetwork country="country4" id="id0" name="name0" logo="logo4" payment-method="payment-method2" status="pending">
  <mcc-mnc-mappings>
    <mcc-mnc-mappings mcc="mcc8" mnc="mnc0"></mcc-mnc-mappings>
  </mcc-mnc-mappings>
</NetworkInfoNetwork>
```

