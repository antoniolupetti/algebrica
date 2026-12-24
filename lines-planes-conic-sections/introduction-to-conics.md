---
title: Introduction to Conics
source: https://algebrica.org/introduction-to-conics/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - circle
  - conic-sections
  - eccentricity
  - ellipse
  - hyperbola
  - parabola
---
## Definition

A conic is the locus of points where a [plane](../planes/) that does not pass through the vertex intersects a right circular double cone, and depending on the inclination of the plane, the section may be a [circle](../circle/), an [ellipse](../ellipse/), a [parabola](../parabola/), or a [hyperbola](../hyperbola/). To see how these curves arise, imagine cutting the cone with a plane perpendicular to its axis. In this case, all points of the section are equidistant from the point where the axis meets the plane, so the section is a circle:

![IMG. 1](svg/circle-1.svg)

If we tilt the plane about a diameter of the circle, we reach a position in which the plane is parallel to exactly one generator of the cone, that is, to just one of the [lines](../lines/) that pass through the vertex and lie on the surface of the cone. In this position, the section is a parabola:

![IMG. 2](svg/parabola-1.svg)

If we tilt the plane further without letting it pass through the vertex, it intersects both nappes of the cone, and the section is a hyperbola:

![IMG. 3](svg/introduction-to-conics-5.svg)

We now return to the position in which the section is a circle and tilt the plane about the same diameter, stopping before the plane becomes parallel to a generator. In this case, we obtain an ellipse:

![IMG. 4](svg/introduction-to-conics-6.svg)

In a rectangular [Cartesian coordinate system](../the-cartesian-coordinate-plane/), each of these curves can be described by a [quadratic equation](../quadratic-equations/). The general equation of a conic has the following form, where the coefficients $a_{ij}$ are [real numbers](../real-numbers/) and at least one of $a_{11},$ $a_{12}$ and $a_{22}$ is nonzero.

$$
\begin{align}
f(x,y) &= a_{11}x^2 + 2a_{12}xy + a_{22}y^2 + 2a_{13}x + 2a_{23}y + a_{33} = 0 \tag{1}
\end{align}
$$

A suitable choice of axes can simplify $(1).$ For a circle, an ellipse, or a hyperbola, we place the origin at the center and choose two mutually perpendicular axes of symmetry as the coordinate axes, whereas for a parabola, we place the origin at the vertex and take the axis of symmetry as the $y$-axis. These choices give the following standard equations:

[class="table-1"]

| Conic         | Standard equation                                |
| ------------- | ------------------------------------------------ |
| Circle        | $x^2+y^2=r^2$                                    |
| Ellipse       | $\displaystyle\frac{x^2}{a^2}+\frac{y^2}{b^2}=1$ |
| Parabola      | $x^2=4py$                                        |
| Hyperbola      | $\displaystyle\frac{x^2}{a^2}-\frac{y^2}{b^2}=1$ |

[/class]

In particular, $r$ denotes the radius of the circle and $p$ the distance from the vertex of the parabola to its focus. For the ellipse, $a$ and $b$ are the lengths of the semimajor and semiminor axes, respectively, and for the hyperbola, they are the lengths of the semi-transverse and semi-conjugate axes.

In analytic geometry, the definition of a conic extends to all equations of the form $(1).$ A conic is degenerate if the [polynomial](../polynomials/) $f(x,y)$ can be factored into two linear polynomials, possibly with [complex coefficients](../complex-numbers/). Consider the following cases:

$$
\begin{align}
x^2-y^2 &= 0 \\[6pt]
x^2 &= 0 \\[6pt]
x^2+y^2 &= 0 \tag{2}
\end{align}
$$

We can write the first equation in $(2)$ in factored form as:

$$(x-y)(x+y)=0$$

This gives the lines $y=x$ and $y=-x.$ The second equation represents the line $x=0$ (with multiplicity two). In the third equation, the sum of the squares of two real numbers is zero only when both numbers are zero, so the locus consists of the origin alone.

- - -

One way to identify a conic from $(1)$ is to calculate the [discriminant](../quadratic-formula/) of the quadratic part, given by the following expression:

$$
\begin{align}
\Delta &= (2a_{12})^2-4a_{11}a_{22} = 4(a_{12}^2-a_{11}a_{22}) \tag{3}
\end{align}
$$

Suppose the conic is nondegenerate and has real points. If $\Delta\lt 0,$ the conic is an ellipse, which is a circle when $a_{11}=a_{22}$ and $a_{12}=0.$ If $\Delta=0,$ the conic is a parabola, and if $\Delta\gt 0,$ it is a hyperbola.

We now compare three equations with the same discriminant:

$$
\begin{align}
x^2+y^2 &= 1 \\[6pt]
x^2+y^2 &= 0 \\[6pt]
x^2+y^2 &= -1 \tag{4}
\end{align}
$$

In all three cases, $\Delta=-4,$ yet the real loci are a circle, a point, and the [empty set](../sets/), respectively. The sign of the discriminant alone is therefore insufficient to identify the conic.

## Focus, directrix, and eccentricity

Ellipses, parabolas, and hyperbolas share a property involving the ratio of two distances. In the plane, fix a point $F,$ called the focus, and a line $d,$ called the directrix, that does not pass through $F.$ Given a number $e\gt0,$ we seek the points $P$ whose distance from the focus is $e$ times their distance from the directrix. The figure shows how to measure these two distances for an ellipse. From a point $P$ on the ellipse, we draw a perpendicular to the directrix $d$ and let $H$ be the foot of this perpendicular on $d$:

![IMG. 5](svg/introduction-to-conics-4.svg)

The lengths of the segments $PF$ and $PH$ are the distances from $P$ to the focus and from $P$ to the directrix, respectively. For all three conics, we can express the condition on these distances as follows:

$$
\begin{align}
\overline{PF} &= e\overline{PH} \tag{5}
\end{align}
$$

No point $P$ satisfying $(5)$ can lie on the directrix, since this would imply $\overline{PH}=0$ and hence $P=F,$ yet $F$ does not lie on $d.$ We can therefore divide both sides of $(5)$ by $\overline{PH}.$ The resulting constant ratio is called the eccentricity of the conic:

$$
\begin{align}
e &= \frac{\overline{PF}}{\overline{PH}} \tag{6}
\end{align}
$$

To see how the value of $e$ determines the type of conic, we take the $y$-axis as the directrix and set $F=(h,0),$ where $h\gt 0.$ For $P=(x,y)$ we have $H=(0,y),$ so $\overline{PH}=\lvert x\rvert.$ We substitute the two distances into $(5)$ and square both sides. This step is reversible because both sides are nonnegative.

$$
\begin{align}
\sqrt{(x-h)^2+y^2} &= e\lvert x\rvert \\[6pt]
(x-h)^2+y^2 &= e^2x^2 \\[6pt]
(1-e^2)x^2+y^2-2hx+h^2 &= 0 \tag{7}
\end{align}
$$

When $e=1,$ the term in $x^2$ vanishes, leaving $y^2=2h(x-h/2).$ This is a parabola whose vertex $(h/2,0)$ lies halfway between the focus and the directrix. If $e\neq 1,$ we [complete the square](../completing-the-square/) in $x$ in the last equation of $(7)$ to obtain:

$$
\begin{align}
(1-e^2)\left(x-\frac{h}{1-e^2}\right)^2+y^2 &= \frac{h^2e^2}{1-e^2} \tag{8}
\end{align}
$$

If $0\lt e\lt 1,$ dividing both sides of $(8)$ by the expression on the right gives a sum of two squares equal to $1.$ The curve is therefore an ellipse. If $e\gt 1,$ the right-hand side is negative, and the same division gives a difference of two squares equal to $1.$ In this case, the curve is a hyperbola. A circle is assigned eccentricity $e=0$ because it is an ellipse whose foci coincide. If we were to set $e=0$ directly in $(5)$ while keeping the directrix at a finite distance from the focus, we would obtain $\overline{PF}=0$ and hence only the point $F.$

[class="table-1"]

| Eccentricity  | Conic         |
| ------------- | ------------- |
| $e=0$         | Circle        |
| $0\lt e\lt 1$ | Ellipse       |
| $e=1$         | Parabola      |
| $e\gt 1$      | Hyperbola      |

[/class]
