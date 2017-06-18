# Syntax

    $proposition->given(Proposition::integerRange($min, $max));

Provides a stream of integers uniformly distributed between `$min` (inclusive) and `$max` (inclusive).

Throws an `Exception` if `$max` is less than `$min`.