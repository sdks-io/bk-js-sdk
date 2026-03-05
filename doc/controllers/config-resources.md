# Config Resources

```ts
const configResourcesController = new ConfigResourcesController(client);
```

## Class Name

`ConfigResourcesController`


# Get Network Info

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

The network-info call allows retrieval of relatively static data about the identity and properties of all mobile networks (carriers) available on the system.

There are two main purposes for this information:

* Some operations require knowledge of the particular mobile network the user's handset resides on. If using a mobile device, this may be derivable using the network-info in conjunction with the device MCC and MNC.
* Some of the below API calls return the network upon which a particular transaction occurred by referring to the ID, so this API may provide information about what that ID means.

The canonical network ID in this API uses an internal proprietary scheme, rather than a public standard identifier. Unfortunately there is no good international standard for representing networks at the granularity that makes sense for a high-level billing service - ITU E.212 specifies MCC and MNC codes, but most logical networks are represented by many different codes due to historical merging of smaller networks or simply different physical networks for regions within the same country. The MCC/MNC list also changes on a not infrequent basis, which E.212 is not always up-to-date with.

Any network ID returned by the payment gateway or batch files is always guaranteed to be found in the 'network-info' response and associated with a human readable name.

```ts
async getNetworkInfo(
  requestOptions?: RequestOptions
): Promise<ApiResponse<NetworkInfo>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`NetworkInfo`](../../doc/models/network-info.md).

## Example Usage

```ts
try {
  const response = await configResourcesController.getNetworkInfo();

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
<network-info>
  <network id="62f270" country="DE" name="O2">
    <mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="262" mnc="07"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="262" mnc="08"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="262" mnc="11"></mcc-mnc-mappings>
    </mcc-mnc-mappings>
  </network>
  <network id="62f230" country="DE" name="e-plus">
    <mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="262" mnc="03"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="262" mnc="05"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="262" mnc="12"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="262" mnc="16"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="262" mnc="17"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="262" mnc="20"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="262" mnc="77"></mcc-mnc-mappings>
    </mcc-mnc-mappings>
  </network>
  <network id="13f050" country="US" name="Sprint">
    <mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="310" mnc="00"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="310" mnc="120"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="311" mnc="490"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="312" mnc="190"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="316" mnc="010"></mcc-mnc-mappings>
    </mcc-mnc-mappings>
  </network>
  <network id="44f002" country="JP" name="SoftBank">
    <mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="04"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="06"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="40"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="41"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="42"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="43"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="44"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="45"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="46"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="47"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="48"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="90"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="92"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="93"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="94"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="95"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="96"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="97"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="440" mnc="98"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="441" mnc="61"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="441" mnc="62"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="441" mnc="63"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="441" mnc="64"></mcc-mnc-mappings>
      <mcc-mnc-mappings mcc="441" mnc="65"></mcc-mnc-mappings>
    </mcc-mnc-mappings>
  </network>
</network-info>
```

