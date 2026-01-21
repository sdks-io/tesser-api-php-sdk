
# Create Wallet Request

## Structure

`CreateWalletRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `workspaceId` | `string` | Required | ID of the workspace. | getWorkspaceId(): string | setWorkspaceId(string workspaceId): void |
| `tenantId` | `?string` | Optional | ID of the tenant that owns this wallet (optional). At most one of tenant_id or counterparty_id may be provided. | getTenantId(): ?string | setTenantId(?string tenantId): void |
| `counterpartyId` | `?string` | Optional | ID of the counterparty that owns this wallet (optional). At most one of tenant_id or counterparty_id may be provided. | getCounterpartyId(): ?string | setCounterpartyId(?string counterpartyId): void |
| `name` | `string` | Required | Name of the wallet account.<br><br>**Constraints**: *Minimum Length*: `1` | getName(): string | setName(string name): void |
| `type` | [`string(Type3Enum)`](../../doc/models/type-3-enum.md) | Required | Wallet type. | getType(): string | setType(string type): void |
| `signature` | `string` | Required | A cryptographic stamp used to verify the integrity and authenticity of the request. This ensures the request was signed by an authorized key. See Documentation > Signing for more details. | getSignature(): string | setSignature(string signature): void |

## Example (as JSON)

```json
{
  "workspace_id": "b53f6690-3242-4942-9907-885779632832",
  "tenant_id": "44031e7e-d416-45f0-a46b-ded12b9751ca",
  "counterparty_id": "96339002-c92e-4422-995f-39599528659b",
  "name": "Treasury Wallet EU",
  "type": "stablecoin_stellar",
  "signature": "eyJwdWJsaWNLZXkiOiJwdWJfZXhhbXBsZSIsInNpZ25hdHVyZSI6InNpZ19leGFtcGxlIiwic2NoZW1lIjoiRUQyNTUxOSJ9"
}
```

