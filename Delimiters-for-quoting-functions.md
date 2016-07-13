There is a wide array of delimiters available for quoting functions (`q`, `qq`, `qw`, `qx`) or regexp functions (`m`, `s`, `qr`). Instead I recommend to use a subset of them.

```perl
q();
q<>;
q{};
q!!;
```

Maybe:

```perl
q//;
```