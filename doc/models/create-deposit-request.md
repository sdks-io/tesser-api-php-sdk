
# Create Deposit Request

## Structure

`CreateDepositRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `fromCurrency` | `string` | Required | Source currency code. | getFromCurrency(): string | setFromCurrency(string fromCurrency): void |
| `toCurrency` | `string` | Required | Destination currency code. | getToCurrency(): string | setToCurrency(string toCurrency): void |
| `fromAmount` | `?string` | Optional | Amount to send. Required if to_amount is missing. | getFromAmount(): ?string | setFromAmount(?string fromAmount): void |
| `toAmount` | `?string` | Optional | Amount to receive. Required if from_amount is missing. | getToAmount(): ?string | setToAmount(?string toAmount): void |
| `tenantId` | `?string` | Optional | Optional tenant ID. | getTenantId(): ?string | setTenantId(?string tenantId): void |
| `toAccountId` | `string` | Required | Destination account ID. | getToAccountId(): string | setToAccountId(string toAccountId): void |
| `toNetwork` | `string` | Required | Network for the deposit. | getToNetwork(): string | setToNetwork(string toNetwork): void |

## Example (as JSON)

```json
{
  "from_currency": "from_currency4",
  "to_currency": "to_currency6",
  "from_amount": "from_amount8",
  "to_amount": "to_amount4",
  "tenant_id": "tenant_id2",
  "to_account_id": "to_account_id0",
  "to_network": "to_network4"
}
```

