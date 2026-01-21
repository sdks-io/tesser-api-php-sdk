
# Create Bank Request

## Structure

`CreateBankRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `workspaceId` | `?string` | Optional | ID of the workspace. | getWorkspaceId(): ?string | setWorkspaceId(?string workspaceId): void |
| `name` | `string` | Required | Name of the bank account.<br><br>**Constraints**: *Minimum Length*: `1` | getName(): string | setName(string name): void |
| `bankName` | `string` | Required | Name of the bank.<br><br>**Constraints**: *Minimum Length*: `1` | getBankName(): string | setBankName(string bankName): void |
| `bankCodeType` | `string` | Required | Type of bank code (e.g., 'SWIFT').<br><br>**Constraints**: *Minimum Length*: `1` | getBankCodeType(): string | setBankCodeType(string bankCodeType): void |
| `bankIdentifierCode` | `string` | Required | Bank identifier code value.<br><br>**Constraints**: *Minimum Length*: `1` | getBankIdentifierCode(): string | setBankIdentifierCode(string bankIdentifierCode): void |
| `bankAccountNumber` | `string` | Required | Bank account number (IBAN, etc).<br><br>**Constraints**: *Minimum Length*: `1` | getBankAccountNumber(): string | setBankAccountNumber(string bankAccountNumber): void |
| `counterpartyId` | `?string` | Optional | ID of the counterparty owner. | getCounterpartyId(): ?string | setCounterpartyId(?string counterpartyId): void |

## Example (as JSON)

```json
{
  "workspace_id": "b53f6690-3242-4942-9907-885779632832",
  "name": "Operating Account - EU",
  "bank_name": "Chase Bank",
  "bank_code_type": "SWIFT",
  "bank_identifier_code": "CHASUS33",
  "bank_account_number": "123456789",
  "counterparty_id": "counterparty_id2"
}
```

