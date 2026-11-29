## Question

Find the projection of the point P = (2, 1, 3) onto the plane:

Pi: x + y + z = 3

Then find the reflection of P across the plane. Verify that the midpoint between the original point and its reflection lies on the plane.

## Solution

**Step 1: Identify the normal vector**

The plane equation is:

x + y + z = 3

Its normal vector is:

n = (1, 1, 1)

The given point is:

P = (2, 1, 3)

**Step 2: Calculate the projection of P onto the plane**

The projection formula is:

P_proj = P - ((n . P - d) / |n|^2) * n

Where:

n = (1, 1, 1)
d = 3
P = (2, 1, 3)

First, calculate the dot product:

n . P = (1)(2) + (1)(1) + (1)(3)

n . P = 2 + 1 + 3 = 6

Next, calculate the squared magnitude of the normal vector:

|n|^2 = 1^2 + 1^2 + 1^2 = 3

Substitute into the projection formula:

P_proj = (2, 1, 3) - ((6 - 3) / 3) * (1, 1, 1)

P_proj = (2, 1, 3) - (1, 1, 1)

Therefore:

P_proj = (1, 0, 2)

**Step 3: Calculate the reflection of P across the plane**

The reflection point is calculated using:

P_reflection = 2 * P_proj - P

Substitute the values:

P_reflection = 2(1, 0, 2) - (2, 1, 3)

P_reflection = (2, 0, 4) - (2, 1, 3)

Therefore:

P_reflection = (0, -1, 1)

**Step 4: Verify the midpoint**

The midpoint between the original point and its reflection is:

M = (P + P_reflection) / 2

Substitute the coordinates:

M = ((2, 1, 3) + (0, -1, 1)) / 2

M = (2, 0, 4) / 2

Therefore:

M = (1, 0, 2)

Now substitute the midpoint into the plane equation:

x + y + z = 3

1 + 0 + 2 = 3

3 = 3

The midpoint lies on the plane.

## Conclusion

The projection of P = (2, 1, 3) onto the plane is:

P_proj = (1, 0, 2)

The reflection of P across the plane is:

P_reflection = (0, -1, 1)

The midpoint between the original point and its reflection is:

M = (1, 0, 2)

Since the midpoint satisfies the plane equation, the verification is correct.