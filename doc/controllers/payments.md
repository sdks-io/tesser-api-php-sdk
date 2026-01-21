# Payments

```php
$paymentsController = $client->getPaymentsController();
```

## Class Name

`PaymentsController`

## Methods

* [Get Payments](../../doc/controllers/payments.md#get-payments)
* [Create Payment](../../doc/controllers/payments.md#create-payment)
* [Get Payment by Id](../../doc/controllers/payments.md#get-payment-by-id)
* [Update Payment](../../doc/controllers/payments.md#update-payment)
* [Review Payment](../../doc/controllers/payments.md#review-payment)


# Get Payments

Retrieve all payments for the authenticated user's organization.

```php
function getPayments(
    string $authorization,
    ?string $startDate = null,
    ?string $endDate = null,
    ?string $paymentType = null,
    ?float $page = null,
    ?float $limit = null
): PaymentListResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `startDate` | `?string` | Query, Optional | Filter payments created on or after this ISO 8601 date. |
| `endDate` | `?string` | Query, Optional | Filter payments created before this ISO 8601 date. |
| `paymentType` | [`?string(PaymentType3Enum)`](../../doc/models/payment-type-3-enum.md) | Query, Optional | Filter payments by type ('withdrawal', 'deposit', 'onramp', 'offramp', 'payment', 'transfer'). |
| `page` | `?float` | Query, Optional | Page number for pagination (1-based). |
| `limit` | `?float` | Query, Optional | Number of items per page. |

## Response Type

[`PaymentListResponse`](../../doc/models/payment-list-response.md)

## Example Usage

```php
$authorization = 'Bearer <token>';

$result = $paymentsController->getPayments($authorization);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Create Payment

Create a payment. Returns the created payment details.

```php
function createPayment(string $authorization, CreatePaymentRequest $body): PaymentResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreatePaymentRequest`](../../doc/models/create-payment-request.md) | Body, Required | - |

## Response Type

[`PaymentResponse`](../../doc/models/payment-response.md)

## Example Usage

```php
$authorization = 'Bearer <token>';

$body = CreatePaymentRequestBuilder::init(
    'USDC',
    'USDC'
)
    ->fromAmount('0.01')
    ->toAmount('0.01')
    ->fromNetwork('POLYGON')
    ->toNetwork('POLYGON')
    ->organizationReferenceId('ref_123')
    ->originatorAccountId('2113b166-5873-42fd-85fe-5b1a02940d43')
    ->sourceAccountId('6de8a7e9-be79-4885-9b65-b25b11d38078')
    ->beneficiaryAccountId('53b7aabd-97bc-4a4f-9f9c-1c1c69474889')
    ->build();

$result = $paymentsController->createPayment(
    $authorization,
    $body
);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Get Payment by Id

Retrieve a specific payment by ID.

```php
function getPaymentById(string $paymentId, string $authorization): PaymentResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentId` | `string` | Template, Required | - |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |

## Response Type

[`PaymentResponse`](../../doc/models/payment-response.md)

## Example Usage

```php
$paymentId = 'paymentId2';

$authorization = 'Bearer <token>';

$result = $paymentsController->getPaymentById(
    $paymentId,
    $authorization
);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Update Payment

Update a payment with accounts.

```php
function updatePayment(string $paymentId, string $authorization, UpdatePaymentRequest $body): PaymentResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentId` | `string` | Template, Required | - |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`UpdatePaymentRequest`](../../doc/models/update-payment-request.md) | Body, Required | - |

## Response Type

[`PaymentResponse`](../../doc/models/payment-response.md)

## Example Usage

```php
$paymentId = 'paymentId2';

$authorization = 'Bearer <token>';

$body = UpdatePaymentRequestBuilder::init(
    '2113b166-5873-42fd-85fe-5b1a02940d43',
    '6de8a7e9-be79-4885-9b65-b25b11d38078',
    '53b7aabd-97bc-4a4f-9f9c-1c1c69474889'
)
    ->organizationReferenceId('ref_456')
    ->build();

$result = $paymentsController->updatePayment(
    $paymentId,
    $authorization,
    $body
);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Review Payment

Manually review and approve or reject a payment requiring risk review.

```php
function reviewPayment(string $paymentId, string $authorization, ReviewPaymentRequest $body): PaymentResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentId` | `string` | Template, Required | Unique identifier of the payment to review |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`ReviewPaymentRequest`](../../doc/models/review-payment-request.md) | Body, Required | - |

## Response Type

[`PaymentResponse`](../../doc/models/payment-response.md)

## Example Usage

```php
$paymentId = '5a9c3e7f-2b1d-4f48-a6e0-8c4b2d1f9a3e';

$authorization = 'Bearer <token>';

$body = ReviewPaymentRequestBuilder::init(
    true
)->build();

$result = $paymentsController->reviewPayment(
    $paymentId,
    $authorization,
    $body
);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |

