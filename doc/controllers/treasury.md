# Treasury

```php
$treasuryController = $client->getTreasuryController();
```

## Class Name

`TreasuryController`

## Methods

* [Create Deposit](../../doc/controllers/treasury.md#create-deposit)
* [Create Withdrawal](../../doc/controllers/treasury.md#create-withdrawal)


# Create Deposit

Create a deposit payment.

```php
function createDeposit(string $authorization, CreateDepositRequest $body): PaymentResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreateDepositRequest`](../../doc/models/create-deposit-request.md) | Body, Required | - |

## Response Type

[`PaymentResponse`](../../doc/models/payment-response.md)

## Example Usage

```php
$authorization = 'Bearer <token>';

$body = CreateDepositRequestBuilder::init(
    'USD',
    'USDC',
    '44031e7e-d416-45f0-a46b-ded12b9751ca',
    'ETHEREUM'
)
    ->fromAmount('1000')
    ->build();

$result = $treasuryController->createDeposit(
    $authorization,
    $body
);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Create Withdrawal

Create a withdrawal payment.

```php
function createWithdrawal(string $authorization, CreateWithdrawalRequest $body): PaymentResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreateWithdrawalRequest`](../../doc/models/create-withdrawal-request.md) | Body, Required | - |

## Response Type

[`PaymentResponse`](../../doc/models/payment-response.md)

## Example Usage

```php
$authorization = 'Bearer <token>';

$body = CreateWithdrawalRequestBuilder::init(
    '44031e7e-d416-45f0-a46b-ded12b9751ca',
    'USDC',
    'USD',
    '55042f8f-e527-56f1-b57c-eef23ca862db',
    'ETHEREUM'
)
    ->fromAmount('1000')
    ->build();

$result = $treasuryController->createWithdrawal(
    $authorization,
    $body
);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |

