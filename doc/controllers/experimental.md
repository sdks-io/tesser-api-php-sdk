# Experimental

```php
$experimentalController = $client->getExperimentalController();
```

## Class Name

`ExperimentalController`


# Execute Payment

Accepts a signature for a payment step. Currently echoes the request, structured for future execution logic.

```php
function executePayment(
    string $paymentId,
    string $stepId,
    string $authorization,
    ExecutePaymentRequestDto $body
): PaymentResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentId` | `string` | Template, Required | Payment ID to execute. |
| `stepId` | `string` | Template, Required | Transfer step ID to execute. |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`ExecutePaymentRequestDto`](../../doc/models/execute-payment-request-dto.md) | Body, Required | - |

## Response Type

[`PaymentResponse`](../../doc/models/payment-response.md)

## Example Usage

```php
$paymentId = 'payment_id0';

$stepId = 'step_id4';

$authorization = 'Bearer <token>';

$body = ExecutePaymentRequestDtoBuilder::init(
    '0xabcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890'
)
    ->turnkeyStamp(
        TurnkeyStampBuilder::init(
            'X-Stamp',
            '...',
            '...'
        )->build()
    )->build();

$result = $experimentalController->executePayment(
    $paymentId,
    $stepId,
    $authorization,
    $body
);
```

