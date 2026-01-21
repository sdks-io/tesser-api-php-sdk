
# Currency

## Structure

`Currency`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | Display name for the currency (e.g., 'Circle USD') | getName(): string | setName(string name): void |
| `key` | `string` | Required | Currency code/key (e.g., 'USDC', 'USD') | getKey(): string | setKey(string key): void |
| `decimals` | `float` | Required | Number of decimal places for the currency | getDecimals(): float | setDecimals(float decimals): void |
| `network` | string | Required | This is a container for any-of cases. | getNetwork(): string | setNetwork(string network): void |

## Example (as JSON)

```json
{
  "name": "name8",
  "key": "key8",
  "decimals": 116.22,
  "network": "String5"
}
```

