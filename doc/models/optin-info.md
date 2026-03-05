
# Optin Info

'optin-info' Response

## Structure

`OptinInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. |
| `optinNetworks` | [`OptinInfoOptinNetwork[] \| undefined`](../../doc/models/optin-info-optin-network.md) | Optional | A list of all supported opt-in methods on a per-network basis. |

## Example (as XML)

```xml
<optin-info>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <optin-network id="my-network-1" payment-method="payment-method4">
    <optin-types>
      <otp>
        <key1>val1</key1>
        <key2>val2</key2>
      </otp>
      <carrier-gw>
        <client-call method="GET" url="http://example.com"></client-call>
      </carrier-gw>
      <silent-mo>
        <send-sms destination="1234">
          <value>value0</value>
        </send-sms>
      </silent-mo>
      <hosted>
        <key1>val1</key1>
        <key2>val2</key2>
      </hosted>
    </optin-types>
  </optin-network>
  <optin-network id="my-network-2" payment-method="payment-method4">
    <optin-types>
      <otp>
        <key1>val1</key1>
        <key2>val2</key2>
      </otp>
      <carrier-gw>
        <client-call url="url0" method="GET"></client-call>
      </carrier-gw>
      <hosted>
        <key1>val1</key1>
        <key2>val2</key2>
      </hosted>
      <silent-mo>
        <send-sms destination="destination6">
          <value>value0</value>
        </send-sms>
      </silent-mo>
    </optin-types>
  </optin-network>
</optin-info>
```

