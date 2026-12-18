---
title: Hyperbola
source: https://algebrica.org/hyperbola/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - asymptote
  - conic-sections
  - eccentricity
  - focus
  - hyperbola
  - vertex
---
## Definition

A [conic](../introduction-to-conics/) is a second-degree algebraic curve in the [plane](../the-cartesian-coordinate-plane/), defined as the [set](../sets/) of points $(x,y)\in\mathbb{R}^2$ that satisfy a [quadratic equation](../quadratic-equations/) in the variables $x$ and $y$ of the following form:

$$f(x,y) = a_{11}x^2 + 2a_{12}xy + a_{22}y^2 + 2a_{13}x + 2a_{23}y + a_{33} = 0 \tag{1}$$

The coefficients $a_{ij}$ are [real numbers](../real-numbers/), and at least one of $a_{11},$ $a_{12},$ and $a_{22}$ is nonzero. Among the conics described by $(1),$ a hyperbola arises when a [plane](../planes/) intersects both nappes of the cone without passing through its vertex. The intersection consists of two disjoint, unbounded curves called the branches of the hyperbola.

![IMG.1](svg/hyperbola-1.svg)

If we place the origin at the center of the hyperbola and take the transverse and conjugate axes as the $x$- and $y$-axes, respectively, the cross term and the linear terms in $(1)$ vanish. Moving the constant term to the right-hand side and dividing both sides by $-a_{33},$ we obtain the standard equation of the hyperbola:

$$\frac{x^2}{a^2}-\frac{y^2}{b^2}=1 \tag{2}$$

Given two distinct fixed points $F_1$ and $F_2$ in the plane, called the foci, a hyperbola is the set of points $P$ for which the [absolute value](../absolute-value/) of the difference between the distances to the two foci is constant:

$$\left|\overline{PF_1}-\overline{PF_2}\right|=k \tag{3}$$

![IMG.2](svg/hyperbola-2.svg)

If we set $F_1=(-c,0)$ and $F_2=(c,0),$ with $c\gt 0,$ the center of the hyperbola is the [midpoint](../the-cartesian-coordinate-plane/) of the segment $F_1F_2$ and coincides with the origin, while the distance between the foci is $2c.$ By the [reverse triangle inequality](../complex-number-fundamental-inequalities/), the left-hand side of $(3)$ is at most $2c.$ For $k=2c$ we obtain the two rays on the $x$-axis defined by $x\leq -c$ and $x\geq c,$ whereas for $k=0$ we obtain the $y$-axis. Thus, $(3)$ defines a nondegenerate hyperbola, a curve consisting of two distinct branches, neither of which is a straight line, if and only if the following condition holds:

$$0\lt k\lt 2c$$

The transverse axis passes through the foci and intersects the hyperbola at the vertices $A=(a,0)$ and $A'=(-a,0).$ The conjugate axis is the [line](../lines/) through the center perpendicular to the transverse axis and does not intersect the curve. The co-vertices $B=(0,b)$ and $B'=(0,-b)$ lie on this axis. The parameters $a$ and $b$ in $(2)$ are the lengths of the semi-transverse and semi-conjugate axes, respectively.

![IMG.3](svg/hyperbola-3.svg)

In this coordinate system, dividing $(1)$ by $-a_{33}$ and comparing the coefficients with those in $(2)$ gives:

$$
\begin{align}
a^2 &= -\frac{a_{33}}{a_{11}} \\[6pt]
b^2 &= \frac{a_{33}}{a_{22}} \tag{4}
\end{align}
$$

To identify a hyperbola directly from the coefficients of $(1)$ without reducing the equation to the standard form $(2),$ we can use the full [coefficient matrix](../matrices/) $A$ and its leading principal block $A_0$ corresponding to the quadratic terms:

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

Equation $(1)$ defines a real nondegenerate hyperbola if and only if the matrices in $(5)$ satisfy the following conditions:

$$
\begin{align}
\det A &\neq 0 \\[6pt]
\det A_0 &\lt 0 \tag{6}
\end{align}
$$

