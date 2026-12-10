
## Question

**Exercise 1. Dominant Terms in a Sequence**

Compute the limit:

lim (n -> infinity) (4n^2 - 3n + 1) / (2n^2 + 5n - 7).

Explain why the highest-degree terms determine the result.

## Solution

We are given the sequence:

a_n = (4n^2 - 3n + 1) / (2n^2 + 5n - 7)

Our goal is to determine the limit of this sequence as n approaches infinity and explain the role of the highest-degree terms.

**Step 1: Identify the degrees of the numerator and denominator**

The numerator is:

4n^2 - 3n + 1

Its highest degree is 2, and its leading coefficient is 4.

The denominator is:

2n^2 + 5n - 7

Its highest degree is also 2, and its leading coefficient is 2.

Since the numerator and denominator have the same degree, we expect the limit to be the ratio of their leading coefficients. We can verify this directly by dividing both expressions by n^2.

**Step 2: Divide the numerator and denominator by n^2**

Since n^2 is the highest power appearing in both polynomials, divide every term in the numerator and denominator by n^2:

a_n = (4n^2/n^2 - 3n/n^2 + 1/n^2) / (2n^2/n^2 + 5n/n^2 - 7/n^2)

Simplifying each term:

a_n = (4 - 3/n + 1/n^2) / (2 + 5/n - 7/n^2)

**Step 3: Apply the limit laws**

As n approaches infinity, the following limits are equal to zero:

lim (n -> infinity) 1/n = 0

lim (n -> infinity) 1/n^2 = 0

Therefore:

lim (n -> infinity) 3/n = 0

lim (n -> infinity) 1/n^2 = 0

lim (n -> infinity) 5/n = 0

lim (n -> infinity) 7/n^2 = 0

Substituting these values into the expression gives:

lim (n -> infinity) a_n
= (4 - 0 + 0) / (2 + 0 - 0)

= 4/2

= 2

The denominator approaches 2, which is not zero. Therefore, the quotient limit law can be applied.

**Step 4: Explain the role of the highest-degree terms**

The highest-degree terms determine the limit because they grow faster than all the lower-degree terms as n approaches infinity.

In this example, the quadratic terms are 4n^2 and 2n^2. The linear and constant terms become insignificant in comparison.

This can be seen by dividing the numerator and denominator by n^2. Every lower-degree term then approaches zero:

3/n -> 0

1/n^2 -> 0

5/n -> 0

7/n^2 -> 0

Consequently, only the leading coefficients remain in the limit:

4/2 = 2

Thus, when the numerator and denominator are polynomials of the same degree, their ratio approaches the ratio of their leading coefficients.

## Conclusion

The limit of the given sequence is:

lim (n -> infinity) (4n^2 - 3n + 1) / (2n^2 + 5n - 7) = 2

The numerator and denominator both have degree 2. As n approaches infinity, the lower-degree terms become negligible compared with the quadratic terms. Therefore, the limit is determined by the ratio of the leading coefficients:

4/2 = 2

Hence, the sequence converges to 2.
