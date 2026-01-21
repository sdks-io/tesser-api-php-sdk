
# Tenant Api Credentials

## Structure

`TenantApiCredentials`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `string` | Required | Auth0 M2M Client ID | getClientId(): string | setClientId(string clientId): void |
| `clientSecret` | `string` | Required | Auth0 M2M Client Secret (only shown once!) | getClientSecret(): string | setClientSecret(string clientSecret): void |
| `tokenEndpoint` | `string` | Required | Auth0 token endpoint URL | getTokenEndpoint(): string | setTokenEndpoint(string tokenEndpoint): void |
| `audience` | `string` | Required | API audience for token requests | getAudience(): string | setAudience(string audience): void |

## Example (as JSON)

```json
{
  "client_id": "client_id8",
  "client_secret": "client_secret4",
  "token_endpoint": "token_endpoint8",
  "audience": "audience2"
}
```

