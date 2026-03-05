
# Account Profile

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of
our payment product. Please disregard unless otherwise directed to include in your integration.**

Returned if result.status == OK and the include-account-profile flag in the request is not explicitly set to false.

## Structure

`AccountProfile`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrierData` | [`AccountProfileAttribute[] \| undefined`](../../doc/models/account-profile-attribute.md) | Optional | - |
| `localData` | [`AccountProfileAttribute[] \| undefined`](../../doc/models/account-profile-attribute.md) | Optional | - |

## Example (as XML)

```xml
<AccountProfile>
  <local-data>
    <local-data key="key1">
      <value>value8</value>
    </local-data>
  </local-data>
  <carrier-data>
    <carrier-data key="email">
      <value>value0</value>
    </carrier-data>
    <carrier-data key="imsi">
      <value>value0</value>
    </carrier-data>
    <carrier-data key="eligibility">
      <value>value0</value>
    </carrier-data>
    <carrier-data key="account-type">
      <value>value0</value>
    </carrier-data>
  </carrier-data>
</AccountProfile>
```

