# Method page: exact scoring and kink search

## Rational area calculation

At height y in [0,1] the horizontal section of triangle j is the interval
[x_j + (j/128)y, x_j + 1/128 + ((j-1)/128)y]; every interval at a given y has the same
width w(y) = (1-y)/128. The union length L(y) equals w plus the sum of "effective gaps"
min(max(0, gap), w) between consecutive sorted left endpoints, where each gap is measured
against the running maximum. Both endpoint families are lines in y, so the set of heights
where two endpoints cross is a finite rational set; between consecutive crossings L(y)
is affine, and the exact area is the slabwise sum (midpoint value times slab width) in
rational arithmetic as shown in `src/kakeya-code.md`.

## Search limits

Testing individual and paired changes did not establish an improvement. The integrand is affine in height between crossings, which justifies the area calculation for fixed offsets. This does not prove that area is piecewise linear as a function of the offsets.
