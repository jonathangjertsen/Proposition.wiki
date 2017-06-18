# Syntax

    $proposition->given(Proposition::stream(function() {
        // ... do something to produce a value and return it
    });

Then when you use [[Proposition::call()]], it will give you a stream of values returned by that function. If the input is not a callable, it will simply yield the value each time.

If you need to pass arguments into the function, do it like this:

    $proposition->given(Proposition::stream(function($arg1, $arg2) {
        // ... do something with the arguments to produce a value and return it
    }, $arg_val_1, $arg_val_2);
