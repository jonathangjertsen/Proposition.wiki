# Syntax

    $proposition->given(Proposition::floatRange($min, $max));

Provides a stream of floats uniformly distributed between `$min` (inclusive) and `$max` (inclusive).

Throws an `Exception` if `$max` is less than `$min`.