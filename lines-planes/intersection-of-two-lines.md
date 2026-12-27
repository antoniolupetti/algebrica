---
title: Intersection of Two Lines
source: https://algebrica.org/intersection-of-two-lines/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - determinant
  - line-equation
  - linear-systems
---
## Intersection of two lines in explicit form

The intersection of two [lines](../lines/) $r$ and $s$ in the [Cartesian plane](../the-cartesian-coordinate-plane/) is the set of points that lie on both lines. Since a point lies on a line if and only if its coordinates satisfy the [equation](../equations/) of the line, finding the intersection requires solving the [system](../systems-of-linear-equations-in-two-variables/) formed by the equations of the two lines. If the lines have exactly one point in common, its coordinates give the unique solution of the system. First consider two nonvertical lines $r$ and $s,$ and let $m_1$ and $m_2$ denote their respective slopes and $q_1$ and $q_2$ their respective $y$-intercepts. Writing the equations in explicit form gives the system:

$$ \tag{1}
\begin{cases}
y=m_1x+q_1 \\[6pt]
y=m_2x+q_2
\end{cases}
$$

Equating the right-hand sides of the equations in system $(1)$ and collecting the terms in $x$ gives:

$$ \tag{2}
\begin{align}
m_1x+q_1 &= m_2x+q_2 \\[6pt]
(m_1-m_2)x &= q_2-q_1
\end{align}
$$

If $m_1\ne m_2,$ we divide both sides of the last equation in $(2)$ by $m_1-m_2$ to obtain the $x$-coordinate of the point of intersection $P$:

$$x_P=\frac{q_2-q_1}{m_1-m_2} \tag{3}$$

To find the $y$-coordinate of $P,$ we substitute $(3)$ into the first equation of system $(1)$ and write the terms over a common denominator:

$$ \tag{4}
\begin{align}
y_P &= m_1\frac{q_2-q_1}{m_1-m_2}+q_1 \\[6pt]
    &= \frac{m_1q_2-m_1q_1+q_1(m_1-m_2)}{m_1-m_2} \\[6pt]
    &= \frac{m_1q_2-m_2q_1}{m_1-m_2}
\end{align}
$$

## Relative positions of two lines

When $m_1=m_2,$ equation $(2)$ reduces to $0=q_2-q_1.$ If $q_1\ne q_2,$ no value of $x$ can satisfy this equality. The lines are therefore parallel and distinct, and system $(1)$ has no solution.

If instead $q_1=q_2,$ the two equations in system $(1)$ are identical. Each value of $x$ corresponds to a point on both lines, so the lines coincide and the system has infinitely many solutions.

![IMG. 1](svg/lines-4.svg)

When $m_1\ne m_2,$ the lines intersect at a single point. In the following figure, the projections of their unique common point $P$ onto the axes give the coordinates $x_P$ and $y_P$ calculated using $(3)$ and $(4).$

![IMG. 2](svg/intersection-of-two-lines-1.svg)

## Intersection of two lines in implicit form

We now consider how to find the point of intersection of two lines whose equations are in implicit form, including the case in which one of the lines is vertical and therefore has no defined slope. Let $r$ and $s$ be the two lines whose equations form the following system:

$$ \tag{5}
\begin{cases}
ax+by+c=0 \\[6pt]
a'x+b'y+c'=0
\end{cases}
$$

For both equations to represent lines, neither $(a,b)$ nor $(a',b')$ can equal $(0,0).$ To determine how many solutions system $(5)$ has, we consider the [determinant](../determinant/) of the [coefficient matrix](../matrices/):

$$
\Delta=\begin{vmatrix}
a & b \\[6pt]
a' & b'
\end{vmatrix}=ab'-a'b \tag{6}
$$

If $b\ne 0$ and $b'\ne 0,$ the slopes are:

$$
\begin{align}
m_1 &= -\frac{a}{b} \\[6pt]
m_2 &= -\frac{a'}{b'}
\end{align}
$$

The condition $m_1=m_2$ is therefore equivalent to $ab'=a'b,$ or equivalently, to $\Delta=0.$ The determinant in $(6)$ is defined even when one or both coefficients of $y$ are zero. When $\Delta\ne 0,$ the [system](../systems-of-linear-equations/) has a unique solution and the lines intersect at a single point, whereas if $\Delta=0,$ the pairs $(a,b)$ and $(a',b')$ are proportional, so there is a number $\lambda\ne 0$ such that $(a',b')=\lambda(a,b).$ Dividing the second equation by $\lambda$ gives two equations with the same coefficients of $x$ and $y.$ If $c'/\lambda\ne c,$ the lines are parallel and distinct and the system has no solution, whereas if $c'/\lambda=c,$ the two equations describe the same line and the system has infinitely many solutions.

