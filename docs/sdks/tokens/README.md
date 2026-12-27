# Tokens

## Overview

### Available Operations

* [~~generate~~](#generate) - Wygenerowanie nowego tokena :warning: **Deprecated**
* [~~getList~~](#getlist) - Pobranie listy wygenerowanych tokenów :warning: **Deprecated**
* [generateRev2](#generaterev2) - Wygenerowanie nowego tokena o określonym okresie ważności (rev2)
* [getListRev2](#getlistrev2) - Pobranie listy wygenerowanych tokenów (rev2)
* [getLimits](#getlimits) - Pobranie danych o limicie tokenów
* [~~getStatus~~](#getstatus) - Pobranie statusu tokena :warning: **Deprecated**
* [revoke](#revoke) - Unieważnienie tokena
* [getStatusRev2](#getstatusrev2) - Pobranie statusu tokena (rev2)
* [approve](#approve) - Zatwierdzenie tokena

## ~~generate~~

**Wycofanie:** operacja jest przestarzała i zostanie wycofana 30.09.2027. Zastępuje ją nowa rewizja: [`POST /tokens/rev2`](/docs/v2/index.html#tag/Tokeny-KSeF/paths/~1tokens~1rev2/post).

Zwraca token, który może być użyty do uwierzytelniania się w KSeF.

Token może być generowany tylko w kontekście NIP lub identyfikatora wewnętrznego. Jest zwracany tylko raz. Zaczyna być aktywny w momencie gdy jego status zmieni się na `Active`.
            
Token wygenerowany od 01.01.2027 jest ważny do końca 90. dnia od dnia wygenerowania, o ile nie zostanie wcześniej unieważniony.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

> :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.

### Example Usage

<!-- UsageSnippet language="php" operationID="generateToken" method="post" path="/tokens" -->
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

$request = new Operations\GenerateTokenRequest(
    permissions: [
        Components\TokenPermissionType::InvoiceRead,
        Components\TokenPermissionType::InvoiceWrite,
    ],
    description: 'Wystawianie i przeglądanie faktur.',
);

$response = $sdk->tokens->generate(
    request: $request
);

if ($response->generateTokenResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `$request`                                                                         | [Operations\GenerateTokenRequest](../../Models/Operations/GenerateTokenRequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |

### Response

**[?Operations\GenerateTokenResponse](../../Models/Operations/GenerateTokenResponse.md)**

### Errors

| Error Type                                    | Status Code                                   | Content Type                                  |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| Errors\ExceptionResponse                      | 400                                           | application/json                              |
| Errors\BadRequestProblemDetailsException      | 400                                           | application/problem+json                      |
| Errors\UnauthorizedProblemDetailsException    | 401                                           | application/problem+json                      |
| Errors\ForbiddenProblemDetailsException       | 403                                           | application/problem+json                      |
| Errors\GoneProblemDetailsException            | 410                                           | application/problem+json                      |
| Errors\TooManyRequestsResponseException       | 429                                           | application/json                              |
| Errors\TooManyRequestsProblemDetailsException | 429                                           | application/problem+json                      |
| Errors\APIException                           | 4XX, 5XX                                      | \*/\*                                         |

## ~~getList~~

**Wycofanie:** operacja jest przestarzała i zostanie wycofana 30.09.2027. Zastępuje ją nowa rewizja: [`GET /tokens/rev2`](/docs/v2/index.html#tag/Tokeny-KSeF/paths/~1tokens~1rev2/get).

Zwraca listę metadanych tokenów. Zakres wyników zależy od sposobu uwierzytelnienia oraz uprawnień podmiotu wywołującego.

Jeżeli podmiot posiada uprawnienie **CredentialsManage** lub **CredentialsRead**, 
usługa zwraca wszystkie tokeny wygenerowane w danym kontekście niezależnie od metody uwierzytelnienia. 

Jeżeli podmiot nie posiada żadnego z powyższych uprawnień, zakres wyników jest ograniczony: 
- Dla podmiotu uwierzytelnionego tokenem zwracany jest wyłącznie token użyty do uwierzytelnienia.
- Dla pozostałych metod uwierzytelnienia zwracane są tokeny,  
których autorem jest wywołujący podmiot – z uwzględnieniem powiązania NIP–PESEL.
            
Statusy tokenów wprowadzone w `rev2` są mapowane na dotychczasowe:
- `NotYetActive` → `Active`,
- `AwaitingApproval` → `Active`,
- `ApprovalExpired` → `Revoked`,
- `Expired` → `Revoked`.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

**Sortowanie:**

- dateCreated (Desc)



> :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.

### Example Usage

<!-- UsageSnippet language="php" operationID="getTokenList" method="get" path="/tokens" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;
use Intermedia\Ksef\Apiv2\Models\Operations;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();

$request = new Operations\GetTokenListRequest();

$response = $sdk->tokens->getList(
    request: $request
);

if ($response->queryTokensResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                        | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `$request`                                                                       | [Operations\GetTokenListRequest](../../Models/Operations/GetTokenListRequest.md) | :heavy_check_mark:                                                               | The request object to use for the request.                                       |

### Response

**[?Operations\GetTokenListResponse](../../Models/Operations/GetTokenListResponse.md)**

### Errors

| Error Type                                    | Status Code                                   | Content Type                                  |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| Errors\ExceptionResponse                      | 400                                           | application/json                              |
| Errors\BadRequestProblemDetailsException      | 400                                           | application/problem+json                      |
| Errors\UnauthorizedProblemDetailsException    | 401                                           | application/problem+json                      |
| Errors\ForbiddenProblemDetailsException       | 403                                           | application/problem+json                      |
| Errors\GoneProblemDetailsException            | 410                                           | application/problem+json                      |
| Errors\TooManyRequestsResponseException       | 429                                           | application/json                              |
| Errors\TooManyRequestsProblemDetailsException | 429                                           | application/problem+json                      |
| Errors\APIException                           | 4XX, 5XX                                      | \*/\*                                         |

## generateRev2

**Dostępność:** operacja będzie dostępna od 01.01.2027.

Zwraca token, który może być użyty do uwierzytelniania w KSeF. Token jest zwracany tylko raz i może być generowany wyłącznie w kontekście NIP lub identyfikatora wewnętrznego. Do uwierzytelniania można go użyć dopiero po uzyskaniu statusu `Active`.
            
Okres ważności tokena określają właściwości `validFrom` i `validTo`:
* `validFrom` może przypadać najpóźniej na koniec 60. dnia od dnia zainicjowania generowania tokena. Jeśli nie zostanie podana, przyjmuje wartość odpowiadającą momentowi inicjacji.
* `validTo` może przypadać najpóźniej na koniec 365. dnia od dnia `validFrom`. Jeśli nie zostanie podana, token jest ważny do końca 90. dnia od dnia `validFrom`.
            
Jeśli okres ważności jeszcze się nie rozpoczął, token, który został zatwierdzony lub nie wymaga zatwierdzenia, ma status `NotYetActive`. Każdy token ma niezależny okres ważności. Wygaśnięcie lub unieważnienie tokena użytego do uwierzytelnienia sesji nie wpływa na ważność nowego tokena.
            
Pierwszy token można wygenerować wyłącznie po uwierzytelnieniu za pomocą Węzła Krajowego lub podpisu w formacie XAdES akceptowanego w procesie uwierzytelniania w KSeF. Kolejne tokeny można generować również w sesji uwierzytelnionej tokenem KSeF.
            
Token wygenerowany po uwierzytelnieniu za pomocą Węzła Krajowego lub podpisu XAdES nie wymaga zatwierdzenia. Token wygenerowany w sesji uwierzytelnionej tokenem KSeF otrzymuje status `AwaitingApproval` i przed użyciem musi zostać zatwierdzony osobnym endpointem, po uwierzytelnieniu za pomocą Węzła Krajowego lub podpisu XAdES. Na zatwierdzenie przewidziano 24 godziny od nadania statusu `AwaitingApproval`. Po tym czasie token przechodzi w status `ApprovalExpired` i nie może już zostać zatwierdzony.
            
Maksymalna liczba tokenów w kontekście to 100. Do limitu wliczają się tokeny w statusach `Active`, `NotYetActive`, `Pending` i `AwaitingApproval`, niezależnie od autora i rewizji endpointu, za pomocą której zostały wygenerowane. Próba wygenerowania tokena ponad limit kończy się błędem.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

### Example Usage

<!-- UsageSnippet language="php" operationID="generateTokenRev2" method="post" path="/tokens/rev2" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;
use Intermedia\Ksef\Apiv2\Models\Components;
use Intermedia\Ksef\Apiv2\Models\Operations;
use Intermedia\Ksef\Apiv2\Utils;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();

$request = new Operations\GenerateTokenRev2Request(
    permissions: [
        Components\TokenPermissionType::InvoiceRead,
        Components\TokenPermissionType::InvoiceWrite,
    ],
    description: 'Wystawianie i przeglądanie faktur.',
    validFrom: Utils\Utils::parseDateTime('2026-11-14T09:48:26.8700925Z'),
    validTo: Utils\Utils::parseDateTime('2026-11-20T09:48:26.8700925Z'),
);

$response = $sdk->tokens->generateRev2(
    request: $request
);

if ($response->generateTokenResponseRev2 !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `$request`                                                                                 | [Operations\GenerateTokenRev2Request](../../Models/Operations/GenerateTokenRev2Request.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |

### Response

**[?Operations\GenerateTokenRev2Response](../../Models/Operations/GenerateTokenRev2Response.md)**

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

## getListRev2

**Dostępność:** operacja będzie dostępna od 01.01.2027.

Zwraca listę metadanych tokenów. Zakres wyników zależy od sposobu uwierzytelnienia oraz uprawnień podmiotu wywołującego.

Jeżeli podmiot posiada uprawnienie **CredentialsManage** lub **CredentialsRead**, 
usługa zwraca wszystkie tokeny wygenerowane w danym kontekście niezależnie od metody uwierzytelnienia. 

Jeżeli podmiot nie posiada żadnego z powyższych uprawnień, zakres wyników jest ograniczony: 
- Dla podmiotu uwierzytelnionego tokenem zwracany jest wyłącznie token użyty do uwierzytelnienia.
- Dla pozostałych metod uwierzytelnienia zwracane są tokeny,  
których autorem jest wywołujący podmiot – z uwzględnieniem powiązania NIP–PESEL.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

**Sortowanie:**

- dateCreated (Desc)



### Example Usage

<!-- UsageSnippet language="php" operationID="getTokenListRev2" method="get" path="/tokens/rev2" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;
use Intermedia\Ksef\Apiv2\Models\Operations;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();

$request = new Operations\GetTokenListRev2Request();

$response = $sdk->tokens->getListRev2(
    request: $request
);

if ($response->queryTokensResponseRev2 !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `$request`                                                                               | [Operations\GetTokenListRev2Request](../../Models/Operations/GetTokenListRev2Request.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |

### Response

**[?Operations\GetTokenListRev2Response](../../Models/Operations/GetTokenListRev2Response.md)**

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

## getLimits

**Dostępność:** operacja będzie dostępna od 01.01.2027.

Zwraca informacje o limicie tokenów w bieżącym kontekście oraz liczbę tokenów, które można jeszcze wygenerować.
            
Do limitu wliczają się tokeny w statusach `Active`, `NotYetActive`, `Pending` i `AwaitingApproval`.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

**Wymagane jedno z uprawnień**: `CredentialsManage`, `CredentialsRead`.

### Example Usage

<!-- UsageSnippet language="php" operationID="getTokenLimits" method="get" path="/tokens/limits" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->tokens->getLimits(

);

if ($response->tokenLimitsResponse !== null) {
    // handle response
}
```

### Response

**[?Operations\GetTokenLimitsResponse](../../Models/Operations/GetTokenLimitsResponse.md)**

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

## ~~getStatus~~

**Wycofanie:** operacja jest przestarzała i zostanie wycofana 30.09.2027. Zastępuje ją nowa rewizja: [`GET /tokens/rev2/{referenceNumber}`](/docs/v2/index.html#tag/Tokeny-KSeF/paths/~1tokens~1rev2~1%7BreferenceNumber%7D/get).

Statusy tokenów wprowadzone w `rev2` są mapowane na dotychczasowe:
- `NotYetActive` → `Active`,
- `AwaitingApproval` → `Active`,
- `ApprovalExpired` → `Revoked`,
- `Expired` → `Revoked`.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

> :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.

### Example Usage

<!-- UsageSnippet language="php" operationID="getTokenStatus" method="get" path="/tokens/{referenceNumber}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->tokens->getStatus(
    referenceNumber: '<value>'
);

if ($response->tokenStatusResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                       | Type                            | Required                        | Description                     |
| ------------------------------- | ------------------------------- | ------------------------------- | ------------------------------- |
| `referenceNumber`               | *string*                        | :heavy_check_mark:              | Numer referencyjny tokena KSeF. |

### Response

**[?Operations\GetTokenStatusResponse](../../Models/Operations/GetTokenStatusResponse.md)**

### Errors

| Error Type                                    | Status Code                                   | Content Type                                  |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| Errors\ExceptionResponse                      | 400                                           | application/json                              |
| Errors\BadRequestProblemDetailsException      | 400                                           | application/problem+json                      |
| Errors\UnauthorizedProblemDetailsException    | 401                                           | application/problem+json                      |
| Errors\ForbiddenProblemDetailsException       | 403                                           | application/problem+json                      |
| Errors\GoneProblemDetailsException            | 410                                           | application/problem+json                      |
| Errors\TooManyRequestsResponseException       | 429                                           | application/json                              |
| Errors\TooManyRequestsProblemDetailsException | 429                                           | application/problem+json                      |
| Errors\APIException                           | 4XX, 5XX                                      | \*/\*                                         |

## revoke

Unieważnia token o podanym numerze referencyjnym. Zakres tokenów dostępnych do unieważnienia zależy od sposobu uwierzytelnienia oraz uprawnień podmiotu wywołującego.

Jeżeli podmiot posiada uprawnienie **CredentialsManage**, 
może unieważnić dowolny aktywny token w danym kontekście niezależnie od metody uwierzytelnienia.

Jeżeli podmiot nie posiada powyższego uprawnienia, zakres unieważnienia jest ograniczony: 
- Dla podmiotu uwierzytelnionego tokenem możliwe jest unieważnienie wyłącznie tokena użytego do uwierzytelnienia. 
- Dla pozostałych metod uwierzytelnienia podmiot może unieważnić tokeny,  
których jest autorem – z uwzględnieniem powiązania NIP–PESEL.
            
Unieważniony token nie pozwoli już na uwierzytelnienie się za jego pomocą. Unieważnienie nie może zostać cofnięte.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

### Example Usage

<!-- UsageSnippet language="php" operationID="revokeToken" method="delete" path="/tokens/{referenceNumber}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->tokens->revoke(
    referenceNumber: '<value>'
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                       | Type                            | Required                        | Description                     |
| ------------------------------- | ------------------------------- | ------------------------------- | ------------------------------- |
| `referenceNumber`               | *string*                        | :heavy_check_mark:              | Numer referencyjny tokena KSeF. |

### Response

**[?Operations\RevokeTokenResponse](../../Models/Operations/RevokeTokenResponse.md)**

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

## getStatusRev2

**Dostępność:** operacja będzie dostępna od 01.01.2027.



**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

### Example Usage

<!-- UsageSnippet language="php" operationID="getTokenStatusRev2" method="get" path="/tokens/rev2/{referenceNumber}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->tokens->getStatusRev2(
    referenceNumber: '<value>'
);

if ($response->tokenStatusResponseRev2 !== null) {
    // handle response
}
```

### Parameters

| Parameter                       | Type                            | Required                        | Description                     |
| ------------------------------- | ------------------------------- | ------------------------------- | ------------------------------- |
| `referenceNumber`               | *string*                        | :heavy_check_mark:              | Numer referencyjny tokena KSeF. |

### Response

**[?Operations\GetTokenStatusRev2Response](../../Models/Operations/GetTokenStatusRev2Response.md)**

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

## approve

**Dostępność:** operacja będzie dostępna od 01.01.2027.

Zatwierdza token w statusie `AwaitingApproval` wskazany numerem referencyjnym. Zatwierdzenia wymaga wyłącznie token, którego generowanie zainicjowano w `rev2` po uwierzytelnieniu tokenem KSeF. Do czasu zatwierdzenia token nie może być użyty do uwierzytelnienia. Tokeny wygenerowane po uwierzytelnieniu inną metodą lub przez dotychczasowe endpointy nie wymagają zatwierdzenia.
            
Na zatwierdzenie tokena przewidziano 24 godziny od momentu nadania statusu `AwaitingApproval`. Po upływie tego czasu token automatycznie przechodzi w status `ApprovalExpired` i nie może już zostać zatwierdzony ani użyty do uwierzytelnienia. Uzyskanie nowego tokena wymaga ponownego zainicjowania generowania.
            
Token może zatwierdzić:
* podmiot posiadający uprawnienia właścicielskie (`Owner`),
* podmiot z uprawnieniem `CredentialsManage`,
* właściciel tokena, jeśli posiada wszystkie uprawnienia przewidziane dla tego tokena.
            
Właścicielem i autorem tokena jest podmiot, który zainicjował jego generowanie, wskazany w `authorIdentifier`. Zatwierdzenie tokena przez inny podmiot nie zmienia jego autora. Przy zatwierdzaniu jako właściciel tożsamość zatwierdzającego musi być zgodna z typem i wartością `authorIdentifier`.
            
Zatwierdzenie tokena innego podmiotu wymaga uprawnień właścicielskich (`Owner`) lub uprawnienia `CredentialsManage` w danym kontekście.
            
Zatwierdzenie wymaga uwierzytelnienia za pomocą Węzła Krajowego lub podpisu w formacie XAdES akceptowanego w procesie uwierzytelniania w KSeF.
            
Po zatwierdzeniu token przechodzi ze statusu `AwaitingApproval` do `Active` albo `NotYetActive`, zależnie od tego, czy rozpoczął się jego okres ważności.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

### Example Usage

<!-- UsageSnippet language="php" operationID="approveToken" method="post" path="/tokens/{referenceNumber}/approve" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->tokens->approve(
    referenceNumber: '<value>'
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                       | Type                            | Required                        | Description                     |
| ------------------------------- | ------------------------------- | ------------------------------- | ------------------------------- |
| `referenceNumber`               | *string*                        | :heavy_check_mark:              | Numer referencyjny tokena KSeF. |

### Response

**[?Operations\ApproveTokenResponse](../../Models/Operations/ApproveTokenResponse.md)**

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