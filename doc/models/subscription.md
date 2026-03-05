
# Subscription

## Structure

`Subscription`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `isSubscription` | `boolean` | Required | True if the charge is for a subscription, false otherwise |
| `period` | [`Period \| undefined`](../../doc/models/period.md) | Optional | The period of the subscription (at which interval the consumer is being charged) |
| `renewal` | `boolean \| undefined` | Optional | False if this is the first charge in a subscription, true if the charge is a renewal (second period onwards) |

## Example (as XML)

```xml
<subscription is-subscription="true">
  <period unit="month" count="1"></period>
  <renewal>true</renewal>
</subscription>
```

