# Best One Line of Python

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

Entry for the make.fun "Best One Line of Python" bounty.
