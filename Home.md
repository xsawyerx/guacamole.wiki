If we could have a Perl subset that could be parsed in a more deterministic way, what would it look like?

Key differences:

* Every piece of code can only be parsed in one single way - no ambiguity
* No HEREDOCs
* The AST doesn't provide extra data when you interpolate inside strings
  * You receive the content of the quoted-string as-is
  * This means `"$foo"` will return `"$foo"` as a string, without telling you of any variables inside it
  * This might change in the future
* `qw<>` values are not split at the moment
  * You receive the content of `qw` as-is
  * They might be in the future, for convenience's sake
* `use` version numbers only support `v? ( [0-9]{1,3} \. )? ( [0-9]{1,3} \. )? [0-9]{1,3}`
  * No spaces allows in version numbers
* No nested delimiters in `q*` functions: `q( () )` or `qw< <...> >` will not work
  * You can escape them: `q< \< \> >`
* The only recognized delimiters for q-like values are: `()`, `[]`, `{}`, `<>`, `//`, `!!`
  * This includes all `q*` values: `q`, `qq`, `qw`, `qx`, `qr`
  * This includes regexes: `//`, `m//`, `s///`, `tr///`, `y///`, `split //`
* No spaces between q-like values and delimiters: `q <foo>` will not work, only `q<foo>`
  * This includes parenthesis: `q()` will work, `q ()` will fail
  * This includes all q-like values: `q()`, `qq()`, `qw()`, `qx()`, `qr()`, `m()`, `s()()`, `tr()()`, `y()()`
* Strings are never auto-quoted: `$hash{'key'}`, not `$hash{key}`
* All optional filehandle functions (`print` et. al.) use braces for filehandles: `print {$fh} ...`
* Indirect object notation is not allowed
  * `print STDERR ...`, `print STDERR ...`, `print {$fh} ...` are supported
* Barewords filehandles are not allowed
  * Except: `STDIN`, `STDOUT`, `STDERR`, `ARGV`, `ARGVOUT`, `DATA`
* Subroutines *must* use parenthesis: `foo($bar)`, not `foo $bar`
  * Methods are exempt from this. `Foo->bar` works, so does `Foo->bar->baz`.
* Prototypes do not change the parsing rules: `first( sub {...}, @foo )`, not `first {...} @foo`
  * We have an open GH issue allowing users to extend the grammar
* All subroutines are expected to be one of the following:
  * `SUB_NAME { SUB_CONTENT }`
  * `SUB_NAME ATTRIBUTES { SUB_CONTENT }`
  * `SUB_NAME SIGNATURE { SUB_CONTENT }`
  * `SUB_NAME ATTRIBUTES SIGNATURE { SUB_CONTENT }`
* Prototypes must be declared with `:prototype(...)`
  * Parenthesis in subroutine declaration are considered subroutine signatures
* Subroutine signatures do not support placeholder (unnamed) variables, at least for now
* `Foo->bar()` will only refer to the class `Foo`, never to function `Foo()` - see above on subroutines requiring parenthesis
* Top-level statements cannot be ambiguous braces, only blocks:
  * `foo() { {} }` - block
  * `foo() { +{} }` - hashref
  * `foo() { return {} }` - hashref
* `_` in file ops is not supported
* No stringy `eval`
* `given`/`when`/`default` are not supported
* Namespaces cannot end with a double colon, so `Foo::->bar()` will not work
* Prefixed dereferencing is only supported with braces
  * `@{$foo}` will work, `@$foo` will not
  * Postfix dereferencing is also supported
* `map` that attempts to return a pair must use parenthesis
  * `map { ( $_ => 1 ) }, @foo`, not `map { $_ => 1 }, @foo`
* Cascading `?:` must use parenthesis to turn it into an expression
  * `$foo ? $bar : $baz ? $quux : $quuz` will not work because it won't know where the expression is
  * `$foo ? $bar : ( $baz ? $quux : $quuz )` should be used instead
* `${f}` will not work because `f` is a bareword