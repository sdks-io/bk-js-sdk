
# Refund Charge Notification

## Structure

`RefundChargeNotification`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `send` | `boolean` | Required | Flag to indicate if a notification should be sent for this refund.<br><br>**Default**: `false` |
| `url` | `string \| undefined` | Optional | Supplies the URL for Boku to send a notification once the refund is complete.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `2147483647` |

## Example (as XML)

```xml
<notification send="true" url="https://www.boku.com/notify"></notification>
```

