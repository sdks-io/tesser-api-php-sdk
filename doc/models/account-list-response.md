
# Account List Response

## Structure

`AccountListResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`AccountListItem[]`](../../doc/models/account-list-item.md) | Required | - | getData(): array | setData(array data): void |

## Example (as JSON)

```json
{
  "data": [
    {
      "id": "id0",
      "workspace_id": "b53f6690-3242-4942-9907-885779632832",
      "type": "fiat_bank",
      "name": "name0",
      "created_at": "created_at8",
      "updated_at": "updated_at6",
      "tenant_id": "String1",
      "counterparty_id": "String7",
      "bank_name": "String7",
      "bank_code_type": "String7"
    }
  ]
}
```

