# Auth

## Overview

### Available Operations

* [~~getCurrentSessions~~](#getcurrentsessions) - Pobranie listy aktywnych sesji :warning: **Deprecated**
* [getCurrentSessionsRev2](#getcurrentsessionsrev2) - Pobranie listy aktywnych sesji (rev2)
* [revokeCurrentSession](#revokecurrentsession) - Unieważnienie aktualnej sesji uwierzytelnienia
* [revokeSession](#revokesession) - Unieważnienie sesji uwierzytelnienia
* [challenge](#challenge) - Inicjalizacja uwierzytelnienia
* [withXades](#withxades) - Uwierzytelnienie z wykorzystaniem podpisu XAdES
* [withKsefToken](#withkseftoken) - Uwierzytelnienie z wykorzystaniem tokena KSeF
* [~~getStatus~~](#getstatus) - Pobranie statusu uwierzytelniania :warning: **Deprecated**
* [getStatusRev2](#getstatusrev2) - Pobranie statusu uwierzytelniania (rev2)
* [redeemToken](#redeemtoken) - Pobranie tokenów dostępowych
* [refreshToken](#refreshtoken) - Odświeżenie tokena dostępowego

## ~~getCurrentSessions~~

**Wycofanie:** operacja jest przestarzała i zostanie wycofana 15.06.2027. Zastępuje ją nowa rewizja: [`GET /auth/sessions/rev2`](/docs/v2/index.html#tag/Aktywne-sesje/paths/~1auth~1sessions~1rev2/get).

Zwraca listę aktywnych sesji uwierzytelnienia.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

**Sortowanie:**

- startDate (Desc)



> :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.

### Example Usage

<!-- UsageSnippet language="php" operationID="getCurrentSessions" method="get" path="/auth/sessions" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getCurrentSessions(
    pageSize: 10
);

if ($response->authenticationListResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                          | Type                                               | Required                                           | Description                                        |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `xContinuationToken`                               | *?string*                                          | :heavy_minus_sign:                                 | Token służący do pobrania kolejnej strony wyników. |
| `pageSize`                                         | *?int*                                             | :heavy_minus_sign:                                 | Rozmiar strony wyników.                            |

### Response

**[?Operations\GetCurrentSessionsResponse](../../Models/Operations/GetCurrentSessionsResponse.md)**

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

## getCurrentSessionsRev2

Zwraca listę aktywnych sesji uwierzytelnienia.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

**Sortowanie:**

- startDate (Desc)




### Example Usage

<!-- UsageSnippet language="php" operationID="getCurrentSessionsRev2" method="get" path="/auth/sessions/rev2" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getCurrentSessionsRev2(
    pageSize: 10
);

if ($response->authenticationListResponseRev2 !== null) {
    // handle response
}
```

### Parameters

| Parameter                                          | Type                                               | Required                                           | Description                                        |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `xContinuationToken`                               | *?string*                                          | :heavy_minus_sign:                                 | Token służący do pobrania kolejnej strony wyników. |
| `pageSize`                                         | *?int*                                             | :heavy_minus_sign:                                 | Rozmiar strony wyników.                            |

### Response

**[?Operations\GetCurrentSessionsRev2Response](../../Models/Operations/GetCurrentSessionsRev2Response.md)**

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

## revokeCurrentSession

Unieważnia sesję powiązaną z tokenem użytym do wywołania tej operacji.

Unieważnienie sesji sprawia, że powiązany z nią refresh token przestaje działać i nie można już za jego pomocą uzyskać kolejnych access tokenów.
**Aktywne access tokeny działają do czasu minięcia ich termin ważności.**

Sposób uwierzytelnienia: `RefreshToken` lub `AccessToken`.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

### Example Usage

<!-- UsageSnippet language="php" operationID="revokeCurrentSession" method="delete" path="/auth/sessions/current" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->revokeCurrentSession(

);

if ($response->statusCode === 200) {
    // handle response
}
```

### Response

**[?Operations\RevokeCurrentSessionResponse](../../Models/Operations/RevokeCurrentSessionResponse.md)**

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

## revokeSession

Unieważnia sesję o podanym numerze referencyjnym.

Unieważnienie sesji sprawia, że powiązany z nią refresh token przestaje działać i nie można już za jego pomocą uzyskać kolejnych access tokenów.
**Aktywne access tokeny działają do czasu minięcia ich termin ważności.**

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

### Example Usage

<!-- UsageSnippet language="php" operationID="revokeSession" method="delete" path="/auth/sessions/{referenceNumber}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->revokeSession(
    referenceNumber: '<value>'
);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                  | Type                                       | Required                                   | Description                                |
| ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ |
| `referenceNumber`                          | *string*                                   | :heavy_check_mark:                         | Numer referencyjny sesji uwierzytelnienia. |

### Response

**[?Operations\RevokeSessionResponse](../../Models/Operations/RevokeSessionResponse.md)**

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

## challenge

Generuje unikalny challenge wymagany w kolejnym kroku operacji uwierzytelnienia.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

### Example Usage

<!-- UsageSnippet language="php" operationID="challenge" method="post" path="/auth/challenge" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->challenge(

);

if ($response->authenticationChallengeResponse !== null) {
    // handle response
}
```

### Response

**[?Operations\ChallengeResponse](../../Models/Operations/ChallengeResponse.md)**

### Errors

| Error Type                                    | Status Code                                   | Content Type                                  |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| Errors\ExceptionResponse                      | 400                                           | application/json                              |
| Errors\BadRequestProblemDetailsException      | 400                                           | application/problem+json                      |
| Errors\TooManyRequestsResponseException       | 429                                           | application/json                              |
| Errors\TooManyRequestsProblemDetailsException | 429                                           | application/problem+json                      |
| Errors\APIException                           | 4XX, 5XX                                      | \*/\*                                         |

## withXades

Rozpoczyna operację uwierzytelniania za pomocą dokumentu XML podpisanego podpisem elektronicznym XAdES.

> Więcej informacji:
> - [Przygotowanie dokumentu XML](https://github.com/CIRFMF/ksef-api/blob/main/uwierzytelnianie.md#1-przygotowanie-dokumentu-xml-authtokenrequest)
> - [Podpis dokumentu XML](https://github.com/CIRFMF/ksef-api/blob/main/uwierzytelnianie.md#2-podpisanie-dokumentu-xades)
> - Obsługiwane schematy:
>   - [auth v2.0](https://github.com/CIRFMF/ksef-api/blob/main/auth/schemy/schemat_auth_v2-0.xsd)
>   - [auth v2.1](https://github.com/CIRFMF/ksef-api/blob/main/auth/schemy/schemat_auth_v2-1.xsd)

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

### Example Usage

<!-- UsageSnippet language="php" operationID="authWithXades" method="post" path="/auth/xades-signature" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->withXades(
    requestBody: '<?xml version="1.0" encoding="utf-8"?>\n<AuthTokenRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="http://ksef.mf.gov.pl/auth/token/2.0">\n    <Challenge>20250625-CR-20F5EE4000-DA48AE4124-46</Challenge>\n    <ContextIdentifier>\n        <Nip>5265877635</Nip>\n    </ContextIdentifier>\n    <SubjectIdentifierType>certificateSubject</SubjectIdentifierType>\n    <ds:Signature xmlns:ds="http://www.w3.org/2000/09/xmldsig#" Id="Signature-9707709">\n        <!-- Tu powinien być podpis XAdES -->\n    </ds:Signature>\n</AuthTokenRequest>'
);

if ($response->authenticationInitResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                                                                                                          | Type                                                                                                                                                                                               | Required                                                                                                                                                                                           | Description                                                                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `requestBody`                                                                                                                                                                                      | *string*                                                                                                                                                                                           | :heavy_check_mark:                                                                                                                                                                                 | N/A                                                                                                                                                                                                |
| `verifyCertificateChain`                                                                                                                                                                           | *?bool*                                                                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                                 | Wymuszenie weryfikacji zaufania łańcucha certyfikatu wraz ze sprawdzeniem statusu certyfikatu (OCSP/CRL) na środowiskach które umożliwiają wykorzystanie samodzielnie wygenerowanych certyfikatów. |

### Response

**[?Operations\AuthWithXadesResponse](../../Models/Operations/AuthWithXadesResponse.md)**

### Errors

| Error Type                                    | Status Code                                   | Content Type                                  |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| Errors\ExceptionResponse                      | 400                                           | application/json                              |
| Errors\BadRequestProblemDetailsException      | 400                                           | application/problem+json                      |
| Errors\TooManyRequestsResponseException       | 429                                           | application/json                              |
| Errors\TooManyRequestsProblemDetailsException | 429                                           | application/problem+json                      |
| Errors\APIException                           | 4XX, 5XX                                      | \*/\*                                         |

## withKsefToken

Rozpoczyna operację uwierzytelniania z wykorzystaniem wcześniej wygenerowanego tokena KSeF.

Token KSeF wraz z timestampem ze wcześniej wygenerowanego challenge'a (w formacie ```token|timestamp```) powinien zostać zaszyfrowany dedykowanym do tego celu kluczem publicznym.
- Timestamp powinien zostać przekazany jako **liczba milisekund od 1 stycznia 1970 roku (Unix timestamp)**.
- Algorytm szyfrowania: **RSA-OAEP (z użyciem SHA-256 jako funkcji skrótu)**.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

### Example Usage

<!-- UsageSnippet language="php" operationID="authWithKsefToken" method="post" path="/auth/ksef-token" -->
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

$request = new Operations\AuthWithKsefTokenRequest(
    challenge: '20250625-CR-2FDC223000-C2BFC98A9C-4E',
    contextIdentifier: new Operations\AuthWithKsefTokenContextIdentifier(
        type: Components\AuthenticationContextIdentifierType::Nip,
        value: '5265877635',
    ),
    encryptedToken: '<value>',
    publicKeyId: 'QIoAK/Yc3s27Z4t3SZY4Mhp8JNLH7Vl4N3lNlJAEig8=',
);

$response = $sdk->auth->withKsefToken(
    request: $request
);

if ($response->authenticationInitResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `$request`                                                                                 | [Operations\AuthWithKsefTokenRequest](../../Models/Operations/AuthWithKsefTokenRequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |

### Response

**[?Operations\AuthWithKsefTokenResponse](../../Models/Operations/AuthWithKsefTokenResponse.md)**

### Errors

| Error Type                                    | Status Code                                   | Content Type                                  |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| Errors\ExceptionResponse                      | 400                                           | application/json                              |
| Errors\BadRequestProblemDetailsException      | 400                                           | application/problem+json                      |
| Errors\TooManyRequestsResponseException       | 429                                           | application/json                              |
| Errors\TooManyRequestsProblemDetailsException | 429                                           | application/problem+json                      |
| Errors\APIException                           | 4XX, 5XX                                      | \*/\*                                         |

## ~~getStatus~~

**Wycofanie:** operacja jest przestarzała i zostanie wycofana 15.06.2027. Zastępuje ją nowa rewizja: [`GET /auth/rev2/{referenceNumber}`](/docs/v2/index.html#tag/Uzyskiwanie-dostepu/paths/~1auth~1rev2~1%7BreferenceNumber%7D/get).

Sprawdza bieżący status operacji uwierzytelniania dla podanego tokena.

Sposób uwierzytelnienia: `AuthenticationToken` otrzymany przy rozpoczęciu operacji uwierzytelniania.
Operacja jest dostępna przez 7 dni.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

> :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.

### Example Usage: Kod 100 | Uwierzytelnianie w toku

<!-- UsageSnippet language="php" operationID="getAuthStatus" method="get" path="/auth/{referenceNumber}" example="Kod 100 | Uwierzytelnianie w toku" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatus(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponse !== null) {
    // handle response
}
```
### Example Usage: Kod 200 | Uwierzytelnianie zakończone sukcesem

<!-- UsageSnippet language="php" operationID="getAuthStatus" method="get" path="/auth/{referenceNumber}" example="Kod 200 | Uwierzytelnianie zakończone sukcesem" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatus(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponse !== null) {
    // handle response
}
```
### Example Usage: Kod 400 | Uwierzytelnianie zakończone niepowodzeniem | Błąd weryfikacji łańcucha certyfikatów

<!-- UsageSnippet language="php" operationID="getAuthStatus" method="get" path="/auth/{referenceNumber}" example="Kod 400 | Uwierzytelnianie zakończone niepowodzeniem | Błąd weryfikacji łańcucha certyfikatów" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatus(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponse !== null) {
    // handle response
}
```
### Example Usage: Kod 400 | Uwierzytelnianie zakończone niepowodzeniem | Certyfikat odwołany

<!-- UsageSnippet language="php" operationID="getAuthStatus" method="get" path="/auth/{referenceNumber}" example="Kod 400 | Uwierzytelnianie zakończone niepowodzeniem | Certyfikat odwołany" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatus(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponse !== null) {
    // handle response
}
```
### Example Usage: Kod 400 | Uwierzytelnianie zakończone niepowodzeniem | Niepoprawny certyfikat

<!-- UsageSnippet language="php" operationID="getAuthStatus" method="get" path="/auth/{referenceNumber}" example="Kod 400 | Uwierzytelnianie zakończone niepowodzeniem | Niepoprawny certyfikat" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatus(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponse !== null) {
    // handle response
}
```
### Example Usage: Kod 400 | Uwierzytelnianie zakończone niepowodzeniem | Nieważny certyfikat

<!-- UsageSnippet language="php" operationID="getAuthStatus" method="get" path="/auth/{referenceNumber}" example="Kod 400 | Uwierzytelnianie zakończone niepowodzeniem | Nieważny certyfikat" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatus(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponse !== null) {
    // handle response
}
```
### Example Usage: Kod 400 | Uwierzytelnianie zakończone niepowodzeniem | Niezaufany łańcuch certyfikatów

<!-- UsageSnippet language="php" operationID="getAuthStatus" method="get" path="/auth/{referenceNumber}" example="Kod 400 | Uwierzytelnianie zakończone niepowodzeniem | Niezaufany łańcuch certyfikatów" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatus(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponse !== null) {
    // handle response
}
```
### Example Usage: Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Błąd weryfikacji łańcucha certyfikatów

<!-- UsageSnippet language="php" operationID="getAuthStatus" method="get" path="/auth/{referenceNumber}" example="Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Błąd weryfikacji łańcucha certyfikatów" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatus(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponse !== null) {
    // handle response
}
```
### Example Usage: Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Certyfikat odwołany

<!-- UsageSnippet language="php" operationID="getAuthStatus" method="get" path="/auth/{referenceNumber}" example="Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Certyfikat odwołany" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatus(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponse !== null) {
    // handle response
}
```
### Example Usage: Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Niepoprawny certyfikat

<!-- UsageSnippet language="php" operationID="getAuthStatus" method="get" path="/auth/{referenceNumber}" example="Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Niepoprawny certyfikat" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatus(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponse !== null) {
    // handle response
}
```
### Example Usage: Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Nieważny certyfikat

<!-- UsageSnippet language="php" operationID="getAuthStatus" method="get" path="/auth/{referenceNumber}" example="Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Nieważny certyfikat" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatus(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponse !== null) {
    // handle response
}
```
### Example Usage: Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Niezaufany łańcuch certyfikatów

<!-- UsageSnippet language="php" operationID="getAuthStatus" method="get" path="/auth/{referenceNumber}" example="Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Niezaufany łańcuch certyfikatów" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatus(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponse !== null) {
    // handle response
}
```
### Example Usage: Kod 500 | Nieznany błąd

<!-- UsageSnippet language="php" operationID="getAuthStatus" method="get" path="/auth/{referenceNumber}" example="Kod 500 | Nieznany błąd" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatus(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `referenceNumber`                                                                   | *string*                                                                            | :heavy_check_mark:                                                                  | Numer referencyjny tokena otrzymanego przy inicjalizacji operacji uwierzytelniania. |

### Response

**[?Operations\GetAuthStatusResponse](../../Models/Operations/GetAuthStatusResponse.md)**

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

## getStatusRev2

Sprawdza bieżący status operacji uwierzytelniania dla podanego tokena.

Sposób uwierzytelnienia: `AuthenticationToken` otrzymany przy rozpoczęciu operacji uwierzytelniania.
Operacja jest dostępna przez 7 dni.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

### Example Usage: Kod 100 | Uwierzytelnianie w toku

<!-- UsageSnippet language="php" operationID="getAuthStatusRev2" method="get" path="/auth/rev2/{referenceNumber}" example="Kod 100 | Uwierzytelnianie w toku" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatusRev2(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponseRev2 !== null) {
    // handle response
}
```
### Example Usage: Kod 200 | Uwierzytelnianie zakończone sukcesem

<!-- UsageSnippet language="php" operationID="getAuthStatusRev2" method="get" path="/auth/rev2/{referenceNumber}" example="Kod 200 | Uwierzytelnianie zakończone sukcesem" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatusRev2(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponseRev2 !== null) {
    // handle response
}
```
### Example Usage: Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Błąd weryfikacji łańcucha certyfikatów

<!-- UsageSnippet language="php" operationID="getAuthStatusRev2" method="get" path="/auth/rev2/{referenceNumber}" example="Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Błąd weryfikacji łańcucha certyfikatów" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatusRev2(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponseRev2 !== null) {
    // handle response
}
```
### Example Usage: Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Certyfikat odwołany

<!-- UsageSnippet language="php" operationID="getAuthStatusRev2" method="get" path="/auth/rev2/{referenceNumber}" example="Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Certyfikat odwołany" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatusRev2(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponseRev2 !== null) {
    // handle response
}
```
### Example Usage: Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Niepoprawny certyfikat

<!-- UsageSnippet language="php" operationID="getAuthStatusRev2" method="get" path="/auth/rev2/{referenceNumber}" example="Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Niepoprawny certyfikat" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatusRev2(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponseRev2 !== null) {
    // handle response
}
```
### Example Usage: Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Nieważny certyfikat

<!-- UsageSnippet language="php" operationID="getAuthStatusRev2" method="get" path="/auth/rev2/{referenceNumber}" example="Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Nieważny certyfikat" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatusRev2(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponseRev2 !== null) {
    // handle response
}
```
### Example Usage: Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Niezaufany łańcuch certyfikatów

<!-- UsageSnippet language="php" operationID="getAuthStatusRev2" method="get" path="/auth/rev2/{referenceNumber}" example="Kod 460 | Uwierzytelnianie zakończone niepowodzeniem | Niezaufany łańcuch certyfikatów" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatusRev2(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponseRev2 !== null) {
    // handle response
}
```
### Example Usage: Kod 500 | Nieznany błąd

<!-- UsageSnippet language="php" operationID="getAuthStatusRev2" method="get" path="/auth/rev2/{referenceNumber}" example="Kod 500 | Nieznany błąd" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->getStatusRev2(
    referenceNumber: '<value>'
);

if ($response->authenticationOperationStatusResponseRev2 !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `referenceNumber`                                                                   | *string*                                                                            | :heavy_check_mark:                                                                  | Numer referencyjny tokena otrzymanego przy inicjalizacji operacji uwierzytelniania. |

### Response

**[?Operations\GetAuthStatusRev2Response](../../Models/Operations/GetAuthStatusRev2Response.md)**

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

## redeemToken

Pobiera parę tokenów (access token i refresh token) wygenerowanych w ramach pozytywnie zakończonego procesu uwierzytelniania.
**Tokeny można pobrać tylko raz.**

Sposób uwierzytelnienia: `AuthenticationToken` otrzymany przy rozpoczęciu operacji uwierzytelniania.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

### Example Usage

<!-- UsageSnippet language="php" operationID="redeemAuthToken" method="post" path="/auth/token/redeem" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->redeemToken(

);

if ($response->authenticationTokensResponse !== null) {
    // handle response
}
```

### Response

**[?Operations\RedeemAuthTokenResponse](../../Models/Operations/RedeemAuthTokenResponse.md)**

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

## refreshToken

Generuje nowy token dostępu na podstawie ważnego refresh tokena.

Sposób uwierzytelnienia: `RefreshToken`.

**Headers:**

`X-Error-Format: problem-details` - ustawienie tego nagłówka powoduje zwracanie błędów w formacie **Problem Details** (`application/problem+json`).

### Example Usage

<!-- UsageSnippet language="php" operationID="refreshAuthToken" method="post" path="/auth/token/refresh" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->auth->refreshToken(

);

if ($response->authenticationTokenRefreshResponse !== null) {
    // handle response
}
```

### Response

**[?Operations\RefreshAuthTokenResponse](../../Models/Operations/RefreshAuthTokenResponse.md)**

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