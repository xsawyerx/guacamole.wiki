Fat comma has a lot of edge cases which aren't too "edge".

We can limit it to the following deterministic syntax:

```
# quoted key
'foo' => 'bar'

# subroutine key (possible arguments)
foo(...) => 'bar'

# constant key (no arguments)
+FOO  => 'bar'
```

Any call other than these (*including* unquoted key) is not supported.