There is a wide array of delimiters available for quoting functions (`q`, `qq`, `qw`, `qx`) or regexp functions (`m`, `s`, `qr`). The problem lies mostly in being able to use letters as well, other than just characters.

These are fine:

```perl
q();
q<>;
q{};
q!!;
qr//
```

These will work, but I'd rather not use them:

```perl
q Z hello Z;
```

The following are confusing and trigger a warning in Perl:

```perl
qq( blah blah #blah );
```

Which is why I think we should also avoid:

```perl
qq# something #;
```