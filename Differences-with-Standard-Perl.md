(Not sure where to put this, but I need to get this out of my head.)

This lists all the stuff that perl might support but Standard Perl doesn't:

* Every piece of code can only be parsed in one single way - no ambiguity
* No HEREDOCs
* No inline POD (for now)
* `use` version numbers only support `v? ( [0-9]{1,3} \. )? ( [0-9]{1,3} \. )? [0-9]{1,3}`
  * No spaces allows in version numbers
* No nested delimiters in q* functions: `q( () )` will not work
* Delimiters for `q*` functions are: `()`, `[]`, `{}`, `<>`, `//`, `!!`
* No spaces between `q*` functions and delimiters
* All optional filehandle functions (`print` et. al.) use braces for filehandles: `print {$fh} ...`
* Indirect object notation is not allowed (`print STDERR ...` and `print {$fh} ...` are supported)
* Barewords (other than `STDIN`, `STDOUT`, and `STDERR`) and class names are not allowed unless keywords
* Subroutines *must* use parenthesis: `foo($bar)`, not `foo $bar`
* Prototypes are parsed but do not change the parsing rules: `first( sub {...}, @foo )`
  * We have an open GH issue for grammars introduced by users
* `Foo->bar()` will only refer to the class `Foo`, never to function `Foo()` - see above on subroutines requiring parenthesis
* Top-level statements cannot be ambiguous braces, only blocks:
  * `foo() { {} }` - block
  * `foo() { +{} }` - hashref
  * `foo() { return {} } - hashref
* `_` in file ops is not recognized
* No stringy `eval`
* No stringy `split`
* `given`/`when`/`default` are not supported