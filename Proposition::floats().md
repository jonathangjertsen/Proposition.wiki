# Syntax

    $proposition->given(Proposition::floats());

Provides a stream of random floats. Because most numbers are big while most interesting numbers are small, it starts out with small floats, then doubles its available range on each iteration. After the range has maxed out, it starts over.