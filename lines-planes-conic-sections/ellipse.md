---
title: The Ellipse
source: https://algebrica.org/ellipse/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - conic-sections
  - ellipse
---
## Definition

A [conic](../introduction-to-conics/) is a second-degree algebraic curve in the [plane](../the-cartesian-coordinate-plane/), defined as the [set](../sets/) of points $(x,y)\in\mathbb{R}^2$ that satisfy a general [quadratic equation](../quadratic-equations/) in the variables $x$ and $y$ of the following form:

$$f(x,y) = a_{11}x^2 + 2a_{12}xy + a_{22}y^2 + 2a_{13}x + 2a_{23}y + a_{33} = 0 \tag{1}$$

Among the conics described by $(1),$ an ellipse arises when a [plane](../planes/) intersects just one nappe of the cone along a closed curve.

![IMG. 1](svg/ellipse-1.svg)


If we place the origin at the center of the ellipse and take its major and minor axes as the $x$- and $y$-axes, respectively, the cross term and the linear terms in $(1)$ vanish. Dividing both sides by $-a_{33}$ and moving the constant term to the right-hand side gives the standard equation of the ellipse:

$$\frac{x^2}{a^2}+\frac{y^2}{b^2}=1 \tag{2}$$

Given two fixed points $F_1$ and $F_2$ in the plane, an ellipse is the set of all points $P$ for which the sum of the distances from $P$ to the two foci is constant, so the following relation holds:

$$\overline{PF_1} + \overline{PF_2} = k \tag{3}$$

![IMG. 2](svg/ellipse-2.svg)

If we set $F_1=(-c,0)$ and $F_2=(c,0),$ with $c\geq 0,$ the center of the ellipse is the [midpoint](../the-cartesian-coordinate-plane/) of the segment $F_1F_2$ and coincides with the origin, while the distance between the foci is $2c.$ By the [triangle inequality](../complex-number-fundamental-inequalities/), the sum of the distances in $(3)$ is at least $2c,$ with equality if and only if $P$ lies on the segment $F_1F_2.$ Thus, $(3)$ defines a nondegenerate ellipse if and only if $k\gt 2c.$ In this coordinate system, the parameters $a$ and $b$ in the standard equation $(2)$ are the lengths of the semi-major and semi-minor axes, respectively, with $a\geq b\gt 0.$

![IMG. 3](svg/ellipse-4.svg)

In this coordinate system, dividing $(1)$ by $-a_{33}$ and comparing its coefficients with those in $(2)$ gives:

$$
\begin{align}
a^2 &= -\frac{a_{33}}{a_{11}} \\[6pt]
b^2 &= -\frac{a_{33}}{a_{22}} \tag{4}
\end{align}
$$

To identify an ellipse directly from the coefficients of $(1)$ without reducing the equation to the standard form $(2),$ we can use the full coefficient [matrix](../matrices/) $A$ and its leading principal block $A_0$ corresponding to the quadratic terms:

$$
\begin{align}
A &= \begin{pmatrix}
a_{11} & a_{12} & a_{13} \\[6pt]
a_{12} & a_{22} & a_{23} \\[6pt]
a_{13} & a_{23} & a_{33}
\end{pmatrix}
\qquad
A_0 = \begin{pmatrix}
a_{11} & a_{12} \\[6pt]
a_{12} & a_{22}
\end{pmatrix} \tag{5}
\end{align}
$$

Equation $(1)$ defines a real nondegenerate ellipse if and only if the matrices in $(5)$ satisfy the following conditions:

$$
\begin{align}
\det A &\neq 0 \\[6pt]
\det A_0 &\gt 0 \\[6pt]
\det A\cdot\mathrm{tr}(A_0) &\lt 0 \tag{6}
\end{align}
$$

In $(6),$ $\mathrm{tr}(A_0)$ denotes the trace of $A_0,$ that is, the sum $a_{11}+a_{22}$ of the entries on the [main diagonal](../matrices/).
## Deriving the standard equation

