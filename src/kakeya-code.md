# Rational area scorer for 128 triangles

The code below reads a JSON file with an `offsets` array of 128 decimal strings. It prints the area as a float and a fraction.

```python
import json, sys
from fractions import Fraction

N = 128

def parse_offsets(strs):
    return [Fraction(s) for s in strs]

def breakpoints(xs):
    s = [Fraction(j, N) for j in range(1, N + 1)] + [Fraction(j - 1, N) for j in range(1, N + 1)]
    c = list(xs) + [x + Fraction(1, N) for x in xs]
    bps = set()
    for i in range(len(c)):
        for k in range(i + 1, len(c)):
            ds = s[i] - s[k]
            if ds == 0:
                continue
            y = (c[k] - c[i]) / ds
            if 0 < y < 1:
                bps.add(y)
    return sorted(bps)

def union_len_exact(starts, w):
    L = w
    m = starts[0]
    for s in starts[1:]:
        if s > m:
            L += min(s - m, w)
            m = s
    return L

def area_exact(xs):
    bps = breakpoints(xs)
    ys = [Fraction(0)] + bps + [Fraction(1)]
    total = Fraction(0)
    for k in range(len(ys) - 1):
        y0, y1 = ys[k], ys[k + 1]
        mid = (y0 + y1) / 2
        w = (1 - mid) / N
        starts = sorted(x + (j + 1) * mid / N for j, x in enumerate(xs))
        total += union_len_exact(starts, w) * (y1 - y0)
    return total

if __name__ == "__main__":
    data = json.load(open(sys.argv[1]))
    xs = parse_offsets(data["offsets"])
    a = area_exact(xs)
    print(float(a))
    print(a)
```
