Payload that follows [CardFactory Schema](https://github.com/TheWebSolver/payment-card/wiki/Factory#schema).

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
array(
    array(
        'alias'      => 'american-express',
        'name'       => 'American Express',
        'breakpoint' => array(4, 10),
        'code'       => array("CID", 4),
        'length'     => array(15),
        'idRange'    => array(34, 37),
    ),
    array(
        'alias'      => 'diners-club',
        'name'       => 'Diners Club',
        'checkLuhn'  => false,
        'breakpoint' => array(4, 10),
        'code'       => array("CVV", 3),
        'length'     => array(16, array(14, 19)),
        'idRange'    => array(55, 30, 36, 38, 39),
    ),
    array(
        'alias'      => 'visa',
        'name'       => 'Visa',
        'type'       => CardFactory::DEBIT_CARD,
        'breakpoint' => array(4, 8, 12),
        'code'       => array("CVV", 3),
        'length'     => array(13, 16, 19),
        'idRange'    => array(4),
    ),
);
```

</td>
<td>

```json
[
  {
    "alias": "american-express",
    "name": "American Express",
    "breakpoint": [4, 10],
    "code": ["CID", 4],
    "length": [15],
    "idRange": [34, 37]
  },
  {
    "alias": "diners-club",
    "name": "Diners Club",
    "checkLuhn": false,
    "breakpoint": [4, 10],
    "code": ["CVV", 3],
    "length": [16, [14, 19]],
    "idRange": [55, 30, 36, 38, 39]
  },
  {
    "alias": "visa",
    "name": "Visa",
    "type": "Debit Card",
    "breakpoint": [4, 8, 12],
    "code": ["CVV", 3],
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
$factory = new CardFactory($payload);
$card    = $factory->createCard(index: 1);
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
array(
    'americanExpress' => array(
        'alias'      => 'american-express',
        'name'       => 'American Express',
        'breakpoint' => array(4, 10),
        'code'       => array("CID", 4),
        'length'     => array(15),
        'idRange'    => array(34, 37),
    ),
    'dinersClub' => array(
        'alias'      => 'diners-club',
        'name'       => 'Diners Club',
        'checkLuhn'  => false,
        'breakpoint' => array(4, 10),
        'code'       => array("CVV", 3),
        'length'     => array(16, array(14, 19)),
        'idRange'    => array(55, 30, 36, 38, 39),
    ),
    'visa' => array(
        'alias'      => 'visa',
        'name'       => 'Visa',
        'type'       => CardFactory::DEBIT_CARD,
        'breakpoint' => array(4, 8, 12),
        'code'       => array("CVV", 3),
        'length'     => array(13, 16, 19),
        'idRange'    => array(4),
    ),
);
```

</td>
<td>

```json
{
  "americanExpress": {
    "alias": "american-express",
    "name": "American Express",
    "breakpoint": [4, 10],
    "code": ["CID", 4],
    "length": [15],
    "idRange": [34, 37]
  },
  "dinersClub": {
    "alias": "diners-club",
    "name": "Diners Club",
    "checkLuhn": false,
    "breakpoint": [4, 10],
    "code": ["CVV", 3],
    "length": [16, [14, 19]],
    "idRange": [55, 30, 36, 38, 39]
  },
  "visa": {
    "alias": "visa",
    "name": "Visa",
    "type": "Debit Card",
    "breakpoint": [4, 8, 12],
    "code": ["CVV", 3],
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
$factory = new CardFactory($payload);
$card    = $factory->createCard(index: 'dinersClub');
```
