## Question

Given the following points:

A = (0, 0, 0)
B = (1, 2, 0)
C = (0, 1, 1)
D = (2, 5, 1)

1. Construct the vectors AB and AC.
2. Find the normal vector n = AB x AC using the cross product.
3. Construct the vector AD and check whether AD dot n = 0.
4. Based on this result, decide whether point D lies in the plane determined by A, B, and C. Justify your answer using the coplanarity criterion.

## Solution

**Step 1: Construct the vectors**

We construct three vectors starting from point A.

The first vector is:

AB = B - A

AB = (1 - 0, 2 - 0, 0 - 0)

Therefore:

AB = (1, 2, 0)

The second vector is:

AC = C - A

AC = (0 - 0, 1 - 0, 1 - 0)

Therefore:

AC = (0, 1, 1)

The third vector is:

AD = D - A

AD = (2 - 0, 5 - 0, 1 - 0)

Therefore:

AD = (2, 5, 1)

**Step 2: Calculate the cross product**

The cross product of AB and AC gives a vector perpendicular to both vectors.

Using the cross product formula:

AB x AC = (AB2*AC3 - AB3*AC2,
           AB3*AC1 - AB1*AC3,
           AB1*AC2 - AB2*AC1)

Substituting the components:

AB x AC = (2*1 - 0*1,
           0*0 - 1*1,
           1*1 - 2*0)

Calculating each component:

First component:

2 - 0 = 2

Second component:

0 - 1 = -1

Third component:

1 - 0 = 1

Therefore:

n = AB x AC = (2, -1, 1)

This vector is normal to the plane determined by points A, B, and C.

**Step 3: Calculate the scalar triple product**

Four points are coplanar if the scalar triple product of the three vectors AB, AC, and AD is zero.

The scalar triple product is:

(AB x AC) dot AD

Substituting the calculated vectors:

(2, -1, 1) dot (2, 5, 1)

= 2*2 + (-1)*5 + 1*1

= 4 - 5 + 1
= 0

Therefore, the scalar triple product is zero.

**Step 4: Interpret the result geometrically**

The cross product AB x AC gives a normal vector to the plane through A, B, and C.

The dot product of this normal vector with AD is zero.

This means that AD is perpendicular to the normal vector and therefore lies in the plane through A, B, and C.

Consequently, point D also belongs to this plane.

Thus, all four points lie in the same plane.

**Final Results**

AB = (1, 2, 0)

AC = (0, 1, 1)

AD = (2, 5, 1)

AB x AC = (2, -1, 1)

(AB x AC) dot AD = 0

The four points A, B, C, and D are coplanar.

## Conclusion

The cross product produces a normal vector to the plane determined by A, B, and C.

The scalar triple product is zero, which confirms that the vector AD lies in the same plane.

Therefore, the four given points are coplanar.