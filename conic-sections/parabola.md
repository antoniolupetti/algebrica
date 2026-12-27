---
title: Parabola
source: https://algebrica.org/parabola/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - conic-sections
  - directrix
  - focus
  - parabola
  - tangent-line
  - vertex
---
## Definition

A [conic](../introduction-to-conics/) is a plane algebraic curve of degree two, defined as the [set](../sets/) of points $(x,y)\in\mathbb{R}^2$ that satisfy a [quadratic equation](../quadratic-equations/) in the variables $x$ and $y$ of the following form:

$$f(x,y) = a_{11}x^2 + 2a_{12}xy + a_{22}y^2 + 2a_{13}x + 2a_{23}y + a_{33} = 0 \tag{1}$$

The coefficients $a_{ij}$ are [real numbers](../real-numbers/), and at least one of $a_{11},$ $a_{12}$ and $a_{22}$ is nonzero. Among the conics described by $(1),$ a parabola arises when a [plane](../planes/) intersects a right circular double cone without passing through its vertex and is parallel to exactly one generator of the cone. In this case, the intersection is a single unbounded curve:

![IMG.1](svg/parabola-1.svg)

Given a [line](../lines/) $d$ in the plane, called the directrix, and a fixed point $F$ not on $d,$ called the focus, a parabola is the locus of points $P$ equidistant from the focus and the directrix. If $H$ is the orthogonal projection of $P$ onto $d,$ we can express this condition as follows:

$$\overline{PF}=\overline{PH}$$

![IMG.2](svg/parabola-2.svg)

The line through the focus perpendicular to the directrix is the axis of symmetry of the parabola. The vertex $V$ is the point where the parabola meets its axis and is therefore the midpoint of the segment joining the focus to its orthogonal projection onto the directrix.

If we take the vertex of the parabola as the [origin](../the-cartesian-coordinate-plane/) and its axis of symmetry as the $y$-axis, $(1)$ reduces to:

$$a_{11}x^2+2a_{23}y=0 \tag{2}$$ 
Solving $(2)$ for $y$ and setting $a=-a_{11}/2a_{23},$ we obtain the standard equation of the parabola:

$$y=ax^2 \tag{3}$$

In the coordinate system chosen for $(2),$ if the focus is $F=(0,p),$ with $p\neq 0,$ the directrix has equation $y=-p.$ For a point $P=(x,y),$ the condition that the two distances be equal becomes:

$$\sqrt{x^2+(y-p)^2}=|y+p| \tag{4}$$

Since both sides of $(4)$ are nonnegative, squaring them gives an equivalent equation:

$$
\begin{align}
x^2+(y-p)^2 &= (y+p)^2 \\[6pt]
x^2 &= 4py \\[6pt]
y &= \frac{1}{4p}x^2 \tag{5}
\end{align}
$$

Comparing $(5)$ with $(3)$ gives:

$$
\begin{align}
a &= \frac{1}{4p} \qquad p=\frac{1}{4a} \tag{6}
\end{align}
$$

The focus $F$ and the directrix $d$ of the parabola are therefore:

$$
\begin{align}
F &= \left(0,\frac{1}{4a}\right) \qquad y=-\frac{1}{4a} \tag{7}
\end{align}
$$

If $a\gt 0,$ the parabola opens upward and the focus lies on the positive $y$-axis, whereas if $a\lt 0,$ the parabola opens downward and the focus lies on the negative $y$-axis. At a fixed distance from the vertex along the axis, the greater the [absolute value](../absolute-value/) of $a,$ the narrower the parabola:

![IMG.3](svg/parabola-3.svg)

## General equation of a parabola with a vertical axis

The general equation of a parabola whose axis is parallel to the $y$-axis is:

$$y = ax^2 + bx + c \tag{8}$$

The coefficient $a$ is nonzero because the equation is quadratic in $x.$

![IMG 4.](svg/parabola-5.svg)

Denoting the [discriminant](../quadratic-formula/) by $\Delta=b^2-4ac$ and [completing the square](../completing-the-square/) in $(8),$ we obtain:

$$y = a\left(x + \frac{b}{2a}\right)^2 - \frac{\Delta}{4a} \tag{9}$$

We can write equation $(9)$ in vertex form, where $h$ and $k$ are the $x$- and $y$-coordinates, respectively, of the vertex $V$ of the parabola:

$$y=a(x-h)^2+k \tag{10}$$

