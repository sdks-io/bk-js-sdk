
# Optin Type Enum

Specifies which method to use to perform the opt-in.

## Enumeration

`OptinTypeEnum`

## Fields

| Name | Description |
|  --- | --- |
| `Otp` | Sends a one-time PIN to the consumer via SMS, confirmed via `confirm-optin`. |
| `Carriergw` | Verifies the consumer via a ping through the carrier gateway. |
| `Hosted` | Redirects the consumer to an issuer-provided UI for verification. |
| `Silentmo` | Verifies the consumer by sending a silent SMS from the device. |

