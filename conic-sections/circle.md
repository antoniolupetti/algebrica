---
title: Circle
source: https://algebrica.org/circle/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - arc
  - chord
  - circle
  - circumference
  - conic-sections
  - radius
  - tangent-line
---
## Definition

A [conic](../introduction-to-conics/) is a plane algebraic curve of degree two, defined as the [set](../sets/) of points $(x,y)\in\mathbb{R}^2$ that satisfy a [second-degree equation](../equations/) in $x$ and $y$ of the following form:

$$f(x,y) = a_{11}x^2 + 2a_{12}xy + a_{22}y^2 + 2a_{13}x + 2a_{23}y + a_{33} = 0 \tag{1}$$

The coefficients $a_{ij}$ are [real numbers](../real-numbers/), and at least one of $a_{11},$ $a_{12}$ and $a_{22}$ is nonzero. Among the conics described by $(1),$ a circle is obtained by intersecting a right circular cone with a [plane](../planes/) that is perpendicular to the axis of the cone and does not pass through its vertex, and the point where the axis meets the plane is the center of the circle.

![IMG. 1](svg/circle-1.svg)

If we take the center of the circle as the origin and choose two perpendicular [Cartesian axes](../the-cartesian-coordinate-plane/), the mixed term and the linear terms in $(1)$ vanish, and the coefficients of $x^2$ and $y^2$ are equal. Dividing both sides by the common coefficient $a_{11}=a_{22}\neq 0$ and setting $r^2=-a_{33}/a_{11},$ we obtain the following standard equation of a circle centered at the origin:

$$x^2+y^2=r^2 \tag{2}$$

Thus, given a center $C$ in the plane and a radius $r\gt 0,$ we can describe the circle $\Gamma$ as the set of points $P$ in the plane that satisfy the condition:

$$d(P,C)=r \tag{3}$$

![IMG. 2](svg/circle-2.svg)


If the center is $C=(x_0,y_0)$ and $P=(x,y),$ we can use the formula for the [distance between two points in the plane](../the-cartesian-coordinate-plane/) to write $(3)$ as follows:

$$\sqrt{(x-x_0)^2+(y-y_0)^2}=r$$

Since both sides are nonnegative, squaring gives the standard equation of a circle with center $C$ and radius $r:$

$$(x-x_0)^2+(y-y_0)^2=r^2 \tag{4}$$

Expanding the squares in $(4)$ and moving all terms to the left gives the following equation:

$$x^2+y^2-2x_0x-2y_0y+x_0^2+y_0^2-r^2=0 \tag{5}$$

To write $(5)$ in the general form of the equation of a circle, we set:

$$
\begin{align}
a &= -2x_0 \\[6pt]
b &= -2y_0 \\[6pt]
c &= x_0^2+y_0^2-r^2
\end{align}
$$

With these substitutions, $(5)$ becomes:

$$x^2+y^2+ax+by+c=0 \tag{6}$$

To identify a circle directly from the coefficients in $(1),$ we consider the full [matrix](../matrices/) $A$ and its leading principal block $A_0,$ which represents the quadratic part:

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
\end{pmatrix} \tag{7}
\end{align}
$$

Comparison with $(6)$ shows that the quadratic part of $(1)$ must have the form:

$$\lambda(x^2+y^2)\tag{8}$$

It follows from $(8)$ that $a_{11}=a_{22}=\lambda\neq 0$ and $a_{12}=0.$ We divide $(1)$ by $\lambda$ and [complete the square](../completing-the-square/) in each variable, then compare the result with $(4)$ to obtain the following identity:

$$r^2=\frac{a_{13}^2+a_{23}^2-\lambda a_{33}}{\lambda^2}=-\frac{\det A}{\lambda^3}$$

Recall that the [trace](../matrices/) of $A_0,$ denoted by $\mathrm{tr}(A_0),$ is the sum of the entries on its main diagonal, so $(7)$ gives:

$$\mathrm{tr}(A_0)=a_{11}+a_{22}=\lambda+\lambda=2\lambda$$

Since $\mathrm{tr}(A_0)$ and $\lambda^3$ have the same sign, the condition $r^2\gt 0$ is equivalent to:

$$\det A\cdot\mathrm{tr}(A_0)\lt 0$$

Let $I$ denote the [identity matrix](../matrices/) of order two. Equation $(1)$ defines a real nondegenerate circle if and only if there is a real number $\lambda\neq 0$ for which both of the following conditions hold:

$$
\begin{align}
A_0 &= \lambda I \\[6pt]
\det A\cdot\mathrm{tr}(A_0) &\lt 0 \tag{9}
\end{align}
$$

