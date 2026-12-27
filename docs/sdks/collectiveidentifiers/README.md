# CollectiveIdentifiers

## Overview

### Available Operations

* [generate](#generate) - Generowanie identyfikatora zbiorczego
* [getList](#getlist) - Pobranie listy identyfikatorów zbiorczych powiązanych z kontekstem
* [getInvoices](#getinvoices) - Pobranie listy faktur wchodzących w skład identyfikatora zbiorczego
* [getListByKsefNumber](#getlistbyksefnumber) - Pobranie listy identyfikatorów zbiorczych po numerze KSeF

## generate

Generuje identyfikator zbiorczy dla przekazanej listy numerów KSeF faktur
wystawionych przez tego samego sprzedawcę.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

**Wymagane jedno z uprawnień**: `InvoiceRead`, `InvoiceWrite`, `CollectiveIdentifierManage`.

### Example Usage

<!-- UsageSnippet language="php" operationID="generateCollectiveIdentifier" method="post" path="/collective-identifiers" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;
use Intermedia\Ksef\Apiv2\Models\Components;
use Intermedia\Ksef\Apiv2\Models\Operations;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();

$request = new Operations\GenerateCollectiveIdentifierRequest(
    invoices: [
        new Components\CollectiveIdentifierInvoice(
            ksefNumber: '1111111111-20260612-6310EC800000-DA',
            payment: new Components\CollectiveIdentifierInvoicePayment(
                amount: 100,
                currency: Components\CurrencyCode::Pln,
            ),
            description: 'Opis faktury 1',
        ),
        new Components\CollectiveIdentifierInvoice(
            ksefNumber: '1111111111-20260612-62EAFD400000-B3',
            payment: new Components\CollectiveIdentifierInvoicePayment(
                amount: 45,
                currency: Components\CurrencyCode::Pln,
            ),
            description: 'Opis faktury 2',
        ),
    ],
);

$response = $sdk->collectiveIdentifiers->generate(
    request: $request
);

if ($response->generateCollectiveIdentifierResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                        | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                       | [Operations\GenerateCollectiveIdentifierRequest](../../Models/Operations/GenerateCollectiveIdentifierRequest.md) | :heavy_check_mark:                                                                                               | The request object to use for the request.                                                                       |

### Response

**[?Operations\GenerateCollectiveIdentifierResponse](../../Models/Operations/GenerateCollectiveIdentifierResponse.md)**

### Errors

| Error Type                                    | Status Code                                   | Content Type                                  |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| Errors\ExceptionResponse                      | 400                                           | application/json                              |
| Errors\BadRequestProblemDetailsException      | 400                                           | application/problem+json                      |
| Errors\UnauthorizedProblemDetailsException    | 401                                           | application/problem+json                      |
| Errors\ForbiddenProblemDetailsException       | 403                                           | application/problem+json                      |
| Errors\TooManyRequestsResponseException       | 429                                           | application/json                              |
| Errors\TooManyRequestsProblemDetailsException | 429                                           | application/problem+json                      |
| Errors\APIException                           | 4XX, 5XX                                      | \*/\*                                         |

## getList

Zwraca listę identyfikatorów zbiorczych wygenerowanych w kontekście.
Dla kontekstu typu NIP zwracane są również identyfikatory zbiorcze, dla których podmiot występuje w roli Podmiotu 1 na fakturze.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

**Sortowanie:**

- dateCreated (Desc)
- collectiveIdentifierNumber (Desc)



**Wymagane jedno z uprawnień**: `InvoiceRead`, `InvoiceWrite`, `CollectiveIdentifierManage`.

### Example Usage

<!-- UsageSnippet language="php" operationID="getCollectiveIdentifiersList" method="post" path="/collective-identifiers/query" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;
use Intermedia\Ksef\Apiv2\Models\Operations;
use Intermedia\Ksef\Apiv2\Utils;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();

$requestBody = new Operations\GetCollectiveIdentifiersListRequestBody(
    collectiveIdentifierNumber: '1111111111-IZ202607-65ED02180000-E7',
    dateCreatedFrom: Utils\Utils::parseDateTime('2026-07-10T12:00:00+02:00'),
    dateCreatedTo: Utils\Utils::parseDateTime('2026-08-10T12:00:00+02:00'),
    invoiceCountFrom: 10,
    invoiceCountTo: 100,
);

$response = $sdk->collectiveIdentifiers->getList(
    pageSize: 10,
    requestBody: $requestBody

);

if ($response->collectiveIdentifiersQueryResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                                 | Type                                                                                                                      | Required                                                                                                                  | Description                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `xContinuationToken`                                                                                                      | *?string*                                                                                                                 | :heavy_minus_sign:                                                                                                        | Token służący do pobrania kolejnej strony wyników.                                                                        |
| `pageSize`                                                                                                                | *?int*                                                                                                                    | :heavy_minus_sign:                                                                                                        | N/A                                                                                                                       |
| `requestBody`                                                                                                             | [?Operations\GetCollectiveIdentifiersListRequestBody](../../Models/Operations/GetCollectiveIdentifiersListRequestBody.md) | :heavy_minus_sign:                                                                                                        | N/A                                                                                                                       |

### Response

**[?Operations\GetCollectiveIdentifiersListResponse](../../Models/Operations/GetCollectiveIdentifiersListResponse.md)**

### Errors

| Error Type                                    | Status Code                                   | Content Type                                  |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| Errors\ExceptionResponse                      | 400                                           | application/json                              |
| Errors\BadRequestProblemDetailsException      | 400                                           | application/problem+json                      |
| Errors\UnauthorizedProblemDetailsException    | 401                                           | application/problem+json                      |
| Errors\ForbiddenProblemDetailsException       | 403                                           | application/problem+json                      |
| Errors\TooManyRequestsResponseException       | 429                                           | application/json                              |
| Errors\TooManyRequestsProblemDetailsException | 429                                           | application/problem+json                      |
| Errors\APIException                           | 4XX, 5XX                                      | \*/\*                                         |

## getInvoices

Zwraca listę numerów KSeF faktur wchodzących w skład identyfikatora zbiorczego.
            
Informacje o opisie, kwocie i walucie płatności są zwracane wyłącznie podmiotowi, który utworzył identyfikator zbiorczy, lub podmiotowi występującemu w roli na danej fakturze.

Jeżeli opis, kwota i waluta płatności zostały określone podczas tworzenia identyfikatora zbiorczego, a podmiot nie ma dostępu do tych informacji, pola dotyczące opisu, kwoty i waluty płatności nie są zwracane, a pole <b>detailsHidden</b> przyjmuje wartość <b>true</b>.

Jeżeli opis, kwota i waluta płatności nie zostały określone podczas tworzenia identyfikatora zbiorczego, ich wartości pozostają puste, a pole <b>detailsHidden</b> przyjmuje wartość <b>false</b>.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

**Sortowanie:**

- ksefNumber (Desc)



**Wymagane jedno z uprawnień**: `InvoiceRead`, `InvoiceWrite`, `CollectiveIdentifierManage`.

### Example Usage

<!-- UsageSnippet language="php" operationID="getCollectiveIdentifierInvoices" method="post" path="/collective-identifiers/invoices" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->collectiveIdentifiers->getInvoices(
    pageSize: 10,
    requestBody: $requestBody

);

if ($response->collectiveIdentifierInvoicesQueryResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                                       | Type                                                                                                                            | Required                                                                                                                        | Description                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `xContinuationToken`                                                                                                            | *?string*                                                                                                                       | :heavy_minus_sign:                                                                                                              | Token służący do pobrania kolejnej strony wyników.                                                                              |
| `pageSize`                                                                                                                      | *?int*                                                                                                                          | :heavy_minus_sign:                                                                                                              | N/A                                                                                                                             |
| `requestBody`                                                                                                                   | [?Operations\GetCollectiveIdentifierInvoicesRequestBody](../../Models/Operations/GetCollectiveIdentifierInvoicesRequestBody.md) | :heavy_minus_sign:                                                                                                              | N/A                                                                                                                             |

### Response

**[?Operations\GetCollectiveIdentifierInvoicesResponse](../../Models/Operations/GetCollectiveIdentifierInvoicesResponse.md)**

### Errors

| Error Type                                    | Status Code                                   | Content Type                                  |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| Errors\ExceptionResponse                      | 400                                           | application/json                              |
| Errors\BadRequestProblemDetailsException      | 400                                           | application/problem+json                      |
| Errors\UnauthorizedProblemDetailsException    | 401                                           | application/problem+json                      |
| Errors\ForbiddenProblemDetailsException       | 403                                           | application/problem+json                      |
| Errors\TooManyRequestsResponseException       | 429                                           | application/json                              |
| Errors\TooManyRequestsProblemDetailsException | 429                                           | application/problem+json                      |
| Errors\APIException                           | 4XX, 5XX                                      | \*/\*                                         |

## getListByKsefNumber

Zwraca listę identyfikatorów zbiorczych związanych z podanym numerem KSeF.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

**Sortowanie:**

- dateCreated (Desc)
- collectiveIdentifierNumber (Desc)



**Wymagane jedno z uprawnień**: `InvoiceRead`, `InvoiceWrite`, `CollectiveIdentifierManage`.

### Example Usage

<!-- UsageSnippet language="php" operationID="getCollectiveIdentifiersByKsefNumber" method="get" path="/collective-identifiers/ksef/{ksefNumber}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->collectiveIdentifiers->getListByKsefNumber(
    ksefNumber: '<value>',
    pageSize: 10

);

if ($response->collectiveIdentifiersByKsefNumberQueryResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                          | Type                                               | Required                                           | Description                                        |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `ksefNumber`                                       | *string*                                           | :heavy_check_mark:                                 | N/A                                                |
| `xContinuationToken`                               | *?string*                                          | :heavy_minus_sign:                                 | Token służący do pobrania kolejnej strony wyników. |
| `pageSize`                                         | *?int*                                             | :heavy_minus_sign:                                 | N/A                                                |

### Response

**[?Operations\GetCollectiveIdentifiersByKsefNumberResponse](../../Models/Operations/GetCollectiveIdentifiersByKsefNumberResponse.md)**

### Errors

| Error Type                                    | Status Code                                   | Content Type                                  |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| Errors\ExceptionResponse                      | 400                                           | application/json                              |
| Errors\BadRequestProblemDetailsException      | 400                                           | application/problem+json                      |
| Errors\UnauthorizedProblemDetailsException    | 401                                           | application/problem+json                      |
| Errors\ForbiddenProblemDetailsException       | 403                                           | application/problem+json                      |
| Errors\TooManyRequestsResponseException       | 429                                           | application/json                              |
| Errors\TooManyRequestsProblemDetailsException | 429                                           | application/problem+json                      |
| Errors\APIException                           | 4XX, 5XX                                      | \*/\*                                         |