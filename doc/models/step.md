
# Step

## Structure

`Step`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | Unique identifier for the step. | getId(): string | setId(string id): void |
| `transferId` | `string` | Required | ID of the parent payment/transfer. | getTransferId(): string | setTransferId(string transferId): void |
| `stepSequence` | `int` | Required | Step sequence number (0-based or 1-based).<br><br>**Constraints**: `>= -9007199254740991`, `<= 9007199254740991` | getStepSequence(): int | setStepSequence(int stepSequence): void |
| `stepType` | [`string(StepTypeEnum)`](../../doc/models/step-type-enum.md) | Required | Step type: 'stablecoin_transfer', 'offramp', 'onramp', 'fiat_transfer'. | getStepType(): string | setStepType(string stepType): void |
| `fromAccountAssetId` | string\|null | Optional | This is a container for any-of cases. | getFromAccountAssetId(): ?string | setFromAccountAssetId(?string fromAccountAssetId): void |
| `fromAccountId` | string\|null | Optional | This is a container for any-of cases. | getFromAccountId(): ?string | setFromAccountId(?string fromAccountId): void |
| `fromAmount` | `string` | Required | Amount sent in this step. | getFromAmount(): string | setFromAmount(string fromAmount): void |
| `fromCurrency` | `string` | Required | Currency code sent in this step. | getFromCurrency(): string | setFromCurrency(string fromCurrency): void |
| `toAccountAssetId` | string\|null | Optional | This is a container for any-of cases. | getToAccountAssetId(): ?string | setToAccountAssetId(?string toAccountAssetId): void |
| `toAccountId` | string\|null | Optional | This is a container for any-of cases. | getToAccountId(): ?string | setToAccountId(?string toAccountId): void |
| `toAmount` | `string` | Required | Amount received in this step. | getToAmount(): string | setToAmount(string toAmount): void |
| `toCurrency` | `string` | Required | Currency code received in this step. | getToCurrency(): string | setToCurrency(string toCurrency): void |
| `transactionHash` | string\|null | Optional | This is a container for any-of cases. | getTransactionHash(): ?string | setTransactionHash(?string transactionHash): void |
| `fees` | [`?(Fee1[])`](../../doc/models/fee-1.md) | Optional | List of fees associated with this step. | getFees(): ?array | setFees(?array fees): void |
| `providerKey` | string([ProviderKeyEnum](../../doc/models/provider-key-enum.md))\|null | Optional | This is a container for any-of cases. | getProviderKey(): ?string | setProviderKey(?string providerKey): void |
| `status` | [`string(Status1Enum)`](../../doc/models/status-1-enum.md) | Required | Step status: 'created', 'submitted', 'confirmed', 'finalized', 'failed'. | getStatus(): string | setStatus(string status): void |
| `statusReasons` | string[]\|null | Optional | This is a container for any-of cases. | getStatusReasons(): ?array | setStatusReasons(?array statusReasons): void |
| `submittedAt` | DateTime\|null | Optional | This is a container for any-of cases. | getSubmittedAt(): ?\DateTime | setSubmittedAt(?\DateTime submittedAt): void |
| `confirmedAt` | DateTime\|null | Optional | This is a container for any-of cases. | getConfirmedAt(): ?\DateTime | setConfirmedAt(?\DateTime confirmedAt): void |
| `finalizedAt` | DateTime\|null | Optional | This is a container for any-of cases. | getFinalizedAt(): ?\DateTime | setFinalizedAt(?\DateTime finalizedAt): void |
| `completedAt` | DateTime\|null | Optional | This is a container for any-of cases. | getCompletedAt(): ?\DateTime | setCompletedAt(?\DateTime completedAt): void |
| `failedAt` | DateTime\|null | Optional | This is a container for any-of cases. | getFailedAt(): ?\DateTime | setFailedAt(?\DateTime failedAt): void |
| `createdAt` | `DateTime` | Required | ISO 8601 timestamp of creation. | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `updatedAt` | `DateTime` | Required | ISO 8601 timestamp of last update. | getUpdatedAt(): \DateTime | setUpdatedAt(\DateTime updatedAt): void |

## Example (as JSON)

```json
{
  "id": "id0",
  "transfer_id": "transfer_id6",
  "step_sequence": 202,
  "step_type": "onramp",
  "from_account_asset_id": "String1",
  "from_account_id": "String7",
  "from_amount": "from_amount6",
  "from_currency": "from_currency2",
  "to_account_asset_id": "String1",
  "to_account_id": "String9",
  "to_amount": "to_amount2",
  "to_currency": "to_currency4",
  "transaction_hash": "String5",
  "status": "completed",
  "created_at": "2016-03-13T12:52:32.123Z",
  "updated_at": "2016-03-13T12:52:32.123Z"
}
```

