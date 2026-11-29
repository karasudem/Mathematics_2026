## Question

Check whether w = (5, 1) can be written as

w = au + bv,

where u = (1, 1) and v = (2, -1).

If so, find a and b, reconstruct w from them, and explain the geometric meaning of the existence of such coefficients.

## Solution

**Step 1: Express the linear combination**

We are given:

u = (1, 1)
v = (2, -1)
w = (5, 1)

We want to determine whether there exist scalars a and b such that:

w = au + bv

Substituting the vectors:

(5, 1) = a(1, 1) + b(2, -1)

**Step 2: Compare the corresponding coordinates**

Multiplying each vector by its scalar gives:

a(1, 1) = (a, a)

b(2, -1) = (2b, -b)

Adding the vectors:

(a, a) + (2b, -b) = (a + 2b, a - b)

Therefore, comparing the coordinates with w = (5, 1), we obtain the system:

a + 2b = 5

a - b = 1

**Step 3: Solve the system**

We have:

a + 2b = 5
a - b = 1

Subtract the second equation from the first:

(a + 2b) - (a - b) = 5 - 1

a + 2b - a + b = 4

Therefore:

3b = 4

b = 4/3

Now substitute b = 4/3 into the second equation:

a - 4/3 = 1

a = 1 + 4/3

Therefore:

a = 7/3

The required coefficients are:

a = 7/3
b = 4/3

**Step 4: Reconstruct the vector w**

To verify the result, substitute the calculated coefficients into the original linear combination:

w = (7/3)u + (4/3)v

Using the given vectors:

w = (7/3)(1, 1) + (4/3)(2, -1)

Multiply each vector by its scalar:

w = (7/3, 7/3) + (8/3, -4/3)

Add the corresponding components:

w = (7/3 + 8/3, 7/3 - 4/3)

Therefore:

w = (15/3, 3/3)

w = (5, 1)

This is exactly the original vector.

The reconstruction is verified.

**Step 5: Explain the geometric meaning**

A linear combination represents a vector formed by scaling and adding other vectors.

Here, the coefficients determine how much of each direction is used:

- The coefficient a = 7/3 scales vector u.
- The coefficient b = 4/3 scales vector v.

The vector w is obtained by adding these two scaled vectors.

The vectors u and v are not parallel because one is not a scalar multiple of the other.

In R^2, two nonparallel vectors span the entire plane. Therefore, every vector in the plane can be represented as a linear combination of u and v.

Furthermore, because u and v are linearly independent, the coefficients representing w are unique.

**Final Results**

a = 7/3

b = 4/3

w = (7/3)(1, 1) + (4/3)(2, -1)

w = (5, 1)

Therefore, w can be written as a linear combination of u and v.

The representation exists and is unique.

## Conclusion

The vector w = (5, 1) is a linear combination of u = (1, 1) and v = (2, -1).

The calculated coefficients reconstruct the original vector exactly.

Geometrically, the two nonparallel vectors span the plane, allowing w to be represented uniquely using their directions.