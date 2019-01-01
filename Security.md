## TOC

- [NotPwnedPassword](#notpwnedpassword)

## NotPwnedPassword

Validates the input (`string`) against the list of pwned passwords of the [HIBP service](https://haveibeenpwned.com/). If the number of hits exceeds the threshold (`int`)this validator will fail.

### Version information

Available since: 1.0.0

### Usage

```php
<?php declare(strict_types);

use HarmonyIO\Validation\Rule\Security\NotPwnedPassword;

(new NotPwnedPassword(6))->validate('password');
```

### Failure reasons

- `Type.String` when the validated value is not a string
- `Security.NotPwnedPassword` when the validated value has been mentioned in the HIBP database more than threshold number of times
