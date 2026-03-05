
# Optin Request Hosted

Container for parameters required _**only**_ when `optin-type` is `hosted`.

## Structure

`OptinRequestHosted`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `forwardUrl` | `string` | Required | Supplies the URL for Boku to redirect the consumer back to the merchant UI to complete authentication.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `2048` |
| `qrInfo` | [`OptinRequestQrInfo \| undefined`](../../doc/models/optin-request-qr-info.md) | Optional | Specifies the format and content of the QR code information returned for issuers that support QR-based processing. |
| `useMobileFlow` | `boolean \| undefined` | Optional | True if a mobile-optimized opt-in flow should be used for this request, false otherwise.<br><br>Example: A non-mobile-optimized flow could display a QR code on the user's mobile. The user would be unable to scan the QR code because they are already on their mobile.<br><br>A mobile-optimized flow could display a mobile login page to the user.<br><br>**Default**: `false` |

## Example (as XML)

```xml
<hosted>
  <forward-url>https://merchant.com/redirect/2032405</forward-url>
  <qr-info></qr-info>
  <use-mobile-flow>false</use-mobile-flow>
</hosted>
```

