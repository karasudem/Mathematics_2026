## Question

Decompose u = (3, 4) into components parallel and perpendicular to v = (1, 2).

Perform the following checks:

1. Verify that u = u_parallel + u_perp.
2. Verify that u_perp dot v = 0.
3. Explain why these are two independent checks of correctness.

## Solution

**Step 1: Calculate the parallel component**

The parallel component of u in the direction of v is its projection onto v.

The projection formula is:

u_parallel = (u dot v / v dot v) * v

First, calculate the dot product:

u dot v = (3, 4) dot (1, 2)

= 3*1 + 4*2

= 3 + 8

= 11

Next, calculate:

v dot v = 1*1 + 2*2

= 1 + 4

= 5

Substituting these values into the projection formula:

u_parallel = (11/5) * (1, 2)

Therefore:

u_parallel = (11/5, 22/5)

**Step 2: Calculate the perpendicular component**

The perpendicular component is obtained by subtracting the parallel component from the original vector.

u_perp = u - u_parallel

Substituting the values:

u_perp = (3, 4) - (11/5, 22/5)

Subtracting corresponding components:

u_perp = (3 - 11/5, 4 - 22/5)

= (15/5 - 11/5, 20/5 - 22/5)

Therefore:

u_perp = (4/5, -2/5)

**Step 3: Verify the reconstruction**

The first required check is:

u = u_parallel + u_perp

Substituting the calculated components:

u_parallel + u_perp = (11/5, 22/5) + (4/5, -2/5)

= (15/5, 20/5)

= (3, 4)

This is exactly the original vector u.

Therefore, the reconstruction is correct.

**Step 4: Verify perpendicularity**

The second required check is that the perpendicular component has a zero dot product with v.

Calculate:

u_perp dot v = (4/5, -2/5) dot (1, 2)

= (4/5)*1 + (-2/5)*2

= 4/5 - 4/5

= 0

Since the dot product is zero, u_perp is perpendicular to v.

The perpendicularity condition is verified.

**Step 5: Explain why the checks are independent**

The two checks verify different properties of the decomposition.

The reconstruction check confirms that the two components add up to the original vector. It ensures that no part of u has been lost or added.

The perpendicularity check confirms that the residual component is actually perpendicular to the direction of v.

Passing the reconstruction check alone does not guarantee perpendicularity. Similarly, perpendicularity alone does not guarantee that the two components reconstruct the original vector.

Therefore, both checks are necessary to establish that the decomposition is correct.

**Final Results**

Original vector:

u = (3, 4)

Direction vector:

v = (1, 2)

Parallel component:

u_parallel = (11/5, 22/5)

Perpendicular component:

u_perp = (4/5, -2/5)

Reconstruction check:

u_parallel + u_perp = (3, 4) = u

Perpendicularity check:

u_perp dot v = 0

## Conclusion

The vector u has been successfully decomposed into parallel and perpendicular components relative to v.

The reconstruction check confirms that the components reproduce the original vector.

The zero dot product confirms that the perpendicular component is orthogonal to v.

Both checks are necessary because they verify two different properties of the decomposition.