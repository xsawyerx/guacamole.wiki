All subroutines have parameters in order to determine their arguments.

```perl
print("Statement");
do( sub { ... } );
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

Method call
--

Calling a method on a bare word is ambiguous: bare word may represent a subroutine or package.

```perl
use ExportsFoo;
Foo->Method; # perl calls sub Foo, then Method on the result
Bar->Method; # perl calls Method on package Bar.
```

To make this unambiguous we:
- require parens after sub calls;
- require `::` after bare word;
- accept string as a package name.

```perl
Foo::Bar->new(); # not ok
Foo::Bar::->new(); # ok, always package
"Foo::Bar"->new(); # ok, always package
Foo::Bar()->new(); # ok, always subroutine

+Foo::Bar->new(); # not ok, plus does not help to disambiguate Foo::Bar
-Foo::Bar->new(); # not ok, neither does minus
```

What about?

* Prototypes definitions, calls?