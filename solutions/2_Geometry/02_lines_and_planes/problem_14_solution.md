## Question

Consider the point:

P = (0, 0, 1)

and the two lines starting from P with direction vectors:

v1 = (2, 1, -1)

v2 = (2, 1, 0)

The plane is:

Pi: z = 0

Determine the relative position of each line with respect to the plane. Find the intersection point for the line that intersects the plane. Explain why the other line is parallel to the plane without solving its parametric equations.

## Solution

**Step 1: Identify the normal vector of the plane**

The plane equation is:

z = 0

We can write it as:

0x + 0y + 1z = 0

Therefore, its normal vector is:

n = (0, 0, 1)

The starting point of both lines is:

P = (0, 0, 1)

**Step 2: Analyze the first line**

The first direction vector is:

v1 = (2, 1, -1)

Calculate the dot product with the normal vector:

v1 . n = (2)(0) + (1)(0) + (-1)(1)

v1 . n = -1

Since the dot product is not zero, the direction vector is not parallel to the plane.

Therefore, the first line intersects the plane at exactly one point.

**Step 3: Find the intersection point of the first line**

The parametric equation of the first line is:

L1: (x, y, z) = (0, 0, 1) + t(2, 1, -1)

Its coordinate equations are:

x = 2t
y = t
z = 1 - t

The plane equation is:

z = 0

Substitute z = 0:

1 - t = 0

t = 1

Substitute t = 1 into the line equations:

x = 2(1) = 2

y = 1

z = 0

Therefore, the intersection point is:

Q = (2, 1, 0)

**Step 4: Analyze the second line**

The second direction vector is:

v2 = (2, 1, 0)

Calculate the dot product with the normal vector:

v2 . n = (2)(0) + (1)(0) + (0)(1)

v2 . n = 0

Since the dot product is zero, the direction vector is parallel to the plane.

However, the starting point is:

P = (0, 0, 1)

This point does not belong to the plane because its z-coordinate is 1, while every point on the plane has z = 0.

Therefore, the second line is parallel to the plane and does not intersect it.

**Step 5: Compare the two lines**

For the first line:

v1 . n = -1

The direction vector is not parallel to the plane, so the line intersects it at Q = (2, 1, 0).

For the second line:

v2 . n = 0

The direction vector is parallel to the plane, and its starting point is not on the plane.

Therefore, the second line is parallel to the plane and has no common point with it.

## Conclusion

The first line intersects the plane z = 0 at:

Q = (2, 1, 0)

The second line is parallel to the plane and does not intersect it.

The dot product with the plane's normal vector determines whether a line's direction is parallel to the plane.