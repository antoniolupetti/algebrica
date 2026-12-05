---
title: The Law of Cosines
source: https://algebrica.org/law-of-cosines/
license: CC BY-NC 4.0
tags:
  - law-of-cosines
  - triangle
  - trigonometry
---

## Definition

The law of cosines allows us to solve triangles when certain combinations of sides and [angles](../angles-and-angular-measure/) are known. Consider a non-degenerate triangle $ABC$ with sides $a = BC,$ $b = CA$ and $c = AB,$ and let $\alpha,$ $\beta$ and $\gamma$ denote the angles at vertices $A,$ $B$ and $C,$ as shown in the figure:

![IMG. 1](svg/law-of-cosines-3.svg)

The pairs of sides and opposite angles are therefore $(a, \alpha),$ $(b, \beta)$ and $(c, \gamma).$ The theorem states that the following equalities hold, allowing us to calculate a side when the other two sides and the included angle are known:

$$ \tag{1}
\begin{align}
a^2 &= b^2 + c^2 - 2bc\cos(\alpha) \\[6pt]
b^2 &= a^2 + c^2 - 2ac\cos(\beta) \\[6pt]
c^2 &= a^2 + b^2 - 2ab\cos(\gamma)
\end{align}
$$

Isolating the [cosine](../sine-and-cosine/) in each equality gives the following formulas, which express the cosines of the angles in terms of the side lengths; the angles themselves are obtained by taking the [inverse cosine](../arccosine-function/):

$$ \tag{2}
\begin{align}
\cos(\alpha) &= \frac{b^2 + c^2 - a^2}{2bc} \\[6pt]
\cos(\beta) &= \frac{a^2 + c^2 - b^2}{2ac} \\[6pt]
\cos(\gamma) &= \frac{a^2 + b^2 - c^2}{2ab}
\end{align}
$$

For example, consider a triangle with $a = b = 1$ and $c = \sqrt{3}.$ The formula for $\cos(\gamma)$ in $(2)$ allows us to determine the angle opposite side $c$ as follows:

$$
\begin{align}
\cos(\gamma) &= \frac{1^2 + 1^2 - (\sqrt{3})^2}{2 \cdot 1 \cdot 1} = -\frac{1}{2} \\[6pt]
\gamma &= \arccos\left(-\frac{1}{2}\right) = 120^\circ
\end{align}
$$

The [Pythagorean theorem](../pythagorean-theorem/) is a special case of the law of cosines. When $\gamma = 90^\circ,$ the cosine is zero, and the third equality in $(1),$ for side $c,$ reduces to the following relation, in which $c$ is the hypotenuse and $a,$ $b$ are the legs:

$$
c^2 = a^2 + b^2 \tag{3}
$$

To derive the formulas in $(1),$ we prove the first equality as an example, choosing a [Cartesian coordinate system](../the-cartesian-coordinate-plane/) with $A$ at the origin and side $AC$ on the positive $x$-axis. Since $AB = c$ and the angle at $A$ is $\alpha,$ the vertices have the following coordinates:

$$ \tag{4}
\begin{align}
A &= (0, 0) \\[6pt]
B &= (c\cos(\alpha), c\sin(\alpha)) \\[6pt]
C &= (b, 0)
\end{align}
$$

Applying the distance formula to the coordinates of $B$ and $C$ in $(4)$ and expanding the squares gives:

$$ \tag{5}
\begin{align}
a^2 &= (b - c\cos(\alpha))^2 + (c\sin(\alpha))^2 \\[6pt]
&= b^2 - 2bc\cos(\alpha) + c^2\cos^2(\alpha) + c^2\sin^2(\alpha) \\[6pt]
&= b^2 - 2bc\cos(\alpha) + c^2(\cos^2(\alpha) + \sin^2(\alpha)) \\[6pt]
&= b^2 + c^2 - 2bc\cos(\alpha)
\end{align}
$$

The last step uses the [identity](../pythagorean-identity/) $\cos^2(\alpha)+\sin^2(\alpha)=1.$ Placing vertex $B$ or $C$ at the origin gives the other two equalities in $(1).$

- - -

We now work through some examples, starting with the calculation of side $c$ of a triangle with $a = 8,$ $b = 6$ and included angle $\gamma = 60^\circ.$ Applying the third equality in $(1)$ gives:

$$ \tag{6}
\begin{align}
c^2 &= 8^2 + 6^2 - 2(8)(6)\cos(60^\circ) \\[6pt]
&= 64 + 36 - 96 \cdot \frac{1}{2} \\[6pt]
&= 52
\end{align}
$$

We then calculate $c$ and obtain:

$$c = \sqrt{52} = 2\sqrt{13} \approx 7.21$$

We now consider another example in which all three sides are known, so that we can determine an angle. Let $a = 5,$ $b = 7$ and $c = 9,$ and calculate the angle $\gamma$ opposite side $c$ using the third formula in $(2)$ and taking the inverse cosine:

$$ \tag{7}
\begin{align}
\cos(\gamma) &= \frac{5^2 + 7^2 - 9^2}{2(5)(7)} \\[6pt]
&= -\frac{7}{70} = -0.1 \\[6pt]
\gamma &= \arccos(-0.1) \approx 95.7^\circ
\end{align}
$$

- - -

The law of cosines also yields Heron's formula, which allows us to calculate the area $K$ of a triangle from the lengths of its three sides. We first let $s$ denote the semiperimeter of the triangle:

$$ \tag{8}
s = \frac{a+b+c}{2}
$$

The area is given by:

$$K = \sqrt{s(s-a)(s-b)(s-c)} \tag{9}$$

## Vector interpretation

The law of cosines can also be expressed in vector form, using the [inner product](../inner-product-spaces/). Consider a triangle $ABC$ and let $\vec{u} = \overrightarrow{CB}$ and $\vec{v} = \overrightarrow{CA}$ be [vectors](../vectors/) with norms $a$ and $b$ that form an angle $\gamma,$ as shown in the figure:

![IMG. 2](svg/law-of-cosines-2.svg)

To recover the law of cosines, we need to express $c^2$ in terms of $a,$ $b$ and $\gamma.$ Side $AB,$ of length $c,$ joins the endpoints of $\vec{u}$ and $\vec{v}$ and is represented by the vector $\vec{v}-\vec{u} = \overrightarrow{BA}.$ The square of its norm equals the inner product of the vector with itself, and expanding this product and applying the geometric definition of the inner product gives the third formula in $(1)$:

$$ \tag{10}
\begin{align}
c^2 &= \|\vec{v}-\vec{u}\|^2 \\[6pt]
&= (\vec{v}-\vec{u})\cdot(\vec{v}-\vec{u}) \\[6pt]
&= a^2+b^2-2\vec{u}\cdot\vec{v} \\[6pt]
&= a^2+b^2-2ab\cos(\gamma)
\end{align}
$$

When $\vec{u}$ and $\vec{v}$ are orthogonal vectors, their inner product is zero and $(10)$ reduces to the Pythagorean theorem in $(3).$
