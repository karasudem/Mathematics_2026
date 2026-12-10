
## Question

**Exercise 11. An n-th Root**

Compute the limit:

lim (n -> infinity) nth_root(5^n + 2^n)

Explain which term dominates and how this situation differs from a polynomial quotient.

## Solution

We are given the sequence:

a_n = nth_root(5^n + 2^n)

We need to calculate its limit as n approaches infinity, identify the dominant term, and explain how this expression differs from a ratio of polynomials.

**Step 1: Identify the dominant term**

The expression inside the root contains two exponential terms:

5^n and 2^n

Both terms increase as n approaches infinity. However, their growth rates are different.

Since 5 is greater than 2, the term 5^n grows much faster than 2^n.

We can compare the two terms by considering their ratio:

2^n / 5^n = (2/5)^n

Since 0 < 2/5 < 1, we have:

lim (n -> infinity) (2/5)^n = 0

This shows that 2^n becomes negligible compared with 5^n as n approaches infinity.

Therefore, 5^n is the dominant term.

**Step 2: Rewrite the expression by factoring out the dominant term**

Starting with:

a_n = nth_root(5^n + 2^n)

Factor 5^n from the expression inside the root:

a_n = nth_root(5^n * (1 + 2^n/5^n))

Simplifying the fraction:

a_n = nth_root(5^n * (1 + (2/5)^n))

Using the property of nth roots:

a_n = 5 * nth_root(1 + (2/5)^n)

This form makes the dominant term easier to identify.

**Step 3: Evaluate the limit**

We know that:

lim (n -> infinity) (2/5)^n = 0

Therefore:

1 + (2/5)^n -> 1

Also, the n-th root of this factor approaches 1:

nth_root(1 + (2/5)^n) -> 1

Consequently:

lim (n -> infinity) a_n

= 5 * 1

= 5

Therefore:

lim (n -> infinity) nth_root(5^n + 2^n) = 5

**Step 4: Justify the result using the Squeeze Theorem**

We can also justify the limit rigorously using inequalities.

Since 5^n and 2^n are positive, and 2^n <= 5^n for positive integers n, we have:

5^n <= 5^n + 2^n <= 2 * 5^n

Taking the n-th root of all three expressions gives:

5 <= nth_root(5^n + 2^n) <= 5 * nth_root(2)

As n approaches infinity:

nth_root(2) -> 1

Therefore, the lower bound approaches 5 and the upper bound also approaches 5.

By the Squeeze Theorem:

lim (n -> infinity) nth_root(5^n + 2^n) = 5

This confirms the result obtained in the previous step.

**Step 5: Explain the difference from a polynomial quotient**

In a polynomial quotient, such as the expression studied in Exercise 2, the behavior of the limit is determined by comparing the degrees of the numerator and denominator.

For example:

- If the numerator has a smaller degree than the denominator, the limit is 0.
- If both degrees are equal, the limit is the ratio of the leading coefficients.
- If the numerator has a greater degree, the absolute value of the quotient grows without bound.

In this exercise, the expression contains exponential terms rather than polynomials.

For exponential expressions with positive bases, the term with the larger base grows faster as n approaches infinity.

Here, 5^n dominates 2^n because 5 is greater than 2.

After factoring out 5^n and taking the n-th root, the dominant term produces the final limit of 5.

Therefore, the main difference is that polynomial quotients are analyzed by comparing polynomial degrees, whereas exponential expressions are analyzed by comparing their bases.

## Conclusion

The limit of the given sequence is:

lim (n -> infinity) nth_root(5^n + 2^n) = 5

The term 5^n dominates 2^n because its base is larger. After factoring out 5^n, the remaining factor approaches 1 when the n-th root is taken.

The Squeeze Theorem also confirms that the limit is 5.

Unlike polynomial quotients, where the degrees of the polynomials determine the limiting behavior, this exercise is governed by the relative growth rates of exponential terms. The exponential term with the larger base dominates as n approaches infinity.
