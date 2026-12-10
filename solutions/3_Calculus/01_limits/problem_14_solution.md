
## Question

**Exercise 14. A 0/0 Limit with Trigonometry**

Compute the limit:

lim (x -> 0) (1 - cos(x))/x^2

Justify the result without using L'Hôpital's rule, using a trigonometric identity and the fundamental trigonometric limit.

## Solution

**Step 1: Identify the indeterminate form**

As x approaches 0:

1 - cos(0) = 0

Also:

0^2 = 0

Therefore, the expression has the indeterminate form 0/0.

**Step 2: Use a trigonometric identity**

We use the identity:

1 - cos(x) = 2sin^2(x/2)

Substituting this identity into the original expression gives:

(1 - cos(x))/x^2 = 2sin^2(x/2)/x^2

**Step 3: Rewrite the expression**

We can rewrite the expression as:

2sin^2(x/2)/x^2
= (1/2) * [sin(x/2)/(x/2)]^2

**Step 4: Apply the fundamental trigonometric limit**

We know that:

lim (u -> 0) sin(u)/u = 1

As x approaches 0, x/2 also approaches 0.

Therefore:

lim (x -> 0) [sin(x/2)/(x/2)]^2 = 1^2 = 1

It follows that:

lim (x -> 0) (1 - cos(x))/x^2
= (1/2) * 1
= 1/2

## Conclusion

The limit is:

lim (x -> 0) (1 - cos(x))/x^2 = 1/2

The result was obtained using the trigonometric identity 1 - cos(x) = 2sin^2(x/2) and the fundamental trigonometric limit.

L'Hôpital's rule was not used.
