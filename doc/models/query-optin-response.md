
# Query Optin Response

'query-optin' Response - General Elements

## Structure

`QueryOptinResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. |
| `merchantId` | `string \| undefined` | Optional | Boku-assigned merchant ID. |
| `optinId` | `string \| undefined` | Optional | Boku-assigned consumer opt-in ID. |
| `optinState` | [`OptinState \| undefined`](../../doc/models/optin-state.md) | Optional | Gives the state of the opt-in at the time this response was returned |
| `timestamp` | `string \| undefined` | Optional | Time original optin request was received ("YYYY-MM-DD hh:mm:ss").<br><br>All timestamps are in UTC.<br><br>**Constraints**: *Pattern*: `^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}$` |

## Example (as XML)

```xml
<query-optin-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <optin-state>
    <optin-status>pending-validate</optin-status>
    <country>GB</country>
    <network-id>gb-super</network-id>
    <account-identifier>te****st@boku.com</account-identifier>
    <issuer-unique-user-id>cc1c4f3</issuer-unique-user-id>
    <msisdn>msisdn8</msisdn>
    <msisdn-tail>msisdn-tail4</msisdn-tail>
  </optin-state>
  <merchant-id>merchant-id6</merchant-id>
  <optin-id>optin-id0</optin-id>
  <timestamp>timestamp6</timestamp>
</query-optin-response>
```

