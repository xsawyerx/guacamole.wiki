(Not sure where to put this, but I need to get this out of my head.)

This lists all the stuff that perl might support but Standard Perl doesn't:

* Every piece of code can only be parsed in one single way - no ambiguity
* No HEREDOCs
* No inline POD (at least for now)
* The AST doesn't provide extra data when you interpolate inside strings
  * The complete value is returned even if it includes stuff like `@{[ free_form_code() ]}`
  * This might change in the future
* `qw<>` values are not split at the moment
  * They might be in the future, for convenience's sake
* `use` version numbers only support `v? ( [0-9]{1,3} \. )? ( [0-9]{1,3} \. )? [0-9]{1,3}`
  * No spaces allows in version numbers
* No nested delimiters in `q*` functions: `q( () )` or `qw< <...> >` will not work
* Only recognized delimiters are: `()`, `[]`, `{}`, `<>`, `//`, `!!`
  * This includes all `q*` functions: `q`, `qq`, `qw`, `qx`, `qr`
  * This includes regexes: `//`, `m//`, `s///`, `tr///`, `y//`, `split //`
* No spaces between `q*` functions and delimiters: `q <foo>` will not work, only `q<foo>`
* Hash keys do not auto-quote. `$hash{'key'}`, not `$hash{key}`
* All optional filehandle functions (`print` et. al.) use braces for filehandles: `print {$fh} ...`
* Indirect object notation is not allowed
  * `print STDERR ...` and `print {$fh} ...` are supported
* Barewords filehandles (other than `STDIN`, `STDOUT`, and `STDERR`) are not allowed
* Subroutines *must* use parenthesis: `foo($bar)`, not `foo $bar`
* Prototypes are parsed but do not change the parsing rules: `first( sub {...}, @foo )`, not `first {...} @foo`
  * We have an open GH issue for grammars introduced by users
* `Foo->bar()` will only refer to the class `Foo`, never to function `Foo()` - see above on subroutines requiring parenthesis
* Top-level statements cannot be ambiguous braces, only blocks:
  * `foo() { {} }` - block
  * `foo() { +{} }` - hashref
  * `foo() { return {} }` - hashref
* `_` in file ops is not supported
* No stringy `eval`
* No stringy `split`
* `given`/`when`/`default` are not supported
* Prototypes must be declared with `:prototype(...)`
* Parenthesis in subroutine declaration are considered subroutine signatures
* Subroutine signatures do not support placeholder (unnamed) variables, at least for now
* Namespaces cannot end with double colon, so `Foo::->bar()` will not work