## Syntax

    $proposition->given(Proposition::asciiStrings($max_len, $extended = false);

Provides a stream of ascii strings up to a length of `$max_len`. If `$extended` is true, the extended ascii codes will be used.

## String generator overview

### Char generators

* For general chars, use [[Proposition::chars()]].
* For alphanumeric chars, use [[Proposition::alphanumerics()]].
* For letters, use [[Proposition::letters()]].
* For uppercase letters, use [[Proposition::upperLetters()]].
* For lowercase letters, use [[Proposition::lowerLetters()]].
* For numeric chars, use [[Proposition::numerics()]].
* For hex chars, use [[Proposition::hexChars()]].
* For base64 chars, use [[Proposition::base64Chars()]].

### String generators

* For general strings, use [[Proposition::asciiStrings()]].
* For alphanumeric strings, use [[Proposition::alphanumericStrings()]].
* For letter strings, use [[Proposition::letterStrings()]].
* For uppercase strings, use [[Proposition::upperStrings()]].
* For lowercase strings, use [[Proposition::lowerStrings()]].
* For numeric strings, use [[Proposition::numericStrings()]].
* For hex strings, use [[Proposition::hexStrings()]].
* For base64 strings, use [[Proposition::base64Strings()]].
