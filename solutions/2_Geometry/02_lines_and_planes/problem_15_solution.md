## Question

Consider a line:

L: x = p + tv

and a plane:

Pi: n . x = d

Classify the possible relative positions of the line and the plane.

Explain the conditions for:

1. One intersection point.
2. Parallel with no common points.
3. The line being entirely contained in the plane.

Give one simple numerical example for each case.

## Solution

**Step 1: Identify the important vectors and expressions**

The line is:

L: x = p + tv

Where:

p = a point on the line
v = the direction vector of the line

The plane is:

Pi: n . x = d

Where:

n = the normal vector of the plane
d = a constant

To determine the relative position of the line and the plane, we calculate:

n . v

This dot product tells us whether the line's direction is parallel to the plane.

**Step 2: Case 1 - One intersection point**

If:

n . v != 0

The direction vector is not parallel to the plane.

Therefore, the line intersects the plane at exactly one point.

We can find the intersection by substituting the line equation into the plane equation:

n . (p + tv) = d

Expand the expression:

n . p + t(n . v) = d

Solve for t:

t = (d - n . p) / (n . v)

Since n . v is not zero, there is exactly one solution.

Example:

Line:

L: (x, y, z) = (0, 0, 1) + t(1, 0, -1)

Plane:

Pi: z = 0

The normal vector is:

n = (0, 0, 1)

The direction vector is:

v = (1, 0, -1)

Calculate the dot product:

n . v = (0)(1) + (0)(0) + (1)(-1)

n . v = -1

Since the dot product is not zero, the line intersects the plane.

From the line equation:

z = 1 - t

Set z = 0:

1 - t = 0

t = 1

The intersection point is:

Q = (1, 0, 0)

**Step 3: Case 2 - Parallel with no common points**

If:

n . v = 0

The direction vector is parallel to the plane.

However, if the starting point does not belong to the plane:

n . p != d

the line does not intersect the plane.

Therefore, the line is parallel to the plane with no common points.

Example:

Line:

L: (x, y, z) = (0, 0, 1) + t(1, 0, 0)

Plane:

Pi: z = 0

The normal vector is:

n = (0, 0, 1)

The direction vector is:

v = (1, 0, 0)

Calculate the dot product:

n . v = (0)(1) + (0)(0) + (1)(0)

n . v = 0

The starting point is:

p = (0, 0, 1)

Calculate:

n . p = (0)(0) + (0)(0) + (1)(1)

n . p = 1

Since:

n . p = 1 != 0 = d

the starting point does not belong to the plane.

Therefore, the line is parallel to the plane and has no common points with it.

**Step 4: Case 3 - The line is entirely contained in the plane**

If:

n . v = 0

and:

n . p = d

the direction vector is parallel to the plane and the starting point belongs to the plane.

Therefore, the entire line lies in the plane.

Example:

Line:

L: (x, y, z) = (1, 0, 0) + t(1, 1, 0)

Plane:

Pi: z = 0

The normal vector is:

n = (0, 0, 1)

The direction vector is:

v = (1, 1, 0)

Calculate the dot product:

n . v = (0)(1) + (0)(1) + (1)(0)

n . v = 0

The starting point is:

p = (1, 0, 0)

Calculate:

n . p = (0)(1) + (0)(0) + (1)(0)

n . p = 0

Since:

n . p = d = 0

the starting point belongs to the plane.

Therefore, the entire line lies in the plane.

**Step 5: Summarize the three cases**

Case 1 - One intersection point:

n . v != 0

The line intersects the plane at exactly one point.

Case 2 - Parallel with no common points:

n . v = 0 and n . p != d

The line is parallel to the plane but does not belong to it.

Case 3 - Entirely contained in the plane:

n . v = 0 and n . p = d

Every point on the line belongs to the plane.

## Conclusion

The relative position of a line and a plane depends on the dot product of the plane's normal vector and the line's direction vector, as well as whether the starting point belongs to the plane.

There are three possible cases:

1. If n . v != 0, the line intersects the plane at exactly one point.
2. If n . v = 0 and n . p != d, the line is parallel to the plane with no common points.
3. If n . v = 0 and n . p = d, the entire line lies in the plane.

These conditions allow us to classify the relative position of any line and plane.