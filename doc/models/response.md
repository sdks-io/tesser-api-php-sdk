
# Response

## Structure

`Response`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `?string` | Optional | - | getStatus(): ?string | setStatus(?string status): void |
| `gitSha` | `?string` | Optional | - | getGitSha(): ?string | setGitSha(?string gitSha): void |
| `env` | `?string` | Optional | - | getEnv(): ?string | setEnv(?string env): void |

## Example (as JSON)

```json
{
  "status": "ok",
  "gitSha": "abc123def456",
  "env": "local"
}
```