The lines $x=\pm a$ and $y=\pm b$ bound the central rectangle, whose sides have lengths $2a$ and $2b.$ The lines containing its diagonals are the [asymptotes](../asymptotes/) of the hyperbola:

$$y=\pm\frac{b}{a}x \tag{7}$$

If the foci lie on the $y$-axis, the roles of $x$ and $y$ are reversed. The transverse axis is vertical, the vertices are $(0,\pm a),$ the co-vertices are $(\pm b,0),$ and the foci are $(0,\pm c).$ The standard equation becomes:

$$\frac{y^2}{a^2}-\frac{x^2}{b^2}=1 \tag{8}$$

In this case, the equations of the asymptotes are:

$$y = \pm\frac{a}{b}x \tag{9}$$

## Deriving the standard equation

To derive the standard equation $(2)$ of the hyperbola, we first determine the constant $k$ in $(3)$ by considering the vertex $A=(a,0).$ Since $k\lt 2c,$ the vertex lies between the two foci, so $a\lt c.$ The difference between the distances from $A$ to $F_1$ and $F_2$ is given by:

$$
\begin{align}
k &= \overline{AF_1}-\overline{AF_2} \\[6pt]
  &= (c+a)-(c-a)=2a \tag{10}
\end{align}
$$

Thus, for an arbitrary point $P=(x,y)$ on the hyperbola, $(3)$ and $(10)$ give:

$$\left|\sqrt{(x+c)^2+y^2}-\sqrt{(x-c)^2+y^2}\right|=2a \tag{11}$$

First consider a point $P$ on the right branch. Since $P$ is closer to $F_2$ than to $F_1,$ the difference in $(11)$ is positive. We can therefore remove the absolute value signs, isolate the first [radical](../radicals/), and square both sides:

$$
\begin{align}
\sqrt{(x+c)^2+y^2} &= 2a+\sqrt{(x-c)^2+y^2} \\[6pt]
(x+c)^2-(x-c)^2 &= 4a^2+4a\sqrt{(x-c)^2+y^2} \\[6pt]
4cx &= 4a^2+4a\sqrt{(x-c)^2+y^2} \\[6pt]
a\sqrt{(x-c)^2+y^2} &= cx-a^2 \tag{12}
\end{align}
$$

Squaring both sides of $(12)$ and collecting the terms in $x^2,$ we finally obtain:

$$
\begin{align}
a^2\left((x-c)^2+y^2\right) &= c^2x^2-2a^2cx+a^4 \\[6pt]
a^2x^2+a^2c^2+a^2y^2 &= c^2x^2+a^4 \\[6pt]
(c^2-a^2)x^2-a^2y^2 &= a^2(c^2-a^2) \tag{13}
\end{align}
$$

Replacing $x$ with $-x$ in $(11)$ interchanges the two radicals and leaves the absolute value of their difference unchanged. Equation $(13)$ also remains unchanged because $x$ appears only as a square. Thus, $(13)$ holds on the left branch as well.

Since $c\gt a,$ we can divide both sides of $(13)$ by $a^2(c^2-a^2)$ to obtain:

$$\frac{x^2}{a^2}-\frac{y^2}{c^2-a^2}=1 \tag{14}$$

Comparing $(14)$ with $(2)$ gives the relationship between the lengths of the semi-axes and the distance from the center to either focus:

$$b^2=c^2-a^2 \qquad\Longleftrightarrow\qquad c^2=a^2+b^2 \tag{15}$$

Equation $(15)$ has a geometric interpretation. If we denote the origin by $O,$ triangle $OAB$ has a [right angle](../right-triangle-trigonometry/) at $O$ and legs of lengths $a$ and $b.$ By the [Pythagorean theorem](../pythagorean-theorem/), the hypotenuse $AB$ therefore has length $c.$

We now verify that every point $P=(x,y)$ satisfying $(2)$ also satisfies $(11).$ Solving $(2)$ for $y^2$ gives:

