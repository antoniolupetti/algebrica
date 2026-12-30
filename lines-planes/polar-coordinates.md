---
title: Polar Coordinates
source: https://algebrica.org/polar-coordinates/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - cartesian-coordinates
  - coordinate-transformation
  - polar-coordinates
---
## Definition and polar coordinate system

To locate a point $Q$ in the plane, we can specify its distance from a fixed point $O,$ called the pole, and indicate the direction in which we must travel from $O$ to reach $Q.$ We fix a ray starting at $O,$ called the polar axis, and, for $Q\neq O,$ draw the ray from $O$ through $Q$ and measure [angles](../angles-and-angular-measure/) from the polar axis, taking the anticlockwise direction as positive.

![IMG. 1](svg/polar-coordinates-1.svg)

The radial coordinate of a point $Q\neq O$ is defined as the following distance:

$$\rho=|OQ|$$

We can therefore represent a point by an [ordered pair](../cartesian-product/) $(\rho,\theta)$ in which the first component is called the radial coordinate and the second the angular coordinate or anomaly. We first consider how to convert the Cartesian coordinates of a point to polar coordinates. Given a rectangular [Cartesian coordinate system](../the-cartesian-coordinate-plane/), we take the origin $O$ as the pole and the positive $x$-axis as the polar axis. Rotating the polar axis anticlockwise through $\pi/2$ gives the positive $y$-axis.

![IMG. 2](svg/polar-coordinates-4.svg)

