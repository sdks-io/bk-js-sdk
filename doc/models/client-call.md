
# Client Call

Describes a HTTP call to be made from the client device via cellular data network as part of the opt-in.
If absent from an optin-info carrier-gw element, indicates that though carrier-gw is supported, the URL must be generated on a per-request basis via a call to `optin`.

## Structure

`ClientCall`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `url` | `string` | Required | URL to be called, containing placeholders that must be replaced before using |
| `method` | [`MethodEnum \| undefined`](../../doc/models/method-enum.md) | Optional | HTTP method to use for the call, usually 'GET' |

## Example (as XML)

```xml
<ClientCall url="url6" method="GET"></ClientCall>
```