$$y^2=b^2\left(\frac{x^2}{a^2}-1\right)$$

Substituting this expression into the formulas for the [distances](../the-cartesian-coordinate-plane/) to the foci and using $(15),$ we obtain:

$$
\begin{align}
\overline{PF_1} &= \sqrt{\left(\frac{cx}{a}+a\right)^2} = \left|\frac{cx}{a}+a\right| \\[6pt]
\overline{PF_2} &= \sqrt{\left(\frac{cx}{a}-a\right)^2} = \left|\frac{cx}{a}-a\right| \tag{16}
\end{align}
$$

It follows from $(2)$ that $|x|\geq a,$ so $|cx/a|\geq c\gt a.$ The two expressions inside the absolute value signs in $(16)$ are both positive for $x\geq a$ and both negative for $x\leq -a.$ Hence $\overline{PF_1}-\overline{PF_2}$ equals $2a$ on the right branch and $-2a$ on the left branch, as required by $(11).$ We have thus derived the standard equation $(2)$ of the hyperbola from the focal definition $(3).$

## Hyperbola with an arbitrary center

How does the equation of a hyperbola change when we translate its center from the origin to an arbitrary point $C=(h,k)$? To answer this question, we need to recall that a translation preserves the lengths of the semi-axes and the distance between the foci. Relative to the new center, the coordinates of a point $P=(x,y)$ are:

$$
\begin{align}
x' &= x-h \\[6pt]
y' &= y-k \tag{17}
\end{align}
$$

If the transverse axis is parallel to the $x$-axis, substituting the values from $(17)$ into $(2)$ gives:

$$\frac{(x-h)^2}{a^2}-\frac{(y-k)^2}{b^2}=1 \tag{18}$$

To find the coordinates of the vertices, co-vertices, and foci, we add $h$ to their abscissas and $k$ to their ordinates. With $c=\sqrt{a^2+b^2}$ we have:

$$
\begin{align}
A' &= (h-a,k) & A &= (h+a,k) \\[6pt]
B' &= (h,k-b) & B &= (h,k+b) \\[6pt]
F_1 &= (h-c,k) & F_2 &= (h+c,k) \tag{19}
\end{align}
$$

The asymptotes translate along with the center, so $(7)$ gives:

$$
\begin{align}
y-k &= \pm\frac{b}{a}(x-h) \tag{20}
\end{align}
$$

If the transverse axis is parallel to the $y$-axis instead, we apply the same translation to $(8)$ and obtain:

$$\frac{(y-k)^2}{a^2}-\frac{(x-h)^2}{b^2}=1 \tag{21}$$

In this case, the vertices, foci, and asymptotes are given, respectively, by:

$$
\begin{align}
A' &= (h,k-a) & A &= (h,k+a) \\[6pt]
F_1 &= (h,k-c) & F_2 &= (h,k+c) \\[6pt]
y-k &= \pm\frac{a}{b}(x-h) \tag{22}
\end{align}
$$

Consider, for example, the hyperbola with vertices $(2,1)$ and $(2,7)$ and foci $(2,-1)$ and $(2,9).$ The transverse axis is the line $x=2.$ To find $a$ and $c,$ we calculate the distances from a vertex and a focus to the center $C,$ the midpoint of the segment joining the vertices:

$$
\begin{align}
C &= \left(2,\frac{1+7}{2}\right)=(2,4) \\[6pt]
a &= 7-4=3 \\[6pt]
c &= 9-4=5 \\[6pt]
b &= \sqrt{25-9}=4 \tag{23}
\end{align}
$$

Substituting the values from $(23)$ into $(21)$ gives the equation of the hyperbola:

$$\frac{(y-4)^2}{9}-\frac{(x-2)^2}{16}=1 \tag{24}$$

## Reduction to standard form

We now determine the center and the lengths of the semi-axes of a hyperbola from its general equation $(1).$ If the cross term $xy$ is absent, we can reduce the equation to standard form by [completing the square](../completing-the-square/) in each variable. Consider, for example, the hyperbola with equation:

