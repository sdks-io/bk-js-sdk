
# Mandate Constraint

Defines transaction behavior constraints associated with a mandate. This field is used to specify conditions under which transactions may be processed.

Applicable only when `optin-purpose` is set to `standing-approval-mandate` or `subscription-mandate`and `optin-type` is set to `hosted`.

## Structure

`MandateConstraint`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mandatePeriod` | [`MandatePeriodEnum`](../../doc/models/mandate-period-enum.md) | Required | Period over which the specified maximum amount will be enforced. |
| `maxAmount` | `number` | Required | The maximum amount that can be processed per period. |

## Example (as XML)

```xml
<mandate-constraint>
  <mandate-period>day</mandate-period>
  <max-amount>217.28</max-amount>
</mandate-constraint>
```

