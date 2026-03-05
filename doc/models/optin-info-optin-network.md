
# Optin Info Optin Network

An opt-in method

## Structure

`OptinInfoOptinNetwork`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `optinTypes` | [`OptinInfoOptinTypes`](../../doc/models/optin-info-optin-types.md) | Required | Container element for each of the individual optin-type specific elements |
| `id` | `string \| undefined` | Optional | - |
| `paymentMethod` | `string \| undefined` | Optional | - |

## Example (as XML)

```xml
<optin-network id="id2" payment-method="payment-method0">
  <optin-types>
    <carrier-gw>
      <client-call url="url0" method="GET"></client-call>
    </carrier-gw>
    <hosted>
      <key1>val1</key1>
      <key2>val2</key2>
    </hosted>
    <otp>
      <key1>val1</key1>
      <key2>val2</key2>
    </otp>
    <silent-mo>
      <send-sms destination="destination6">
        <value>value0</value>
      </send-sms>
    </silent-mo>
  </optin-types>
</optin-network>
```