Let us derive the standard equation $(2)$ of the ellipse from the focal definition in $(3).$ To determine the constant $k,$ we choose the vertex $P=(a,0)$ at the right-hand end of the major axis and add its distances from the foci $F_1=(-c,0)$ and $F_2=(c,0)$:

$$
\begin{align}
k &= \overline{PF_1}+\overline{PF_2} \\[6pt]
  &= (a+c)+(a-c)=2a \tag{7}
\end{align}
$$

By $(7),$ equation $(3)$ takes the following form for an arbitrary point $P=(x,y)$ on the ellipse:

$$\sqrt{(x+c)^2+y^2} + \sqrt{(x-c)^2+y^2} = 2a \tag{8}$$

Carrying out the calculations gives:

$$
\begin{align}
\sqrt{(x+c)^2+y^2} &= 2a - \sqrt{(x-c)^2+y^2} \\[6pt]
(x+c)^2+y^2 &= 4a^2 - 4a\sqrt{(x-c)^2+y^2} + (x-c)^2+y^2 \\[6pt]
4cx &= 4a^2 - 4a\sqrt{(x-c)^2+y^2} \\[6pt]
a\sqrt{(x-c)^2+y^2} &= a^2 - cx
\end{align}
$$

Squaring both sides and collecting the terms in $x^2,$ we obtain:

$$
\begin{align}
a^2\left((x-c)^2+y^2\right) &= a^4 - 2a^2cx + c^2x^2 \\[6pt]
a^2x^2 - 2a^2cx + a^2c^2 + a^2y^2 &= a^4 - 2a^2cx + c^2x^2 \\[6pt]
x^2(a^2-c^2) + a^2y^2 &= a^2(a^2-c^2) \tag{9}
\end{align}
$$

Setting $x=0$ in $(9)$ gives $y^2=a^2-c^2,$ and since the ellipse intersects the $y$-axis at the co-vertices $(0,\pm b),$ it follows that $b^2=a^2-c^2.$ Substituting this result into $(9)$ and dividing both sides by $a^2b^2,$ we recover the standard form in $(2)$:

$$
\begin{align}
b^2x^2+a^2y^2 &= a^2b^2 \\[6pt]
\frac{x^2}{a^2}+\frac{y^2}{b^2} &= 1 \tag{10}
\end{align}
$$

Conversely, if $P=(x,y)$ satisfies $(10),$ substituting $y^2=b^2(1-x^2/a^2)$ into $(8)$ gives:

$$
\begin{align}
\overline{PF_1} &= \sqrt{\left(a+\frac{cx}{a}\right)^2}=a+\frac{cx}{a} \\[6pt]
\overline{PF_2} &= \sqrt{\left(a-\frac{cx}{a}\right)^2}=a-\frac{cx}{a}
\end{align}
$$

Since $|x|\leq a$ and $c\lt a,$ we have:

$$a\pm \frac{cx}{a}\geq a-c\gt 0$$

Thus, the sum of the distances is $2a,$ as required by $(8).$ Finally, if the foci of the ellipse lie on the $y$-axis, interchanging $x$ and $y$ in $(2)$ gives:

$$\frac{x^2}{b^2}+\frac{y^2}{a^2}=1$$

Let us now find the standard equation of an ellipse given the coordinates of its vertices and foci. Consider, for example, the vertices $(\pm 10,0)$ and the foci $(\pm 6,0).$ The midpoint of the vertices is the origin, so the semi-major axis has length $a=10$ and the distance from the center to either focus is $c=6.$ It follows that:

$$b^2=a^2-c^2=100-36=64$$

Since the major axis coincides with the $x$-axis, equation $(2)$ becomes:

$$
\begin{align}
\frac{x^2}{100}+\frac{y^2}{64} &= 1 \tag{11}
\end{align}
$$

If instead the vertices are $(2,-1)$ and $(2,9)$ and the foci are $(2,1)$ and $(2,7),$ the major axis lies on the [line](../lines/) $x=2,$ so to find the lengths of the semi-axes, we first locate the center $C$:

