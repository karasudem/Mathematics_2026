## Question

Find the intersection line of the two planes:

Pi1: x + y + z = 3

Pi2: x - y + z = 1

Find the parametric equation of the intersection line and its direction vector in two ways:

1. By solving the system of equations.
2. By calculating the cross product of the two normal vectors.

Compare the two direction vectors.

## Solution

**Step 1: Solve the system of equations**

The two plane equations are:

x + y + z = 3

x - y + z = 1

Subtract the second equation from the first equation:

(x + y + z) - (x - y + z) = 3 - 1

2y = 2

Therefore:

y = 1

Substitute y = 1 into the first plane equation:

x + 1 + z = 3

x + z = 2

Rearrange:

z = 2 - x

**Step 2: Write the parametric equation of the intersection line**

Let:

x = t

Then:

y = 1

z = 2 - t

Therefore, the parametric equation is:

L: (x, y, z) = (0, 1, 2) + t(1, 0, -1)

The direction vector is:

v = (1, 0, -1)

**Step 3: Find the direction vector using the cross product**

The normal vector of the first plane is:

n1 = (1, 1, 1)

The normal vector of the second plane is:

n2 = (1, -1, 1)

The direction vector of the intersection line is perpendicular to both normal vectors.

Therefore, we calculate their cross product:

v = n1 x n2

v = (1, 1, 1) x (1, -1, 1)

Calculate each component:

v = (1(1) - 1(-1), 1(1) - 1(1), 1(-1) - 1(1))

v = (1 + 1, 1 - 1, -1 - 1)

Therefore:

v = (2, 0, -2)

We can simplify this vector by dividing each component by 2:

v = (1, 0, -1)

**Step 4: Compare the two direction vectors**

Using the system of equations, we obtained:

v1 = (1, 0, -1)

Using the cross product, we obtained:

v2 = (2, 0, -2)

These vectors are scalar multiples of each other:

v2 = 2v1

Therefore, they represent the same direction.

**Step 5: Verify the intersection line**

The parametric equations are:

x = t
y = 1
z = 2 - t

Substitute into the first plane equation:

t + 1 + (2 - t) = 3

3 = 3

Now substitute into the second plane equation:

t - 1 + (2 - t) = 1

1 = 1

Both equations are satisfied for every value of t.

Therefore, the entire line belongs to both planes.

## Conclusion

The intersection line of the two planes is:

L: (x, y, z) = (0, 1, 2) + t(1, 0, -1)

The direction vector obtained from the system of equations is:

v1 = (1, 0, -1)

The direction vector obtained from the cross product is:

v2 = (2, 0, -2)

Both vectors represent the same direction because they are scalar multiples of each other.

The parametric line satisfies both plane equations.