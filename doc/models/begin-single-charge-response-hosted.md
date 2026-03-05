
# Begin Single Charge Response Hosted

## Structure

`BeginSingleChargeResponseHosted`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `redirectUrl` | `string` | Required | URL, where the user should be redirected to so the charge, can be authorized<br><br>**Constraints**: *Maximum Length*: `2048` |
| `qrInfo` | [`BeginSingleChargeResponseQrInfo \| undefined`](../../doc/models/begin-single-charge-response-qr-info.md) | Optional | - |

## Example (as XML)

```xml
<hosted>
  <redirect-url>https://www.superwallet.com/authorize</redirect-url>
  <qr-info>
    <source>source2</source>
    <type>qr-content</type>
  </qr-info>
</hosted>
```

