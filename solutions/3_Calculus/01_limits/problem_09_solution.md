
## Question

**Exercise 9. One-Sided Limits and an Asymptote**

Analyze the left-hand and right-hand limits of the function:

f(x) = 1 / (x - 2)

as x approaches 2.

Does the two-sided limit exist? Interpret the result on a sketch and identify the vertical asymptote.

## Solution

We are given the function:

f(x) = 1 / (x - 2)

We need to examine the behavior of the function as x approaches 2 from the left and from the right, determine whether the two-sided limit exists, and identify the vertical asymptote.

**Step 1: Identify the point where the function is undefined**

The denominator of the function is:

x - 2

At x = 2:

x - 2 = 2 - 2 = 0

Therefore, the function is undefined at x = 2.

This indicates that we need to investigate the behavior of the function near this point.

**Step 2: Calculate the left-hand limit**

The left-hand limit describes the behavior of the function as x approaches 2 through values smaller than 2.

We write:

lim (x -> 2-) 1 / (x - 2)

When x approaches 2 from the left, the denominator is negative and approaches zero.

For example:

If x = 1.9, then f(x) = 1 / (-0.1) = -10.

If x = 1.99, then f(x) = 1 / (-0.01) = -100.

If x = 1.999, then f(x) = 1 / (-0.001) = -1000.

As x gets closer to 2 from the left, the function values decrease without bound.

Therefore:

lim (x -> 2-) 1 / (x - 2) = -infinity

**Step 3: Calculate the right-hand limit**

The right-hand limit describes the behavior of the function as x approaches 2 through values greater than 2.

We write:

lim (x -> 2+) 1 / (x - 2)

When x approaches 2 from the right, the denominator is positive and approaches zero.

For example:

If x = 2.1, then f(x) = 1 / 0.1 = 10.

If x = 2.01, then f(x) = 1 / 0.01 = 100.

If x = 2.001, then f(x) = 1 / 0.001 = 1000.

As x gets closer to 2 from the right, the function values increase without bound.

Therefore:

lim (x -> 2+) 1 / (x - 2) = +infinity

**Step 4: Determine whether the two-sided limit exists**

For a finite two-sided limit to exist, the left-hand and right-hand limits must both approach the same finite value.

In this exercise:

Left-hand limit:

lim (x -> 2-) f(x) = -infinity

Right-hand limit:

lim (x -> 2+) f(x) = +infinity

The two one-sided limits are different. Therefore, the two-sided limit does not exist as a finite real number.

We can write:

lim (x -> 2) 1 / (x - 2) does not exist.

**Step 5: Identify the vertical asymptote and interpret the graph**

A vertical asymptote occurs when the function becomes unbounded as x approaches a particular value.

In this case:

- From the left, the function approaches negative infinity.
- From the right, the function approaches positive infinity.

Therefore, the vertical asymptote is:

x = 2

The graph has two separate branches:

- For x < 2, the function is below the x-axis and decreases without bound as it approaches x = 2.
- For x > 2, the function is above the x-axis and increases without bound as it approaches x = 2.

The graph approaches the vertical line x = 2 from both sides without intersecting it.

**Graph of the function:**

![Graph of f(x) = 1/(x - 2), showing the vertical asymptote x = 2](images/exercise_09_vertical_asymptote.png)

The dashed vertical line represents the asymptote x = 2. The left branch approaches negative infinity, while the right branch approaches positive infinity.

## Conclusion

For the function f(x) = 1 / (x - 2), the left-hand limit is:

lim (x -> 2-) 1 / (x - 2) = -infinity

The right-hand limit is:

lim (x -> 2+) 1 / (x - 2) = +infinity

Since the one-sided limits approach opposite infinities, the two-sided limit does not exist as a finite real number.

The function has a vertical asymptote at x = 2. The graph approaches negative infinity from the left and positive infinity from the right.
