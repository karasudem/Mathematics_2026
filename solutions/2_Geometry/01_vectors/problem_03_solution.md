## Question

For v = (3, 4), find a unit vector e with the same direction and orientation.

1. Check that ||e|| = 1.
2. Reconstruct v in the form v = ||v||e.
3. Explain what changes during normalization and what remains unchanged.

## Solution

**Step 1: Calculate the length of vector v**

The length of a vector in R^2 is calculated using the Euclidean norm:

||v|| = sqrt(x^2 + y^2)

Given:

v = (3, 4)

Substituting the components:

||v|| = sqrt(3^2 + 4^2)

||v|| = sqrt(9 + 16)

||v|| = sqrt(25)

Therefore:

||v|| = 5

**Step 2: Find the unit vector e**

A unit vector has length equal to 1 and the same direction and orientation as the original vector.

To obtain a unit vector, divide the original vector by its positive length:

e = v / ||v||

Substituting the values:

e = (3, 4) / 5

Therefore:

e = (3/5, 4/5)

**Step 3: Verify that the length of e is equal to 1**

Calculate the Euclidean norm of e:

||e|| = sqrt((3/5)^2 + (4/5)^2)

||e|| = sqrt(9/25 + 16/25)

||e|| = sqrt(25/25)

Therefore:

||e|| = 1

The unit vector condition is verified.

**Step 4: Reconstruct the original vector**

The original vector should be recovered using:

v = ||v||e

Substituting the calculated values:

v = 5(3/5, 4/5)

v = (3, 4)

This is exactly the original vector.

Therefore, the reconstruction is correct.

**Step 5: Explain the geometric meaning of normalization**

Normalization changes the length of a nonzero vector to 1 while preserving its direction and orientation.

The original vector has length 5, whereas the normalized vector has length 1.

Since the original vector is divided by a positive scalar, its direction and orientation remain unchanged.

Thus, normalization separates the direction of a vector from its magnitude.

**Final Results**

||v|| = 5

e = (3/5, 4/5)

||e|| = 1

v = 5e = (3, 4)

All calculations and the reconstruction have been verified.