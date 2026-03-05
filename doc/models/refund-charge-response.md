
# Refund Charge Response

'refund-charge' Response - General Elements

## Structure

`RefundChargeResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chargeId` | `string` | Required | ID of the charge being refunded<br><br>**Constraints**: *Maximum Length*: `24` |
| `merchantId` | `string` | Required | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` |
| `merchantRequestId` | `string` | Required | Merchant-assigned request ID.<br><br>**Constraints**: *Maximum Length*: `50` |
| `result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. |
| `country` | `string \| undefined` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` |
| `networkId` | `string \| undefined` | Optional | Issuer's Network ID.<br><br>**Constraints**: *Maximum Length*: `10` |
| `refundId` | `string \| undefined` | Optional | Boku-assigned refund ID<br>If null, no refund was created, e.g. because the request was rejected.<br><br>**Constraints**: *Maximum Length*: `24` |
| `refundStatus` | [`RefundStatusEnum \| undefined`](../../doc/models/refund-status-enum.md) | Optional | Status of the refund at the time this response was returned.<br><br>If 'in-progress' is returned, the refund call should be re-issued with the same request ID until a final status is reached.<br>If null, no refund was created, e.g. because the request was rejected. |
| `settlement` | [`Settlement \| undefined`](../../doc/models/settlement.md) | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Element containing settlement information about the original charge. |
| `timestamp` | `string \| undefined` | Optional | Time request was received ("YYYY-MM-DD hh:mm:ss").<br><br>All timestamps are in UTC.<br><br>**Constraints**: *Pattern*: `^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}$` |

## Example (as XML)

```xml
<refund-charge-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <timestamp>2015-02-40 04:44:16</timestamp>
  <merchant-id>gatewaymerchant</merchant-id>
  <merchant-request-id>1002009</merchant-request-id>
  <charge-id>b368363a00bbddbf794eba33</charge-id>
  <refund-id>XVIbtRtytRtbIVX</refund-id>
  <refund-status>success</refund-status>
  <country>GB</country>
  <network-id>gb-super</network-id>
  <settlement>
    <account-id>account-id2</account-id>
    <currency>currency2</currency>
    <exchange-rate>221.16</exchange-rate>
    <gross-merchant-amount>26.12</gross-merchant-amount>
  </settlement>
</refund-charge-response>
```

