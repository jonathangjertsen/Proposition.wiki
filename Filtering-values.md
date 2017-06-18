There will be no `filter`-like functionality in Proposition. Instead, you should do your filtering in the callback to `call`.

For example, if you want to exclude prime numbers, do:

    $proposition
        ->given(Proposition::integers())
        ->call(function($n) {
            if (is_prime($n)) {
                return;
            }

            // ...do your test on the remaining non-prime numbers
        });