
## Question

**Exercise 15. Observation Versus Proof**

Choose one sequence and one function from the assignment.

For the sequence, calculate several values for increasingly large n.

For the function, prepare a table of values with arguments approaching the limit point from the left and from the right.

Sketch the behavior of both. Compare the observations with the analytical results and explain why finite calculations or a sketch do not prove the existence of a limit.

## Solution

**Part 1: Sequence**

We choose the sequence:

a_n = (2/3)^n

From Exercise 4, we know that:

lim (n -> infinity) (2/3)^n = 0

We calculate several values for increasing n:

| n | a_n = (2/3)^n |
|---|---|
| 1 | 0.666667 |
| 2 | 0.444444 |
| 5 | 0.131687 |
| 10 | 0.017342 |
| 20 | 0.000301 |

All numerical values are rounded to six decimal places.

The table shows that the sequence values become smaller as n increases. They get closer and closer to zero.

**Sequence sketch:**

![Graph of the sequence a_n = (2/3)^n](images/exercise_15_sequence_graph.png)

The graph shows that the sequence approaches zero as n increases.

**Part 2: Function**

We choose the function:

f(x) = 1/(x - 2)

We investigate its behavior as x approaches 2 from the left and from the right.

**Values approaching 2 from the left:**

| x | f(x) |
|---|---|
| 1.9 | -10 |
| 1.99 | -100 |
| 1.999 | -1000 |

As x approaches 2 from the left, the function values decrease without bound.

Therefore:

lim (x -> 2-) 1/(x - 2) = -infinity

**Values approaching 2 from the right:**

| x | f(x) |
|---|---|
| 2.1 | 10 |
| 2.01 | 100 |
| 2.001 | 1000 |

As x approaches 2 from the right, the function values increase without bound.

Therefore:

lim (x -> 2+) 1/(x - 2) = +infinity

**Function sketch:**

![Graph of f(x) = 1/(x - 2)](images/exercise_15_function_graph.png)

The graph shows a vertical asymptote at x = 2. The function approaches negative infinity from the left and positive infinity from the right.

Since the one-sided limits are different, the two-sided limit does not exist.

**Part 3: Observation Versus Analytical Results**

For the sequence, the numerical values and the graph suggest that the sequence approaches zero. The analytical result confirms this:

lim (n -> infinity) (2/3)^n = 0

For the function, the tables and graph show that the values become unbounded in opposite directions as x approaches 2. The analytical results confirm that the two-sided limit does not exist.

Numerical calculations and sketches are useful because they help us understand and visualize the behavior of sequences and functions. However, they only show a finite number of values or a limited part of a graph.

They cannot prove that a limit exists or does not exist for all possible values approaching a point or infinity. A mathematical proof is needed to establish the result rigorously.

## Conclusion

The sequence (2/3)^n approaches zero as n approaches infinity.

The function f(x) = 1/(x - 2) has a vertical asymptote at x = 2. Its left-hand limit is negative infinity and its right-hand limit is positive infinity. Therefore, its two-sided limit does not exist.

This exercise demonstrates that numerical tables and graphs help us observe limit behavior, but only analytical reasoning and mathematical proofs can establish conclusions rigorously.
