All subroutines have parameters in order to determine their arguments. No need for special cases like `return` anymore.

```perl
print("Statement");
return ();
do( sub { ... } );
```

Referencing and dereferencing of subroutines:

```perl
# proper array deref and call
$coderef->();

# postfix deref:
$coderef->&*;
goto $coderef->&*;

# retrieve ref (do not call):
\&subname;
goto \&subname;
```

Not supported:

```perl
# Dynamically calling without prototypes
&foo;

# dynamically call without prototypes (extra confusing)
&foo();

# double digil deref
&$coderef;
&{$coderef}
```

What about?

* Prototypes definitions, calls?