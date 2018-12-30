## TOC

- [NativeEmailAddress](#nativeemailaddress)
- [RfcEmailAddress](#rfcemailaddress)

## NativeEmailAddress

Validates the input (`string`) to be a valid email address according to [PHP's native email validation](http://php.net/manual/en/filter.filters.validate.php) rules.

### Version information

Available since: 1.0.0

### Usage

```php
<?php declare(strict_types);

use HarmonyIO\Validation\Rule\Email\NativeEmailAddress;

(new NativeEmailAddress())->validate('test@example.com');
```

### Failure reasons

- `Type.String` when the validated value is not a string
- `Email.NativeEmailAddress` when the validated value is not a valid email address

## RfcEmailAddress

Validates the input (`string`) to be a valid email address according to more RFCs than PHP's native email validation. Uses [`egulias/EmailValidator`](https://github.com/egulias/EmailValidator) to validate email addresses.

### Version information

Available since: 1.0.0

### Usage

```php
<?php declare(strict_types);

use HarmonyIO\Validation\Rule\Email\RfcEmailAddress;

(new RfcEmailAddress())->validate('test@example.com');
```

### Failure reasons

- `Type.String` when the validated value is not a string
- `Email.RfcEmailAddress` when the validated value is not a valid email address
