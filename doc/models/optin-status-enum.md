
# Optin Status Enum

Gives the status of the opt-in at the time this response was returned

## Enumeration

`OptinStatusEnum`

## Fields

| Name | Description |
|  --- | --- |
| `Pendingvalidate` | the consumer's opt-in details/authenticity is not yet been validated as being correct. For eg we have not yet verified if the user is authenticated to perform operations with the issuer by redirecting to the issuer provided UI |
| `Pendingconfirm` | all consumer and other opt-in details are validated at this point, we are simply awaiting confirmation from the caller that they wish this opt-in to be active for billing. |
| `Active` | the opt-in completed as valid and available for billing. |
| `Closed` | the opt-in was closed (e.g. because of a cancel-optin call) and can no longer be used for charges, but may be used for refunds if it had previously been active. |

