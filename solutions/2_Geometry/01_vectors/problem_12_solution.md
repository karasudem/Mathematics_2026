## Question

Given the points A = (1, 0, 2), B = (2, 1, 0), and C = (0, 3, 1):

1. Construct two vectors lying in the plane.
2. Find a vector perpendicular to both vectors.
3. Check the perpendicularity using dot products.

## Solution

**Step 1: Construct two vectors in the plane**

The vectors AB and AC are constructed by subtracting the coordinates of the starting point A from the coordinates of the ending points B and C.

Given:

A = (1, 0, 2)
B = (2, 1, 0)
C = (0, 3, 1)

First, calculate AB:

AB = B - A

AB = (2 - 1, 1 - 0, 0 - 2)

Therefore:

AB = (1, 1, -2)

Next, calculate AC:

AC = C - A

AC = (0 - 1, 3 - 0, 1 - 2)

Therefore:

AC = (-1, 3, -1)

Both vectors lie in the plane because they connect point A to points B and C.

**Step 2: Find a vector perpendicular to both vectors**

The cross product of two vectors in R^3 produces a vector perpendicular to both original vectors.

We calculate:

n = AB x AC

Using the cross product formula:

AB x AC = (AB2*AC3 - AB3*AC2,
           AB3*AC1 - AB1*AC3,
           AB1*AC2 - AB2*AC1)

Substituting the components:

n = (1*(-1) - (-2)*3,
     (-2)*(-1) - 1*(-1),
     1*3 - 1*(-1))

Calculating each component:

First component:

-1 + 6 = 5

Second component:

2 + 1 = 3

Third component:

3 + 1 = 4

Therefore:

n = (5, 3, 4)

This is a normal vector to the plane because it is perpendicular to both in-plane vectors.

**Step 3: Verify perpendicularity using dot products**

Two vectors are perpendicular if their dot product is zero.

First, check the dot product of n and AB:

n dot AB = (5, 3, 4) dot (1, 1, -2)

= 5*1 + 3*1 + 4*(-2)

= 5 + 3 - 8

= 0

Therefore, n is perpendicular to AB.

Next, check the dot product of n and AC:

n dot AC = (5, 3, 4) dot (-1, 3, -1)

= 5*(-1) + 3*3 + 4*(-1)

= -5 + 9 - 4

= 0

Therefore, n is also perpendicular to AC.

Both perpendicularity conditions are satisfied.

**Step 4: Geometric interpretation**

The vectors AB and AC describe two directions lying in the plane determined by points A, B, and C.

Their cross product produces a normal vector perpendicular to both directions.

Since n is perpendicular to two nonparallel directions in the plane, it is perpendicular to the entire plane.

A normal vector can therefore be used to describe the orientation of a plane in three-dimensional space.

**Final Results**

AB = (1, 1, -2)

AC = (-1, 3, -1)

n = AB x AC = (5, 3, 4)

n dot AB = 0

n dot AC = 0

The vector n = (5, 3, 4) is perpendicular to both in-plane vectors.

## Conclusion

The cross product of two nonparallel vectors lying in a plane produces a normal vector to that plane.

The two dot-product calculations confirm that the resulting vector is perpendicular to both original vectors.

Therefore, n = (5, 3, 4) is a valid normal vector to the plane determined by A, B, and C.