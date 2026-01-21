
# Fee 1

## Structure

`Fee1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `feeAmount` | `string` | Required | Fee amount. | getFeeAmount(): string | setFeeAmount(string feeAmount): void |
| `feeCurrency` | `string` | Required | Fee currency code. | getFeeCurrency(): string | setFeeCurrency(string feeCurrency): void |
| `type` | `string` | Required | Fee type (e.g., 'gas', 'provider'). | getType(): string | setType(string type): void |
| `metadata` | array\|null | Optional | This is a container for any-of cases. | getMetadata(): ?array | setMetadata(?array metadata): void |

## Example (as JSON)

```json
{
  "fee_amount": "fee_amount6",
  "fee_currency": "fee_currency6",
  "type": "type8",
  "metadata": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