To find the center and radius, we complete the square in $(6)$ for both variables and compare the result with the standard form $(4)$:

$$
\begin{align}
x^2+ax+\frac{a^2}{4}+y^2+by+\frac{b^2}{4}
&= \frac{a^2+b^2}{4}-c \\[6pt]
\left(x+\frac{a}{2}\right)^2+\left(y+\frac{b}{2}\right)^2
&= \frac{a^2+b^2}{4}-c \tag{10}
\end{align}
$$

The left-hand side of $(10)$ is the square of the distance from $P=(x,y)$ to $C=(-a/2,-b/2).$ If we denote the right-hand side by $\rho,$ we can distinguish the following cases. In the first case, $\rho\gt 0,$ and $(6)$ describes a circle with center $C$ and radius given by:

$$r=\sqrt{\rho}=\sqrt{\frac{a^2+b^2}{4}-c} \tag{11}$$


In the second case, $\rho=0,$ so the distance from the center is zero and the circle degenerates to the single point $C.$ Finally, if $\rho\lt 0,$ no point in the plane satisfies $(10)$ because the sum of the squares on the left cannot be negative.

- - -

For $r\gt 0,$ equation $(4)$ describes the circle with center $C$ and radius $r.$ Replacing the equals sign with $\leq$ includes the interior points as well and gives the disk, also called the closed disk:

$$(x-x_0)^2+(y-y_0)^2\leq r^2 \tag{12}$$

Replacing $\leq$ with $\lt$ in $(12)$ gives the open disk, which contains only the interior points. The circle is the common boundary of the two disks.

## Radius, chord, and diameter

A circle has several basic elements, all defined in terms of its center and the points on the circle.

![IMG. 3](svg/circle-3.svg)

The first is the radius $r,$ introduced in $(2)$ and $(3),$ which is the length of the [line segment](../lines/) joining the center to a point on the circle. A second element is a chord, a segment with both endpoints on the circle. Finally, a diameter is a chord that passes through the center and is the longest possible chord, with length $2r.$ We can express the length of a chord in terms of the radius and the angle it subtends at the center of the circle. If $\theta$ denotes the measure of this angle in [radians](../angles-and-angular-measure/), with $0\lt\theta\leq\pi,$ the length $c$ of the chord is given by the following formula:

$$c = 2r\sin\left(\frac{\theta}{2}\right)\tag{13}$$

![IMG. 4](svg/circle-4.svg)

To derive $(13),$ we first consider the case $0\lt\theta\lt\pi.$ As Figure 4 shows, the chord is the base of the isosceles triangle it forms with the two radii. Drawing the altitude from the center to the chord bisects both the chord and the central angle $\theta.$ In each of the two resulting [right triangles](../right-triangle-trigonometry/), the side opposite the angle $\theta/2$ has length $c/2$ and the hypotenuse has length $r.$ By the definition of the [sine](../sine-and-cosine/), we therefore have:

$$\sin\left(\frac{\theta}{2}\right)=\frac{c/2}{r}=\frac{c}{2r} \tag{14}$$

Multiplying both sides of $(14)$ by $2r$ gives $(13).$ When $\theta=\pi,$ the chord is a diameter and the formula still holds because $\sin(\pi/2)=1$ and hence $c=2r.$

## Arcs and circular sectors

Two distinct points on a circle divide it into two arcs. The segment joining the two points is the chord common to both arcs.

![IMG. 5](svg/circle-5.svg)

If $\theta$ denotes the central angle corresponding to the arc, measured in [radians](../angles-and-angular-measure/), and $r$ is the radius of the circle, the [arc length](../arc-length-of-a-curve/) $\gamma$ is given by the formula:

$$\gamma = r\theta \tag{15}$$

A circular sector is the part of a disk bounded by an arc and the two radii joining the center to the endpoints of the arc. The area $A$ of a circular sector is given by the following formula:

$$A = \frac{1}{2}r^2\theta \tag{16}$$

![IMG. 6](svg/circle-6.svg)

We can also derive $(15)$ and $(16)$ using [integrals](../definite-integrals/). Imagine rotating one of the two radii of the sector about the center of the circle. As the angle $\varphi$ varies from $0$ to $\theta,$ the endpoint of the radius traces the arc and the segment sweeps out the entire sector. In [polar coordinates](../polar-coordinates/), the distance $\rho$ from the center is constant along the arc and equal to $r.$ To [calculate the area](../finding-areas-by-integration/) of the sector, we let $\rho$ vary from $0$ to $r$ for each value of $\varphi.$ This gives:

