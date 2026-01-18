📦 This Payment Card package is a sub-repo split of a PHP Validator which is currently under development.

# Welcome

This package can be used to validate various Payment Cards such as Debit/Credit Card. For more flexibility, the Luhn validation is not enforced by default but can easily be incorporated with [first-party](https://github.com/thewebsolver/luhn-algorithm) package.

> If [Luhn Algorithm](https://github.com/thewebsolver/luhn-algorithm) package is not installed, the Luhn validation is skipped. Meaning the Card Number will never be checked against Luhn Algorithm and will always pass the Luhn Validation.

## Features

- [Payment Card Interface](../blob/main/Src/Interfaces/PaymentCard.php): Contract to create implementation of Payment Card
- [Payment Card Factory](../blob/main/Src/PaymentCardFactory.php): Card Factory to create Payment Cards on demand from an array, a PHP file, or a [JSON](../blob/main/Resource/paymentCards.json) file (recommended)
- [Payment Card Type](../blob/main/Src/PaymentCardType.php): Base class used by Card Factory that can be extended for specific card type. Eg: [test Napas Card](../blob/main/Tests/Fixture/NapasCard.php)
- [Traits](../blob/main/Src/Traits): Promote composition over inheritance for maximum flexibility and fluent Developer Experience

## Quick Setup

### Installation

```sh
composer require thewebsolver/payment-card
```

To use Luhn validation using the first-party package:

```sh
composer require thewebsolver/luhn-algorithm
```

### Bootstrap

To validate Payment Card, either using defaults or from your Payment Cards defined in a JSON file, we first need to define a class that uses [Payment Card Resolver](../blob/main/Src/Traits/PaymentCardResolver.php).

> In the first-party PHP Validator package (currently in development and unfortunately not available), this is provided as a validation rule and you do not need to manually create your own class.

For more details, check with cached [JSON file](../blob/main/Resource/paymentCards.json) as well as other [test resources](../blob/main/Tests/Resource) on how Payment Card Type can be defined using Payment Card Schema.

### Usage

Using [Test Payment Card Validator](../blob/main/Tests/Fixture/PaymentCardValidator.php) in your bootstrap file.

```php
namespace App\Validation;

use TheWebSolver\Codegarage\PaymentCard\PaymentCardFactory;
use TheWebSolver\Codegarage\Test\Fixture\PaymentCardValidator;


$payload                   = 'path/to/Resource/paymentCards.json';
$americanExpressCardNumber = 378282246310005;
$discoverCardNumber        = 6493505952542224798;

$allCardsValidator = new PaymentCardValidator(new PaymentCardFactory($payload));

$allCardsValidator->validate($americanExpressCardNumber); // true
$allCardsValidator->validate($discoverCardNumber);        // true

// If application only allows subset of payment cards, then allowed payload indices can be passed as a second parameter.
$allowedPayloadIndices = [ 'americanExpress', 'mastercard', 'visa' ];
$allowedCardsValidator = new PaymentCardValidator(new PaymentCardFactory($payload, $allowedPayloadIndices));

$allowedCardsValidator->validate($americanExpressCardNumber); // true
$allowedCardsValidator->validate($discoverCardNumber);        // false
```
