
# Optin Purpose Enum

Purpose of the Opt-In
Defines the behavioral scope and validity of an opt-in. The value determines how long the user’s authorization remains valid and under what conditions it may be reused.

Supported Values:

- standing-approval: Default opt-in behavior. Valid for subsequent charges until explicitly revoked by the user.
- single-transaction: Valid for a single charge only. Any attempt to reuse this opt-in will result in an error.
- subscription: Valid for recurring charges as part of a single subscription. Remains valid until revoked.
- standing-approval-mandate: Valid for transaction behaviors defined by the user for a specific processing bank and merchant. Must be used in conjunction with mandate-constraints.
- subscription-mandate: Valid for subsequent charges until revoked. It indicates that the mandate will be used for recurring charges as part of a single subscription. Must be used with Mandate Constraints and requires a Product SKU, which must match between opt-in and charge.

## Enumeration

`OptinPurposeEnum`

## Fields

| Name |
|  --- |
| `Standingapproval` |
| `Singletransaction` |
| `Subscription` |
| `Standingapprovalmandate` |
| `Subscriptionmandate` |

