
# Create Tenant Request

## Structure

`CreateTenantRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `businessLegalName` | `string` | Required | Legal name of the business tenant.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | getBusinessLegalName(): string | setBusinessLegalName(string businessLegalName): void |
| `businessDba` | string\|null | Optional | This is a container for any-of cases. | getBusinessDba(): ?string | setBusinessDba(?string businessDba): void |
| `businessAddressCountry` | string\|null | Optional | This is a container for any-of cases. | getBusinessAddressCountry(): ?string | setBusinessAddressCountry(?string businessAddressCountry): void |
| `businessStreetAddress1` | string\|null | Optional | This is a container for any-of cases. | getBusinessStreetAddress1(): ?string | setBusinessStreetAddress1(?string businessStreetAddress1): void |
| `businessStreetAddress2` | string\|null | Optional | This is a container for any-of cases. | getBusinessStreetAddress2(): ?string | setBusinessStreetAddress2(?string businessStreetAddress2): void |
| `businessCity` | string\|null | Optional | This is a container for any-of cases. | getBusinessCity(): ?string | setBusinessCity(?string businessCity): void |
| `businessState` | string\|null | Optional | This is a container for any-of cases. | getBusinessState(): ?string | setBusinessState(?string businessState): void |
| `businessLegalEntityIdentifier` | string\|null | Optional | This is a container for any-of cases. | getBusinessLegalEntityIdentifier(): ?string | setBusinessLegalEntityIdentifier(?string businessLegalEntityIdentifier): void |
| `webhookUrl` | string\|null | Optional | This is a container for any-of cases. | getWebhookUrl(): ?string | setWebhookUrl(?string webhookUrl): void |

## Example (as JSON)

```json
{
  "business_legal_name": "business_legal_name2",
  "webhook_url": "https://acme.com/webhooks/tesser",
  "business_dba": "String3",
  "business_address_country": "String9",
  "business_street_address1": "String3",
  "business_street_address2": "String7",
  "business_city": "String9"
}
```

