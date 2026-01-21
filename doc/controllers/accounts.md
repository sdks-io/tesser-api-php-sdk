# Accounts

```php
$accountsController = $client->getAccountsController();
```

## Class Name

`AccountsController`

## Methods

* [Find All](../../doc/controllers/accounts.md#find-all)
* [Create Bank](../../doc/controllers/accounts.md#create-bank)
* [Create Wallet](../../doc/controllers/accounts.md#create-wallet)
* [Find One 2](../../doc/controllers/accounts.md#find-one-2)
* [Update](../../doc/controllers/accounts.md#update)


# Find All

Retrieve all accounts (both bank and wallet accounts) for your workspace.

```php
function findAll(
    string $authorization,
    ?string $type = null,
    ?string $tenantId = null,
    ?string $counterpartyId = null,
    ?bool $includeSensitive = null
): AccountListResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `type` | [`?string(Type4Enum)`](../../doc/models/type-4-enum.md) | Query, Optional | Filter by account type |
| `tenantId` | `?string` | Query, Optional | Filter by tenant ID. At most one of tenant_id or counterparty_id may be provided. |
| `counterpartyId` | `?string` | Query, Optional | Filter by counterparty ID. At most one of tenant_id or counterparty_id may be provided. |
| `includeSensitive` | `?bool` | Query, Optional | If true, includes sensitive fields like bank_account_number. |

## Response Type

[`AccountListResponse`](../../doc/models/account-list-response.md)

## Example Usage

```php
$authorization = 'Bearer <token>';

$result = $accountsController->findAll($authorization);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Create Bank

Create a new fiat bank account.

```php
function createBank(string $authorization, CreateBankRequest $body): CreateBankResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreateBankRequest`](../../doc/models/create-bank-request.md) | Body, Required | Bank account details |

## Response Type

[`CreateBankResponse`](../../doc/models/create-bank-response.md)

## Example Usage

```php
$authorization = 'Bearer <token>';

$body = CreateBankRequestBuilder::init(
    'Operating Account - EU',
    'Chase Bank',
    'SWIFT',
    'CHASUS33',
    '123456789'
)
    ->counterpartyId('2a7e1c9f-4b3d-4a82-b6e0-8f5c2d1a9b3e')
    ->build();

$result = $accountsController->createBank(
    $authorization,
    $body
);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Create Wallet

Create a new stablecoin wallet account.

```php
function createWallet(string $authorization, CreateWalletRequest $body): CreateWalletResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreateWalletRequest`](../../doc/models/create-wallet-request.md) | Body, Required | Wallet account details |

## Response Type

[`CreateWalletResponse`](../../doc/models/create-wallet-response.md)

## Example Usage

```php
$authorization = 'Bearer <token>';

$body = CreateWalletRequestBuilder::init(
    'b53f6690-3242-4942-9907-885779632832',
    'Treasury Wallet (Omnibus)',
    Type3Enum::STABLECOIN_ETHEREUM,
    'eyJwdWJsaWNLZXkiOiJwdWJfZXhhbXBsZSIsInNpZ25hdHVyZSI6InNpZ19leGFtcGxlIiwic2NoZW1lIjoiRUQyNTUxOSJ9'
)->build();

$result = $accountsController->createWallet(
    $authorization,
    $body
);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Find One 2

Retrieve a specific account (wallet or bank) by its unique identifier

```php
function findOne2(string $id, string $authorization, ?bool $includeSensitive = null): AccountResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Account ID (UUID) |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `includeSensitive` | `?bool` | Query, Optional | If true, includes sensitive fields like bank_account_number. |

## Response Type

[`AccountResponse`](../../doc/models/account-response.md)

## Example Usage

```php
$id = '7a3d8f2e-6b4c-4a91-b8e5-2f9c1d7e3a0b';

$authorization = 'Bearer <token>';

$result = $accountsController->findOne2(
    $id,
    $authorization
);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Update

Update an existing account's information.

```php
function update(string $id, string $authorization, UpdateAccountRequest $body): UpdateAccountResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Account ID (UUID) |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`UpdateAccountRequest`](../../doc/models/update-account-request.md) | Body, Required | - |

## Response Type

[`UpdateAccountResponse`](../../doc/models/update-account-response.md)

## Example Usage

```php
$id = '7a3d8f2e-6b4c-4a91-b8e5-2f9c1d7e3a0b';

$authorization = 'Bearer <token>';

$body = UpdateAccountRequestBuilder::init()
    ->name('Updated Treasury Wallet')
    ->build();

$result = $accountsController->update(
    $id,
    $authorization,
    $body
);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |

