
# Msisdn Network Response

## Structure

`MsisdnNetworkResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. |
| `country` | `string \| undefined` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` |
| `msisdn` | `string \| undefined` | Optional | Consumer's mobile phone number normalized into international MSISDN format: country code + mobile phone number |
| `networkId` | `string \| undefined` | Optional | Unique identifier for the network |

## Example (as XML)

```xml
<msisdn-network-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <country>country8</country>
  <msisdn>msisdn4</msisdn>
  <network-id>network-id6</network-id>
</msisdn-network-response>
```