$$
\begin{align}
C &= \left(2,\frac{-1+9}{2}\right)=(2,4) \\[6pt]
a &= 9-4=5 \\[6pt]
c &= 7-4=3 \\[6pt]
b &= \sqrt{25-9}=4 \tag{12}
\end{align}
$$

Since the center is $C=(2,4),$ we replace $x$ with $x-2$ and $y$ with $y-4$ in the standard equation for an ellipse with a vertical major axis to obtain:

$$
\begin{align}
\frac{(x-2)^2}{16}+\frac{(y-4)^2}{25} &= 1 \tag{13}
\end{align}
$$

## Ellipse with an arbitrary center

Let us now find the equation of an ellipse when its center is translated from the origin to an arbitrary point $C=(h,k).$

![IMG. 4](svg/ellipse-5.svg)

We first note that the lengths of the semi-axes and the eccentricity remain unchanged and that we can express the coordinates of a point relative to the new center by making the following substitution in $(2)$:

$$
\begin{align}
x &\mapsto x-h \\[6pt]
y &\mapsto y-k
\end{align}
$$

If the major axis is parallel to the $x$-axis, we obtain:

$$
\begin{align}
\frac{(x-h)^2}{a^2}+\frac{(y-k)^2}{b^2} &= 1 \tag{14}
\end{align}
$$

From $(14)$ we find the coordinates of the vertices $A_1,A_2,$ the co-vertices $B_1,B_2$ and the foci $F_1,F_2,$ where $c=\sqrt{a^2-b^2}$:

$$
\begin{align}
A_1 &= (h-a,k) & A_2 &= (h+a,k) \\[6pt]
B_1 &= (h,k-b) & B_2 &= (h,k+b) \\[6pt]
F_1 &= (h-c,k) & F_2 &= (h+c,k) \tag{15}
\end{align}
$$

If the major axis is parallel to the $y$-axis, we interchange the denominators in $(14)$ to obtain the standard equation of the translated ellipse:

$$
\begin{align}
\frac{(x-h)^2}{b^2}+\frac{(y-k)^2}{a^2} &= 1 \tag{16}
\end{align}
$$

## Reduction to standard form

If $(1)$ represents an ellipse and has no cross term $xy,$ we can find the center and the lengths of the semi-axes by [completing the square](../completing-the-square/) in each variable. Let us apply this procedure to the following equation:

$$
\begin{align}
4x^2+9y^2-16x+18y-11 &= 0 \tag{17}
\end{align}
$$

Grouping the terms in $x$ and those in $y$ and factoring out the coefficients of the quadratic terms, we can write $(17)$ as follows:

$$
\begin{align}
4(x^2-4x)+9(y^2+2y) &= 11 \tag{18}
\end{align}
$$

To complete the squares in $(18),$ we carry out the following calculations:

$$
\begin{align}
4(x^2-4x+4)+9(y^2+2y+1) &= 11+16+9 \\[6pt]
4(x-2)^2+9(y+1)^2 &= 36 \\[6pt]
\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4} &= 1 \tag{19}
\end{align}
$$

Comparing $(19)$ with $(14)$ gives the center and the lengths of the semi-axes of the ellipse. Since the major axis is parallel to the $x$-axis, we use $(15)$ to find the coordinates of the vertices and foci:

$$
\begin{align}
a &= 3 & b &= 2 \\[6pt]
C &= (2,-1) & c &= \sqrt{9-4}=\sqrt{5} \\[6pt]
A_1 &= (-1,-1) & A_2 &= (5,-1) \\[6pt]
B_1 &= (2,-3) & B_2 &= (2,1) \\[6pt]
F_1 &= (2-\sqrt{5},-1) & F_2 &= (2+\sqrt{5},-1) \tag{20}
\end{align}
$$

## Eccentricity