In the figure above, if $|OA|=3,$ the Cartesian coordinates of $A$ are $(3,0)$ and those of $B$ are $(0,3).$ As a point $Q$ moves along the dashed arc from $A$ to $B,$ its radial coordinate (the length $|OQ|$) remains equal to $3,$ while its angular coordinate increases from $0$ to $\pi/2.$ Suppose now that we know the Cartesian coordinates $x$ and $y$ of $Q.$ We know that the radial coordinate $\rho$ is the distance from $Q$ to the origin, so [Pythagoras' theorem](../pythagorean-theorem/) gives $\rho^2=x^2+y^2$ and, since $\rho\geq 0,$ we have:

$$ \tag{1}
\begin{align}
\rho &= \sqrt{x^2+y^2}
\end{align}
$$

If $Q$ coincides with the pole, $(1)$ gives $\rho=0$ and the angle $\theta$ is indeterminate, whereas for $Q\neq O,$ the coordinates $x$ and $y$ are the signed projections of the line segment $OQ$ onto the two axes. Dividing each of these projections by the length $\rho$ gives the [cosine and sine](../sine-and-cosine/) of $\theta$:

$$ \tag{2}
\begin{align}
\cos\theta &= \frac{x}{\rho} \\[6pt]
\sin\theta &= \frac{y}{\rho}
\end{align}
$$

Equations $(2)$ determine a unique angle $\theta$ in the interval $[0,2\pi).$ If $x\neq 0,$ dividing the second equation by the first gives:

$$ \tag{3}
\begin{align}
\tan\theta &= \frac{y}{x}
\end{align}
$$

Since the [tangent](../tangent-and-cotangent/) has period $\pi,$ equation $(3)$ determines two opposite rays. To choose the ray that contains $Q,$ we consider the signs of the Cartesian coordinates of the point. Setting $\beta=\arctan(y/x)$ for $x\neq 0,$ we obtain the value of $\theta$ in the interval $[0,2\pi)$ for each point $Q\neq O$ as follows:

$$
\begin{align}
\theta &=
\begin{cases}
\beta & \text{if } x\gt 0,\ y\geq 0 \\[6pt]
\beta+2\pi & \text{if } x\gt 0,\ y\lt 0 \\[6pt]
\beta+\pi & \text{if } x\lt 0 \\[6pt]
\pi/2 & \text{if } x=0,\ y\gt 0 \\[6pt]
3\pi/2 & \text{if } x=0,\ y\lt 0
\end{cases}
\end{align}
$$

Suppose now that we know the polar coordinates $(\rho,\theta)$ of the point $Q$ and wish to find its Cartesian coordinates. Multiplying both sides of each equation in $(2)$ by $\rho$ gives the formulae for the inverse transformation:

$$ \tag{4}
\begin{align}
x &= \rho\cos\theta \\[6pt]
y &= \rho\sin\theta
\end{align}
$$

Note that if we identify the Cartesian plane with the complex plane, equations $(4)$ allow us to write the [complex number](../complex-numbers/) $z=x+iy$ in both [trigonometric](../complex-numbers-trigonometric-form/) and [exponential form](../complex-numbers-exponential-form/).

- - -

We now examine why several pairs of polar coordinates can represent the same point in the plane and how to select a single pair for each point. We begin by showing that adding a whole number of turns to the angular coordinate of $Q$ leaves the ray $OQ$ unchanged. If we use $\sim$ to denote the relation between two pairs of polar coordinates that represent the same point, then for every $k\in\mathbb{Z}$ we have:

$$ \tag{5}
\begin{align}
(\rho,\theta) &\sim (\rho,\theta+2k\pi)
\end{align}
$$

To remove the ambiguity in $(5)$ we can choose coordinates that satisfy the following conditions:

$$ \tag{6}
\begin{align}
\rho &\gt 0 \\[6pt]
0 &\leq\theta\lt 2\pi
\end{align}
$$

Under conditions $(6),$ each point in the plane other than the pole corresponds to exactly one pair of polar coordinates $(\rho,\theta)$ and, conversely, each pair satisfying these conditions determines exactly one point in the plane. Indeed, each point other than the pole determines a unique ray starting at $O$ and a unique distance from $O.$ Conversely, on each ray there is exactly one point at the given distance.

- - -

As an example, let us find the polar coordinates of the point $Q(-3,\sqrt{3}).$ Applying $(1)$ and $(3)$ gives:

$$ \tag{7}
\begin{align}
\rho &= \sqrt{(-3)^2+(\sqrt{3})^2}=2\sqrt{3} \\[6pt]
\tan\theta &= -\frac{\sqrt{3}}{3}
\end{align}
$$

From the second equation in $(7)$ we obtain:

$$\beta=\arctan(-\sqrt{3}/3)=-\pi/6$$

Since $x\lt 0$ and $y\gt 0,$ the point lies in the second quadrant, so we add $\pi$ to $\beta$ to obtain $\theta=5\pi/6.$ The polar coordinates of $Q$ are therefore:

$$Q = (2\sqrt{3},5\pi/6)$$

We now find the Cartesian coordinates of the point with polar coordinates $(\sqrt{6},7\pi/4).$ Since $7\pi/4=2\pi-\pi/4,$ the cosine and sine of the angle have the same absolute value. In the fourth quadrant the cosine is positive and the sine is negative, so substituting these values into $(4)$ gives:

$$ \tag{8}
\begin{align}
x &= \sqrt{6}\cos\frac{7\pi}{4}=\sqrt{6}\frac{\sqrt{2}}{2}=\sqrt{3} \\[6pt]
y &= \sqrt{6}\sin\frac{7\pi}{4}=-\sqrt{6}\frac{\sqrt{2}}{2}=-\sqrt{3}
\end{align}
$$

Thus, from $(8)$ we obtain the following Cartesian coordinates for the point $Q$:

$$Q = (\sqrt{3},-\sqrt{3})$$

## Distance between two points in polar coordinates

We now consider how to find the distance between two points given their polar coordinates:

$$
\begin{align}
P_1 &=(\rho_1,\theta_1) \\[6pt]
P_2 &=(\rho_2,\theta_2)
\end{align}
$$

Suppose first that $O,$ $P_1$ and $P_2$ are not collinear, so that in the triangle $OP_1P_2$ we know the lengths $\rho_1$ and $\rho_2$ of the two sides that meet at the pole.

![IMG. 3](svg/polar-coordinates-5.svg)

The grey arc marks the angle $\theta_2-\theta_1$ between the two rays. The side opposite this angle is the line segment $P_1P_2,$ whose length $d$ is the distance we seek. Since the interior angle at $O$ has the same cosine as the difference $\theta_2-\theta_1$ (the cosine is an [even function](../even-and-odd-functions/) with period $2\pi$), applying the [law of cosines](../law-of-cosines/) to the side opposite this angle gives:

$$ \tag{10}
\begin{align}
d(P_1,P_2) &= \sqrt{\rho_1^2+\rho_2^2-2\rho_1\rho_2\cos(\theta_2-\theta_1)}
\end{align}
$$

As an example, let us calculate the distance between two points $P_1$ and $P_2$ with the following polar coordinates:

$$ \tag{11}
\begin{align}
P_1 &= \left(8,\frac{\pi}{12}\right) \\[6pt]
P_2 &= \left(5,\frac{5\pi}{12}\right)
\end{align}
$$

From $(11)$ we find that the angle between the rays $OP_1$ and $OP_2$ measures $5\pi/12-\pi/12=\pi/3$ and, since $\cos(\pi/3)=1/2,$ applying $(10)$ gives:

$$
\begin{align}
d(P_1,P_2) &= \sqrt{8^2+5^2-2\cdot 8\cdot 5\cos\frac{\pi}{3}} \\[6pt]
&= \sqrt{64+25-40} \\[6pt]
&= \sqrt{49}=7
\end{align}
$$

The distance between $P_1$ and $P_2$ is therefore $7.$

## Polar equations and loci

So far we have used polar coordinates to locate a point in the plane, but we can also use them to describe a locus, that is, the set of points in the plane whose polar coordinates satisfy a given equation. We begin with the simplest cases, in which one coordinate remains constant while the other varies. We first fix $\rho=R,$ where $R\gt 0,$ and let $\theta$ vary from $0$ to $2\pi,$ obtaining all points at a distance $R$ from the pole, that is, the [circle](../circle/) with centre $O$ and radius $R.$ If instead we fix $\theta=\theta_0$ and let $\rho$ vary from $0$ to $+\infty,$ we obtain the ray starting at $O$ that makes an angle $\theta_0$ with the polar axis. By drawing circles centred at $O$ with equally spaced radii and rays from $O$ at equal angular intervals, we obtain the following polar grid:

![IMG. 4](svg/polar-coordinates-3.svg)

In the figure, the radii of successive circles differ by one unit and the angle between successive rays is $\pi/4.$ The point $Q$ lies on the third circle out from the pole and on the first ray we encounter as we rotate the polar axis anticlockwise, so its polar coordinates are $(3,\pi/4).$ More generally, a polar equation describes the locus of points for which at least one pair of polar coordinates satisfies the equation and takes the following form:

$$F(\rho,\theta)=0$$

When we can write the equation in the form $\rho=f(\theta),$ for each angle in the domain of $f$ for which $f(\theta)\geq 0,$ the value of $f(\theta)$ gives the distance from the pole to the point on the curve along the corresponding ray. For example, since $x=\rho\cos\theta,$ the polar equation $\rho\cos\theta=3$ describes the [line](../lines/) with Cartesian equation $x=3.$

We now consider how to identify the locus described by the polar equation $\rho=2R\cos\theta,$ where $R\gt 0.$ To show that this locus is a circle and find its centre and radius, we rewrite the equation in Cartesian coordinates using $(4)$ and obtain:

$$ \tag{12}
\begin{align}
\rho^2 &= 2R\rho\cos\theta \\[6pt]
x^2+y^2 &= 2Rx \\[6pt]
(x-R)^2+y^2 &= R^2
\end{align}
$$

Equation $(12)$ thus gives the circle with centre $(R,0)$ and radius $R.$

## Summary

[class="entry-summary"]
- **Radial coordinate** $\displaystyle \rho=\sqrt{x^2+y^2}$
- **Angular coordinate** $\displaystyle \cos\theta=\frac{x}{\rho},\quad \sin\theta=\frac{y}{\rho}$ for $\rho\gt 0$
- **Cartesian coordinates** $x=\rho\cos\theta,\quad y=\rho\sin\theta$
- **Distance between two points** $\displaystyle d(P_1,P_2)=\sqrt{\rho_1^2+\rho_2^2-2\rho_1\rho_2\cos(\theta_2-\theta_1)}$
[/class]