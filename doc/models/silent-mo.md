
# Silent Mo

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

Indicates that this network supports "silent MO" based opt-in verification, and gives instructions on the MO to send.

## Structure

`SilentMo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sendSms` | [`SendSms`](../../doc/models/send-sms.md) | Required | Describes an SMS to be sent from the client device. |

## Example (as XML)

```xml
<SilentMo>
  <send-sms destination="destination6">
    <value>value0</value>
  </send-sms>
</SilentMo>
```