$$16x^2-9y^2-64x-18y-89=0 \tag{25}$$

Grouping the terms in $x$ and those in $y$ and factoring out the coefficients of the quadratic terms, we can write $(25)$ as:

$$16(x^2-4x)-9(y^2+2y)=89 \tag{26}$$

Completing the squares gives:

$$
\begin{align}
16(x^2-4x+4)-9(y^2+2y+1) &= 89+64-9 \\[6pt]
16(x-2)^2-9(y+1)^2 &= 144 \\[6pt]
\frac{(x-2)^2}{9}-\frac{(y+1)^2}{16} &= 1 \tag{27}
\end{align}
$$

Comparing $(27)$ with $(18)$ gives the center and the lengths of the semi-axes of the hyperbola. Since the transverse axis is parallel to the $x$-axis, we use $(19)$ to find the coordinates of the vertices and foci:

$$
\begin{align}
a &= 3 & b &= 4 \\[6pt]
C &= (2,-1) & c &= \sqrt{9+16}=5 \\[6pt]
A' &= (-1,-1) & A &= (5,-1) \\[6pt]
B' &= (2,-5) & B &= (2,3) \\[6pt]
F_1 &= (-3,-1) & F_2 &= (7,-1) \tag{28}
\end{align}
$$

The asymptotes pass through the center $C=(2,-1)$ and have equations:

$$
\begin{align}
y+1 &= \pm\frac{4}{3}(x-2) \tag{29}
\end{align}
$$

## Eccentricity and directrices

The eccentricity of a hyperbola is the ratio of the center-to-focus distance $c$ to the length $a$ of the semi-transverse axis. From $(15)$ we obtain:

$$e = \frac{c}{a} = \frac{\sqrt{a^2 + b^2}}{a} \tag{30}$$

The eccentricity measures how widely the branches of the hyperbola open. When $e$ is close to $1,$ the branches are narrow. For a fixed value of $a,$ as $e$ increases, the foci move farther from the center and the branches open wider. Since the eccentricity depends only on the ratio $c/a$ of the center-to-focus distance $c$ to the length $a$ of the semi-transverse axis, two hyperbolas with the same eccentricity have the same shape even if they differ in size.

![IMG.5](svg/hyperbola-5.svg)

Since $c\gt a,$ the eccentricity is always greater than $1.$ It follows from $b^2 = c^2 - a^2$ that:

$$\frac{b}{a} = \sqrt{e^2 - 1} \tag{31}$$

In $(7),$ the [slopes](../lines/) of the two asymptotes are $\pm b/a.$ Replacing $b/a$ with the expression in $(31),$ we obtain:

$$
\begin{align}
m_1 &= \sqrt{e^2-1} \\[6pt]
m_2 &= -\sqrt{e^2-1} \tag{32}
\end{align}
$$

Thus, as $e$ increases, so does the [acute angle](../angles-and-angular-measure/) that each asymptote makes with the $x$-axis. If $a=b,$ the hyperbola is rectangular, its asymptotes are perpendicular, and its eccentricity is $e=\sqrt{2}.$ With the foci on the $x$-axis, the standard equation becomes:

$$x^2 - y^2 = a^2 \tag{33}$$

![IMG.4](svg/hyperbola-4.svg)

We now introduce the concept of a directrix. Each focus $F$ of the hyperbola is associated with a line $d,$ called a directrix, such that for every point $P$ on the hyperbola, the ratio of the distance from $P$ to the focus to the [distance](../lines/) from $P$ to the line is equal to the eccentricity $e:$

$$\frac{PF}{Pd} = e$$

For the hyperbola given by $(2),$ the directrices corresponding to the foci $F_1=(-c,0)$ and $F_2=(c,0)$ have the respective equations $x=-a/e$ and $x=a/e.$

## Polar and parametric equations

We now derive the polar equations of the hyperbola from the ratio of the distances from a point to a focus and its corresponding directrix. To do so, we take the focus $F_1=(-c,0)$ as the pole and orient the polar axis in the positive direction of the $x$-axis.