In particular, we have:

$$
\begin{align}
h &= -\frac{b}{2a} \qquad k=-\frac{\Delta}{4a} \tag{11}
\end{align}
$$

The axis of symmetry of the parabola described by $(10)$ is the vertical line with equation:

$$x = h = -\frac{b}{2a}$$

The vertex is:

$$V\left(-\frac{b}{2a}, -\frac{\Delta}{4a}\right)$$

The signed vertical displacements of the focus $F$ and the directrix $d$ from the vertex are:

$$
\begin{align}
F :\ \frac{1}{4a} \qquad d:\ -\frac{1}{4a} \tag{12}
\end{align}
$$

The focus has the same $x$-coordinate $h$ as the vertex. Adding the respective displacements in $(12)$ to the $y$-coordinate $k$ of the vertex and substituting the values of $h$ and $k$ from $(11),$ we obtain the coordinates of the focus and the equation of the directrix:

$$
\begin{align}
F &= \left(h,k+\frac{1}{4a}\right) = \left(-\frac{b}{2a},\frac{1-\Delta}{4a}\right) \\[6pt]
d &:\ y=k-\frac{1}{4a}=-\frac{1+\Delta}{4a} \tag{13}
\end{align}
$$

Two special cases follow from the general equation. When $b = 0$ and $c \neq 0,$ the equation becomes $y = ax^2 + c,$ with vertex $V(0, c)$ and the $y$-axis as its axis of symmetry. When $c = 0$ and $b \neq 0,$ the equation becomes $y = ax^2 + bx,$ with vertex:

$$V\left(-\frac{b}{2a}, -\frac{b^2}{4a}\right) \tag{14}$$

## Parabola with a horizontal axis

Interchanging $x$ and $y$ in $(3)$ gives the equation of a parabola with its vertex at the origin and the $x$-axis as its axis of symmetry:

$$x = ay^2 \tag{15}$$

![IMG 5.](svg/parabola-4.svg)

Making the same interchange in $(7)$ gives the coordinates of the focus and the equation of the directrix:

$$
\begin{align}
F &= \left(\frac{1}{4a},0\right) \qquad x=-\frac{1}{4a} \tag{16}
\end{align}
$$

When $a \gt 0,$ the parabola opens to the right, as shown in the figure, whereas when $a \lt 0$ it opens to the left. Interchanging $x$ and $y$ in $(8)$ gives the general equation of a parabola whose axis is parallel to the $x$-axis:

$$x = ay^2 + by + c \tag{17}$$ 

The axis of symmetry of the parabola in $(17)$ is the horizontal line:

$$y = -\frac{b}{2a} \tag{18}$$

If the vertex is $V=(h,k),$ [completing the square](../completing-the-square/) in $(17)$ gives:

$$x-h=a(y-k)^2 \tag{19}$$

Setting $\Delta=b^2-4ac$ and interchanging the roles of $x$ and $y$ in $(11)$ and $(13),$ we obtain:

$$
\begin{align}
V &= (h,k) = \left(-\frac{\Delta}{4a},-\frac{b}{2a}\right) \\[6pt]
F &= \left(h+\frac{1}{4a},k\right) = \left(\frac{1-\Delta}{4a},-\frac{b}{2a}\right) \\[6pt]
d &:\ x=h-\frac{1}{4a}= -\frac{1+\Delta}{4a} \tag{20}
\end{align}
$$

## Translating a parabola

The vertex form $(10)$ has a simple geometric interpretation. We translate the parabola $(3)$ so that its vertex moves from the origin to the point $V=(h,k).$ The point $(x,y)$ on the translated parabola corresponds to the point $(x-h,y-k)$ on the original parabola. It follows that:

$$y-k=a(x-h)^2 \tag{21}$$

Applying the same translation to the parabola $(15)$ gives $(19).$ In both cases, the focus and the directrix are also translated by the [vector](../vectors/) $(h,k).$

As an example, let us determine the translation from the equation:

$$y=2x^2-12x+13$$

We [complete the square](../completing-the-square/) by first factoring $2$ out of the first two terms:

$$
\begin{align}
y &= 2(x^2-6x)+13 \\[6pt]
  &= 2(x^2-6x+9-9)+13 \\[6pt]
  &= 2(x-3)^2-18+13 \\[6pt]
  &= 2(x-3)^2-5 \tag{22}