$$
\begin{align}
\gamma &= \int_0^\theta r \ d\varphi = r\theta \\[6pt]
A &= \int_0^\theta \int_0^r \rho \ d\rho \ d\varphi = \frac{1}{2}r^2\theta
\end{align}
$$

## Circumference of a circle

Let us see how to calculate the circumference of a circle. Imagine rotating the radius through one full turn. Its endpoint traces the entire circle and the radius sweeps out the disk described by $(12).$ Setting $\theta=2\pi$ in $(15)$ and $(16)$ gives the circumference $L$ of the circle and the area $A$ of the disk, respectively:

$$
\begin{align}
L &= 2\pi r \\[6pt]
A &= \pi r^2 \tag{17}
\end{align}
$$

We can also approximate the circumference by measuring a series of line segments. We divide the circle into $n$ equal arcs, with $n\geq 3,$ and replace each arc with the chord joining its endpoints. This gives us an inscribed regular polygon with $n$ sides, each of which subtends an angle of $2\pi/n$ radians at the center.

![IMG. 7](svg/circle-8.svg)

From $(13)$ we obtain the length $c_n$ of one side and hence the perimeter $p_n$ of the polygon, given by:

$$
\begin{align}
c_n &= 2r\sin\left(\frac{\pi}{n}\right) \\[6pt]
p_n &= nc_n = 2nr\sin\left(\frac{\pi}{n}\right) \\[6pt]
    &= 2\pi r\frac{\sin(\pi/n)}{\pi/n} \tag{18}
\end{align}
$$

As we increase the number of sides, the perimeter gets closer to the circumference of the circle. To see why, we set $x=\pi/n$ in $(18)$ and evaluate the following [limit](../remarkable-limits/), which brings us back to $(17)$:

$$\lim_{n\to\infty}p_n=2\pi r\lim_{x\to 0^+}\frac{\sin x}{x}=2\pi r \tag{19}$$

Since the diameter has length $d=2r,$ the ratio $L/d$ is the same for all circles and equals $\pi.$

## Circles and lines

Returning to the polygon in Figure 7, we extend one of its sides in both directions to obtain a [line](../lines/) that meets the circle at the two endpoints of the chord. Let us see what happens as we move the line away from the center while keeping it parallel to its original position.

![IMG. 8](svg/circle-7.svg)

Let $D$ denote the distance from the center $C$ to the line. As long as $D\lt r,$ the line is a secant, and the chord gets shorter as $D$ increases. When $D=r,$ the two endpoints coincide and the line is tangent to the circle. If $D\gt r,$ the line lies outside the circle and no longer meets it. To find the points where a nonvertical line intersects the circle, we combine $(6)$ and the equation of the line to obtain the following system:

$$
\begin{cases}
x^2+y^2+ax+by+c=0 \\[6pt]
y=mx+q
\end{cases} \tag{20}
$$

Substituting $y=mx+q$ into the first equation of the system $(20)$ gives:

$$(1+m^2)x^2+(2mq+a+bm)x+q^2+bq+c=0 \tag{21}$$

Each real solution of $(21)$ corresponds to a point of intersection. If the [discriminant](../quadratic-formula/) $\Delta$ is positive, we obtain two distinct real solutions, so the line is a secant. When $\Delta=0,$ the two solutions coincide and the line is tangent to the circle. If $\Delta\lt 0,$ equation $(21)$ has no real solutions and the line lies outside the circle.

If the line is vertical, its equation is $x=k.$ Substituting $k$ for $x$ in $(6)$ gives a [quadratic equation](../quadratic-equations/) in $y,$ to which the same criterion applies.

## Summary

[class="entry-summary"]
- **Definition** A _circle_ is the set of all points in a plane at a fixed distance $r\gt 0$ from a fixed point $C.$ The point $C$ is the _center_ and the distance $r$ is the _radius_.
- **Equation** $(x-x_0)^2+(y-y_0)^2=r^2$ (standard form)
- **Equation** $x^2+y^2+ax+by+c=0$ (general form)
- **Center** $\displaystyle C=(x_0,y_0)=\left(-\frac{a}{2},-\frac{b}{2}\right)$
- **Radius** $\displaystyle r=\sqrt{\frac{a^2+b^2}{4}-c}$ where $a^2+b^2\gt 4c$
- **Diameter** $d=2r$
- **Circumference** $L=2\pi r=\pi d$
- **Area of the disk** $A=\pi r^2$
- **Arc length** $\gamma=r\theta$ where $\theta$ is the central angle in radians
- **Sector area** $\displaystyle A=\frac{1}{2}r^2\theta$ where $\theta$ is the central angle in radians
- **Special case** The [unit circle](../unit-circle/) has center $(0,0),$ radius $1$ and equation $x^2+y^2=1.$
[/class]
