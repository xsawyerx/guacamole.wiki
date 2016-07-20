All subroutines have parameters in order to determine their arguments.

```perl
print("Statement");
do( sub { ... } );
```

FIXME: add prose
```perl
Foo::Bar->new(); # not ok, need to look at 'Bar' definition to know
Foo::Bar::->new(); # ok, always package
"Foo::Bar"->new(); # ok, always package
Foo::Bar()->new(); # ok, always subroutine
+Foo::Bar->new(); # not ok, plus does not help to disambiguate Bar
-Foo::Bar->new(); # not ok, neither does this
```

Referencing and dereferencing of subroutines:

```perl
# proper subroutine deref and call
$coderef->();

# postfix deref:
$coderef->&*;
goto $coderef->&*;

# by name
\&subname;
goto \&subname;
```

Not supported:

```perl
# Dynamically calling without prototypes
&foo;

# dynamically call without prototypes (extra confusing)
&foo();

# double sigil deref
&$coderef;
&{$coderef}
```

`return` is a special case which consumed everything until the last closing parenthesis:

```perl
foo(1, return(2, 3), 4); # returns (2, 3, 4)
```

Instead, only allow `return` as a stand-alone statement with a pair of top-level parenthesis around arguments:

```perl
return(1, 2);     # ok
return(1, 2), 3;  # not ok
return(@foo);     # ok
return @foo;      # not ok
foo(1, return 2); # not ok
```

(`package` keyword is not allowed in expressions, so it seems there is precedent for stand-alone statement operators like this already.)

What about?

* Prototypes definitions, calls?