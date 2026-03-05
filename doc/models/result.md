
# Result

The 'result' element is defined in every response type. It is used to convey the outcome of an API request.

## Structure

`Result`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `message` | `string` | Required | Description of the reason code |
| `reasonCode` | `number` | Required | Provides additional information for the status |
| `retriable` | `boolean` | Required | **true** if the request can be retried; **false** otherwise |
| `status` | [`ResultStatusEnum`](../../doc/models/result-status-enum.md) | Required | The status of the operation |
| `invalidRequestFields` | [`InvalidRequestField[] \| undefined`](../../doc/models/invalid-request-field.md) | Optional | - |
| `retryDelay` | `number \| undefined` | Optional | Minimum milliseconds to delay before re-trying request |

## Example (as XML)

```xml
<result status="OK">
  <reason-code>0</reason-code>
  <message>Operation Successful</message>
  <retriable>false</retriable>
  <invalid-request-fields>
    <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
  </invalid-request-fields>
  <retry-delay>144</retry-delay>
</result>
```

