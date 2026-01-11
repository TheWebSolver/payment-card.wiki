Payload that follows [PaymentCardFactory Schema](https://github.com/TheWebSolver/payment-card/wiki/Factory#schema).

Payload [With Keys](#with-keys) and [Without Keys](#without-keys) demonstrates **_three_** of the common Payment Card types.

## Optional Key Usage

Optional keys whose values are provided in payload examples ([With Keys](#with-keys) and [Without Keys](#without-keys)) below:

| Card Name   | Schema Key  | Schema Value | Getter Method                    |
| ----------- | ----------- | ------------ | -------------------------------- |
| Diners Club | `checkLuhn` | _false_      | `$card->needsLuhnCheck(): false` |
| Visa        | `type`      | _Debit Card_ | `$card->getType(): 'Debit Card'` |

## Without Keys

<table>
<thead>
<th>PHP Indexed Array of Associative Arrays</th>
<th>JSON Array of Objects</th>
</thead>
<tbody>
<tr>
<td>

```php
[
    [
        'alias'      => 'american-express',
        'name'       => 'American Express',
        'code'       => ['name' => "CID", 'size' => 4],
        'breakpoint' => [4, 10],
        'length'     => [15],
        'idRange'    => [34, 37],
    ],
    [
        'alias'      => 'diners-club',
        'name'       => 'Diners Club',
        'checkLuhn'  => false,
        'code'       => ['name' => "CVV", 'size' => 3],
        'breakpoint' => [4, 10],
        'length'     => [16, [14, 19]],
        'idRange'    => [55, 30, 36, 38, 39],
    ],
    [
        'alias'      => 'visa',
        'name'       => 'Visa',
        'type'       => PaymentCardFactory::DEBIT_CARD,
        'code'       => ['name' => "CVV", 'size' => 3],
        'breakpoint' => [4, 8, 12],
        'length'     => [13, 16, 19],
        'idRange'    => [4],
    ],
];
```

</td>
<td>

```json
[
  {
    "alias": "american-express",
    "name": "American Express",
    "code": {"name": "CID", "size": 4},
    "breakpoint": [4, 10],
    "length": [15],
    "idRange": [34, 37]
  },
  {
    "alias": "diners-club",
    "name": "Diners Club",
    "checkLuhn": false,
    "code": {"name": "CVV", "size": 3},
    "breakpoint": [4, 10],
    "length": [16, [14, 19]],
    "idRange": [55, 30, 36, 38, 39]
  },
  {
    "alias": "visa",
    "name": "Visa",
    "type": "Debit Card",
    "code": {"name": "CVV", "size": 3},
    "breakpoint": [4, 8, 12],
    "length": [13, 16, 19],
    "idRange": [4]
  }
]
```

</td>
</tr>
</tbody>
</table>

Getting **Diners Club** Card instance from factory.

```php
$dinersClub = (new PaymentCardFactory($payload))->create(1);
```

## With Keys

<table>
<thead>
<th>PHP Associative Array of Associative Arrays</th>
<th>JSON Object of Objects</th>
</thead>
<tbody>
<tr>
<td>

```php
[
    'americanExpress' => [
        'alias'      => 'american-express',
        'name'       => 'American Express',
        'code'       => ['name' => "CID", 'size' => 4],
        'breakpoint' => [4, 10],
        'length'     => [15],
        'idRange'    => [34, 37],
    ],
    'dinersClub' => [
        'alias'      => 'diners-club',
        'name'       => 'Diners Club',
        'checkLuhn'  => false,
        'code'       => ['name' => "CVV", 'size' => 3],
        'breakpoint' => [4, 10],
        'length'     => [16, [14, 19]],
        'idRange'    => [55, 30, 36, 38, 39],
    ],
    'visa' => [
        'alias'      => 'visa',
        'name'       => 'Visa',
        'type'       => PaymentCardFactory::DEBIT_CARD,
        'code'       => ['name' => "CVV", 'size' => 3],
        'breakpoint' => [4, 8, 12],
        'length'     => [13, 16, 19],
        'idRange'    => [4],
    ],
];
```

</td>
<td>

```json
{
  "americanExpress": {
    "alias": "american-express",
    "name": "American Express",
    "code": {"name": "CID", "size": 4},
    "breakpoint": [4, 10],
    "length": [15],
    "idRange": [34, 37]
  },
  "dinersClub": {
    "alias": "diners-club",
    "name": "Diners Club",
    "checkLuhn": false,
    "code": {"name": "CVV", "size": 3},
    "breakpoint": [4, 10],
    "length": [16, [14, 19]],
    "idRange": [55, 30, 36, 38, 39]
  },
  "visa": {
    "alias": "visa",
    "name": "Visa",
    "type": "Debit Card",
    "code": {"name": "CVV", "size": 3},
    "breakpoint": [4, 8, 12],
    "length": [13, 16, 19],
    "idRange": [4]
  }
```

</td>
</tr>
</tbody>
<table>

Getting **Diners Club** Card instance from factory.

```php
$dinersClub = (new PaymentCardFactory($payload))->create('dinersClub');
```
