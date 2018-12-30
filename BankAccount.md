## TOC

- Iban
  - Country
    - [Albania](#albania)
    - [Andorra](#andorra)
    - [Austria](#austria)
    - [Azerbaijan](#azerbaijan)
    - [Bahrain](#bahrain)
    - [Belgium](#belgium)
    - [BosniaAndHerzegovina](#bosniaandherzegovina)
    - [Brazil](#brazil)
    - [BritishVirginIslands](#britishvirginislands)
    - [Bulgaria](#bulgaria)
    - [CostaRica](#costarica)

## Albania

Validates the input (`string`) to be a valid Albanian IBAN code.

### Version information

Available since: 1.0.0

### Usage

```php
<?php declare(strict_types);

use HarmonyIO\Validation\Rule\BankAccount\Iban\Country\Albania;

(new Albania())->validate('AL47212110090000000235698741');
```

### Failure reasons

- `Type.String` when the validated value is not a string
- `BankAccount.Iban.Country.Albania` when the validated value is not a valid Albanian IBAN code
- `BankAccount.Iban.Checksum` when the validated value's checksum digit is not valid

## Andorra

Validates the input (`string`) to be a valid Andorran IBAN code.

### Version information

Available since: 1.0.0

### Usage

```php
<?php declare(strict_types);

use HarmonyIO\Validation\Rule\BankAccount\Iban\Country\Andorra;

(new Andorra())->validate('AD1200012030200359100100');
```

### Failure reasons

- `Type.String` when the validated value is not a string
- `BankAccount.Iban.Country.Andorra` when the validated value is not a valid Andorran IBAN code
- `BankAccount.Iban.Checksum` when the validated value's checksum digit is not valid

## Austria

Validates the input (`string`) to be a valid Austrian IBAN code.

### Version information

Available since: 1.0.0

### Usage

```php
<?php declare(strict_types);

use HarmonyIO\Validation\Rule\BankAccount\Iban\Country\Austria;

(new Austria())->validate('AT611904300234573201');
```

### Failure reasons

- `Type.String` when the validated value is not a string
- `BankAccount.Iban.Country.Austria` when the validated value is not a valid Austrian IBAN code
- `BankAccount.Iban.Checksum` when the validated value's checksum digit is not valid

## Azerbaijan

Validates the input (`string`) to be a valid Azerbaijani IBAN code.

### Version information

Available since: 1.0.0

### Usage

```php
<?php declare(strict_types);

use HarmonyIO\Validation\Rule\BankAccount\Iban\Country\Azerbaijan;

(new Azerbaijan())->validate('AZ21NABZ00000000137010001944');
```

### Failure reasons

- `Type.String` when the validated value is not a string
- `BankAccount.Iban.Country.Azerbaijan` when the validated value is not a valid Azerbaijani IBAN code
- `BankAccount.Iban.Checksum` when the validated value's checksum digit is not valid

## Bahrain

Validates the input (`string`) to be a valid Bahraini IBAN code.

### Version information

Available since: 1.0.0

### Usage

```php
<?php declare(strict_types);

use HarmonyIO\Validation\Rule\BankAccount\Iban\Country\Bahrain;

(new Bahrain())->validate('BH67BMAG00001299123456');
```

### Failure reasons

- `Type.String` when the validated value is not a string
- `BankAccount.Iban.Country.Bahrain` when the validated value is not a valid Bahraini IBAN code
- `BankAccount.Iban.Checksum` when the validated value's checksum digit is not valid

## Belgium

Validates the input (`string`) to be a valid Belgium IBAN code.

### Version information

Available since: 1.0.0

### Usage

```php
<?php declare(strict_types);

use HarmonyIO\Validation\Rule\BankAccount\Iban\Country\Belgium;

(new Belgium())->validate('BE68539007547034');
```

### Failure reasons

- `Type.String` when the validated value is not a string
- `BankAccount.Iban.Country.Belgium` when the validated value is not a valid Belgium IBAN code
- `BankAccount.Iban.Checksum` when the validated value's checksum digit is not valid

## Belgium

Validates the input (`string`) to be a valid Belgian IBAN code.

### Version information

Available since: 1.0.0

### Usage

```php
<?php declare(strict_types);

use HarmonyIO\Validation\Rule\BankAccount\Iban\Country\Belgium;

(new Belgium())->validate('BE68539007547034');
```

### Failure reasons

- `Type.String` when the validated value is not a string
- `BankAccount.Iban.Country.Belgium` when the validated value is not a valid Belgian IBAN code
- `BankAccount.Iban.Checksum` when the validated value's checksum digit is not valid

## BosniaAndHerzegovina

Validates the input (`string`) to be a valid Bosnian IBAN code.

### Version information

Available since: 1.0.0

### Usage

```php
<?php declare(strict_types);

use HarmonyIO\Validation\Rule\BankAccount\Iban\Country\BosniaAndHerzegovina;

(new BosniaAndHerzegovina())->validate('BA391290079401028494');
```

### Failure reasons

- `Type.String` when the validated value is not a string
- `BankAccount.Iban.Country.BosniaAndHerzegovina` when the validated value is not a valid Bosnian IBAN code
- `BankAccount.Iban.Checksum` when the validated value's checksum digit is not valid

## Brazil

Validates the input (`string`) to be a valid Brazilian IBAN code.

### Version information

Available since: 1.0.0

### Usage

```php
<?php declare(strict_types);

use HarmonyIO\Validation\Rule\BankAccount\Iban\Country\Brazil;

(new Brazil())->validate('BR9700360305000010009795493P1');
```

### Failure reasons

- `Type.String` when the validated value is not a string
- `BankAccount.Iban.Country.Brazil` when the validated value is not a valid Brazilian IBAN code
- `BankAccount.Iban.Checksum` when the validated value's checksum digit is not valid

## BritishVirginIslands

Validates the input (`string`) to be a valid IBAN code from the British Virgin Islands.

### Version information

Available since: 1.0.0

### Usage

```php
<?php declare(strict_types);

use HarmonyIO\Validation\Rule\BankAccount\Iban\Country\BritishVirginIslands;

(new BritishVirginIslands())->validate('VG96VPVG0000012345678901');
```

### Failure reasons

- `Type.String` when the validated value is not a string
- `BankAccount.Iban.Country.BritishVirginIslands` when the validated value is not a valid IBAN code from the British Virgin Islands
- `BankAccount.Iban.Checksum` when the validated value's checksum digit is not valid

## Bulgaria

Validates the input (`string`) to be a valid Bulgarian IBAN code.

### Version information

Available since: 1.0.0

### Usage

```php
<?php declare(strict_types);

use HarmonyIO\Validation\Rule\BankAccount\Iban\Country\Bulgaria;

(new Bulgaria())->validate('BG80BNBG96611020345678');
```

### Failure reasons

- `Type.String` when the validated value is not a string
- `BankAccount.Iban.Country.Bulgaria` when the validated value is not a valid Bulgarian IBAN code
- `BankAccount.Iban.Checksum` when the validated value's checksum digit is not valid

## Bulgaria

Validates the input (`string`) to be a valid Bulgarian IBAN code.

### Version information

Available since: 1.0.0

### Usage

```php
<?php declare(strict_types);

use HarmonyIO\Validation\Rule\BankAccount\Iban\Country\Bulgaria;

(new Bulgaria())->validate('BG80BNBG96611020345678');
```

### Failure reasons

- `Type.String` when the validated value is not a string
- `BankAccount.Iban.Country.Bulgaria` when the validated value is not a valid Bulgarian IBAN code
- `BankAccount.Iban.Checksum` when the validated value's checksum digit is not valid

## CostaRica

Validates the input (`string`) to be a valid Costa Rican IBAN code.

### Version information

Available since: 1.0.0

### Usage

```php
<?php declare(strict_types);

use HarmonyIO\Validation\Rule\BankAccount\Iban\Country\CostaRica;

(new CostaRica())->validate('CR05015202001026284066');
```

### Failure reasons

- `Type.String` when the validated value is not a string
- `BankAccount.Iban.Country.CostaRica` when the validated value is not a valid Costa Rican IBAN code
- `BankAccount.Iban.Checksum` when the validated value's checksum digit is not valid
