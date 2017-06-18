There will be no `map`-like functionality in Proposition. Instead, you should do your mappings in the callback to `call`.

For example, if your mapping function is the fibonnaci numbers, just do

    $proposition
        ->given(Proposition::integers())
        ->call(function($n) {
            $fib = nth_fibonacci_number($n);

            // ...do your test on $fib
        });