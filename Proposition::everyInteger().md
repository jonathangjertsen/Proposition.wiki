# Syntax

    $proposition->given(Proposition::everyInteger($min, $max));

Provides a stream with every integer between `$min` (inclusive) and `$max` (inclusive).

Throws an `Exception` if `$max` is less than `$min`.
