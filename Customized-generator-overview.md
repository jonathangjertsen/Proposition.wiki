* To get an infinite stream of values created by a function, use [[Proposition::stream()]].
* To get an infinite stream of the same value, use [[Proposition::stream()]], but provide a value instead of a function.
* To get values that may come from multiple other generators, use [[Proposition::combine()]], or put the generators in an array and provide that as an argument to [[given()|Proposition::given()]].
* To get values that may come from multiple other generators, with a user-defined probability distribution, use [[Proposition::weightedCombine()]].
* To shuffle the values from another generator, use [[Proposition::reshuffle()]]. Note: [[given()|Proposition::given()]] already does this by default.