The chord through $F_1$ perpendicular to the transverse axis is called the latus rectum. Substituting $x=-c$ into $(2)$ and using $(15),$ we obtain the equation that determines the ordinates of the endpoints of the chord:

$$y^2=\frac{b^4}{a^2} \tag{34}$$

From $(34)$ we obtain the ordinates $\pm b^2/a,$ so the chord has length $2b^2/a.$ Using $(31),$ we can express half this length in terms of the eccentricity:

$$\ell=\frac{b^2}{a}=a(e^2-1) \tag{35}$$

A point $P$ with [polar coordinates](../polar-coordinates/) $(r,\theta)$ has abscissa $x=-c+r\cos\theta$ and lies at a distance $r$ from $F_1.$ Since the corresponding directrix has equation $x=-a/e,$ the definition of eccentricity and $(35),$ with $c=ae,$ give:

$$
\begin{align}
r &= e\left|x+\frac{a}{e}\right| \\[6pt]
  &= \left|er\cos\theta-\ell\right| \tag{36}
\end{align}
$$

Since $a/e\lt a,$ the directrix separates the two branches. On the left branch we have $x+a/e\lt 0,$ while on the right branch we have $x+a/e\gt 0.$ Removing the absolute value signs in $(36)$ and solving for $r,$ we obtain the polar equations of the two branches of the hyperbola:

$$
\begin{align}
r_{\text{left}} &= \frac{\ell}{1+e\cos\theta} \\[6pt]
r_{\text{right}} &= \frac{\ell}{e\cos\theta-1} \tag{37}
\end{align}
$$

Since $r\gt 0,$ the denominators in $(37)$ must be positive. We must therefore have $\cos\theta\gt -1/e$ for the left branch and $\cos\theta\gt 1/e$ for the right branch.

We can also describe each branch by expressing the [Cartesian coordinates](../the-cartesian-coordinate-plane/) in terms of a real parameter $t.$ Just as the [cosine and sine](../sine-and-cosine/) parametrize the [unit circle](../unit-circle/) $x^2+y^2=1,$ the [hyperbolic cosine and sine](../hyperbolic-sine-and-cosine/) parametrize the right branch of the rectangular hyperbola $x^2-y^2=1$:

$$
\begin{align}
x &= \cosh t = \frac{e^t+e^{-t}}{2} \\[6pt]
y &= \sinh t = \frac{e^t-e^{-t}}{2} \tag{38}
\end{align}
$$

In $(38)$ the letter $e$ denotes the base of the [natural logarithm](../logarithms/). The definitions of the hyperbolic cosine and sine yield the following [identity](../hyperbolic-identities/):

$$\cosh^2 t-\sinh^2 t=1 \tag{39}$$

Comparing $(39)$ with $(2)$ gives the parametric equations of the hyperbola:

$$
\begin{align}
x &= \pm a\cosh t \\[6pt]
y &= b\sinh t \tag{40}
\end{align}
$$

Since $\cosh t\geq 1$ for every $t\in\mathbb{R},$ the positive sign in $(40)$ gives the right branch and the negative sign gives the left branch.

## Hyperbolas and lines

We now consider how the position of a line in the plane affects the number of points at which it intersects the hyperbola given by $(2).$ We begin with a nonvertical [line](../lines/) of the form:

$$y=mx+q \tag{41}$$

Substituting $(41)$ into $(2)$ and multiplying both sides by $a^2b^2,$ we obtain an equation for the abscissas of the points of intersection:

$$
\begin{align}
b^2x^2-a^2(mx+q)^2 &= a^2b^2 \\[6pt]
(b^2-a^2m^2)x^2-2a^2mqx-a^2(q^2+b^2) &= 0 \tag{42}
\end{align}
$$

If $m\neq\pm b/a,$ the coefficient of $x^2$ is nonzero and $(42)$ is a [quadratic equation](../quadratic-equations/). Its [discriminant](../quadratic-formula/) is:

$$\Delta=4a^2b^2(q^2+b^2-a^2m^2) \tag{43}$$

