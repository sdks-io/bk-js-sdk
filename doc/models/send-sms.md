
# Send Sms

Describes an SMS to be sent from the client device.

## Structure

`SendSms`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `destination` | `string \| undefined` | Optional | Destination address (short-code or phone number) to send the message to |
| `value` | `string \| undefined` | Optional | Body of the message to be sent, containing placeholders that must be replaced before using |

## Example (as XML)

```xml
<SendSms destination="destination4">
  <value>value2</value>
</SendSms>
```

