
## Question

**Exercise 3. A Square Root and Removing an Indeterminate Form**

Compute the limit:

lim (n -> infinity) (sqrt(n^2 + 5n) - n).

Use the conjugate expression and explain why the transformation removes the difficulty.

## Solution

We are given the sequence:

a_n = sqrt(n^2 + 5n) - n

We need to calculate its limit as n approaches infinity.

**Step 1: Identify the difficulty**

Consider the two terms in the expression:

sqrt(n^2 + 5n) and n.

As n approaches infinity, both terms approach positive infinity.

Therefore, the original expression has the indeterminate form:

+infinity - infinity

We cannot determine the limit by simply subtracting the limits of these two terms.

To solve this problem, we use the conjugate expression to transform the original expression into an equivalent form that is easier to evaluate.

**Step 2: Multiply by the conjugate expression**

The conjugate of sqrt(n^2 + 5n) - n is sqrt(n^2 + 5n) + n.

Multiply the expression by this conjugate divided by itself:

a_n = (sqrt(n^2 + 5n) - n) * (sqrt(n^2 + 5n) + n) / (sqrt(n^2 + 5n) + n)

Using the difference of squares identity:

(a - b)(a + b) = a^2 - b^2

we obtain:

a_n = ((n^2 + 5n) - n^2) / (sqrt(n^2 + 5n) + n)

Simplifying the numerator:

a_n = 5n / (sqrt(n^2 + 5n) + n)

**Step 3: Divide the numerator and denominator by n**

Since n approaches positive infinity, n is positive for sufficiently large n.

We can therefore factor n out of the square root:

sqrt(n^2 + 5n) = n * sqrt(1 + 5/n)

Substituting this into the expression:

a_n = 5n / (n * sqrt(1 + 5/n) + n)

Factor n out of the denominator:

a_n = 5n / (n * (sqrt(1 + 5/n) + 1))

Cancel n from the numerator and denominator:

a_n = 5 / (sqrt(1 + 5/n) + 1)

**Step 4: Evaluate the limit**

As n approaches infinity:

5/n -> 0

Therefore:

sqrt(1 + 5/n) -> sqrt(1 + 0)

= sqrt(1)

= 1

Substituting this into the simplified expression:

lim (n -> infinity) a_n

= 5 / (1 + 1)

= 5/2

Thus, the limit of the sequence is 5/2.

**Step 5: Explain why the conjugate transformation removes the difficulty**

The original expression contains the difference between two quantities that both approach positive infinity:

sqrt(n^2 + 5n) - n

This produces the indeterminate form infinity minus infinity, which cannot be evaluated directly.

Multiplying by the conjugate allows us to use the difference of squares identity:

(sqrt(n^2 + 5n) - n)(sqrt(n^2 + 5n) + n)

= (n^2 + 5n) - n^2

= 5n

This eliminates the square root from the numerator and simplifies the expression.

After dividing the numerator and denominator by n, the expression becomes:

5 / (sqrt(1 + 5/n) + 1)

Now the limit can be evaluated directly because the denominator approaches 2, which is a nonzero number.

Therefore, rationalizing the expression removes the indeterminate form and makes the limit straightforward to calculate.

## Conclusion

The limit of the given sequence is:

lim (n -> infinity) (sqrt(n^2 + 5n) - n) = 5/2

The conjugate expression transforms the original difference of two quantities approaching infinity into a simpler equivalent expression.

By using the difference of squares identity and dividing by n, we obtain an expression whose limit can be evaluated directly.

Hence, the sequence converges to 5/2.
