
# Transfer Step

## Structure

`TransferStep`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | Unique identifier for the step. | getId(): string | setId(string id): void |
| `transferId` | `string` | Required | ID of the parent payment/transfer. | getTransferId(): string | setTransferId(string transferId): void |
| `stepSequence` | `int` | Required | Step sequence number (0-based or 1-based).<br><br>**Constraints**: `>= -9007199254740991`, `<= 9007199254740991` | getStepSequence(): int | setStepSequence(int stepSequence): void |
| `stepType` | [`string(StepTypeEnum)`](../../doc/models/step-type-enum.md) | Required | Step type: 'stablecoin_transfer', 'offramp', 'onramp', 'fiat_transfer'. | getStepType(): string | setStepType(string stepType): void |
| `fromAccountAssetId` | string\|null | Optional | This is a container for any-of cases. | getFromAccountAssetId(): ?string | setFromAccountAssetId(?string fromAccountAssetId): void |
| `fromAmount` | `string` | Required | Amount sent in this step. | getFromAmount(): string | setFromAmount(string fromAmount): void |
| `fromCurrency` | `string` | Required | Currency code sent in this step. | getFromCurrency(): string | setFromCurrency(string fromCurrency): void |
| `toAccountAssetId` | string\|null | Optional | This is a container for any-of cases. | getToAccountAssetId(): ?string | setToAccountAssetId(?string toAccountAssetId): void |
| `toAmount` | `string` | Required | Amount received in this step. | getToAmount(): string | setToAmount(string toAmount): void |
| `toCurrency` | `string` | Required | Currency code received in this step. | getToCurrency(): string | setToCurrency(string toCurrency): void |
| `transactionHash` | string\|null | Optional | This is a container for any-of cases. | getTransactionHash(): ?string | setTransactionHash(?string transactionHash): void |
| `fees` | [`?(Fee1[])`](../../doc/models/fee-1.md) | Optional | List of fees associated with this step. | getFees(): ?array | setFees(?array fees): void |
| `providerKey` | string([ProviderKeyEnum](../../doc/models/provider-key-enum.md))\|null | Optional | This is a container for any-of cases. | getProviderKey(): ?string | setProviderKey(?string providerKey): void |
| `status` | [`string(StatusEnum)`](../../doc/models/status-enum.md) | Required | Step status: 'created', 'submitted', 'confirmed', 'finalized', 'failed'. | getStatus(): string | setStatus(string status): void |
| `statusReasons` | `?(array<?(array<?string>)>)` | Optional | Array of reasons explaining the current status (if any). | getStatusReasons(): ?array | setStatusReasons(?array statusReasons): void |
| `submittedAt` | DateTime\|null | Optional | This is a container for any-of cases. | getSubmittedAt(): ?\DateTime | setSubmittedAt(?\DateTime submittedAt): void |
| `confirmedAt` | DateTime\|null | Optional | This is a container for any-of cases. | getConfirmedAt(): ?\DateTime | setConfirmedAt(?\DateTime confirmedAt): void |
| `finalizedAt` | DateTime\|null | Optional | This is a container for any-of cases. | getFinalizedAt(): ?\DateTime | setFinalizedAt(?\DateTime finalizedAt): void |
| `completedAt` | DateTime\|null | Optional | This is a container for any-of cases. | getCompletedAt(): ?\DateTime | setCompletedAt(?\DateTime completedAt): void |
| `failedAt` | DateTime\|null | Optional | This is a container for any-of cases. | getFailedAt(): ?\DateTime | setFailedAt(?\DateTime failedAt): void |
| `createdAt` | `DateTime` | Required | ISO 8601 timestamp of creation. | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `updatedAt` | `DateTime` | Required | ISO 8601 timestamp of last update. | getUpdatedAt(): \DateTime | setUpdatedAt(\DateTime updatedAt): void |
| `fromAccountId` | string\|null | Optional | This is a container for any-of cases. | getFromAccountId(): ?string | setFromAccountId(?string fromAccountId): void |
| `toAccountId` | string\|null | Optional | This is a container for any-of cases. | getToAccountId(): ?string | setToAccountId(?string toAccountId): void |

## Example (as JSON)

```json
{
  "id": "id4",
  "transfer_id": "transfer_id0",
  "step_sequence": 244,
  "step_type": "stablecoin_transfer",
  "from_account_asset_id": "String5",
  "from_amount": "from_amount0",
  "from_currency": "from_currency6",
  "to_account_asset_id": "String5",
  "to_amount": "to_amount6",
  "to_currency": "to_currency8",
  "transaction_hash": "String1",
  "fees": [
    {
      "fee_amount": "fee_amount2",
      "fee_currency": "fee_currency8",
      "type": "type0",
      "metadata": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "fee_amount": "fee_amount2",
      "fee_currency": "fee_currency8",
      "type": "type0",
      "metadata": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "provider_key": "alfred",
  "status": "submitted",
  "created_at": "2016-03-13T12:52:32.123Z",
  "updated_at": "2016-03-13T12:52:32.123Z"
}
```

