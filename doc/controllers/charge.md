# Charge

The 'charge' method submits charges to the associated consumer account that is registered with the merchant. The 'query-charge' method can be used in cases when the result of a prior charge is unknown. The 'reverse-charge' method can be used in cases when the result of a prior charge is unknown.

#### Charge (synchronous)

| Step | Description | API |
|------|-------------|-----|
| 1 | Merchant sends request to Boku to charge the consumer for a purchase using their registered payment method | 'charge' API method |
| 2 | Boku responds with success or failure | |

#### Charge (asynchronous)

| Step | Description | API |
|------|-------------|-----|
| 1 | Merchant sends request to Boku to charge the consumer for a purchase using their registered payment method. | 'charge' API method |
| 2 | Boku responds with pending transaction status | |
| 3 | Merchant repeatedly polls until the purchase completes | |
| 4| Boku responds with success or failure | |

#### Reverse Charge

| Step | Description | API |
|------|-------------|-----|
| 1 | Merchant sends request to Boku to reverse a charge. Typically used when a merchant does not receive a response for a charge request | 'reverse-charge' API method |
| 2 | Boku responds with success or failure | |

#### Handling charge timeouts and network errors

In situations where the outcome of a `charge` call is uncertain to the merchant, the merchant must take action to resolve the final state of the charge.

These situations include timeouts where a well-formed in-progress response was sent to the merchant (reason code 23), a well-formed internal error response (reason code 35), a malformed response or unexpected HTTP error, as well as network errors such as connection-reset or socket-timeout where Boku may not have even received the original request at all.

The API provides several different ways to do this depending on how the merchant wishes to proceed with the charge:

1. Give up and reverse the charge, regardless of whether it succeeded, failed, or is still in progress.
   * Issue a reverse-charge-request with the same merchant-request-id as was used for the charge-request.
2. Continue to try and proceed with the charge, even if Boku never received the original request.
   * Send another charge-request identical to the first charge request. (Charge API is idempotent.)
3. Check on the status of the charge, but do not start a new one if it is not processing already.
   * Poll the current status of the charge by sending a query-charge-request with the merchant-request-id used in the original charge-request.

### API idempotency and duplicate or retried requests

All API calls that can modify state or have side-effects are idempotent based on the `merchant-request-id` field during the idempotency window, which is 24 hours.

This means that any request received by Boku that has the same `merchant-request-id` to a prior request and has the same field values as that prior request, will either return a logically equivalent response to the previous response or in cases where the previous response was incomplete or indeterminate may return the current known state of the requested operation.

This feature exists to ensure accidental duplicate actions are not executed and to provide a general solution for retries in case of indeterminate outcomes.

It does ultimately rely on an appropriate merchant-request-id generation strategy to be useful, though, so merchants need to take great care in how they generate and supply those IDs.

#### Idempotency examples

Here are some examples using charge calls to illustrate this behavior:

* A charge request results in success, and then a duplicate charge request is received:
  * The second request receives the same success response as the first, and no new transaction is created.
* A charge request results in a billing error, such as insufficient funds, and then a duplicate charge request is received:
  * The second request receives the same error response as the first, and no new transaction is created.
* A charge request takes longer than the given `timeout` parameter and returns in-progress status (23), and then a duplicate charge request is received:
  * If the charge is still incomplete, will return the same in-progress status as last time.
  * If the charge has completed since the first response was returned, will return the final status of the charge (success or fail). This final status response will be identical to if the charge had completed within the timeout in the first place.
* A charge request resulted in an internal error and the processing state was indeterminate, so internal-error status (35) was returned, and then a duplicate charge request is received:
  * If the internal error occurred before the charge was recorded, no processing has occurred and so a new charge will be initiated by the second request.
  * If the internal error occurred after the charge was recorded, then the current status of the charge initiated in the first request will be returned.
  * If an internal error is experienced again, internal-error (35) will be returned.

#### On the idempotency window

The idempotency window is 24 hours, which means idempotency only applies for 24 hours after the last request was received with a given `merchant-request-id`.

If a request is re-issued for the first time over 24 hours after the original request was received it will be treated as a brand new request, and be entirely independent of the first request.

The 24-hour window is a sliding window based on the last usage of a particular `merchant-request-id`. Thus, for potentially long-running operations, requests may be repeatedly reissued for as long as necessary, as long as the gap between two requests never exceeds 24 hours.

#### On request conflicts

Idempotency applies only for duplicate requests on the basis of `merchant-request-id` that are logically equivalent. If a request is received with the same `merchant-request-id` and is not equivalent to the previous request then it will be rejected with error 124 "Idempotent request ID conflict".

