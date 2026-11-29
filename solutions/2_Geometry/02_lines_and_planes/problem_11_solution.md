## Question

Find the equation of the plane containing the line:

L: (x, y, z) = (1, 0, 2) + t(1, 1, -1)

and the point:

P = (0, 2, 1)

Verify that the entire line and the given point belong to the plane.

## Solution

**Step 1: Identify a point and a direction vector on the line**

The line is:

L: (x, y, z) = (1, 0, 2) + t(1, 1, -1)

A point on the line is:

A = (1, 0, 2)

The direction vector is:

v = (1, 1, -1)

The additional point is:

P = (0, 2, 1)

**Step 2: Construct a second vector in the plane**

We construct a vector from point A to point P:

w = P - A

w = (0, 2, 1) - (1, 0, 2)

w = (-1, 2, -1)

Both vectors v and w lie in the plane.

**Step 3: Calculate the normal vector using the cross product**

The cross product of the two vectors gives a normal vector to the plane:

n = v x w

n = (1, 1, -1) x (-1, 2, -1)

Calculate each component:

n = (1(-1) - (-1)(2), (-1)(-1) - 1(-1), 1(2) - 1(-1))

n = (-1 + 2, 1 + 1, 2 + 1)

Therefore:

n = (1, 2, 3)

**Step 4: Find the plane equation**

The point-normal form of a plane is:

a(x - x0) + b(y - y0) + c(z - z0) = 0

Using normal vector n = (1, 2, 3) and point A = (1, 0, 2):

1(x - 1) + 2(y - 0) + 3(z - 2) = 0

Simplifying:

x - 1 + 2y + 3z - 6 = 0

The plane equation is:

x + 2y + 3z - 7 = 0

**Step 5: Verify that the entire line belongs to the plane**

The parametric equations of the line are:

x = 1 + t
y = t
z = 2 - t

Substitute them into the plane equation:

(1 + t) + 2t + 3(2 - t) - 7 = 0

1 + t + 2t + 6 - 3t - 7 = 0

0 = 0

The equation is true for every value of t.

Therefore, the entire line lies in the plane.

**Step 6: Verify that point P belongs to the plane**

The given point is:

P = (0, 2, 1)

Substitute its coordinates into the plane equation:

x + 2y + 3z - 7 = 0

0 + 2(2) + 3(1) - 7 = 0

0 + 4 + 3 - 7 = 0

0 = 0

Therefore, point P also belongs to the plane.

## Conclusion

The normal vector of the plane is:

n = (1, 2, 3)

The equation of the plane is:

x + 2y + 3z - 7 = 0

Substitution confirms that the entire line and the given point P = (0, 2, 1) belong to the plane.