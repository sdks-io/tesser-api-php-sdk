
# Counterparty

## Structure

`Counterparty`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | Unique identifier for the counterparty. | getId(): string | setId(string id): void |
| `workspaceId` | `string` | Required | Workspace this counterparty belongs to. | getWorkspaceId(): string | setWorkspaceId(string workspaceId): void |
| `classification` | [`string(ClassificationEnum)`](../../doc/models/classification-enum.md) | Required | Classification: 'individual' or 'business'. | getClassification(): string | setClassification(string classification): void |
| `tenantId` | string\|null | Optional | This is a container for any-of cases. | getTenantId(): ?string | setTenantId(?string tenantId): void |
| `individualFirstName` | string\|null | Optional | This is a container for any-of cases. | getIndividualFirstName(): ?string | setIndividualFirstName(?string individualFirstName): void |
| `individualLastName` | string\|null | Optional | This is a container for any-of cases. | getIndividualLastName(): ?string | setIndividualLastName(?string individualLastName): void |
| `individualAddressCountry` | string\|null | Optional | This is a container for any-of cases. | getIndividualAddressCountry(): ?string | setIndividualAddressCountry(?string individualAddressCountry): void |
| `individualDateOfBirth` | string\|null | Optional | This is a container for any-of cases. | getIndividualDateOfBirth(): ?string | setIndividualDateOfBirth(?string individualDateOfBirth): void |
| `individualNationalIdentificationNumber` | string\|null | Optional | This is a container for any-of cases. | getIndividualNationalIdentificationNumber(): ?string | setIndividualNationalIdentificationNumber(?string individualNationalIdentificationNumber): void |
| `individualStreetAddress1` | string\|null | Optional | This is a container for any-of cases. | getIndividualStreetAddress1(): ?string | setIndividualStreetAddress1(?string individualStreetAddress1): void |
| `individualStreetAddress2` | string\|null | Optional | This is a container for any-of cases. | getIndividualStreetAddress2(): ?string | setIndividualStreetAddress2(?string individualStreetAddress2): void |
| `individualCity` | string\|null | Optional | This is a container for any-of cases. | getIndividualCity(): ?string | setIndividualCity(?string individualCity): void |
| `individualState` | string\|null | Optional | This is a container for any-of cases. | getIndividualState(): ?string | setIndividualState(?string individualState): void |
| `individualPostalCode` | string\|null | Optional | This is a container for any-of cases. | getIndividualPostalCode(): ?string | setIndividualPostalCode(?string individualPostalCode): void |
| `businessLegalName` | string\|null | Optional | This is a container for any-of cases. | getBusinessLegalName(): ?string | setBusinessLegalName(?string businessLegalName): void |
| `businessDba` | string\|null | Optional | This is a container for any-of cases. | getBusinessDba(): ?string | setBusinessDba(?string businessDba): void |
| `businessAddressCountry` | string\|null | Optional | This is a container for any-of cases. | getBusinessAddressCountry(): ?string | setBusinessAddressCountry(?string businessAddressCountry): void |
| `businessStreetAddress1` | string\|null | Optional | This is a container for any-of cases. | getBusinessStreetAddress1(): ?string | setBusinessStreetAddress1(?string businessStreetAddress1): void |
| `businessStreetAddress2` | string\|null | Optional | This is a container for any-of cases. | getBusinessStreetAddress2(): ?string | setBusinessStreetAddress2(?string businessStreetAddress2): void |
| `businessCity` | string\|null | Optional | This is a container for any-of cases. | getBusinessCity(): ?string | setBusinessCity(?string businessCity): void |
| `businessState` | string\|null | Optional | This is a container for any-of cases. | getBusinessState(): ?string | setBusinessState(?string businessState): void |
| `businessLegalEntityIdentifier` | string\|null | Optional | This is a container for any-of cases. | getBusinessLegalEntityIdentifier(): ?string | setBusinessLegalEntityIdentifier(?string businessLegalEntityIdentifier): void |
| `createdAt` | `string` | Required | Creation timestamp in ISO 8601 format. | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `updatedAt` | `string` | Required | Last update timestamp in ISO 8601 format. | getUpdatedAt(): string | setUpdatedAt(string updatedAt): void |

## Example (as JSON)

```json
{
  "id": "id2",
  "workspace_id": "workspace_id4",
  "classification": "individual",
  "tenant_id": "String3",
  "individual_first_name": "String7",
  "individual_last_name": "String3",
  "individual_address_country": "String7",
  "individual_date_of_birth": "String9",
  "created_at": "created_at0",
  "updated_at": "updated_at2"
}
```

