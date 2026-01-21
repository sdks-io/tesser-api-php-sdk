# Counterparties

```php
$counterpartiesController = $client->getCounterpartiesController();
```

## Class Name

`CounterpartiesController`

## Methods

* [Create](../../doc/controllers/counterparties.md#create)
* [Find All 1](../../doc/controllers/counterparties.md#find-all-1)
* [Find One](../../doc/controllers/counterparties.md#find-one)
* [Update 1](../../doc/controllers/counterparties.md#update-1)


# Create

Create a new counterparty for your workspace.

A counterparty is any external party that your organization transacts with,
such as vendors, customers, or partners.

**Classifications:**

- **individual**: A natural person (requires first/last name)
- **business**: A legal entity (requires legal name)

```php
function create(string $authorization, CreateCounterpartyRequest $body): CreateCounterpartyResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreateCounterpartyRequest`](../../doc/models/create-counterparty-request.md) | Body, Required | - |

## Response Type

[`CreateCounterpartyResponse`](../../doc/models/create-counterparty-response.md)

## Example Usage

```php
$authorization = 'Bearer <token>';

$body = CreateCounterpartyRequestBuilder::init(
    ClassificationEnum::INDIVIDUAL
)
    ->individualFirstName(
        'John'
    )
    ->individualLastName(
        'Doe'
    )
    ->individualAddressCountry(
        'US'
    )
    ->individualDateOfBirth(
        '1980-01-01'
    )
    ->individualNationalIdentificationNumber(
        '123456789'
    )
    ->individualStreetAddress1(
        '123 Main St'
    )
    ->individualStreetAddress2(
        'Apt 4B'
    )
    ->individualCity(
        'New York'
    )
    ->individualState(
        'NY'
    )
    ->individualPostalCode(
        '10001'
    )
    ->build();

$result = $counterpartiesController->create(
    $authorization,
    $body
);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Find All 1

Retrieve all counterparties for your workspace with optional filtering.

Use query parameters to filter results:

- **classification**: Filter by 'individual' or 'business'

```php
function findAll1(
    string $authorization,
    ?string $classification = null,
    ?bool $includeSecure = null
): CounterpartyListResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `classification` | [`?string(Classification7Enum)`](../../doc/models/classification-7-enum.md) | Query, Optional | Filter by classification |
| `includeSecure` | `?bool` | Query, Optional | Include secure fields (PII) |

## Response Type

[`CounterpartyListResponse`](../../doc/models/counterparty-list-response.md)

## Example Usage

```php
$authorization = 'Bearer <token>';

$result = $counterpartiesController->findAll1($authorization);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Find One

Retrieve a specific counterparty by its unique identifier

```php
function findOne(
    string $id,
    string $authorization,
    ?string $classification = null,
    ?bool $includeSecure = null
): CounterpartyResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Counterparty ID (UUID) |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `classification` | [`?string(Classification7Enum)`](../../doc/models/classification-7-enum.md) | Query, Optional | Filter by classification ('individual' or 'business'). |
| `includeSecure` | `?bool` | Query, Optional | Include secure fields (PII) |

## Response Type

[`CounterpartyResponse`](../../doc/models/counterparty-response.md)

## Example Usage

```php
$id = '3e9a7c2f-1b8d-4e56-a0f3-5c2d8b1e9a7f';

$authorization = 'Bearer <token>';

$result = $counterpartiesController->findOne(
    $id,
    $authorization
);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Update 1

Update an existing counterparty's information.

Only provide the fields you want to update. At least one field must be provided.

**Note:** If changing classification from 'individual' to 'business' (or vice versa),
make sure to also provide the appropriate fields for the new classification.

```php
function update1(string $id, string $authorization, UpdateCounterpartyRequest $body): UpdateCounterpartyResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Counterparty ID (UUID) |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`UpdateCounterpartyRequest`](../../doc/models/update-counterparty-request.md) | Body, Required | - |

## Response Type

[`UpdateCounterpartyResponse`](../../doc/models/update-counterparty-response.md)

## Example Usage

```php
$id = '3e9a7c2f-1b8d-4e56-a0f3-5c2d8b1e9a7f';

$authorization = 'Bearer <token>';

$body = UpdateCounterpartyRequestBuilder::init()->build();

$result = $counterpartiesController->update1(
    $id,
    $authorization,
    $body
);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |

