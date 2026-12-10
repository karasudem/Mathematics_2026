
## Question

**Exercise 8. A Square Root in a Function Limit**

Compute the limit:

lim (x -> 4) (sqrt(x) - 2) / (x - 4)

by rationalizing the numerator. Compare the method with Exercise 3.

## Solution

We are given the function:

f(x) = (sqrt(x) - 2) / (x - 4)

We need to calculate its limit as x approaches 4 by using the conjugate expression and compare this method with the one used in Exercise 3.

**Step 1: Direct substitution**

First, substitute x = 4 into the numerator and denominator.

Numerator:

sqrt(4) - 2 = 2 - 2 = 0

Denominator:

4 - 4 = 0

Therefore, direct substitution gives:

0/0

This is an indeterminate form. It means that we cannot determine the limit directly and need to simplify the expression first.

**Step 2: Multiply by the conjugate expression**

The conjugate of sqrt(x) - 2 is sqrt(x) + 2.

Multiply the numerator and denominator by this conjugate:

f(x) = [(sqrt(x) - 2)(sqrt(x) + 2)] / [(x - 4)(sqrt(x) + 2)]

Using the difference of squares identity:

(a - b)(a + b) = a^2 - b^2

we obtain:

f(x) = (x - 4) / [(x - 4)(sqrt(x) + 2)]

**Step 3: Cancel the common factor**

For x not equal to 4, we can cancel the common factor (x - 4):

f(x) = 1 / (sqrt(x) + 2)

This simplified expression is equivalent to the original function for x not equal to 4.

It is now possible to evaluate the limit by direct substitution.

**Step 4: Evaluate the limit**

Using the simplified expression:

lim (x -> 4) (sqrt(x) - 2) / (x - 4)

= lim (x -> 4) 1 / (sqrt(x) + 2)

Since the square root function is continuous at x = 4, we can substitute x = 4 directly:

= 1 / (sqrt(4) + 2)

= 1 / (2 + 2)

= 1/4

Therefore:

lim (x -> 4) (sqrt(x) - 2) / (x - 4) = 1/4

**Step 5: Compare the method with Exercise 3**

In Exercise 3, we calculated the limit of the sequence:

a_n = sqrt(n^2 + 5n) - n

Both expressions initially involved a difference containing a square root and required rationalization using the conjugate expression.

However, there are some differences between the two exercises:

- In Exercise 3, the variable n approached infinity, while in this exercise, the variable x approaches the finite value 4.
- In Exercise 3, multiplying by the conjugate simplified the difference of two terms that both approached infinity.
- In this exercise, multiplying by the conjugate produces a common factor (x - 4), which can be canceled for x not equal to 4.
- In both exercises, the conjugate transformation removes the difficulty and produces an equivalent expression that is easier to evaluate.

The main idea is the same: rationalizing an expression can eliminate an indeterminate form and make the limit easier to calculate.

## Conclusion

The limit of the given function is:

lim (x -> 4) (sqrt(x) - 2) / (x - 4) = 1/4

By multiplying the numerator and denominator by the conjugate expression, the difference of squares identity produces a common factor of (x - 4). After canceling this factor for x not equal to 4, the expression becomes 1 / (sqrt(x) + 2).

Substituting x = 4 into the simplified expression gives the final result of 1/4.

The method is similar to Exercise 3 because both problems use rationalization to remove an indeterminate form, although the variables approach different values.
