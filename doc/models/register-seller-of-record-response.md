
# Register Seller of Record Response

## Structure

`RegisterSellerOfRecordResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. |
| `country` | `string \| undefined` | Optional | ISO 3166-1 alpha-2 country code.<br><br>**Constraints**: *Pattern*: `^[A-Z]{2}$` |
| `merchantId` | `string \| undefined` | Optional | Boku-assigned merchant ID.<br><br>**Constraints**: *Maximum Length*: `50` |
| `merchantRequestId` | `string \| undefined` | Optional | Merchant-assigned unique request ID.<br><br>**Constraints**: *Maximum Length*: `50` |
| `sellerOfRecordId` | `string \| undefined` | Optional | Boku-generated ID associated with seller of record. This ID will be used in subsequent requests.<br><br>**Constraints**: *Maximum Length*: `50` |
| `sellerOfRecordStatus` | [`SellerOfRecordStatusEnum \| undefined`](../../doc/models/seller-of-record-status-enum.md) | Optional | The status of Seller Of Record |

## Example (as XML)

```xml
<register-seller-of-record-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <country>country4</country>
  <merchant-id>merchant-id2</merchant-id>
  <merchant-request-id>merchant-request-id2</merchant-request-id>
  <seller-of-record-id>seller-of-record-id6</seller-of-record-id>
  <seller-of-record-status>pending</seller-of-record-status>
</register-seller-of-record-response>
```

