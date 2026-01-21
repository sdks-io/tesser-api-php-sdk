
# Turnkey Stamp

Optional Turnkey stamp data for server-side signing

## Structure

`TurnkeyStamp`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `stampHeaderName` | `string` | Required | - | getStampHeaderName(): string | setStampHeaderName(string stampHeaderName): void |
| `stampHeaderValue` | `string` | Required | - | getStampHeaderValue(): string | setStampHeaderValue(string stampHeaderValue): void |
| `turnkeyBody` | `string` | Required | - | getTurnkeyBody(): string | setTurnkeyBody(string turnkeyBody): void |

## Example (as JSON)

```json
{
  "stampHeaderName": "stampHeaderName8",
  "stampHeaderValue": "stampHeaderValue2",
  "turnkeyBody": "turnkeyBody4"
}
```

