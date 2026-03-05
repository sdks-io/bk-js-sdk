
# Begin Single Charge Request Hosted

## Structure

`BeginSingleChargeRequestHosted`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `forwardUrl` | `string` | Required | Supplies the URL for Boku to redirect the consumer back to the merchant UI to complete authentication.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `2048` |
| `qrInfo` | [`BeginSingleChargeRequestQrInfo \| undefined`](../../doc/models/begin-single-charge-request-qr-info.md) | Optional | 'Begin Single Charge request QR info' - General Parameters |
| `useMobileFlow` | `boolean \| undefined` | Optional | True if a mobile-optimized purchase flow should be used for this request, false otherwise.<br><br>Example: A non-mobile-optimized flow could display a QR code on the user's mobile. The user would be unable to scan the QR code because they are already on their mobile.<br><br>A mobile-optimized flow could display a mobile login page to the user.<br><br>**Default**: `false` |

## Example (as XML)

```xml
<hosted>
  <forward-url>https://www.boku.com/forward</forward-url>
  <qr-info>
    <type>qr-content</type>
  </qr-info>
  <use-mobile-flow>false</use-mobile-flow>
</hosted>
```

