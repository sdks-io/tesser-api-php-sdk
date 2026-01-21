
# Execute Payment Request Dto

## Structure

`ExecutePaymentRequestDto`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `signature` | `string` | Required | Signature for the specified payment step. | getSignature(): string | setSignature(string signature): void |
| `turnkeyStamp` | [`?TurnkeyStamp`](../../doc/models/turnkey-stamp.md) | Optional | Optional Turnkey stamp data for server-side signing | getTurnkeyStamp(): ?TurnkeyStamp | setTurnkeyStamp(?TurnkeyStamp turnkeyStamp): void |

## Example (as JSON)

```json
{
  "signature": "signature6",
  "turnkey_stamp": {
    "stampHeaderName": "stampHeaderName0",
    "stampHeaderValue": "stampHeaderValue4",
    "turnkeyBody": "turnkeyBody2"
  }
}
```

