Fat comma has a lot of edge cases which aren't too "edge".

We can limit it to the following deterministic syntax:

```perl
# quoted key
'foo' => 'bar'

# subroutine key (possible arguments)
foo(...) => 'bar'

# constant key (no arguments)
+FOO  => 'bar'
```

Not supported:
```perl
# unquoted key
foo => 'bar';

# implicit subroutine call
foo
  => 'bar';
foo ,=> 'bar';

# stringify to "-foo"
-foo => 'bar'
```