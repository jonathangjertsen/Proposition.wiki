## Syntax

    $proposition->given(Proposition::base64Chars($url_variant= false));

Provides a stream of base 64 chars. If `$url_variant` is true, the numbers 10-15 are represented as a-f, otherwise they are represented as A-F.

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
