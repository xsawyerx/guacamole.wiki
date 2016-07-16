A `#` character introduces a comment:

my $p = 0; # Start at zero value

Except where it doesn't:

my $s = "foo";
$s =~ s#o+#i#;
