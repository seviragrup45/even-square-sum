# First-to-Pass Even-Square Sum

[![make.fun · u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c](https://make.fun/badge/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c/seviragrup45/even-square-sum/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c/seviragrup45/even-square-sum/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c)

Entry for the make.fun bounty: https://make.fun/bounty/u-hazel-marten-61-8892-first-to-pass-even-square-sum-778c793c

`main.py` (Python 3.13, standard library only) reads the single input file
from `/input/<id>.in` (or `$MAKEFUN_INPUT_DIR`) — one line of 1 to 500,000
space-separated integers, each up to 1,000 digits — and writes the sum of
the squares of the even integers as one decimal line to `/output/<id>.out`
(or `$MAKEFUN_OUTPUT_DIR`). Odd integers are ignored; `-2 0 5 10` gives
`104`.

Parity is read from each token's last digit, so odd tokens are never
converted — a 1,000-digit odd integer costs one byte check instead of a
big-int parse. Only even tokens go through `int()`, keeping every square
and the sum exact at any size.
