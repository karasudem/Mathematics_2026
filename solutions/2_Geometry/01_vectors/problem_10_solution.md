## Question

The points A = (0, 0, 0), B = (2, 1, 0), and C = (1, 3, 2) form a triangle.

1. Construct AB and AC.
2. Compute the area of the parallelogram using the cross product.
3. Find the area of the triangle.
4. Explain the factor 1/2.

## Solution

**Step 1: Construct the vectors AB and AC**

To construct a vector from point A to another point, we subtract the coordinates of the starting point from the coordinates of the ending point.

Given:

A = (0, 0, 0)
B = (2, 1, 0)
C = (1, 3, 2)

The vector AB is:

AB = B - A

AB = (2 - 0, 1 - 0, 0 - 0)

Therefore:

AB = (2, 1, 0)

Similarly, the vector AC is:

AC = C - A

AC = (1 - 0, 3 - 0, 2 - 0)

Therefore:

AC = (1, 3, 2)

These two vectors describe two sides of the triangle starting at point A.

**Step 2: Calculate the cross product**

The cross product of two vectors in R^3 is perpendicular to both vectors.

Its magnitude gives the area of the parallelogram formed by the two vectors.

Using the cross product formula:

AB x AC = (AB2*AC3 - AB3*AC2,
           AB3*AC1 - AB1*AC3,
           AB1*AC2 - AB2*AC1)

Substituting the components:

AB x AC = (1*2 - 0*3,
           0*1 - 2*2,
           2*3 - 1*1)

Calculating each component:

First component:

1*2 - 0*3 = 2

Second component:

0*1 - 2*2 = -4

Third component:

2*3 - 1*1 = 5

Therefore:

AB x AC = (2, -4, 5)

**Step 3: Calculate the area of the parallelogram**

The area of the parallelogram is equal to the magnitude of the cross product.

For a vector (x, y, z), its magnitude is:

||v|| = sqrt(x^2 + y^2 + z^2)

Therefore:

||AB x AC|| = sqrt(2^2 + (-4)^2 + 5^2)

= sqrt(4 + 16 + 25)

= sqrt(45)

= 3*sqrt(5)

Thus, the area of the parallelogram is:

Area = 3*sqrt(5)

**Step 4: Calculate the area of the triangle**

A diagonal divides a parallelogram into two congruent triangles.

Therefore, the area of the triangle is half the area of the parallelogram.

Area of triangle = (1/2) * 3*sqrt(5)

Therefore:

Area of triangle = 3*sqrt(5)/2

**Step 5: Geometric interpretation**

The vectors AB and AC form two adjacent sides of a parallelogram.

The magnitude of their cross product gives the area of this parallelogram.

The triangle ABC occupies exactly half of that parallelogram because the diagonal divides it into two equal-area triangles.

This explains why the triangle area formula contains the factor 1/2.

**Final Results**

AB = (2, 1, 0)

AC = (1, 3, 2)

AB x AC = (2, -4, 5)

Parallelogram area = 3*sqrt(5)

Triangle area = 3*sqrt(5)/2

## Conclusion

The cross product provides a geometric method for calculating areas in three-dimensional space.

Its magnitude gives the area of the parallelogram formed by two vectors.

The area of the triangle is half this value because the diagonal divides the parallelogram into two congruent triangles.