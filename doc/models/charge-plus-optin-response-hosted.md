
# Charge Plus Optin Response Hosted

## Structure

`ChargePlusOptinResponseHosted`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `redirectUrl` | `string` | Required | URL, where the user should be redirected to so the charge can be authorized<br><br>**Constraints**: *Maximum Length*: `2048` |

## Example (as XML)

```xml
<hosted>
  <redirect-url>https://www.superwallet.com/authorize</redirect-url>
</hosted>
```

