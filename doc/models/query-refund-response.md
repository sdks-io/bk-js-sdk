
# Query Refund Response

## Structure

`QueryRefundResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. |
| `refunds` | [`Refund[] \| undefined`](../../doc/models/refund.md) | Optional | - |

## Example (as XML)

```xml
<query-refund-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <refunds>
    <refunds>
      <result status="ERROR">
        <reason-code>900</reason-code>
        <message>Internal operator Error</message>
        <retriable>false</retriable>
        <invalid-request-fields>
          <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
        </invalid-request-fields>
        <retry-delay>68</retry-delay>
      </result>
      <refund-status>failed</refund-status>
      <refund-id>875662390484533248</refund-id>
      <timestamp>2019-06-18 10:37:19</timestamp>
      <merchant-id>gatewaymerchant</merchant-id>
      <merchant-refund-id>refund-5iwtn63lxr7nv9s0r7atf7rt</merchant-refund-id>
      <charge-id>5iwtn63lxr7nv9s0r7atf7rt</charge-id>
      <reason-code>20</reason-code>
      <country>GB</country>
      <network-id>gb-super</network-id>
      <currency>GBP</currency>
      <refund-amount>12.34</refund-amount>
      <type>refund</type>
      <merchant-transaction-id>9002005</merchant-transaction-id>
    </refunds>
  </refunds>
</query-refund-response>
```

