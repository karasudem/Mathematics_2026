
## Question

**Exercise 7. Limit at a Point and Canceling a Factor**

Compute the limit:

lim (x -> 3) (x^2 - 4x + 3) / (x - 3).

Explain why the function value at x = 3 is not needed to compute the limit.

## Solution

We are given the function:

f(x) = (x^2 - 4x + 3) / (x - 3)

We need to calculate its limit as x approaches 3 and explain why the function does not need to be defined at x = 3 for the limit to exist.

**Step 1: Direct substitution**

First, substitute x = 3 into the numerator and denominator.

Numerator:

3^2 - 4(3) + 3 = 9 - 12 + 3 = 0

Denominator:

3 - 3 = 0

Therefore, direct substitution gives:

0/0

This is an indeterminate form. It does not mean that the limit does not exist. Instead, it indicates that we need to simplify the expression before evaluating the limit.

**Step 2: Factor the numerator**

We need to factor the quadratic expression:

x^2 - 4x + 3

We look for two numbers whose product is 3 and whose sum is -4.

These numbers are -1 and -3.

Therefore:

x^2 - 4x + 3 = (x - 1)(x - 3)

Substituting this factorization into the original expression gives:

f(x) = ((x - 1)(x - 3)) / (x - 3)

**Step 3: Cancel the common factor**

For x not equal to 3, we can cancel the common factor (x - 3):

f(x) = x - 1, for x not equal to 3.

This simplification is valid for all x in the domain of the original function except x = 3.

Although the original expression is undefined at x = 3, the simplified expression can be used to calculate the limit as x approaches 3.

**Step 4: Evaluate the limit**

Using the simplified expression:

lim (x -> 3) (x^2 - 4x + 3) / (x - 3)

= lim (x -> 3) (x - 1)

Since x - 1 is a continuous function, we can substitute x = 3 directly:

= 3 - 1

= 2

Therefore:

lim (x -> 3) (x^2 - 4x + 3) / (x - 3) = 2

**Step 5: Explain why the function value at x = 3 is not needed**

The limit describes the behavior of a function as x approaches a particular point. It does not depend on the actual value of the function at that point.

In this exercise, the original function is undefined at x = 3 because its denominator becomes zero.

However, for every x not equal to 3, the original expression simplifies to:

f(x) = x - 1

As x approaches 3 from both the left and the right, the values of x - 1 approach 2.

Therefore, the limit exists even though the original function is not defined at x = 3.

This illustrates an important distinction:

- The function value f(3) is undefined.
- The limit as x approaches 3 exists and equals 2.

The limit depends on the behavior of the function near the point, not on its value at the point itself.

## Conclusion

The limit of the given function is:

lim (x -> 3) (x^2 - 4x + 3) / (x - 3) = 2

By factoring the numerator and canceling the common factor (x - 3), the original expression simplifies to x - 1 for x not equal to 3.

Although the original function is undefined at x = 3, its limit exists because the function approaches 2 from both sides.

Therefore, the value of a function at a particular point is not necessary for determining its limit at that point.
