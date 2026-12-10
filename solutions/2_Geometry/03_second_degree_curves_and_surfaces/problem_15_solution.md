
## Question

Recognition and Sketch Without a Given Name

1. Reduce the equation

4x^2 + 9y^2 - 8x + 36y + 4 = 0

to canonical form. Identify the curve, its center, semiaxis lengths, and main features. Make a sketch.

2. Consider the surface

4x^2 + y^2 = z^2.

Describe its cross-sections with the planes z = c, x = 0, and y = 0. Use the cross-sections to identify the surface and make a sketch.

## Solution

For the first equation:

4x^2 + 9y^2 - 8x + 36y + 4 = 0

First, we complete the square:

4(x^2 - 2x) + 9(y^2 + 4y) + 4 = 0

Complete the square in each group:

4[(x - 1)^2 - 1] + 9[(y + 2)^2 - 4] + 4 = 0

Expand:

4(x - 1)^2 - 4 + 9(y + 2)^2 - 36 + 4 = 0

Simplify:

4(x - 1)^2 + 9(y + 2)^2 = 36

Divide both sides by 36:

(x - 1)^2/9 + (y + 2)^2/4 = 1

This is the canonical form of an ellipse.

Its center is:

C = (1, -2)

The semiaxis lengths are:

a = 3 (horizontal direction)

b = 2 (vertical direction)

The full major axis length is 6, and the full minor axis length is 4.

The major axis is horizontal because the larger denominator, 9, is under the x-term.

The vertices are:

(-2, -2) and (4, -2)

The co-vertices are:

(1, 0) and (1, -4)

The distance from the center to each focus is:

c = sqrt(a^2 - b^2)

c = sqrt(9 - 4)

c = sqrt(5)

Therefore, the foci are:

(1 - sqrt(5), -2) and (1 + sqrt(5), -2)

The ellipse is wider horizontally because its horizontal semiaxis is longer than its vertical semiaxis.

For the second surface:

4x^2 + y^2 = z^2

We examine its cross-sections.

When z = c:

Substitute z = c:

4x^2 + y^2 = c^2

For c != 0, divide both sides by c^2:

x^2/(c^2/4) + y^2/c^2 = 1

This is an ellipse centered at (0, 0, c).

Its semiaxis lengths are:

Along the x-axis: |c|/2

Along the y-axis: |c|

When c = 0:

4x^2 + y^2 = 0

Since both terms are non-negative, this equation is satisfied only when:

x = 0 and y = 0

Therefore, the cross-section is a single point at the origin (0, 0, 0).

As |c| increases, both semiaxis lengths increase. The horizontal elliptical cross-sections become larger as we move away from the origin in either direction along the z-axis.

When x = 0:

Substitute x = 0:

y^2 = z^2

Factorize:

(y - z)(y + z) = 0

Therefore:

z = y or z = -y

The cross-section consists of two intersecting straight lines in the yz-plane.

When y = 0:

Substitute y = 0:

4x^2 = z^2

Factorize:

(2x - z)(2x + z) = 0

Therefore:

z = 2x or z = -2x

The cross-section consists of two intersecting straight lines in the xz-plane.

These cross-sections show that the surface is an elliptic double cone with its vertex at the origin and its axis along the z-axis.

The following sketches illustrate the ellipse and the elliptic double cone.

![Exercise 15 - Ellipse and elliptic double cone](images/exercise_15_final_sketches.png)

The ellipse has a horizontal major axis and is centered at (1, -2).

The elliptic double cone opens in both the positive and negative z-directions. Its horizontal cross-sections are ellipses, while its vertical cross-sections through the z-axis consist of pairs of intersecting straight lines.

## Conclusion

The first equation represents an ellipse in canonical form:

(x - 1)^2/9 + (y + 2)^2/4 = 1

Its center is (1, -2), its horizontal semiaxis is 3, and its vertical semiaxis is 2. Its major axis is horizontal, and its foci are (1 - sqrt(5), -2) and (1 + sqrt(5), -2).

The second equation represents an elliptic double cone with its vertex at the origin and its axis along the z-axis.

Its horizontal cross-sections are ellipses with semiaxis lengths |c|/2 and |c|. At z = 0, the cross-section is a single point. Its vertical cross-sections through the z-axis consist of two intersecting straight lines.
