# InternalIds

## Overview

### Available Operations

* [create](#create) - Tworzenie identyfikatora wewnętrznego
* [update](#update) - Aktualizacja identyfikatora wewnętrznego
* [getList](#getlist) - Pobranie listy identyfikatorów wewnętrznych

## create

**Dostępność:** operacja będzie dostępna od 01.01.2027.

Metoda pozwala na utworzenie identyfikatora wewnętrznego dla kontekstu NIP.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

**Wymagane jedno z uprawnień**: `Owner`, `SubunitManage`.

### Example Usage

<!-- UsageSnippet language="php" operationID="createInternalId" method="post" path="/internal-ids" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->internalIds->create(
    request: $request
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `$request`                                                                               | [Operations\CreateInternalIdRequest](../../Models/Operations/CreateInternalIdRequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |

### Response

**[?Operations\CreateInternalIdResponse](../../Models/Operations/CreateInternalIdResponse.md)**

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

## update

**Dostępność:** operacja będzie dostępna od 01.01.2027.

Metoda pozwala na zaktualizowanie nazwy jednostki identyfikatora wewnętrznego

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

**Wymagane jedno z uprawnień**: `Owner`, `SubunitManage`.

### Example Usage

<!-- UsageSnippet language="php" operationID="updateInternalId" method="post" path="/internal-ids/{internalId}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->internalIds->update(
    internalId: '<id>',
    requestBody: $requestBody

);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `internalId`                                                                                      | *string*                                                                                          | :heavy_check_mark:                                                                                | N/A                                                                                               |
| `requestBody`                                                                                     | [?Operations\UpdateInternalIdRequestBody](../../Models/Operations/UpdateInternalIdRequestBody.md) | :heavy_minus_sign:                                                                                | N/A                                                                                               |

### Response

**[?Operations\UpdateInternalIdResponse](../../Models/Operations/UpdateInternalIdResponse.md)**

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

**Dostępność:** operacja będzie dostępna od 01.01.2027.

 Metoda pozwala na odczytanie listy identyfikatorów wewnętrznych zdefiniowanych dla kontekstu NIP.

 Odpowiedź może być filtrowana na podstawie następujących parametrów:
 - **id** – wartość identyfikatora
 - **name** – nazwa jednostki wewnętrznej

#### Stronicowanie wyników
Zapytanie zwraca **jedną stronę wyników** o rozmiarze określonym w parametrze pageSize.
- Jeżeli dostępna jest kolejna strona wyników, w odpowiedzi pojawi się **`continuationToken`**.
- Aby pobrać kolejną stronę, należy ponownie wywołać zapytanie, przekazując otrzymany **`continuationToken`** w nagłówku **`x-continuation-token`**.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

**Sortowanie:**

- id (Asc)



**Wymagane jedno z uprawnień**: `Owner`, `SubunitManage`.

### Example Usage

<!-- UsageSnippet language="php" operationID="getInternalIdsList" method="post" path="/internal-ids/query" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->internalIds->getList(
    pageSize: 10,
    queryInternalIdsRequest: $queryInternalIdsRequest

);

if ($response->queryInternalIdsResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `xContinuationToken`                                                                      | *?string*                                                                                 | :heavy_minus_sign:                                                                        | Token służący do pobrania kolejnej strony wyników.                                        |
| `pageSize`                                                                                | *?int*                                                                                    | :heavy_minus_sign:                                                                        | Rozmiar strony wyników.                                                                   |
| `queryInternalIdsRequest`                                                                 | [?Components\QueryInternalIdsRequest](../../Models/Components/QueryInternalIdsRequest.md) | :heavy_minus_sign:                                                                        | N/A                                                                                       |

### Response

**[?Operations\GetInternalIdsListResponse](../../Models/Operations/GetInternalIdsListResponse.md)**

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