## Syntax

    $proposition->given(Proposition::evilStrings())

Provides a stream of evil strings like `"* WHERE 1=1; --"` and `"<script>alert('xss')</script>"`.