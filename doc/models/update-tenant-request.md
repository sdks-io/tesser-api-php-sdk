
# Update Tenant Request

## Structure

`UpdateTenantRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `businessLegalName` | `?string` | Optional | Updated legal business name.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | getBusinessLegalName(): ?string | setBusinessLegalName(?string businessLegalName): void |
| `businessDba` | string\|null | Optional | This is a container for any-of cases. | getBusinessDba(): ?string | setBusinessDba(?string businessDba): void |
| `businessAddressCountry` | string\|null | Optional | This is a container for any-of cases. | getBusinessAddressCountry(): ?string | setBusinessAddressCountry(?string businessAddressCountry): void |
| `webhookUrl` | string\|null | Optional | This is a container for any-of cases. | getWebhookUrl(): ?string | setWebhookUrl(?string webhookUrl): void |

## Example (as JSON)

```json
{
  "business_legal_name": "business_legal_name0",
  "business_dba": "String1",
  "business_address_country": "String7",
  "webhook_url": "String7"
}
```

