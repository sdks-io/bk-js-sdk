
# Account Profile Response Record

Container element for a list of returned record elements. Provided if result status == OK.

## Structure

`AccountProfileResponseRecord`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `result` | [`AccountProfileResultStatusEnum`](../../doc/models/account-profile-result-status-enum.md) | Required | The status of the operation |
| `selector` | [`AccountProfileSelector`](../../doc/models/account-profile-selector.md) | Required | Account Profile Selector - General elements |
| `accountProfile` | [`AccountProfile \| undefined`](../../doc/models/account-profile.md) | Optional | **DISCLAIMER: This API or element is use-case specific and not needed for generic usage of<br>our payment product. Please disregard unless otherwise directed to include in your integration.**<br><br>Returned if result.status == OK and the include-account-profile flag in the request is not explicitly set to false. |
| `optinId` | `string \| undefined` | Optional | - |
| `optinState` | [`OptinState \| undefined`](../../doc/models/optin-state.md) | Optional | Gives the state of the opt-in at the time this response was returned |

## Example (as XML)

```xml
<AccountProfileResponseRecord>
  <result>not-authorized</result>
  <selector optin-id="FAHVkwAAABNDTgAAAAAAAA" msisdn="15555551212" acr="" network-id="my-network">
    <merchant-optin-id>merchant-optin-id8</merchant-optin-id>
  </selector>
  <account-profile>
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
  </account-profile>
  <optin-state>
    <optin-status>pending-validate</optin-status>
    <country>GB</country>
    <network-id>gb-super</network-id>
    <account-identifier>te****st@boku.com</account-identifier>
    <issuer-unique-user-id>cc1c4f3</issuer-unique-user-id>
    <msisdn>msisdn8</msisdn>
    <msisdn-tail>msisdn-tail4</msisdn-tail>
  </optin-state>
  <optin-id>optin-id2</optin-id>
</AccountProfileResponseRecord>
```

