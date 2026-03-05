
# Account Profile Response

'account-profile' Response - General Elements

## Structure

`AccountProfileResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `result` | [`Result`](../../doc/models/result.md) | Required | The 'result' element is defined in every response type. It is used to convey the outcome of an API request. |
| `records` | [`AccountProfileResponseRecord[] \| undefined`](../../doc/models/account-profile-response-record.md) | Optional | Container element for a list of returned record elements. Provided if result status == OK. |

## Example (as XML)

```xml
<account-profile-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
    <invalid-request-fields>
      <invalid-request-fields path="path0" reason="reason2"></invalid-request-fields>
    </invalid-request-fields>
    <retry-delay>68</retry-delay>
  </result>
  <records>
    <records>
      <selector optin-id="535763050955802561:US" acr="acr0" msisdn="msisdn2" network-id="network-id4">
        <merchant-optin-id>merchant-optin-id8</merchant-optin-id>
      </selector>
      <result>ok</result>
      <optin-id>535763050955802561:US</optin-id>
      <optin-state>
        <country>GB</country>
        <optin-status>active</optin-status>
        <network-id>13f050</network-id>
        <msisdn>12015555964</msisdn>
        <msisdn-tail>5964</msisdn-tail>
        <account-identifier>account-identifier2</account-identifier>
        <issuer-unique-user-id>issuer-unique-user-id4</issuer-unique-user-id>
      </optin-state>
      <account-profile>
        <local-data>
          <local-data key="account-blacklisted">
            <value>value8</value>
          </local-data>
          <local-data key="integrator-account-tenure">
            <value>value8</value>
          </local-data>
          <local-data key="integrator-other-merchant-purchase">
            <value>value8</value>
          </local-data>
          <local-data key="successful-transaction-value">
            <value>value8</value>
          </local-data>
          <local-data key="successful-transaction-count">
            <value>value8</value>
          </local-data>
          <local-data key="successful-transaction">
            <value>value8</value>
          </local-data>
          <local-data key="refunded">
            <value>value8</value>
          </local-data>
          <local-data key="refund-value">
            <value>value8</value>
          </local-data>
          <local-data key="refund-count">
            <value>value8</value>
          </local-data>
        </local-data>
        <carrier-data>
          <carrier-data key="account-type">
            <value>value0</value>
          </carrier-data>
          <carrier-data key="eligibility">
            <value>value0</value>
          </carrier-data>
          <carrier-data key="account-status">
            <value>value0</value>
          </carrier-data>
          <carrier-data key="spend-limit">
            <value>value0</value>
          </carrier-data>
          <carrier-data key="insufficient-funds">
            <value>value0</value>
          </carrier-data>
          <carrier-data key="prepaid-balance">
            <value>value0</value>
          </carrier-data>
          <carrier-data key="account-tenure">
            <value>value0</value>
          </carrier-data>
          <carrier-data key="spend-limit-amount">
            <value>value0</value>
          </carrier-data>
          <carrier-data key="spend-limit-type">
            <value>value0</value>
          </carrier-data>
          <carrier-data key="iccide">
            <value>value0</value>
          </carrier-data>
          <carrier-data key="purchase">
            <value>value0</value>
          </carrier-data>
          <carrier-data key="failed-transactions">
            <value>value0</value>
          </carrier-data>
          <carrier-data key="first-name">
            <value>value0</value>
          </carrier-data>
          <carrier-data key="autopay">
            <value>value0</value>
          </carrier-data>
        </carrier-data>
      </account-profile>
    </records>
    <records>
      <selector optin-id="535763059545737153:US" acr="acr0" msisdn="msisdn2" network-id="network-id4">
        <merchant-optin-id>merchant-optin-id8</merchant-optin-id>
      </selector>
      <result>ok</result>
      <optin-id>535763059545737153:US</optin-id>
      <optin-state>
        <country>GB</country>
        <optin-status>active</optin-status>
        <network-id>13f050</network-id>
        <msisdn>12015555964</msisdn>
        <msisdn-tail>5964</msisdn-tail>
        <account-identifier>account-identifier2</account-identifier>
        <issuer-unique-user-id>issuer-unique-user-id4</issuer-unique-user-id>
      </optin-state>
      <account-profile>
        <local-data>
          <local-data key="blacklisted">
            <value>value8</value>
          </local-data>
          <local-data key="refunded">
            <value>value8</value>
          </local-data>
          <local-data key="successful-transaction">
            <value>value8</value>
          </local-data>
          <local-data key="tenure">
            <value>value8</value>
          </local-data>
        </local-data>
        <carrier-data>
          <carrier-data key="account-status">
            <value>value0</value>
          </carrier-data>
        </carrier-data>
      </account-profile>
    </records>
  </records>
</account-profile-response>
```

