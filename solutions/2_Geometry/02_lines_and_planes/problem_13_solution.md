## Question

Find the closest point on the plane:

Pi: x + 2y + 2z = 4

to the point:

P = (3, 0, 0)

Calculate the distance from the point to the plane and verify that the connecting segment is perpendicular to the plane.

## Solution

**Step 1: Identify the normal vector**

The plane equation is:

x + 2y + 2z = 4

Its normal vector is:

n = (1, 2, 2)

The given point is:

P = (3, 0, 0)

**Step 2: Calculate the projection onto the plane**

The projection formula is:

H = P - ((n . P - d) / |n|^2) * n

Where:

P = (3, 0, 0)
n = (1, 2, 2)
d = 4

First, calculate the dot product:

n . P = (1)(3) + (2)(0) + (2)(0)

n . P = 3

Next, calculate the squared magnitude of the normal vector:

|n|^2 = 1^2 + 2^2 + 2^2

|n|^2 = 1 + 4 + 4 = 9

Substitute into the projection formula:

H = (3, 0, 0) - ((3 - 4) / 9) * (1, 2, 2)

H = (3, 0, 0) - (-1/9) * (1, 2, 2)

H = (3, 0, 0) + (1/9, 2/9, 2/9)

Therefore, the closest point is:

H = (28/9, 2/9, 2/9)

**Step 3: Verify that the closest point belongs to the plane**

Substitute H into the plane equation:

x + 2y + 2z = 4

28/9 + 2(2/9) + 2(2/9) = 4

28/9 + 4/9 + 4/9 = 4

36/9 = 4

4 = 4

Therefore, H belongs to the plane.

**Step 4: Calculate the distance from P to the plane**

The distance formula is:

d = |Ax0 + By0 + Cz0 + D| / sqrt(A^2 + B^2 + C^2)

The plane in general form is:

x + 2y + 2z - 4 = 0

The coefficients are:

A = 1
B = 2
C = 2
D = -4

Substitute the point P = (3, 0, 0):

d = |1(3) + 2(0) + 2(0) - 4| / sqrt(1^2 + 2^2 + 2^2)

d = |3 - 4| / sqrt(9)

d = 1/3

Therefore, the shortest distance is:

d = 1/3

**Step 5: Verify that the connecting segment is perpendicular to the plane**

Calculate the vector from P to H:

PH = H - P

PH = (28/9, 2/9, 2/9) - (3, 0, 0)

PH = (28/9 - 27/9, 2/9, 2/9)

PH = (1/9, 2/9, 2/9)

The normal vector is:

n = (1, 2, 2)

We can see that:

PH = (1/9) * n

Therefore, the connecting vector is a scalar multiple of the normal vector.

Since the normal vector is perpendicular to the plane, the connecting segment is also perpendicular to the plane.

## Conclusion

The closest point on the plane to P = (3, 0, 0) is:

H = (28/9, 2/9, 2/9)

The shortest distance is:

d = 1/3

The connecting vector is:

PH = (1/9, 2/9, 2/9)

Since PH is a scalar multiple of the normal vector (1, 2, 2), the connecting segment is perpendicular to the plane.