\end{align}
$$

Comparing $(22)$ with $(10),$ we see that translation by the vector $(3,-5)$ maps the parabola $y=2x^2$ onto the given parabola. The vertex is therefore $V=(3,-5)$ and the axis of symmetry is the line $x=3.$ Since $a=2,$ equation $(13)$ gives:

$$
\begin{align}
F &= \left(3,-5+\frac{1}{8}\right)=\left(3,-\frac{39}{8}\right) \\[6pt]
d &:\ y=-5-\frac{1}{8}=-\frac{41}{8} \tag{23}
\end{align}
$$

## The latus rectum

The latus rectum of a parabola is the chord through the focus parallel to the directrix. Since the translation in $(21)$ preserves distances, it suffices to find the length of the latus rectum for $y=ax^2.$

![IMG 6.](svg/parabola-6.svg)

The endpoints $A$ and $B$ have the same $y$-coordinate as the focus. Substituting the value given by $(7)$ into the equation of the parabola gives:

$$
\begin{align}
ax^2 &= \frac{1}{4a} \\[6pt]
x^2 &= \frac{1}{4a^2} \\[6pt]
x &= \pm\frac{1}{2|a|} \tag{24}
\end{align}
$$

Since the chord is horizontal, its length is the difference between the $x$-coordinates found in $(24)$:

$$\overline{AB}=\frac{1}{2|a|}-\left(-\frac{1}{2|a|}\right)=\frac{1}{|a|} \tag{25}$$

By $(25),$ doubling $|a|$ halves the length of the latus rectum.

## Eccentricity and polar equation

The eccentricity $e$ of a [conic](../introduction-to-conics/) with focus $F$ and corresponding directrix $d$ is the constant ratio of a point's distance from the focus to its distance from the directrix as the point $P$ varies along the conic.

![IMG. 7](svg/parabola-9.svg)

If we denote these distances by $r$ and $\delta,$ respectively, the eccentricity $e$ is given by:

$$e=\frac{r}{\delta} \tag{26}$$

For $0\lt e\lt 1$ we obtain an [ellipse](../ellipse/), and for $e\gt 1$ a [hyperbola](../hyperbola/). When $e=1,$ equation $(26)$ expresses the defining property of a parabola, namely that the two distances are equal, $r=\delta.$

- - -

We can derive the equation of the conic in [polar coordinates](../polar-coordinates/) from $(26)$ by taking the focus $F$ as the pole. The distance $r$ from $P$ to the focus is then the radial coordinate of $P.$ As shown in the figure, the directrix has equation $x=-h,$ where $h\gt 0$ is the distance from the focus to the directrix. In the half-plane $x\gt-h,$ which contains the focus, the distance from $P$ to the directrix is:

$$\delta=x+h=r\cos\theta+h \tag{27}$$ 
Substituting $(27)$ into $(26)$ gives:

$$
\begin{align}
r &= e(r\cos\theta+h) \\[6pt]
r(1-e\cos\theta) &= eh \\[6pt]
r &= \frac{eh}{1-e\cos\theta} \tag{28}
\end{align}
$$

For $e=1,$ the entire parabola lies in the half-plane $x\gt-h,$ since for $x\leq-h$ we would have $r\geq -x\gt -x-h=\delta.$ Setting $e=1$ in $(28)$ gives the polar equation of the parabola for $0\lt\theta\lt 2\pi:$

$$r=\frac{h}{1-\cos\theta}\tag{29}$$

For the other positions of the directrix, we obtain the following equations, valid for all [angles](../angles-and-angular-measure/) for which the denominator is nonzero:

$$
\begin{align}
x=h &\quad\Longrightarrow\quad r=\frac{h}{1+\cos\theta} \\[6pt]
y=\pm h &\quad\Longrightarrow\quad r=\frac{h}{1\pm\sin\theta} \tag{30}
\end{align}
$$

We return to the parabola given by $(29).$ Since the directrix is vertical, the latus rectum $AB$ lies on the vertical line through the focus $F.$ Its endpoints therefore correspond to the angles $\theta=\pi/2$ and $\theta=3\pi/2.$ The [cosine](../sine-and-cosine/) of each angle is zero, so $(29)$ gives $\overline{FA}=\overline{FB}=h.$ It then follows from $(25)$ that:

$$h=\frac{\overline{AB}}{2}=\frac{1}{2|a|} \tag{31}$$

