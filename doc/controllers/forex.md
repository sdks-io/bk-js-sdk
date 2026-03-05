# Forex

```ts
const forexController = new ForexController(client);
```

## Class Name

`ForexController`


# Forex

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

The 'forex' request retrieves the latest foreign exchange rate for a given source and destination currency. Boku's foreign exchange rates are daily average mid-point rates and are updated every 24 hours.

```ts
async forex(
  body: ForexRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ForexResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ForexRequest`](../../doc/models/forex-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ForexResponse`](../../doc/models/forex-response.md).

## Example Usage

```ts
const body: ForexRequest = {
  from: 'EUR',
  merchantId: 'gatewaymerchant',
  to: 'GBP',
};

try {
  const response = await forexController.forex(body);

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
<forex-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
  <from>EUR</from>
  <to>GBP</to>
  <exchange-rate>0.853731</exchange-rate>
  <merchant-id>gatewaymerchant</merchant-id>
</forex-response>
```