In addition to its foci, an ellipse is characterized by its eccentricity, the ratio of the distance between the foci to the length of the major axis. For every nondegenerate ellipse, the eccentricity $e$ satisfies the following [inequality](../inequalities/):

$$0 \leq e \lt 1 \tag{21}$$

Its value is given by the following expression:

$$e = \frac{c}{a} = \frac{\sqrt{a^2 - b^2}}{a} \tag{22}$$

![IMG. 5](svg/ellipse-3.svg)

The closer $e$ is to $0,$ the more closely the ellipse resembles a [circle](../circumference/). As $e$ approaches $1,$ the ellipse becomes more elongated.

## Area and perimeter

Let us now calculate the area and perimeter of the ellipse. To find the area, we start with a disk of radius $a$ and multiply the $y$-coordinate of each point by $b/a.$ This gives the region bounded by the ellipse in $(2).$ The $x$-coordinates remain unchanged, so the area is also multiplied by $b/a.$ We can therefore write:

$$
\begin{align}
A &= \pi a^2\frac{b}{a}=\pi ab \tag{23}
\end{align}
$$

To calculate the perimeter $L,$ we note that it is four times the [length of the arc](../arc-length-of-a-curve/) in the first quadrant. In terms of the eccentricity given by $(22),$ we can therefore express the perimeter using the complete elliptic integral of the second kind $E(e)$:

$$
\begin{align}
L &= 4a\int_0^{\pi/2}\sqrt{1-e^2\sin^2\theta}\ d\theta \\[6pt]
  &= 4aE(e) \tag{24}
\end{align}
$$

Since $(24)$ cannot in general be expressed in terms of elementary functions, we can use Ramanujan's approximation for ellipses of moderate eccentricity:

$$
\begin{align}
L &\approx \pi\left[3(a+b)-\sqrt{(3a+b)(a+3b)}\right] \tag{25}
\end{align}
$$

When $a=b,$ however, $(25)$ gives the exact value $2\pi a.$

## Parametric and polar equations

In addition to the representation in $(2),$ an ellipse admits both a parametric representation and a representation in [polar coordinates](../polar-coordinates/). To derive the parametric equations of the ellipse in $(2),$ we choose the following point on a [circle](../circumference/) with center $O=(0,0)$ and radius $a$:

$$Q=(a\cos t,a\sin t) \tag{26}$$

As in the area calculation in $(23),$ we leave the $x$-coordinate of $Q$ unchanged and multiply its $y$-coordinate by $b/a$ to obtain the coordinates $x$ and $y$ of the corresponding point $P$:

$$
\begin{align}
x &= a\cos t \\[6pt]
y &= b\sin t \tag{27}
\end{align}
$$

As $t$ varies over the [interval](../intervals/) $[0,2\pi),$ the point $P=(x,y)$ traces the entire ellipse. The parameter $t,$ called the eccentric anomaly, measures the [angle](../angles-and-angular-measure/) that the radius $OQ$ makes with the positive $x$-axis and generally differs from the angle $\gamma,$ which is the polar angle of $P$ relative to the center:

![IMG. 6](svg/ellipse-6.svg)

To express the equation of the ellipse in polar coordinates, we take the focus $F_2=(c,0)$ as the pole. We denote the distance from $F_2$ to $P$ by $r$ and the angle that the ray $F_2P$ makes with the positive $x$-axis by $\theta.$ The $x$-coordinate of $P$ is therefore $x=c+r\cos\theta.$ From $(7)$ we find the distance from $P$ to the other focus, $\overline{F_1P}=2a-r.$ Taking the difference of the squares of the distances to the two foci gives:

$$
\begin{align}
(2a-r)^2-r^2 &= (x+c)^2-(x-c)^2 \\[6pt]
4a^2-4ar &= 4c(c+r\cos\theta) \\[6pt]
r(a+c\cos\theta) &= a^2-c^2=b^2 \tag{28}
\end{align}
$$

Let $\ell=b^2/a.$ Dividing $(28)$ by $a$ and recalling that $e=c/a,$ we obtain the polar equation of the ellipse:

