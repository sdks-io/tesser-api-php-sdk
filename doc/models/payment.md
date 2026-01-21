
# Payment

## Structure

`Payment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | Unique identifier for the payment. | getId(): string | setId(string id): void |
| `workspaceId` | `string` | Required | Workspace ID the payment belongs to. | getWorkspaceId(): string | setWorkspaceId(string workspaceId): void |
| `organizationReferenceId` | string\|null | Optional | This is a container for any-of cases. | getOrganizationReferenceId(): ?string | setOrganizationReferenceId(?string organizationReferenceId): void |
| `direction` | [`string(DirectionEnum)`](../../doc/models/direction-enum.md) | Required | Payment direction: 'inbound', 'outbound', 'internal'. | getDirection(): string | setDirection(string direction): void |
| `paymentType` | [`string(PaymentTypeEnum)`](../../doc/models/payment-type-enum.md) | Required | Type of payment operation: 'payment' (wallet-to-wallet), 'offramp' (crypto-to-fiat), 'onramp' (fiat-to-crypto), 'withdrawal', 'deposit', or 'transfer'. | getPaymentType(): string | setPaymentType(string paymentType): void |
| `sourceAccountId` | string\|null | Optional | This is a container for any-of cases. | getSourceAccountId(): ?string | setSourceAccountId(?string sourceAccountId): void |
| `originatorAccountId` | string\|null | Optional | This is a container for any-of cases. | getOriginatorAccountId(): ?string | setOriginatorAccountId(?string originatorAccountId): void |
| `beneficiaryAccountId` | string\|null | Optional | This is a container for any-of cases. | getBeneficiaryAccountId(): ?string | setBeneficiaryAccountId(?string beneficiaryAccountId): void |
| `fromAmount` | `string` | Required | Amount to send. | getFromAmount(): string | setFromAmount(string fromAmount): void |
| `fromCurrency` | `string` | Required | Source currency code. | getFromCurrency(): string | setFromCurrency(string fromCurrency): void |
| `fromNetwork` | string\|null | Optional | This is a container for any-of cases. | getFromNetwork(): ?string | setFromNetwork(?string fromNetwork): void |
| `toAmount` | `string` | Required | Amount to receive. | getToAmount(): string | setToAmount(string toAmount): void |
| `toCurrency` | `string` | Required | Destination currency code. | getToCurrency(): string | setToCurrency(string toCurrency): void |
| `toNetwork` | string\|null | Optional | This is a container for any-of cases. | getToNetwork(): ?string | setToNetwork(?string toNetwork): void |
| `riskStatus` | [`string(RiskStatusEnum)`](../../doc/models/risk-status-enum.md) | Required | Current risk status. | getRiskStatus(): string | setRiskStatus(string riskStatus): void |
| `riskStatusReasons` | `?(array<?(array<?string>)>)` | Optional | List of reasons for risk status. | getRiskStatusReasons(): ?array | setRiskStatusReasons(?array riskStatusReasons): void |
| `riskReviewedBy` | string\|null | Optional | This is a container for any-of cases. | getRiskReviewedBy(): ?string | setRiskReviewedBy(?string riskReviewedBy): void |
| `riskReviewedAt` | DateTime\|null | Optional | This is a container for any-of cases. | getRiskReviewedAt(): ?\DateTime | setRiskReviewedAt(?\DateTime riskReviewedAt): void |
| `balanceStatus` | string([BalanceStatusEnum](../../doc/models/balance-status-enum.md))\|null | Optional | This is a container for any-of cases. | getBalanceStatus(): ?string | setBalanceStatus(?string balanceStatus): void |
| `balanceReservedAt` | DateTime\|null | Optional | This is a container for any-of cases. | getBalanceReservedAt(): ?\DateTime | setBalanceReservedAt(?\DateTime balanceReservedAt): void |
| `steps` | [`?(Step[])`](../../doc/models/step.md) | Optional | Optional list of system-generated steps that make up this payment/transfer route. | getSteps(): ?array | setSteps(?array steps): void |
| `createdAt` | `DateTime` | Required | ISO 8601 timestamp of creation. | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `updatedAt` | `DateTime` | Required | ISO 8601 timestamp of last update. | getUpdatedAt(): \DateTime | setUpdatedAt(\DateTime updatedAt): void |
| `expiresAt` | `DateTime` | Required | ISO 8601 timestamp when the quote expires. | getExpiresAt(): \DateTime | setExpiresAt(\DateTime expiresAt): void |

## Example (as JSON)

```json
{
  "id": "id8",
  "workspace_id": "workspace_id0",
  "organization_reference_id": "String7",
  "direction": "outbound",
  "payment_type": "payment",
  "source_account_id": "String7",
  "originator_account_id": "String3",
  "beneficiary_account_id": "String7",
  "from_amount": "from_amount4",
  "from_currency": "from_currency0",
  "from_network": "String7",
  "to_amount": "to_amount0",
  "to_currency": "to_currency2",
  "risk_status": "unchecked",
  "created_at": "2016-03-13T12:52:32.123Z",
  "updated_at": "2016-03-13T12:52:32.123Z",
  "expires_at": "2016-03-13T12:52:32.123Z"
}
```

