## Syntax

    $proposition->given(Proposition::weightedCombine($descriptor1,  $descriptor2, ..., $descriptorN));

Each `$descriptor` should be an array like: `['weight' => float|int, 'generator' => Generator]`. It will then provide values from each `$descriptor['generator']` with probability `$descriptor['weight']` divided by the sum of all the weights.

Weights can be any non-negative number. An exception will be thrown if any of the weights are less than 0.