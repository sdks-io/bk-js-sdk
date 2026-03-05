
# Optin Request Qr Info

Specifies the format and content of the QR code information returned for issuers that support QR-based processing.

## Structure

`OptinRequestQrInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`TypeEnum`](../../doc/models/type-enum.md) | Required | - |

## Example (as XML)

```xml
<qr-info>
  <type>qr-content</type>
</qr-info>
```

