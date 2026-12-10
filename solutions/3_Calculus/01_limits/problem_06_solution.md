
## Question

**Exercise 6. From a Sequence to a Function — Limit at Infinity**

Compute the limit:

lim (x -> infinity) (3x^2 - x + 1) / (5x^2 + 4x - 2).

Compare the method with Exercise 1. Explain what changes when n is replaced by a real variable x and what remains the same.

## Solution

We are given the function:

f(x) = (3x^2 - x + 1) / (5x^2 + 4x - 2)

We need to calculate its limit as x approaches infinity and compare the method with the one used in Exercise 1.

**Step 1: Identify the dominant terms**

The numerator is:

3x^2 - x + 1

The denominator is:

5x^2 + 4x - 2

Both the numerator and denominator are polynomials of degree 2.

The leading term in the numerator is 3x^2, while the leading term in the denominator is 5x^2.

Since both polynomials have the same degree, we expect the limit to equal the ratio of their leading coefficients.

**Step 2: Divide the numerator and denominator by x^2**

Divide every term in the numerator and denominator by x^2:

f(x) = (3x^2/x^2 - x/x^2 + 1/x^2) / (5x^2/x^2 + 4x/x^2 - 2/x^2)

Simplifying:

f(x) = (3 - 1/x + 1/x^2) / (5 + 4/x - 2/x^2)

**Step 3: Evaluate the limit**

As x approaches infinity:

1/x -> 0

1/x^2 -> 0

4/x -> 0

2/x^2 -> 0

Applying the limit laws:

lim (x -> infinity) f(x)

= (3 - 0 + 0) / (5 + 0 - 0)

= 3/5

The denominator approaches 5, which is nonzero. Therefore, the quotient limit law can be applied.

Hence:

lim (x -> infinity) (3x^2 - x + 1) / (5x^2 + 4x - 2) = 3/5

**Step 4: Compare the method with Exercise 1**

In Exercise 1, we calculated the limit of a sequence:

a_n = (4n^2 - 3n + 1) / (2n^2 + 5n - 7)

We divided the numerator and denominator by n^2 because it was the highest power in both polynomials.

The same method is used in this exercise. We divide the numerator and denominator by x^2 because it is the highest power of x.

The main difference is the variable:

- In Exercise 1, n represents a natural number, and the sequence is examined as n approaches infinity.
- In this exercise, x represents a real variable, and the function is examined as x approaches positive infinity.

Although the variables belong to different sets, the algebraic method remains the same.

In both cases, the highest-degree terms determine the limit because all lower-degree terms become negligible after dividing by the highest power of the variable.

**Step 5: Explain what changes and what remains the same**

What changes:

The sequence in Exercise 1 is defined for natural-number values of n, while the function in this exercise is defined for real values of x wherever its denominator is nonzero.

A sequence is examined only at integer values, whereas a function can be examined at real values.

What remains the same:

- The limit is calculated as the variable approaches positive infinity.
- The highest-degree terms dominate the behavior of the expression.
- Dividing the numerator and denominator by the highest power simplifies the expression.
- All terms with lower powers approach zero.
- When the numerator and denominator have the same degree, the limit is the ratio of their leading coefficients.

Therefore, the method used for sequences can also be applied to rational functions at infinity.

## Conclusion

The limit of the given function is:

lim (x -> infinity) (3x^2 - x + 1) / (5x^2 + 4x - 2) = 3/5

The numerator and denominator both have degree 2. After dividing by x^2, all lower-degree terms approach zero, leaving only the leading coefficients.

The method is the same as in Exercise 1. The main difference is that Exercise 1 uses a natural-number variable n, while this exercise uses a real variable x. However, the principle of dominant terms remains unchanged.
