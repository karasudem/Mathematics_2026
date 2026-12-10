
## Question

**Exercise 2. Different Growth Rates**

Compute the following limits:

1. lim (n -> infinity) (3n + 1) / (n^2 + 4)

2. lim (n -> infinity) (2n^3 - n) / (5n^2 + 1)

Compare the two results and formulate a general observation about the degrees of the numerator and denominator.

## Solution

We are given two limits involving ratios of polynomials. To solve them, we will compare the degrees of the numerator and denominator and use the dominant terms to determine the behavior of each expression as n approaches infinity.

**Part 1: Calculate the first limit**

We need to evaluate:

lim (n -> infinity) (3n + 1) / (n^2 + 4)

The numerator is a polynomial of degree 1, while the denominator is a polynomial of degree 2.

Since the denominator has a higher degree, it grows faster than the numerator as n approaches infinity.

To calculate the limit, divide every term in the numerator and denominator by n^2, which is the highest power of n in the expression:

(3n + 1) / (n^2 + 4)

= (3n/n^2 + 1/n^2) / (n^2/n^2 + 4/n^2)

Simplifying:

= (3/n + 1/n^2) / (1 + 4/n^2)

As n approaches infinity, the following terms approach zero:

3/n -> 0

1/n^2 -> 0

4/n^2 -> 0

Applying the limit laws:

lim (n -> infinity) (3n + 1) / (n^2 + 4)

= (0 + 0) / (1 + 0)

= 0

Therefore, the first sequence converges to 0.

**Part 2: Calculate the second limit**

We need to evaluate:

lim (n -> infinity) (2n^3 - n) / (5n^2 + 1)

The numerator is a polynomial of degree 3, while the denominator is a polynomial of degree 2.

In this case, the numerator has a higher degree and therefore grows faster than the denominator.

Divide every term in the numerator and denominator by n^2:

(2n^3 - n) / (5n^2 + 1)

= (2n^3/n^2 - n/n^2) / (5n^2/n^2 + 1/n^2)

Simplifying:

= (2n - 1/n) / (5 + 1/n^2)

Now consider the behavior of the numerator and denominator separately.

As n approaches infinity:

2n -> +infinity

1/n -> 0

1/n^2 -> 0

Therefore, the numerator satisfies:

2n - 1/n -> +infinity

The denominator satisfies:

5 + 1/n^2 -> 5

Since the denominator approaches the positive constant 5, while the numerator approaches positive infinity, their quotient also approaches positive infinity.

Thus:

lim (n -> infinity) (2n^3 - n) / (5n^2 + 1) = +infinity

The second sequence does not converge to a finite real number; it diverges to positive infinity.

**Part 3: Compare the results and formulate a general observation**

The two limits demonstrate how the degrees of the numerator and denominator determine the behavior of a ratio of polynomials.

In the first limit:

- The numerator has degree 1.
- The denominator has degree 2.
- The denominator grows faster than the numerator.
- Consequently, the ratio approaches 0.

In the second limit:

- The numerator has degree 3.
- The denominator has degree 2.
- The numerator grows faster than the denominator.
- Since both leading coefficients are positive, the ratio approaches positive infinity.

From these examples, we can formulate the following general rules for ratios of polynomials as n approaches positive infinity:

1. If the degree of the numerator is smaller than the degree of the denominator, the limit is 0.

2. If the degrees of the numerator and denominator are equal, the limit equals the ratio of their leading coefficients.

3. If the degree of the numerator is greater than the degree of the denominator, the absolute value of the ratio grows without bound. The sign of the divergence is determined by the ratio of the leading coefficients.

These rules follow from the fact that the highest-degree terms dominate the behavior of polynomials as n becomes very large. All lower-degree terms become negligible in comparison.

## Conclusion

The first limit is:

lim (n -> infinity) (3n + 1) / (n^2 + 4) = 0

The second limit is:

lim (n -> infinity) (2n^3 - n) / (5n^2 + 1) = +infinity

The first sequence converges to zero because the denominator has a higher degree than the numerator. The second sequence diverges to positive infinity because the numerator has a higher degree and both leading coefficients are positive.

Therefore, the relative degrees of the numerator and denominator determine the behavior of polynomial ratios as n approaches infinity. The dominant terms provide the essential information needed to evaluate these limits.
