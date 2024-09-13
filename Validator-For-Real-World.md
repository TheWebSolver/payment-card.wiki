## Using Defaults

This example uses valid [Payment Cards] from library and assumes [Luhn Validator] package is installed.

> 💡 Even if Luhn package is not installed, the validation returns the same result. Its just Luhn Validation is skipped.

Corresponding [PHPUnit Test][default-validator] for the below validation.

```php
namespace App\Validation;

use TheWebSolver\Codegarage\PaymentCard\Traits\CardResolver;
use TheWebSolver\Codegarage\PaymentCard\CardInterface as Card;
use TheWebSolver\Codegarage\PaymentCard\CardFactory as Factory;

class DefaultValidator {
    use CardResolver {
        getCards as public;
    }

    private const PAYLOAD = 'Resource/paymentCards.json';

    /** @param ?string[] $allowedCards */
    public function __construct(?array $allowedCards = null, Factory $factory = new Factory()) {
        if (empty($allowedCards)) {
            return;
        }

        $this->withoutDefaults()->setCards(
            ...array_map( $factory->withPayload( self::PAYLOAD )->createCard( ... ), $allowedCards )
        );
    }

    public function validate(string|int $cardNumber): bool {
        return $this->resolveCardFromNumber($cardNumber) instanceof Card;
    }
}

// All default cards are allowed.
$validator = new DefaultValidator();
$isValid   = $validator->validate(cardNumber: /*Master Card*/ 5105105105105100); // true

// Only three cards are allowed.
$validator = new DefaultValidator(allowedCards: ['americanExpress', 'dinersClub', 'visa']);
$NoOfCards = count( $validator->getCards() );                                        // 3
$isValid   = $validator->validate(cardNumber: /*Master Card*/ 5105105105105100);     // false
$isValid   = $validator->validate(cardNumber: /*American Express*/ 378282246310005); // true
```

[Payment Cards]: ../blob/main/Resource/paymentCards.json
[Luhn Validator]: https://github.com/thewebsolver/luhn-algorithm
[default-validator]: ../blob/main/Tests/CustomValidatorTest.php#L52
