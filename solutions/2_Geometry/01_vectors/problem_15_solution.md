## Question

For a = (1, 2, 1), b = (2, 4, 2), and c = (2, 0, 3), compute the cosine for every pair, order the pairwise angles, and explain the value for a and b.

## Solution

**Step 1: Write the cosine formula**

The cosine of the angle between two nonzero vectors u and v is calculated using:

cos(theta) = (u dot v) / (|u| * |v|)

First, we calculate the lengths of all three vectors.

For vector a:

|a| = sqrt(1^2 + 2^2 + 1^2)

|a| = sqrt(1 + 4 + 1)

|a| = sqrt(6)

For vector b:

|b| = sqrt(2^2 + 4^2 + 2^2)

|b| = sqrt(4 + 16 + 4)

|b| = sqrt(24)

For vector c:

|c| = sqrt(2^2 + 0^2 + 3^2)

|c| = sqrt(4 + 0 + 9)

|c| = sqrt(13)

**Step 2: Calculate the cosine between a and b**

First, calculate their dot product:

a dot b = 1*2 + 2*4 + 1*2

a dot b = 2 + 8 + 2

a dot b = 12

Using the cosine formula:

cos(theta_ab) = (a dot b) / (|a| * |b|)

= 12 / (sqrt(6) * sqrt(24))

= 12 / sqrt(144)

= 12 / 12

Therefore:

cos(theta_ab) = 1

This means that the angle between a and b is 0 degrees.

**Step 3: Calculate the cosine between a and c**

First, calculate their dot product:

a dot c = 1*2 + 2*0 + 1*3

a dot c = 2 + 0 + 3

a dot c = 5

Using the cosine formula:

cos(theta_ac) = (a dot c) / (|a| * |c|)

= 5 / (sqrt(6) * sqrt(13))

Therefore:

cos(theta_ac) = 5 / sqrt(78)

**Step 4: Calculate the cosine between b and c**

First, calculate their dot product:

b dot c = 2*2 + 4*0 + 2*3

b dot c = 4 + 0 + 6

b dot c = 10

Using the cosine formula:

cos(theta_bc) = (b dot c) / (|b| * |c|)

= 10 / (sqrt(24) * sqrt(13))

= 10 / sqrt(312)

Since sqrt(312) = 2*sqrt(78):

cos(theta_bc) = 10 / (2*sqrt(78))

Therefore:

cos(theta_bc) = 5 / sqrt(78)

**Step 5: Compare and order the angles**

The three cosine values are:

cos(theta_ab) = 1

cos(theta_ac) = 5 / sqrt(78)

cos(theta_bc) = 5 / sqrt(78)

Since cosine decreases as the angle increases on the interval from 0 to pi, a larger cosine corresponds to a smaller angle.

Therefore:

theta_ab < theta_ac = theta_bc

The angle between a and b is 0 degrees.

The other two angles are equal because their cosine values are equal.

**Step 6: Explain why the angle between a and b is zero**

Notice that:

b = 2a

Indeed:

2a = 2*(1, 2, 1)

2a = (2, 4, 2)

This is exactly vector b.

Therefore, b is a positive scalar multiple of a.

Multiplying a vector by a positive scalar changes its length but does not change its direction.

Consequently, a and b point in exactly the same direction, so the angle between them is zero degrees.

**Final Results**

cos(theta_ab) = 1

cos(theta_ac) = 5 / sqrt(78)

cos(theta_bc) = 5 / sqrt(78)

Angle ordering:

theta_ab < theta_ac = theta_bc

The angle between a and b is 0 degrees because b = 2a.

## Conclusion

The cosine formula gives the pairwise angles between the three vectors.

Vectors a and b have the same direction because b is twice a.

The remaining two angles are equal because their cosine values are equal.

Therefore, the increasing order of the angles is:

theta_ab < theta_ac = theta_bc.