Examples of conflicting are things such as using the same request ID for a request of a different type or issuing a duplicate charge request with a differing amount or user account.

```ts
const chargeController = new ChargeController(client);
```

## Class Name

`ChargeController`

## Methods

* [Charge](../../doc/controllers/charge.md#charge)
* [Query Charge](../../doc/controllers/charge.md#query-charge)
* [Reverse Charge](../../doc/controllers/charge.md#reverse-charge)
* [Begin Single Charge](../../doc/controllers/charge.md#begin-single-charge)
* [Charge Msisdn](../../doc/controllers/charge.md#charge-msisdn)
* [Charge Plus Optin](../../doc/controllers/charge.md#charge-plus-optin)


# Charge

The 'charge' request processes a payment against a previously authorized opt-in. The 'optin-id' received in the 'optin'/'confirm-optin' response must be supplied in order to validate the consumer payment method.

If the 'optin-id' and the other parameters of the request are valid, the charge is submitted to the issuer for processing. A 'charge-id' is returned in the API response.

'Charge' may operate as a synchronous request, fully asynchronous, or synchronous with fallback to asynchronous after a timeout. The timeout is supplied with the request, or can default to a value configurable for the merchant. The 'charge' method returns a unique 'charge-id' in all cases where the request has been accepted for processing, including success, failure, and pending cases.

The 'charge' method is idempotent. If the same request is sent again (with the same 'merchant-request-id'), Boku will return the current status of the transaction. For example:

* If the transaction has completed successfully, a response code of "0" will be returned.
* If the transaction has completed with a billing error, a response code of "107" will be   returned
* If the charge request has been accepted and is being processed, a response code of "139" will   be returned. Final confirmation may take several days, depending on the payment method (e.g.,   direct debit).

```ts
async charge(
  body: ChargeRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ChargeResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ChargeRequest`](../../doc/models/charge-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ChargeResponse`](../../doc/models/charge-response.md).

## Example Usage

```ts
const body: ChargeRequest = {
  currency: 'GBP',
  merchantId: 'gatewaymerchant',
  merchantItemDescription: 'Puzzle game',
  merchantRequestId: '1002008',
  merchantTransactionId: '9002005',
  totalAmount: 12.34,
  consumerIpAddress: '24.196.237.108',
  merchantData: 'TY235g897qWs',
  optinId: 'IVXecDoa2f6Y3oOqp1f7',
  timeout: {
    after: BigInt(10000),
  },
};

try {
  const response = await chargeController.charge(body);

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
<charge-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
  <timestamp>2015-02-40 04:44:16</timestamp>
  <charge-id>b368363a00bbddbf794eba33</charge-id>
  <charge-status>success</charge-status>
  <merchant-data>TY235g897qWs</merchant-data>
  <merchant-id>gatewaymerchant</merchant-id>
  <merchant-request-id>1002008</merchant-request-id>
  <merchant-transaction-id>9002005</merchant-transaction-id>
  <optin-id>IVXecDoa2f6Y3oOqp1f7</optin-id>
  <country>GB</country>
  <network-id>13F040</network-id>
  <settlement>
    <currency>USD</currency>
    <gross-merchant-amount>14.99</gross-merchant-amount>
    <exchange-rate>0.03</exchange-rate>
  </settlement>
</charge-response>
```


# Query Charge

Retrieves the status and all details of prior charges matching the given request criteria.

Each returned charge element is similar to a charge-response: although some elements are missing, all present elements have the same names, format and meaning as those in the original charge-response.

The query-charge API call is guaranteed to return transactions up to 1 year old. If the transaction was created before that period, this API may return no results.

Criteria are evaluated in an AND fashion, i.e. if more than one field is supplied then all will be used to filter the returned charge elements. In normal usage this is not relevant, since you would only supply one of the three fields by itself.

The query-charge request one of the following values to be exclusively provided: charge-id, merchant-request-id, or merchant-transaction-id.

```ts
async queryCharge(
  body: QueryChargeRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<QueryChargeResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`QueryChargeRequest`](../../doc/models/query-charge-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`QueryChargeResponse`](../../doc/models/query-charge-response.md).

## Example Usage

```ts
const body: QueryChargeRequest = {
  country: 'GB',
  merchantId: 'gatewaymerchant',
  merchantTransactionId: '9002005',
};

try {
  const response = await chargeController.queryCharge(body);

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
<query-charge-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Found 1 result(s)</message>
    <retriable>false</retriable>
  </result>
  <charges>
    <charges>
      <result status="OK">
        <reason-code>0</reason-code>
        <message>Operation successful</message>
        <retriable>false</retriable>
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
    </charges>
  </charges>
</query-charge-response>
```


# Reverse Charge

**DISCLAIMER: This API is use-case specific and not required for standard payment product integrations. Please disregard unless otherwise directed to include in your integration.**

The Reverse Charge API reverses a charge request. This method is typically used when the result of a prior charge is unknown, and the charge was made within the last hour.

An unknown result can occur for several reasons:

* Network issue
* Request timed out by merchant
* Response received but could not be recorded

Reverse charge requests should be submitted within one hour of the original charge. Requests submitted after one hour will be rejected. In those cases, use the Refund Charge API instead.

_**NOTE:** The Reverse Charge API is not applicable for direct debit charge requests. This is because direct debit transactions (e.g., BACS) are processed asynchronously through banking networks and cannot be programmatically reversed once submitted. Use the Refund Charge API to reverse a direct debit charge._

Due to the 24-hour idempotency window on charge requests, a reverse charge made more than 24 hours after the original request could still succeed and impact settlement reports. Boku strongly recommends using the Refund Charge API for any charge ID older than 24 hours.

In most cases, a reversal request will return a status of "OK" even if Boku never received the original charge.

```ts
async reverseCharge(
  body: ReverseChargeRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ReverseChargeResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ReverseChargeRequest`](../../doc/models/reverse-charge-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ReverseChargeResponse`](../../doc/models/reverse-charge-response.md).

## Example Usage

```ts
const body: ReverseChargeRequest = {
  country: 'GB',
  merchantId: 'gatewaymerchant',
  merchantRequestId: '1002008',
};

try {
  const response = await chargeController.reverseCharge(body);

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
<reverse-charge-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
  <timestamp>2015-02-40 04:44:16</timestamp>
  <merchant-id>gatewaymerchant</merchant-id>
  <merchant-request-id>1002008</merchant-request-id>
  <reversal-id>tRtbIVXyXVIbtRtytRt</reversal-id>
  <country>GB</country>
</reverse-charge-response>
```


# Begin Single Charge

The purpose of the 'begin-single-charge' API call is to initiate a one time charge. Currently, this feature is limited to eWallet payment methods only. The 'begin-single-charge' call initiates a process in which a consumer is required to authenticate themselves each time a purchase is requested. This API provides a payment option for consumers who choose not to save a payment method with the merchant.

The Merchant can obtain information on the status of the charge made through the 'begin-single-charge' API in the following ways

* 'query-charge' API
* notification to a Merchant's notification URL specified in the 'begin-single-charge' request

```ts
async beginSingleCharge(
  body: BeginSingleChargeRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<BeginSingleChargeResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`BeginSingleChargeRequest`](../../doc/models/begin-single-charge-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`BeginSingleChargeResponse`](../../doc/models/begin-single-charge-response.md).

## Example Usage

```ts
const body: BeginSingleChargeRequest = {
  chargeType: 'hosted',
  country: 'country0',
  currency: 'currency6',
  hosted: {
    forwardUrl: 'https://www.boku.com/forward',
  },
  merchantConsumerId: 'merchant-consumer-id0',
  merchantId: 'merchant-id6',
  merchantItemDescription: 'merchant-item-description0',
  merchantRequestId: 'merchant-request-id2',
  merchantTransactionId: 'merchant-transaction-id0',
  paymentMethod: 'payment-method6',
  totalAmount: 51.22,
  sellerOfRecord: {
    id: '73tdolramou0m6jnqyb6pkk3',
  },
  timeout: {
    after: BigInt(10000),
  },
};

try {
  const response = await chargeController.beginSingleCharge(body);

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
<begin-single-charge-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
  <timestamp>2020-10-06 21:22:01</timestamp>
  <merchant-id>gatewaymerchant</merchant-id>
  <merchant-request-id>1602044513536</merchant-request-id>
  <merchant-transaction-id>1602044514238</merchant-transaction-id>
  <charge-id>6n2nmozqd4s0y485gh711o2z</charge-id>
  <charge-status>in-progress</charge-status>
  <country>GB</country>
  <payment-method>superwallet</payment-method>
  <hosted>
    <redirect-url>https://www.superwallet.com/authorize</redirect-url>
  </hosted>
</begin-single-charge-response>
```


# Charge Msisdn

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

The 'charge-msisdn' request processes a payment against previously obtained consumer consent for charging.

If the 'network', 'msisdn' and 'country' and the other parameters of the request are valid, the charge is submitted to the operator for processing. A 'charge-id' is returned in the API response.

'Charge-msisdn' will operate as a synchronous request. The timeout is supplied with the request, or can default to a value configurable per merchant. The 'charge-msisdn' method returns a unique 'charge-id' in all cases where the request has been accepted for processing, including success, failure, and pending cases.

The 'charge-msisdn' method is idempotent. If the same request is sent again (with the same 'merchant-request-id'), Boku will return the current status of the transaction. For example:

If the transaction has completed successfully, a response code of "0" will be returned.
If the transaction has completed with a billing error, a response code of "107" will be returned

```ts
async chargeMsisdn(
  body: ChargeMsisdnRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ChargeResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ChargeMsisdnRequest`](../../doc/models/charge-msisdn-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ChargeResponse`](../../doc/models/charge-response.md).

## Example Usage

```ts
const body: ChargeMsisdnRequest = {
  country: 'GB',
  currency: 'GBP',
  merchantId: 'gatewaymerchant',
  merchantItemDescription: 'Puzzle game',
  merchantRequestId: '1002008',
  merchantTransactionId: '9002005',
  msisdn: '15551234567',
  network: '13f040',
  totalAmount: 12.34,
  merchantData: 'TY235g897qWs',
  timeout: {
    after: BigInt(10000),
  },
};

try {
  const response = await chargeController.chargeMsisdn(body);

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
<charge-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
  <timestamp>2015-02-40 04:44:16</timestamp>
  <merchant-id>gatewaymerchant</merchant-id>
  <charge-id>b368363a00bbddbf794eba33</charge-id>
  <charge-status>success</charge-status>
  <merchant-data>TY235g897qWs</merchant-data>
  <merchant-request-id>1002008</merchant-request-id>
  <merchant-transaction-id>9002005</merchant-transaction-id>
  <optin-id>IVXecDoa2f6Y3oOqp1f7</optin-id>
  <country>GB</country>
  <network-id>13f040</network-id>
</charge-response>
```


# Charge Plus Optin

The purpose of the 'charge-plus-optin' API call is to initiate a one time charge and create an optin that becomes valid once the charge is complete. Currently, this feature is limited to certain eWallet payment methods only.

After a `charge-plus-optin` call, an opt-in is usually in status `pending-validate`.

The Merchant can obtain information on the status of the charge made through the 'charge-plus-optin' API in from the notification to the notification URL specified in the 'charge-plus-optin' request

```ts
async chargePlusOptin(
  body: ChargePlusOptinRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ChargePlusOptinResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ChargePlusOptinRequest`](../../doc/models/charge-plus-optin-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ChargePlusOptinResponse`](../../doc/models/charge-plus-optin-response.md).

## Example Usage

```ts
const body: ChargePlusOptinRequest = {
  chargeType: 'hosted',
  country: 'country0',
  currency: 'currency6',
  hosted: {
    forwardUrl: 'https://www.boku.com/forward',
  },
  merchantConsumerId: 'merchant-consumer-id0',
  merchantId: 'merchant-id6',
  merchantItemDescription: 'merchant-item-description0',
  merchantRequestId: 'merchant-request-id2',
  merchantTransactionId: 'merchant-transaction-id0',
  notificationUrl: 'notification-url2',
  paymentMethod: 'payment-method6',
  totalAmount: 51.22,
  optinTerms: {
    optinPurpose: OptinPurposeEnum.Singletransaction,
    amount: 12.34,
    currency: 'GBP',
    validThrough: '2020-09-18T16:00:00',
  },
  sellerOfRecord: {
    id: '73tdolramou0m6jnqyb6pkk3',
  },
  timeout: {
    after: BigInt(10000),
  },
};

try {
  const response = await chargeController.chargePlusOptin(body);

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
<charge-plus-optin-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
  <timestamp>2020-10-06 21:22:01</timestamp>
  <merchant-id>gatewaymerchant</merchant-id>
  <merchant-request-id>1602044513536</merchant-request-id>
  <merchant-transaction-id>1602044514238</merchant-transaction-id>
  <charge-id>6n2nmozqd4s0y485gh711o2z</charge-id>
  <charge-status>in-progress</charge-status>
  <optin-id>IVXecDoa2f6Y3oOqp1f7</optin-id>
  <country>GB</country>
  <payment-method>superwallet</payment-method>
  <hosted>
    <redirect-url>https://www.superwallet.com/authorize</redirect-url>
  </hosted>
</charge-plus-optin-response>
```

