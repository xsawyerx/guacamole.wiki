A `#` character introduces a comment:

```perl
my $p = 0; # Start at zero value
```

Except where it doesn't:

```perl
my $s = "foo";
$s =~ s#o+#i#;
```

This is insane; the tokenizer is usually able to deal with comments!
