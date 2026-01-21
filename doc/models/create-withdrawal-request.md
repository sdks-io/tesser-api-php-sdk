
# Create Withdrawal Request

## Structure

`CreateWithdrawalRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `toAccountId` | `string` | Required | Destination account ID. | getToAccountId(): string | setToAccountId(string toAccountId): void |
| `fromCurrency` | `string` | Required | Source currency code. | getFromCurrency(): string | setFromCurrency(string fromCurrency): void |
| `toCurrency` | `string` | Required | Destination currency code. | getToCurrency(): string | setToCurrency(string toCurrency): void |
| `fromAmount` | `?string` | Optional | Amount to send. Required if to_amount is missing. | getFromAmount(): ?string | setFromAmount(?string fromAmount): void |
| `toAmount` | `?string` | Optional | Amount to receive. Required if from_amount is missing. | getToAmount(): ?string | setToAmount(?string toAmount): void |
| `tenantId` | `?string` | Optional | Optional tenant ID. | getTenantId(): ?string | setTenantId(?string tenantId): void |
| `fromAccountId` | `string` | Required | Source account ID. | getFromAccountId(): string | setFromAccountId(string fromAccountId): void |
| `fromNetwork` | `string` | Required | Network for the withdrawal. | getFromNetwork(): string | setFromNetwork(string fromNetwork): void |

## Example (as JSON)

```json
{
  "to_account_id": "to_account_id4",
  "from_currency": "from_currency8",
  "to_currency": "to_currency0",
  "from_amount": "from_amount2",
  "to_amount": "to_amount8",
  "tenant_id": "tenant_id6",
  "from_account_id": "from_account_id2",
  "from_network": "from_network4"
}
```