## Parabolas and lines

We now find the points of intersection of a parabola in the standard form given by $(8)$ and a general [line](../lines/) with equation $y = mx + q.$ To find these points, we must solve the following system:

$$ \tag{32}
\begin{cases}
y = ax^2 + bx + c \\[6pt]
y = mx + q
\end{cases}
$$

Equating the right-hand sides of the equations in system $(32)$ and collecting terms gives:

$$
\begin{align}
&ax^2 + bx + c = mx + q \\[6pt]
&ax^2 + (b - m)x + (c - q) = 0 \tag{33}
\end{align}
$$

The solutions are the $x$-coordinates of the [points of intersection](../geometrical-meaning-quadratic-equations/) of the parabola and the line:


![IMG 8.](svg/parabola-7.svg)

Equation $(33)$ has at most two distinct [roots](../roots-of-a-polynomial/), and its [discriminant](../quadratic-formula/) is:

$$\Delta = (b - m)^2 - 4a(c - q)$$
When $\Delta\gt 0,$ the roots of $(33)$ are real and distinct, and the line is a secant to the parabola. When $\Delta=0,$ the equation has a double real root, and the line is tangent to the parabola. Finally, if $\Delta\lt 0,$ the equation has no real roots, and the line does not intersect the parabola.

## Tangent lines through a given point

The number of tangents to the parabola through a point $P$ depends on the position of $P.$ If $P$ lies outside the parabola, two tangents pass through $P.$ If $P$ lies on the parabola, exactly one tangent passes through it. If $P$ lies inside the parabola, no tangent passes through it.

![IMG 9.](svg/parabola-8.svg)

Since the parabola $(8)$ has no vertical tangents, we can write the equation of a tangent through $P=(x_0,y_0)$ in the form $y-y_0=m(x-x_0).$ To determine its [slope](../lines/), we consider the system:

$$ \tag{34}
\begin{cases}
y - y_0 = m(x - x_0) \\[6pt]
y = ax^2 + bx + c
\end{cases}
$$

Eliminating $y$ from system $(34)$ gives a [quadratic equation](../quadratic-equations-with-parameters/) in $x$ whose coefficients depend on $m.$ For the line to be tangent, we set the discriminant of this equation equal to zero and solve for $m.$ Substituting each real solution into $y-y_0=m(x-x_0)$ gives the equations of the tangent lines. As an example, let us find the tangents through $P(3,-6)$ to the parabola with equation:

$$y = x^2 - 4 \tag{35}$$ 
A nonvertical line through $P$ has equation:

$$y - y_0 = m(x - x_0) \tag{36}$$

Substituting $x_0 = 3$ and $y_0 = -6$ gives:

$$y + 6 = m(x - 3)$$

Combining this equation with $(35)$ gives the system:

$$
\begin{cases}
y = x^2 - 4 \\[6pt]
y + 6 = m(x - 3)
\end{cases}
$$

Eliminating $y$ from the system gives:

$$
\begin{align}
&x^2 - 4 = m(x - 3) - 6 \\[6pt]
&x^2 - mx + 3m + 2 = 0
\end{align}
$$

The discriminant of this quadratic equation in $x$ is:

$$
\begin{align}
\Delta &= (-m)^2 - 4(1)(3m + 2) \\[6pt]
     &= m^2 - 12m - 8 \tag{37}
\end{align}
$$

The condition for tangency is $\Delta=0,$ so $m$ satisfies the following equation, which we solve using the [quadratic formula](../quadratic-formula/):

$$
\begin{align}
&m^2 - 12m - 8 = 0 \\[6pt]
&m = \frac{12 \pm \sqrt{144 + 32}}{2} = \frac{12 \pm 4\sqrt{11}}{2} = 6 \pm 2\sqrt{11}
\end{align}
$$

The two slopes are therefore:

$$
\begin{align}
m_1 &= 6 - 2\sqrt{11} \\[6pt]
m_2 &= 6 + 2\sqrt{11} \tag{38}
\end{align}
$$

Substituting the values of $m$ from $(38)$ into $y+6=m(x-3)$ gives the two tangents through $P(3,-6)$:

$$
\begin{align}
y &= \left(6 - 2\sqrt{11}\right)x + 6\sqrt{11} - 24 \\[6pt]
y &= \left(6 + 2\sqrt{11}\right)x - 6\sqrt{11} - 24
\end{align}
$$
