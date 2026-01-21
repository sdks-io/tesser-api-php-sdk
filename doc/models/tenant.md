
# Tenant

## Structure

`Tenant`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | Unique identifier for the tenant | getId(): string | setId(string id): void |
| `workspaceId` | `string` | Required | Workspace ID the tenant belongs to | getWorkspaceId(): string | setWorkspaceId(string workspaceId): void |
| `businessLegalName` | string | Required | This is a container for any-of cases. | getBusinessLegalName(): string | setBusinessLegalName(string businessLegalName): void |
| `businessDba` | string | Required | This is a container for any-of cases. | getBusinessDba(): string | setBusinessDba(string businessDba): void |
| `businessAddressCountry` | string | Required | This is a container for any-of cases. | getBusinessAddressCountry(): string | setBusinessAddressCountry(string businessAddressCountry): void |
| `businessStreetAddress1` | string | Required | This is a container for any-of cases. | getBusinessStreetAddress1(): string | setBusinessStreetAddress1(string businessStreetAddress1): void |
| `businessStreetAddress2` | string | Required | This is a container for any-of cases. | getBusinessStreetAddress2(): string | setBusinessStreetAddress2(string businessStreetAddress2): void |
| `businessCity` | string | Required | This is a container for any-of cases. | getBusinessCity(): string | setBusinessCity(string businessCity): void |
| `businessState` | string | Required | This is a container for any-of cases. | getBusinessState(): string | setBusinessState(string businessState): void |
| `businessLegalEntityIdentifier` | string | Required | This is a container for any-of cases. | getBusinessLegalEntityIdentifier(): string | setBusinessLegalEntityIdentifier(string businessLegalEntityIdentifier): void |
| `country` | string | Required | This is a container for any-of cases. | getCountry(): string | setCountry(string country): void |
| `webhookUrl` | string | Required | This is a container for any-of cases. | getWebhookUrl(): string | setWebhookUrl(string webhookUrl): void |
| `createdAt` | `string` | Required | Creation timestamp in ISO 8601 format | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `updatedAt` | `string` | Required | Last update timestamp in ISO 8601 format | getUpdatedAt(): string | setUpdatedAt(string updatedAt): void |

## Example (as JSON)

```json
{
  "id": "id0",
  "workspace_id": "workspace_id2",
  "business_legal_name": "String7",
  "business_dba": "String7",
  "business_address_country": "String9",
  "business_street_address1": "String7",
  "business_street_address2": "String3",
  "business_city": "String3",
  "business_state": "String7",
  "business_legal_entity_identifier": "String3",
  "country": "String5",
  "webhook_url": "String3",
  "created_at": "created_at8",
  "updated_at": "updated_at6"
}
```

