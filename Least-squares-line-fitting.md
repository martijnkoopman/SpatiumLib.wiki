Fit a line through a set of points while minimizing the sum of the squares of the residuals.

The line is defined by equation: `y = ax + b`

We wish to calculate `a` (slope) and `b` (y-intercept).

**Points**
```
X Y
2 20
6 18
20 10
30 6
40 2
```

# Code
```
spatium::Matrix A = {
  { 2, 1 },
};
```
