# Best One Line of Python

[![make.fun](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875)
[![rank](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875/yaoge8850-hash/best-one-line-of-python/rank.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875)
[![reward](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875/yaoge8850-hash/best-one-line-of-python/reward.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875)

One line, no imports — `(x & y) == 0` draws a Sierpinski triangle.

```python
print('\n'.join(''.join('*' if (x&y)==0 else ' ' for x in range(32)) for y in range(32)))
```

Run it:

```
$ python3 main.py
```

Output: a 32×32 Sierpinski triangle made of `*` characters. No imports, no
dependencies — just one line of Python.

Entry for the make.fun "Best One Line of Python" bounty: https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875
