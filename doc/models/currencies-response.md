
# Currencies Response

## Structure

`CurrenciesResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`Currency[]`](../../doc/models/currency.md) | Required | List of all supported currencies | getData(): array | setData(array data): void |

## Example (as JSON)

```json
{
  "data": [
    {
      "name": "name0",
      "key": "key0",
      "decimals": 174.24,
      "network": "String7"
    }
  ]
}
```

