# Tenants

```php
$tenantsController = $client->getTenantsController();
```

## Class Name

`TenantsController`

## Methods

* [Create 1](../../doc/controllers/tenants.md#create-1)
* [Find All 2](../../doc/controllers/tenants.md#find-all-2)
* [Find One 1](../../doc/controllers/tenants.md#find-one-1)
* [Update 2](../../doc/controllers/tenants.md#update-2)


# Create 1

Create a new tenant for your workspace. Tenants are business customers that integrate via APIs.

```php
function create1(string $authorization, CreateTenantRequest $body): CreateTenantResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreateTenantRequest`](../../doc/models/create-tenant-request.md) | Body, Required | - |

## Response Type

[`CreateTenantResponse`](../../doc/models/create-tenant-response.md)

## Example Usage

```php
$authorization = 'Bearer <token>';

$body = CreateTenantRequestBuilder::init(
    'Acme Corporation'
)
    ->businessDba(
        'Acme Co'
    )
    ->businessAddressCountry(
        'US'
    )
    ->businessStreetAddress1(
        '123 Corp Blvd'
    )
    ->businessStreetAddress2(
        'Suite 100'
    )
    ->businessCity(
        'New York'
    )
    ->businessState(
        'NY'
    )
    ->businessLegalEntityIdentifier(
        '123456789'
    )
    ->webhookUrl(
        'https://example.com/webhooks/tesser'
    )
    ->build();

$result = $tenantsController->create1(
    $authorization,
    $body
);
```

## Example Response *(as JSON)*

```json
{
  "data": {
    "id": "4e8c2a6f-1b9d-4f37-a5e0-7c3b8d2f1a9e",
    "workspace_id": "b53f6690-3242-4942-9907-885779632832",
    "business_legal_name": "Acme Corporation",
    "business_dba": "Acme Co",
    "business_address_country": "US",
    "business_street_address1": "123 Corp Blvd",
    "business_street_address2": "Suite 100",
    "business_city": "New York",
    "business_state": "NY",
    "business_legal_entity_identifier": "9876543210",
    "country": "US",
    "webhook_url": "https://acme.com/webhooks/tesser",
    "created_at": "2024-01-15T10:30:00.000Z",
    "updated_at": "2024-01-15T10:30:00.000Z"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Find All 2

Retrieve all tenants for your workspace with optional search filtering.

```php
function findAll2(string $authorization, ?bool $includeSecure = null): TenantListResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `includeSecure` | `?bool` | Query, Optional | Include secure fields (PII) |

## Response Type

[`TenantListResponse`](../../doc/models/tenant-list-response.md)

## Example Usage

```php
$authorization = 'Bearer <token>';

$result = $tenantsController->findAll2($authorization);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Find One 1

Retrieve a specific tenant by its unique identifier

```php
function findOne1(string $id, string $authorization, ?bool $includeSecure = null): TenantResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Tenant ID (UUID) |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `includeSecure` | `?bool` | Query, Optional | Include secure fields (PII) |

## Response Type

[`TenantResponse`](../../doc/models/tenant-response.md)

## Example Usage

```php
$id = '4e8c2a6f-1b9d-4f37-a5e0-7c3b8d2f1a9e';

$authorization = 'Bearer <token>';

$result = $tenantsController->findOne1(
    $id,
    $authorization
);
```

## Example Response *(as JSON)*

```json
{
  "data": {
    "id": "4e8c2a6f-1b9d-4f37-a5e0-7c3b8d2f1a9e",
    "workspace_id": "b53f6690-3242-4942-9907-885779632832",
    "business_legal_name": "Acme Corporation",
    "business_dba": "Acme Co",
    "business_address_country": "US",
    "business_street_address1": "123 Corp Blvd",
    "business_street_address2": "Suite 100",
    "business_city": "New York",
    "business_state": "NY",
    "business_legal_entity_identifier": "9876543210",
    "country": "US",
    "webhook_url": "https://acme.com/webhooks/tesser",
    "created_at": "2024-01-15T10:30:00.000Z",
    "updated_at": "2024-01-15T10:30:00.000Z"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Update 2

Update an existing tenant's information.

Only the following fields can be updated:

- business_legal_name
- business_dba
- business_address_country
- webhook_url

At least one field must be provided.

```php
function update2(string $id, string $authorization, UpdateTenantRequest $body): UpdateTenantResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Tenant ID (UUID) |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`UpdateTenantRequest`](../../doc/models/update-tenant-request.md) | Body, Required | - |

## Response Type

[`UpdateTenantResponse`](../../doc/models/update-tenant-response.md)

## Example Usage

```php
$id = '4e8c2a6f-1b9d-4f37-a5e0-7c3b8d2f1a9e';

$authorization = 'Bearer <token>';

$body = UpdateTenantRequestBuilder::init()
    ->businessDba(
        'Acme Corp Updated'
    )
    ->webhookUrl(
        'https://acme.com/webhooks/tesser'
    )
    ->build();

$result = $tenantsController->update2(
    $id,
    $authorization,
    $body
);
```

## Example Response *(as JSON)*

```json
{
  "data": {
    "id": "4e8c2a6f-1b9d-4f37-a5e0-7c3b8d2f1a9e",
    "workspace_id": "b53f6690-3242-4942-9907-885779632832",
    "business_legal_name": "Acme Corporation",
    "business_dba": "Acme Corp Updated",
    "business_address_country": "US",
    "business_street_address1": "123 Corp Blvd",
    "business_street_address2": "Suite 100",
    "business_city": "New York",
    "business_state": "NY",
    "business_legal_entity_identifier": "9876543210",
    "country": "US",
    "webhook_url": "https://acme.com/webhooks/tesser",
    "created_at": "2024-01-15T10:30:00.000Z",
    "updated_at": "2024-03-01T12:00:00.000Z"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |

