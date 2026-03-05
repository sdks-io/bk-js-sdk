
# Query Charge Response

## Structure

`QueryChargeResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. |
| `charges` | [`Charge[] \| undefined`](../../doc/models/charge.md) | Optional | - |

## Example (as XML)

```xml
<query-charge-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Found 1 result(s)</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <charges>
    <charges>
      <result status="OK">
        <reason-code>0</reason-code>
        <message>Operation successful</message>
        <retriable>false</retriable>
        <invalid-request-fields>
          <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
        </invalid-request-fields>
        <retry-delay>68</retry-delay>
      </result>
      <charge-status>success</charge-status>
      <charge-id>b368363a00bbddbf794eba33</charge-id>
      <timestamp>2015-02-40 04:44:16</timestamp>
      <merchant-id>gatewaymerchant</merchant-id>
      <merchant-transaction-id>9002005</merchant-transaction-id>
      <country>GB</country>
      <network-id>gb-super</network-id>
      <currency>GBP</currency>
      <total-amount>12.34</total-amount>
      <merchant-item-description>Puzzle game</merchant-item-description>
      <issuer-transaction-reference>issuer-transaction-reference4</issuer-transaction-reference>
      <issuer-unique-user-id>issuer-unique-user-id6</issuer-unique-user-id>
      <merchant-data>merchant-data0</merchant-data>
      <reversal></reversal>
    </charges>
  </charges>
</query-charge-response>
```

