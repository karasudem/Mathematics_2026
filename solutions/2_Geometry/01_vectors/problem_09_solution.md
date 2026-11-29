## Question

For u = (1, 2, 0) and v = (0, 1, 3):

1. Compute u x v.
2. Use dot products to check perpendicularity to both vectors.
3. Compute v x u and compare the results.

## Solution

**Step 1: Recall the cross product formula**

The cross product of two vectors in R^3 produces a new vector that is perpendicular to both original vectors.

For two vectors

u = (u1, u2, u3)
v = (v1, v2, v3)

the cross product is calculated as:

u x v = (u2*v3 - u3*v2, u3*v1 - u1*v3, u1*v2 - u2*v1)

Given:

u = (1, 2, 0)
v = (0, 1, 3)

**Step 2: Calculate u x v**

Substituting the components into the formula:

u x v = (2*3 - 0*1, 0*0 - 1*3, 1*1 - 2*0)

Calculating each component:

First component:

2*3 - 0*1 = 6

Second component:

0*0 - 1*3 = -3

Third component:

1*1 - 2*0 = 1

Therefore:

u x v = (6, -3, 1)

**Step 3: Verify perpendicularity to u**

A vector is perpendicular to another vector if their dot product is zero.

We calculate:

(u x v) dot u = (6, -3, 1) dot (1, 2, 0)

= 6*1 + (-3)*2 + 1*0

= 6 - 6 + 0

Therefore:

(u x v) dot u = 0

Thus, the cross product is perpendicular to u.

**Step 4: Verify perpendicularity to v**

Now calculate the dot product with v:

(u x v) dot v = (6, -3, 1) dot (0, 1, 3)

= 6*0 + (-3)*1 + 1*3

= 0 - 3 + 3

Therefore:

(u x v) dot v = 0

Thus, the cross product is also perpendicular to v.

Both perpendicularity conditions are verified.

**Step 5: Calculate v x u**

Now reverse the order of the original vectors.

Using the same cross product formula:

v x u = (1*0 - 3*2, 3*1 - 0*0, 0*2 - 1*1)

Calculating each component:

First component:

0 - 6 = -6

Second component:

3 - 0 = 3

Third component:

0 - 1 = -1

Therefore:

v x u = (-6, 3, -1)

**Step 6: Compare the results**

We obtained:

u x v = (6, -3, 1)

v x u = (-6, 3, -1)

Comparing the components:

v x u = -(u x v)

Therefore:

u x v = -(v x u)

Reversing the order of the vectors changes the direction of the cross product but does not change its length.

Geometrically, both results are perpendicular to the original vectors, but they point in opposite directions.

**Final Results**

u x v = (6, -3, 1)

(u x v) dot u = 0

(u x v) dot v = 0

v x u = (-6, 3, -1)

v x u = -(u x v)

The cross product is perpendicular to both original vectors, and reversing the order changes its orientation.

## Conclusion

The cross product produces a vector perpendicular to both original vectors.

The dot-product checks confirm perpendicularity.

Changing the order of the original vectors reverses the direction of the cross product while preserving its magnitude.