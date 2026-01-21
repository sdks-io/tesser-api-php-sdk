
# Create Payment Request

## Structure

`CreatePaymentRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `fromCurrency` | `string` | Required | Source currency code (e.g., 'USDC'). See GET /currencies for supported values.<br><br>**Constraints**: *Minimum Length*: `1` | getFromCurrency(): string | setFromCurrency(string fromCurrency): void |
| `toCurrency` | `string` | Required | Destination currency code (e.g., 'USD'). See GET /currencies for supported values.<br><br>**Constraints**: *Minimum Length*: `1` | getToCurrency(): string | setToCurrency(string toCurrency): void |
| `fromAmount` | `?string` | Optional | Amount to send in source currency units. Required if to_amount is not provided. | getFromAmount(): ?string | setFromAmount(?string fromAmount): void |
| `toAmount` | `?string` | Optional | Amount to receive in destination currency units. Required if from_amount is not provided. | getToAmount(): ?string | setToAmount(?string toAmount): void |
| `fromNetwork` | `?string` | Optional | Blockchain network for source currency (e.g., 'POLYGON'). See GET /networks for supported values.<br><br>**Constraints**: *Minimum Length*: `1` | getFromNetwork(): ?string | setFromNetwork(?string fromNetwork): void |
| `toNetwork` | `?string` | Optional | Blockchain network for destination currency (if applicable). See GET /networks for supported values.<br><br>**Constraints**: *Minimum Length*: `1` | getToNetwork(): ?string | setToNetwork(?string toNetwork): void |
| `organizationReferenceId` | `?string` | Optional | Optional external reference ID for the organization. | getOrganizationReferenceId(): ?string | setOrganizationReferenceId(?string organizationReferenceId): void |
| `originatorAccountId` | `?string` | Optional | ID of the account originating the payment. | getOriginatorAccountId(): ?string | setOriginatorAccountId(?string originatorAccountId): void |
| `sourceAccountId` | `?string` | Optional | ID of the source account (e.g., wallet). | getSourceAccountId(): ?string | setSourceAccountId(?string sourceAccountId): void |
| `beneficiaryAccountId` | `?string` | Optional | ID of the beneficiary account. | getBeneficiaryAccountId(): ?string | setBeneficiaryAccountId(?string beneficiaryAccountId): void |

## Example (as JSON)

```json
{
  "from_currency": "from_currency8",
  "to_currency": "to_currency0",
  "from_amount": "from_amount2",
  "to_amount": "to_amount8",
  "from_network": "from_network4",
  "to_network": "to_network8",
  "organization_reference_id": "organization_reference_id4"
}
```

