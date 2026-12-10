
## Question

**Exercise 12. Exponential Function Limit**

Compute the limit:

lim (x -> 0) (1 + 3x)^(1/x)

Connect this limit with Exercise 5 and show the transformation.

## Solution

**Step 1: Recall the classical limit**

From Exercise 5, we know that:

lim (n -> infinity) (1 + 1/n)^n = e

The same fundamental limit can be used to calculate the given function limit.

**Step 2: Rewrite the expression**

We start with:

lim (x -> 0) (1 + 3x)^(1/x)

Rewrite the exponent:

1/x = 3/(3x)

Therefore:

(1 + 3x)^(1/x) = (1 + 3x)^(3/(3x))

**Step 3: Apply a substitution**

Let:

t = 3x

When x approaches 0, t also approaches 0.

The expression becomes:

(1 + t)^(3/t)

We can rewrite it as:

[(1 + t)^(1/t)]^3

**Step 4: Apply the classical limit**

Using the classical limit:

lim (t -> 0) (1 + t)^(1/t) = e

Therefore:

lim (t -> 0) [(1 + t)^(1/t)]^3 = e^3

**Final result:**

lim (x -> 0) (1 + 3x)^(1/x) = e^3

**Step 5: Connection with Exercise 5**

Exercise 5 introduced the classical limit that defines the number e.

In this exercise, the same limit is used after a substitution. The coefficient 3 in the expression produces the exponent 3 in the final result.

## Conclusion

The limit is equal to e^3.

This exercise uses the classical limit from Exercise 5. By making the substitution t = 3x and rewriting the expression, we obtain the standard form of the exponential limit.