$$
\begin{align}
r(\theta) &= \frac{\ell}{1+e\cos\theta} \tag{29}
\end{align}
$$

When $\theta=\pi/2,$ the segment $F_2P$ is perpendicular to the major axis and, by symmetry, forms half of the chord through $F_2$ and $P.$ Its length, called the semi-latus rectum, follows from $(29)$:

$$
\begin{align}
r\left(\frac{\pi}{2}\right) &= \ell = \frac{b^2}{a} \tag{30}
\end{align}
$$

## Ellipses and lines

To study the intersections of a line with the ellipse, let us return to the Cartesian equation $(2).$ Consider a [nonvertical line](../lines/) with equation:

$$y=mx+q \tag{31}$$

In $(2)$ we substitute $mx+q$ for $y$ as in $(31)$ and multiply both sides by $a^2b^2.$ The $x$-coordinates of the points of intersection are the real solutions of the following equation:

$$
\begin{align}
(a^2m^2+b^2)x^2+2a^2mqx+a^2(q^2-b^2) &= 0 \tag{32}
\end{align}
$$

The [discriminant](../quadratic-formula/) $\Delta$ of $(32)$ is:

$$\Delta=4a^2b^2(a^2m^2+b^2-q^2) \tag{33}$$ 
Its sign determines which of the following cases applies:

+ When $\Delta\gt 0,$ the line is a secant and therefore intersects the ellipse at two distinct points.
+ If $\Delta=0,$ the line is tangent to the ellipse at a single point.
+ Finally, when $\Delta\lt 0,$ the line does not intersect the ellipse.

For a vertical line $x=h,$ equation $(2)$ gives $y^2=b^2(1-h^2/a^2).$ Thus, the line is a secant if $|h|\lt a,$ is tangent to the ellipse if $|h|=a$ and lies outside the ellipse if $|h|\gt a.$

To find the tangent at a point $P_0=(x_0,y_0)$ on the ellipse with $y_0\neq 0,$ we require $x_0$ to be a [double root](../roots-of-a-polynomial/) of $(32).$ Since $mx_0+q=y_0,$ we obtain:

$$
\begin{align}
(a^2m^2+b^2)x_0+a^2mq &= 0 \\[6pt]
b^2x_0+a^2my_0 &= 0 \\[6pt]
m &= -\frac{b^2x_0}{a^2y_0} \tag{34}
\end{align}
$$

Substituting $(34)$ into $y-y_0=m(x-x_0)$ and using the fact that $P_0$ satisfies $(2),$ we obtain the equation of the tangent:

$$
\begin{align}
\frac{xx_0}{a^2}+\frac{yy_0}{b^2}
&= \frac{x_0^2}{a^2}+\frac{y_0^2}{b^2} = 1 \tag{35}
\end{align}
$$

Equation $(35)$ also holds when $y_0=0.$ In this case, $x_0=\pm a$ and $(35)$ reduces to $x=x_0,$ the equation of the vertical tangent at the vertex in question.

## Summary

[class="entry-summary"]
- **Definition** An _ellipse_ is the set of points in the plane for which the sum of the distances from two fixed points is constant. These two points are called the _foci_ (plural of _focus_).
- **Equation** $\displaystyle \frac{x^2}{a^2}+\frac{y^2}{b^2}=1$ (standard form)
- **Center** $(0,0)$
- **Foci** $(\pm c,0)$ where $c=\sqrt{a^2-b^2}$ if $a\gt b.$
- **Foci** $(0,\pm c)$ where $c=\sqrt{b^2-a^2}$ if $a\lt b.$
- **x-intercepts** $(a,0)$ and $(-a,0)$
- **y-intercepts** $(0,b)$ and $(0,-b)$
- **Focal property** For any point $P$ on the ellipse, the sum of its distances from the foci is $2a$ if $a\gt b$ or $2b$ if $b\gt a.$
- **Special case** If $a=b,$ the ellipse is a circle.
[/class]