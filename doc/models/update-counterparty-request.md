
# Update Counterparty Request

## Structure

`UpdateCounterpartyRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `classification` | [`?string(ClassificationEnum)`](../../doc/models/classification-enum.md) | Optional | Classification: 'individual' or 'business'. | getClassification(): ?string | setClassification(?string classification): void |
| `tenantId` | string\|null | Optional | This is a container for any-of cases. | getTenantId(): ?string | setTenantId(?string tenantId): void |
| `individualFirstName` | string\|null | Optional | This is a container for any-of cases. | getIndividualFirstName(): ?string | setIndividualFirstName(?string individualFirstName): void |
| `individualLastName` | string\|null | Optional | This is a container for any-of cases. | getIndividualLastName(): ?string | setIndividualLastName(?string individualLastName): void |
| `individualAddressCountry` | string\|null | Optional | This is a container for any-of cases. | getIndividualAddressCountry(): ?string | setIndividualAddressCountry(?string individualAddressCountry): void |
| `businessLegalName` | string\|null | Optional | This is a container for any-of cases. | getBusinessLegalName(): ?string | setBusinessLegalName(?string businessLegalName): void |
| `businessDba` | string\|null | Optional | This is a container for any-of cases. | getBusinessDba(): ?string | setBusinessDba(?string businessDba): void |
| `businessAddressCountry` | string\|null | Optional | This is a container for any-of cases. | getBusinessAddressCountry(): ?string | setBusinessAddressCountry(?string businessAddressCountry): void |

## Example (as JSON)

```json
{
  "classification": "individual",
  "tenant_id": "00001eca-0000-0000-0000-000000000000",
  "individual_first_name": "String1",
  "individual_last_name": "String5",
  "individual_address_country": "String1"
}
```

