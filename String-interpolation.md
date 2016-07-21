```perl
${a}               # not ok, a bare word
${a()}             # ok
${+a}              # not ok
${+a()}            # ok
"$a"               # ok
"${a}_foo"         # ok, maybe
"${a()}"           # not ok
"${foo->bar}"      # not ok
"@{[random code]}" # not ok