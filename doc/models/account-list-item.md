
# Account List Item

## Structure

`AccountListItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | Unique identifier for the account. | getId(): string | setId(string id): void |
| `workspaceId` | `?string` | Optional | ID of the workspace. | getWorkspaceId(): ?string | setWorkspaceId(?string workspaceId): void |
| `tenantId` | string\|null | Optional | This is a container for any-of cases. | getTenantId(): ?string | setTenantId(?string tenantId): void |
| `counterpartyId` | string\|null | Optional | This is a container for any-of cases. | getCounterpartyId(): ?string | setCounterpartyId(?string counterpartyId): void |
| `type` | [`string(TypeEnum)`](../../doc/models/type-enum.md) | Required | Account type. | getType(): string | setType(string type): void |
| `name` | `string` | Required | Account name. | getName(): string | setName(string name): void |
| `bankName` | string\|null | Optional | This is a container for any-of cases. | getBankName(): ?string | setBankName(?string bankName): void |
| `bankCodeType` | string\|null | Optional | This is a container for any-of cases. | getBankCodeType(): ?string | setBankCodeType(?string bankCodeType): void |
| `bankIdentifierCode` | string\|null | Optional | This is a container for any-of cases. | getBankIdentifierCode(): ?string | setBankIdentifierCode(?string bankIdentifierCode): void |
| `cryptoWalletAddress` | string\|null | Optional | This is a container for any-of cases. | getCryptoWalletAddress(): ?string | setCryptoWalletAddress(?string cryptoWalletAddress): void |
| `bankAccountNumber` | string\|null | Optional | This is a container for any-of cases. | getBankAccountNumber(): ?string | setBankAccountNumber(?string bankAccountNumber): void |
| `createdAt` | `string` | Required | Creation timestamp. | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `updatedAt` | `string` | Required | Last update timestamp. | getUpdatedAt(): string | setUpdatedAt(string updatedAt): void |

## Example (as JSON)

```json
{
  "id": "id8",
  "workspace_id": "b53f6690-3242-4942-9907-885779632832",
  "type": "stablecoin_solana",
  "name": "name8",
  "created_at": "created_at6",
  "updated_at": "updated_at4",
  "tenant_id": "String9",
  "counterparty_id": "String5",
  "bank_name": "String5",
  "bank_code_type": "String5"
}
```

