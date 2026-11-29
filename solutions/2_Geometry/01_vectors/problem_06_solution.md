## Question

Find the projection of u = (4, 2) onto the direction v = (1, 1).

Then compute the perpendicular component

r = u - proj_v u

and verify that r dot v = 0.

Explain the result geometrically.

## Solution

**Step 1: Recall the projection formula**

The projection of a vector u onto the direction of a nonzero vector v is calculated using:

proj_v u = ((u dot v) / (v dot v)) * v

This formula gives the component of u that is parallel to v.

Given:

u = (4, 2)
v = (1, 1)

**Step 2: Calculate the dot products**

First, calculate the dot product of u and v:

u dot v = 4*1 + 2*1

u dot v = 4 + 2 = 6

Next, calculate the dot product of v with itself:

v dot v = 1*1 + 1*1

v dot v = 2

**Step 3: Calculate the projection**

Substituting the values into the projection formula:

proj_v u = (6/2) * (1, 1)

proj_v u = 3 * (1, 1)

Therefore:

proj_v u = (3, 3)

The projection of u onto the direction of v is (3, 3).

**Step 4: Calculate the perpendicular component**

The perpendicular component is obtained by subtracting the projection from the original vector:

r = u - proj_v u

Substituting the values:

r = (4, 2) - (3, 3)

Subtracting corresponding components:

r = (4 - 3, 2 - 3)

Therefore:

r = (1, -1)

**Step 5: Verify perpendicularity**

Two vectors are perpendicular if their dot product is zero.

We calculate:

r dot v = (1, -1) dot (1, 1)

r dot v = 1*1 + (-1)*1

r dot v = 1 - 1

Therefore:

r dot v = 0

Since the dot product is zero, r is perpendicular to v.

The perpendicularity condition is verified.

**Step 6: Explain the geometric meaning**

The original vector u is decomposed into two components:

- The parallel component is proj_v u = (3, 3).
- The perpendicular component is r = (1, -1).

The original vector can be reconstructed by adding these two components:

u = proj_v u + r

u = (3, 3) + (1, -1)

u = (4, 2)

Geometrically, the projection represents the part of u lying in the direction of v.

The residual vector r represents the remaining part, which is perpendicular to v.

Thus, the original vector is expressed as the sum of a parallel component and a perpendicular component.

**Final Results**

u = (4, 2)
v = (1, 1)

proj_v u = (3, 3)

r = (1, -1)

r dot v = 0

The perpendicularity condition is satisfied, and the decomposition is verified.

## Conclusion

The projection and the residual vector provide a decomposition of u into parallel and perpendicular components.

The zero dot product confirms that the residual vector is perpendicular to the direction of projection.