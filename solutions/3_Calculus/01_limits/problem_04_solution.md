
## Question

**Exercise 4. Powers and Oscillation**

Analyze the following sequences:

1. (2/3)^n
2. (3/2)^n
3. (-1)^n
4. (-1)^n / n

For each sequence, describe its behavior and justify your answer.

## Solution

We will analyze each sequence separately by examining how its terms behave as n approaches infinity.

**Part 1: Analyze the sequence (2/3)^n**

The given sequence is:

a_n = (2/3)^n

The base of this exponential sequence is 2/3.

Since:

0 < 2/3 < 1

repeated multiplication by a number between 0 and 1 makes the terms smaller and smaller.

For example, the first few terms are:

n = 1: a_1 = 2/3

n = 2: a_2 = 4/9

n = 3: a_3 = 8/27

n = 4: a_4 = 16/81

As n increases, the terms approach zero.

Using the standard limit rule for exponential sequences, if 0 < r < 1, then r^n approaches zero as n approaches infinity.

Therefore:

lim (n -> infinity) (2/3)^n = 0

The sequence is convergent because it approaches the finite limit 0.

**Part 2: Analyze the sequence (3/2)^n**

The given sequence is:

a_n = (3/2)^n

The base of this exponential sequence is 3/2.

Since:

3/2 > 1

repeated multiplication by a number greater than 1 makes the terms grow without bound.

For example, the first few terms are:

n = 1: a_1 = 3/2

n = 2: a_2 = 9/4

n = 3: a_3 = 27/8

n = 4: a_4 = 81/16

Each term is greater than the previous term, and the values increase without bound.

Using the standard limit rule for exponential sequences, if r > 1, then r^n approaches positive infinity as n approaches infinity.

Therefore:

lim (n -> infinity) (3/2)^n = +infinity

The sequence diverges because it does not approach a finite real number; instead, its terms increase without bound.

**Part 3: Analyze the sequence (-1)^n**

The given sequence is:

a_n = (-1)^n

The sequence alternates between -1 and 1 depending on whether n is odd or even.

For example:

n = 1: a_1 = -1

n = 2: a_2 = 1

n = 3: a_3 = -1

n = 4: a_4 = 1

Therefore, the sequence continues alternating between -1 and 1 as n increases.

The subsequence of even-indexed terms is always equal to 1:

a_(2n) = 1

The subsequence of odd-indexed terms is always equal to -1:

a_(2n-1) = -1

Since these two subsequences approach different values, the original sequence cannot have a single limit.

Therefore:

lim (n -> infinity) (-1)^n does not exist.

The sequence is divergent because it oscillates between -1 and 1 instead of approaching one fixed value.

**Part 4: Analyze the sequence (-1)^n / n**

The given sequence is:

a_n = (-1)^n / n

The numerator alternates between -1 and 1, while the denominator increases without bound.

For example:

n = 1: a_1 = -1

n = 2: a_2 = 1/2

n = 3: a_3 = -1/3

n = 4: a_4 = 1/4

n = 5: a_5 = -1/5

The signs alternate, but the absolute values become smaller as n increases.

We can justify the limit by considering the absolute value:

|a_n| = |(-1)^n / n| = 1/n

Since:

lim (n -> infinity) 1/n = 0

and the absolute value of the sequence approaches zero, the sequence itself must also approach zero.

Equivalently, we can use the inequalities:

-1/n <= (-1)^n/n <= 1/n

Both the lower and upper bounds approach zero as n approaches infinity.

By the Squeeze Theorem:

lim (n -> infinity) (-1)^n/n = 0

Therefore, the sequence is convergent, even though its terms alternate between positive and negative values.

**Part 5: Compare the behavior of the four sequences**

The four sequences demonstrate different types of behavior:

1. (2/3)^n approaches zero because its base is between 0 and 1. It is convergent.

2. (3/2)^n increases without bound because its base is greater than 1. It diverges to positive infinity.

3. (-1)^n alternates between -1 and 1 and does not approach a single value. It is divergent.

4. (-1)^n/n alternates between positive and negative values, but its absolute value approaches zero. It is convergent.

These examples show that exponential sequences, alternating sequences, and alternating sequences with a denominator that grows without bound can have different limiting behavior.

## Conclusion

The limits and behaviors of the four sequences are:

1. lim (n -> infinity) (2/3)^n = 0. The sequence converges to zero.

2. lim (n -> infinity) (3/2)^n = +infinity. The sequence diverges to positive infinity.

3. lim (n -> infinity) (-1)^n does not exist. The sequence diverges because it oscillates between -1 and 1.

4. lim (n -> infinity) (-1)^n/n = 0. The sequence converges to zero because its absolute value approaches zero.

In conclusion, a sequence does not need to be monotonically increasing or decreasing to converge. The fourth sequence demonstrates that an alternating sequence can still converge if the absolute values of its terms approach zero.