We now return to the case $\Delta\ne 0,$ in which the lines $r$ and $s$ intersect at a single point. To find the coordinates of their point of intersection, we apply the [elimination method](../systems-of-linear-equations-in-two-variables/) to system $(5).$ To eliminate $y,$ we multiply the first equation by $b'$ and the second by $b,$ then subtract the second from the first. To eliminate $x,$ we multiply the two original equations by $a'$ and $a,$ respectively, then subtract the first from the second. This gives:

$$ \tag{7}
\begin{align}
(ab'-a'b)x &= bc'-b'c \\[6pt]
(ab'-a'b)y &= a'c-ac'
\end{align}
$$

The common coefficient in the two equations in $(7)$ is the determinant defined in $(6),$ so dividing by $\Delta$ gives the coordinates of the point of intersection:

$$ \tag{8}
\begin{align}
x &= \frac{bc'-b'c}{\Delta} \\[6pt]
y &= \frac{a'c-ac'}{\Delta}
\end{align}
$$

The formulas in $(8)$ are precisely those obtained by applying [Cramer's rule](../cramers-rule/) to system $(5).$ As an example, let us find the point of intersection of the lines $y=x+2$ and $y=-2x+8.$ Writing the two [equations](../linear-equations/) in implicit form gives the system:

$$ \tag{9}
\begin{cases}
x-y+2=0 \\[6pt]
2x+y-8=0
\end{cases}
$$

From $(6)$ we obtain $\Delta=1\cdot 1-2(-1)=3,$ so the lines intersect at a single point. Substituting the coefficients of system $(9)$ into $(8)$ gives:

$$ \tag{10}
\begin{align}
x &= \frac{(-1)(-8)-1\cdot 2}{3}=2 \\[6pt]
y &= \frac{2\cdot 2-1(-8)}{3}=4
\end{align}
$$

From $(10)$ we see that the two lines meet at $(2,4).$ Finally, consider the vertical line $x=3$ and the line $y=2x-1.$ In implicit form, the system is:

$$ \tag{11}
\begin{cases}
x-3=0 \\[6pt]
2x-y-1=0
\end{cases}
$$

In the first equation of $(11),$ the coefficient of $y$ is zero, but the determinant of the system is $\Delta=1(-1)-2\cdot 0=-1.$ We can therefore apply $(8)$ in this case as well:

$$
\begin{align}
x_P &= \frac{0(-1)-(-1)(-3)}{-1}=3 \\[6pt]
y_P &= \frac{2(-3)-1(-1)}{-1}=5
\end{align}
$$

The lines meet at $(3,5),$ as we can verify by substituting $x=3$ directly into the equation $y=2x-1.$

## Matrix interpretation

In the examples above, the determinant $\Delta$ in $(6)$ is always nonzero, and solving the system is fairly straightforward. When $\Delta=0,$ we can distinguish between distinct parallel lines and coincident lines by applying the [Rouché-Capelli theorem](../rouche-capelli-theorem/) to system $(5)$ written in the following matrix form:

$$
\begin{align}
A &=
\begin{pmatrix}
a & b \\[6pt]
a' & b'
\end{pmatrix}
\qquad
\mathbf{b} =
\begin{pmatrix}
-c \\[6pt]
-c'
\end{pmatrix}
\end{align}
$$

By the Rouché-Capelli theorem, the system has a solution only if $A$ and the [augmented matrix](../systems-of-linear-equations/) $(A\mid\mathbf{b})$ have the same [rank](../rank-of-a-matrix/). When $\Delta\ne 0,$ the rank of $A$ is $2$ and equals that of the augmented matrix, which has only two rows. Since the common rank equals the number of unknowns, the system has a unique solution, so the lines intersect at a single point. When $\Delta=0,$ the two rows of $A$ are nonzero and satisfy the following relation:

$$(a',b')=\lambda(a,b) \tag{12}$$

Thus, in this case, the rank of $A$ is $1.$ If $c'=\lambda c,$ the proportionality relation in $(12)$ also holds for the rows of the augmented matrix, so its rank is $1$ and the system has infinitely many solutions depending on one parameter, which means that the lines coincide.

Finally, if $c'\ne\lambda c,$ the rows of the augmented matrix are [linearly independent](../linear-combinations/), and its rank is $2.$ Since the two matrices have different ranks, the system has no solution and the lines are distinct and parallel.
