<!-- Start SDK Example Usage [usage] -->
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