The sign of $\Delta$ therefore determines the position of the line relative to the hyperbola as follows.

+ When $\Delta\gt 0,$ the line is a secant and intersects the hyperbola at two distinct points.
+ If $\Delta=0,$ the line is tangent to the hyperbola and the [double root](../roots-of-a-polynomial/) of $(42)$ is the abscissa of the point of tangency.
+ If $\Delta\lt 0,$ the line is external to the hyperbola and has no points in common with it.

For a vertical line $x=h,$ equation $(2)$ gives:

$$y^2=b^2(h^2/a^2-1)$$

The line is therefore secant to the hyperbola for $|h|\gt a,$ tangent to it for $|h|=a,$ and external to it for $|h|\lt a.$

To find the tangent at a point $P_0=(x_0,y_0)$ on the hyperbola with $y_0\neq 0,$ we require $x_0$ to be a double root of $(42).$ Since the line passes through $P_0,$ we have $mx_0+q=y_0,$ which gives:

$$
\begin{align}
(b^2-a^2m^2)x_0-a^2mq &= 0 \\[6pt]
b^2x_0-a^2my_0 &= 0 \\[6pt]
m &= \frac{b^2x_0}{a^2y_0} \tag{44}
\end{align}
$$

Substituting $(44)$ into $y-y_0=m(x-x_0)$ and using the fact that $P_0$ satisfies $(2),$ we obtain the equation of the tangent:

$$
\begin{align}
\frac{xx_0}{a^2}-\frac{yy_0}{b^2} &=\frac{x_0^2}{a^2}-\frac{y_0^2}{b^2}=1 \tag{45}
\end{align}
$$

Equation $(45)$ also holds at the vertices, where $y_0=0$ and $x_0=\pm a.$ In both cases it reduces to $x=x_0,$ the equation of the vertical tangent.

The remaining case is that of a line with the same direction as one of the asymptotes in $(7),$ that is, $m=\pm b/a.$ In this case the quadratic term in $(42)$ vanishes, and dividing both sides by $-a^2$ gives:

$$2mqx+q^2+b^2=0 \tag{46}$$

If $q=0,$ the line coincides with an asymptote and $(46)$ has no solutions because $b^2\gt 0.$ If $q\neq 0,$ however, $(46)$ is a [linear equation](../linear-equations/) with the unique solution $x=-(q^2+b^2)/(2mq).$ The line therefore intersects the hyperbola at a single point without being tangent to it.

## Summary

[class="entry-summary"]
- **Definition** A _hyperbola_ is the set of points in the plane for which the absolute difference between the distances to two fixed points is a positive constant less than the distance between those points. The two fixed points are called the _foci_ (plural of _focus_).
- **Equation** $\displaystyle \frac{x^2}{a^2}-\frac{y^2}{b^2}=1$ (horizontal transverse axis)
- **Equation** $\displaystyle \frac{y^2}{a^2}-\frac{x^2}{b^2}=1$ (vertical transverse axis)
- **Center** $(0,0)$ in both standard forms
- **Foci** $(\pm c,0)$ for a horizontal transverse axis and $(0,\pm c)$ for a vertical transverse axis, where $c=\sqrt{a^2+b^2}.$
- **x-intercepts** $(a,0)$ and $(-a,0)$ for a horizontal transverse axis, none for a vertical transverse axis
- **y-intercepts** $(0,a)$ and $(0,-a)$ for a vertical transverse axis, none for a horizontal transverse axis
- **Asymptotes** $\displaystyle y=\pm\frac{b}{a}x$ for a horizontal transverse axis and $\displaystyle y=\pm\frac{a}{b}x$ for a vertical transverse axis
- **Eccentricity** $\displaystyle e=\frac{c}{a}\gt 1$
- **Focal property** For any point $P$ on the hyperbola, the absolute difference between its distances to the foci is $2a.$
- **Special case** If $a=b,$ the hyperbola is rectangular and its asymptotes are perpendicular.
[/class]
