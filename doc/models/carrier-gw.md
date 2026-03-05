
# Carrier Gw

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

Indicates that this network supports some kind of "carrier gateway" based opt-in verification, and gives instructions on how to do so.

## Structure

`CarrierGw`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientCall` | [`ClientCall`](../../doc/models/client-call.md) | Required | Describes a HTTP call to be made from the client device via cellular data network as part of the opt-in.<br>If absent from an optin-info carrier-gw element, indicates that though carrier-gw is supported, the URL must be generated on a per-request basis via a call to `optin`. |

## Example (as XML)

```xml
<CarrierGw>
  <client-call url="url0" method="GET"></client-call>
</CarrierGw>
```

