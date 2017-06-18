# Syntax

    $proposition->given(Proposition::fixedLengthArray(Generator $generator, $array_size))

Provides a stream of arrays with length `$array_size` where the elements are provided by the `$generator`.

For arrays of arbitrary length up to a maximum size, use [[Proposition::arrays()]].