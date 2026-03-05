# Fund-Check

```ts
const fundCheckController = new FundCheckController(client);
```

## Class Name

`FundCheckController`


# Schedule Fund Check

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

The 'fund-check' request schedules a balance check for a given optin for the amount send in request. If there is not enough balance, sms is send for further user action to top-up balance. Sms will only be send once every seven days for any number of fund-check request.

```ts
async scheduleFundCheck(
  body: FundCheckRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<FundCheckResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`FundCheckRequest`](../../doc/models/fund-check-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`FundCheckResponse`](../../doc/models/fund-check-response.md).

## Example Usage

```ts
const body: FundCheckRequest = {
  amount: 12.34,
  currency: 'GBP',
  merchantId: 'payment-gatewaytest',
  optinId: 'IVXecDoa2f6Y3oOqp1f7',
};

try {
  const response = await fundCheckController.scheduleFundCheck(body);

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```

## Example Response *(as XML)*

```xml
<fund-check-response>
  <merchant-id>payment-gateway-test</merchant-id>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
</fund-check-response>
```

