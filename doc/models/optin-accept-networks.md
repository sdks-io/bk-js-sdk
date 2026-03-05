
# Optin Accept Networks

A container element that allows the merchant to restrict which networks are permitted for this request.

- If omitted, all networks enabled on the merchant account will be allowed.

- If specified, only the networks listed and enabled for the merchant will be permitted.

## Structure

`OptinAcceptNetworks`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `networks` | [`OptinNetwork[]`](../../doc/models/optin-network.md) | Required | Specifies the set of networks to which the opt-in request is restricted.<br><br>**Constraints**: *Minimum Items*: `1`, *Maximum Items*: `2147483647` |

## Example (as XML)

```xml
<accept-networks>
  <network id="id8" mcc="mcc8" mnc="mnc0" name="name8"></network>
</accept-networks>
```

