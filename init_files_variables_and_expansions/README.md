# Shell, init files, variables and expansions

- 0-alias: alias ls='rm -f *'
- 1-hello_you: echo "hello $(whoami)"
- 2-path: export PATH="$PATH:/action"
- 3-paths: echo "$PATH" | tr ':' '\n' | grep -c .
- 4-global_variables: printenv
- 5-local_variables: set
- 6-create_local_variable: BEST=School
- 7-create_global_variable: export BEST=School
- 8-true_knowledge: echo $((TRUEKNOWLEDGE + 128))
- 9-divide_and_rule: echo $((POWER / DIVIDE))
- 10-love_exponent_breath: echo $((BREATH ** LOVE))
- 11-binary_to_decimal: echo $((2#$BINARY))
- 12-combinations: echo {a..z}{a..z} | tr ' ' '\n' | grep -v oo
- 13-print_float: printf "%.2f\n" "$NUM"
- 14-decimal_to_hexadecimal: printf "%x\n" "$DECIMAL"
