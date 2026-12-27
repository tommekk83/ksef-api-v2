# intermedia/ksef-api-v2

Developer-friendly & type-safe Php SDK specifically catered to leverage *intermedia/ksef-api-v2* API.

<div align="left">
    <a href="https://www.speakeasy.com/?utm_source=intermedia/ksef-api-v2&utm_campaign=php"><img src="https://www.speakeasy.com/assets/badges/built-by-speakeasy.svg" /></a>
    <a href="https://opensource.org/licenses/MIT">
        <img src="https://img.shields.io/badge/License-MIT-blue.svg" style="width: 100px; height: 28px;" />
    </a>
</div>

<!-- Start Summary [summary] -->
## Summary

KSeF API PR: **Wersja API:** 2.11.1 (build 2.11.1-pr-20261222.1+6d9b07b5a0e02448dc5beb5135f1718ae1c6b038)<br>
**Klucze publiczne** Ministerstwa Finansów (dla danego środowiska): [Pobierz klucze](#tag/Certyfikaty-klucza-publicznego)<br>
**Limity żądań API:** [Limity i ograniczenia](#tag/Limity-i-ograniczenia)<br>
**Historia zmian:** [Changelog](https://github.com/CIRFMF/ksef-api/blob/main/api-changelog.md)<br>
**Rozszerzona dokumentacja API:** [ksef-docs](https://github.com/CIRFMF/ksef-api/tree/main)

**Adres serwera API:** `https://api.ksef.mf.gov.pl/v2`
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [intermedia/ksef-api-v2](#intermediaksef-api-v2)
  * [SDK Installation](#sdk-installation)
  * [SDK Example Usage](#sdk-example-usage)
  * [Authentication](#authentication)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
* [Development](#development)
  * [Maturity](#maturity)
  * [Contributions](#contributions)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

The SDK relies on [Composer](https://getcomposer.org/) to manage its dependencies.

To install the SDK and add it as a dependency to an existing `composer.json` file:
```bash
composer require "intermedia/ksef-api-v2"
```
<!-- End SDK Installation [installation] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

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
<!-- End SDK Example Usage [usage] -->
### AuthTokenRequest XML generation with XAdES signature example

```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2\AuthTokenRequest;
use Intermedia\Ksef\Apiv2\Models\Components\{TContextIdentifier, TNip, SubjectIdentifierTypeEnum};

$req = new AuthTokenRequest(
    '20250625-CR-20F5EE4000-DA48AE4124-46',
    TContextIdentifier::fromNip(new TNip('5265877635')),
    SubjectIdentifierTypeEnum::CERTIFICATE_SUBJECT
);

// PEM Signature (private key and public certificate in separate files)
$signedXml = $req->signWithXadesToString('/path/to/private.pem', '/path/to/cert.pem');

// or PKCS#12 (private key and public certificate in one .p12 file)
$signedXml = $req->signWithXadesToString('/path/to/cert.p12', null, 'password_to_p12');
```
<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security scheme globally:

| Name     | Type | Scheme      |
| -------- | ---- | ----------- |
| `bearer` | http | HTTP Bearer |

To authenticate with the API the `bearer` parameter must be set when initializing the SDK. For example:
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
<!-- End Authentication [security] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [Auth](docs/sdks/auth/README.md)

* [~~getCurrentSessions~~](docs/sdks/auth/README.md#getcurrentsessions) - Pobranie listy aktywnych sesji :warning: **Deprecated**
* [getCurrentSessionsRev2](docs/sdks/auth/README.md#getcurrentsessionsrev2) - Pobranie listy aktywnych sesji (rev2)
* [revokeCurrentSession](docs/sdks/auth/README.md#revokecurrentsession) - Unieważnienie aktualnej sesji uwierzytelnienia
* [revokeSession](docs/sdks/auth/README.md#revokesession) - Unieważnienie sesji uwierzytelnienia
* [challenge](docs/sdks/auth/README.md#challenge) - Inicjalizacja uwierzytelnienia
* [withXades](docs/sdks/auth/README.md#withxades) - Uwierzytelnienie z wykorzystaniem podpisu XAdES
* [withKsefToken](docs/sdks/auth/README.md#withkseftoken) - Uwierzytelnienie z wykorzystaniem tokena KSeF
* [~~getStatus~~](docs/sdks/auth/README.md#getstatus) - Pobranie statusu uwierzytelniania :warning: **Deprecated**
* [getStatusRev2](docs/sdks/auth/README.md#getstatusrev2) - Pobranie statusu uwierzytelniania (rev2)
* [redeemToken](docs/sdks/auth/README.md#redeemtoken) - Pobranie tokenów dostępowych
* [refreshToken](docs/sdks/auth/README.md#refreshtoken) - Odświeżenie tokena dostępowego

### [Certificates](docs/sdks/certificates/README.md)

* [getLimits](docs/sdks/certificates/README.md#getlimits) - Pobranie danych o limitach certyfikatów
* [getEnrollmentData](docs/sdks/certificates/README.md#getenrollmentdata) - Pobranie danych do wniosku certyfikacyjnego
* [processEnrollment](docs/sdks/certificates/README.md#processenrollment) - Wysyłka wniosku certyfikacyjnego
* [getEnrollmentStatus](docs/sdks/certificates/README.md#getenrollmentstatus) - Pobranie statusu przetwarzania wniosku certyfikacyjnego

Status wniosku jest dostępny przez 30 dni.
* [retrieve](docs/sdks/certificates/README.md#retrieve) - Pobranie certyfikatu lub listy certyfikatów
* [revoke](docs/sdks/certificates/README.md#revoke) - Unieważnienie certyfikatu
* [getList](docs/sdks/certificates/README.md#getlist) - Pobranie listy metadanych certyfikatów

### [CollectiveIdentifiers](docs/sdks/collectiveidentifiers/README.md)

* [generate](docs/sdks/collectiveidentifiers/README.md#generate) - Generowanie identyfikatora zbiorczego
* [getList](docs/sdks/collectiveidentifiers/README.md#getlist) - Pobranie listy identyfikatorów zbiorczych powiązanych z kontekstem
* [getInvoices](docs/sdks/collectiveidentifiers/README.md#getinvoices) - Pobranie listy faktur wchodzących w skład identyfikatora zbiorczego
* [getListByKsefNumber](docs/sdks/collectiveidentifiers/README.md#getlistbyksefnumber) - Pobranie listy identyfikatorów zbiorczych po numerze KSeF

### [InternalIds](docs/sdks/internalids/README.md)

* [create](docs/sdks/internalids/README.md#create) - Tworzenie identyfikatora wewnętrznego
* [update](docs/sdks/internalids/README.md#update) - Aktualizacja identyfikatora wewnętrznego
* [getList](docs/sdks/internalids/README.md#getlist) - Pobranie listy identyfikatorów wewnętrznych

### [Invoices](docs/sdks/invoices/README.md)

* [getByKsefNumber](docs/sdks/invoices/README.md#getbyksefnumber) - Pobranie faktury po numerze KSeF
* [getList](docs/sdks/invoices/README.md#getlist) - Pobranie listy metadanych faktur
* [export](docs/sdks/invoices/README.md#export) - Eksport paczki faktur
* [getExportStatus](docs/sdks/invoices/README.md#getexportstatus) - Pobranie statusu eksportu paczki faktur

### [Limits](docs/sdks/limits/README.md)

* [getContext](docs/sdks/limits/README.md#getcontext) - Pobranie limitów dla bieżącego kontekstu
* [getSubject](docs/sdks/limits/README.md#getsubject) - Pobranie limitów dla bieżącego podmiotu
* [getApiRate](docs/sdks/limits/README.md#getapirate) - Pobranie aktualnie obowiązujących limitów API

### [Peppol](docs/sdks/peppol/README.md)

* [listProviders](docs/sdks/peppol/README.md#listproviders) - Pobranie listy dostawców usług Peppol

### [Permissions](docs/sdks/permissions/README.md)

* [grantToPersons](docs/sdks/permissions/README.md#granttopersons) - Nadanie osobom fizycznym uprawnień do pracy w KSeF
* [grantToEntities](docs/sdks/permissions/README.md#granttoentities) - Nadanie podmiotom uprawnień do obsługi faktur
* [grantAuthorizations](docs/sdks/permissions/README.md#grantauthorizations) - Nadanie uprawnień podmiotowych
* [grantIndirectly](docs/sdks/permissions/README.md#grantindirectly) - Nadanie uprawnień w sposób pośredni
* [grantToSubunits](docs/sdks/permissions/README.md#granttosubunits) - Nadanie uprawnień administratora podmiotu podrzędnego
* [grantRights](docs/sdks/permissions/README.md#grantrights) - Nadanie uprawnień administratora podmiotu unijnego
* [grantToEuEntities](docs/sdks/permissions/README.md#granttoeuentities) - Nadanie uprawnień reprezentanta podmiotu unijnego
* [revoke](docs/sdks/permissions/README.md#revoke) - Odebranie uprawnień
* [revokeAuthorizations](docs/sdks/permissions/README.md#revokeauthorizations) - Odebranie uprawnień podmiotowych
* [getOperationStatus](docs/sdks/permissions/README.md#getoperationstatus) - Pobranie statusu operacji
* [checkAttachmentStatus](docs/sdks/permissions/README.md#checkattachmentstatus) - Sprawdzenie statusu zgody na wystawianie faktur z załącznikiem
* [getPersonalGrants](docs/sdks/permissions/README.md#getpersonalgrants) - Pobranie listy własnych uprawnień
* [getPersonGrants](docs/sdks/permissions/README.md#getpersongrants) - Pobranie listy uprawnień do pracy w KSeF nadanych osobom fizycznym lub podmiotom
* [getSubunitsGrants](docs/sdks/permissions/README.md#getsubunitsgrants) - Pobranie listy uprawnień administratorów jednostek i podmiotów podrzędnych
* [getEntityGrants](docs/sdks/permissions/README.md#getentitygrants) - Pobranie listy uprawnień do obsługi faktur w bieżącym kontekście
* [getEntityRoles](docs/sdks/permissions/README.md#getentityroles) - Pobranie listy ról podmiotu
* [getSubordinateEntitiesRoles](docs/sdks/permissions/README.md#getsubordinateentitiesroles) - Pobranie listy podmiotów podrzędnych
* [getAuthorizationsGrants](docs/sdks/permissions/README.md#getauthorizationsgrants) - Pobranie listy uprawnień podmiotowych do obsługi faktur
* [getEuEntityGrants](docs/sdks/permissions/README.md#geteuentitygrants) - Pobranie listy uprawnień administratorów lub reprezentantów podmiotów unijnych uprawnionych do samofakturowania

### [Security](docs/sdks/security/README.md)

* [getPublicKeyCertificates](docs/sdks/security/README.md#getpublickeycertificates) - Pobranie certyfikatów

### [Sessions](docs/sdks/sessions/README.md)

* [getList](docs/sdks/sessions/README.md#getlist) - Pobranie listy sesji
* [getStatus](docs/sdks/sessions/README.md#getstatus) - Pobranie statusu sesji
* [getUpo](docs/sdks/sessions/README.md#getupo) - Pobranie UPO dla sesji
* [openOnline](docs/sdks/sessions/README.md#openonline) - Otwarcie sesji interaktywnej
* [closeOnline](docs/sdks/sessions/README.md#closeonline) - Zamknięcie sesji interaktywnej
* [openBatch](docs/sdks/sessions/README.md#openbatch) - Otwarcie sesji wsadowej
* [closeBatch](docs/sdks/sessions/README.md#closebatch) - Zamknięcie sesji wsadowej

#### [Sessions.Invoices](docs/sdks/sessionsinvoices/README.md)

* [getList](docs/sdks/sessionsinvoices/README.md#getlist) - Pobranie faktur sesji
* [getStatus](docs/sdks/sessionsinvoices/README.md#getstatus) - Pobranie statusu faktury z sesji
* [getFailed](docs/sdks/sessionsinvoices/README.md#getfailed) - Pobranie niepoprawnie przetworzonych faktur sesji
* [getInvoiceUpoByKsefNumber](docs/sdks/sessionsinvoices/README.md#getinvoiceupobyksefnumber) - Pobranie UPO faktury z sesji na podstawie numeru KSeF
* [getUpo](docs/sdks/sessionsinvoices/README.md#getupo) - Pobranie UPO faktury z sesji na podstawie numeru referencyjnego faktury
* [sendOnline](docs/sdks/sessionsinvoices/README.md#sendonline) - Wysłanie faktury

### [Tokens](docs/sdks/tokens/README.md)

* [~~generate~~](docs/sdks/tokens/README.md#generate) - Wygenerowanie nowego tokena :warning: **Deprecated**
* [~~getList~~](docs/sdks/tokens/README.md#getlist) - Pobranie listy wygenerowanych tokenów :warning: **Deprecated**
* [generateRev2](docs/sdks/tokens/README.md#generaterev2) - Wygenerowanie nowego tokena o określonym okresie ważności (rev2)
* [getListRev2](docs/sdks/tokens/README.md#getlistrev2) - Pobranie listy wygenerowanych tokenów (rev2)
* [getLimits](docs/sdks/tokens/README.md#getlimits) - Pobranie danych o limicie tokenów
* [~~getStatus~~](docs/sdks/tokens/README.md#getstatus) - Pobranie statusu tokena :warning: **Deprecated**
* [revoke](docs/sdks/tokens/README.md#revoke) - Unieważnienie tokena
* [getStatusRev2](docs/sdks/tokens/README.md#getstatusrev2) - Pobranie statusu tokena (rev2)
* [approve](docs/sdks/tokens/README.md#approve) - Zatwierdzenie tokena

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Error Handling [errors] -->
## Error Handling

Handling errors in this SDK should largely match your expectations. All operations return a response object or throw an exception.

By default an API error will raise a `Errors\APIException` exception, which has the following properties:

| Property       | Type                                    | Description           |
|----------------|-----------------------------------------|-----------------------|
| `$message`     | *string*                                | The error message     |
| `$statusCode`  | *int*                                   | The HTTP status code  |
| `$rawResponse` | *?\Psr\Http\Message\ResponseInterface*  | The raw HTTP response |
| `$body`        | *string*                                | The response content  |

When custom error responses are specified for an operation, the SDK may also throw their associated exception. You can refer to respective *Errors* tables in SDK docs for more details on possible exception types for each operation. For example, the `getCurrentSessionsRev2` method throws the following exceptions:

| Error Type                                    | Status Code | Content Type             |
| --------------------------------------------- | ----------- | ------------------------ |
| Errors\ExceptionResponse                      | 400         | application/json         |
| Errors\BadRequestProblemDetailsException      | 400         | application/problem+json |
| Errors\UnauthorizedProblemDetailsException    | 401         | application/problem+json |
| Errors\ForbiddenProblemDetailsException       | 403         | application/problem+json |
| Errors\TooManyRequestsResponseException       | 429         | application/json         |
| Errors\TooManyRequestsProblemDetailsException | 429         | application/problem+json |
| Errors\APIException                           | 4XX, 5XX    | \*/\*                    |

### Example

```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;
use Intermedia\Ksef\Apiv2\Models\Errors;

$sdk = Apiv2\Client::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();

try {
    $response = $sdk->auth->getCurrentSessionsRev2(
        pageSize: 10
    );

    if ($response->authenticationListResponseRev2 !== null) {
        // handle response
    }
} catch (Errors\ExceptionResponseThrowable $e) {
    // handle $e->$container data
    throw $e;
} catch (Errors\BadRequestProblemDetailsExceptionThrowable $e) {
    // handle $e->$container data
    throw $e;
} catch (Errors\UnauthorizedProblemDetailsExceptionThrowable $e) {
    // handle $e->$container data
    throw $e;
} catch (Errors\ForbiddenProblemDetailsExceptionThrowable $e) {
    // handle $e->$container data
    throw $e;
} catch (Errors\TooManyRequestsResponseExceptionThrowable $e) {
    // handle $e->$container data
    throw $e;
} catch (Errors\TooManyRequestsProblemDetailsExceptionThrowable $e) {
    // handle $e->$container data
    throw $e;
} catch (Errors\APIException $e) {
    // handle default exception
    throw $e;
}
```
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Override Server URL Per-Client

The default server can be overridden globally using the `setServerUrl(string $serverUrl)` builder method when initializing the SDK client instance. For example:
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Intermedia\Ksef\Apiv2;

$sdk = Apiv2\Client::builder()
    ->setServerURL('https://api.ksef.mf.gov.pl/v2')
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
<!-- End Server Selection [server] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->

# Development

## Maturity

This SDK is in beta, and there may be breaking changes between versions without a major version update. Therefore, we recommend pinning usage
to a specific package version. This way, you can install the same version each time without breaking changes unless you are intentionally
looking for the latest version.

## Contributions

While we value open-source contributions to this SDK, this library is generated programmatically. Any manual changes added to internal files will be overwritten on the next generation. 
We look forward to hearing your feedback. Feel free to open a PR or an issue with a proof of concept and we'll do our best to include it in a future release. 

### SDK Created by [Speakeasy](https://www.speakeasy.com/?utm_source=intermedia/ksef-api-v2&utm_campaign=php)
