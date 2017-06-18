## Syntax

    $proposition->given(Proposition::combine($generator1, $generator2, ..., $generatorN));

Provides values which have a 1/N probability of coming from `$generator1`, 1/N probability of coming from `$generator2`, and so on.

For a weighted probability distribution, use [[Proposition::weightedCombine()]].