---
title: Heron's Formula
source: https://algebrica.org/heron-formula/
license: CC BY-NC 4.0
tags:
  - herons-formula
  - triangle
  - triangle-area
  - trigonometry
---

## Statement and proof

Heron's formula gives the area of a triangle from the lengths of its sides, without requiring its height. The familiar formula for the area of a triangle is:

$$A = \frac{\text{base} \cdot \text{height}}{2} \tag{1}$$

To see how $(1)$ can be written in another form, consider a triangle whose side lengths $a,$ $b$ and $c$ satisfy the following triangle inequalities:

$$ \tag{2}
\begin{align}
a &\lt b+c \\[6pt]
b &\lt a+c \\[6pt]
c &\lt a+b
\end{align}
$$

First, we define the semiperimeter $s$ of the triangle:

$$
s = \frac{a+b+c}{2} \tag{3}
$$

Using the semiperimeter defined in $(3),$ Heron's formula gives the area $A$ of the triangle as follows:

$$
A = \sqrt{s(s-a)(s-b)(s-c)} \tag{4}
$$

![IMG. 1](svg/herons-formula-1.svg)


If one of the inequalities in $(2)$ becomes an equality, for instance $a=b+c,$ then $(3)$ gives $s=a.$ The factor $s-a$ in $(4)$ vanishes: the vertices are collinear and the area is zero. If one side exceeds the sum of the other two, the three lengths cannot form a triangle.

As an example, we use $(4)$ to calculate the area of the triangle with sides $a=13,$ $b=14$ and $c=15.$ We first check that the sides satisfy the inequalities in $(2)$:

$$
\begin{align}
13 &\lt 14+15=29 \\[6pt]
14 &\lt 13+15=28 \\[6pt]
15 &\lt 13+14=27
\end{align}
$$

We can now calculate the semiperimeter and the differences required in $(4)$:

$$ \tag{5}
\begin{align}
s &= \frac{13+14+15}{2}=21 \\[6pt]
s-a &= 21-13=8 \\[6pt]
s-b &= 21-14=7 \\[6pt]
s-c &= 21-15=6
\end{align}
$$

Substituting the values from $(5)$ into $(4)$ gives the following expression for the area of the triangle:

$$ \tag{6}
\begin{align}
A &= \sqrt{21\cdot8\cdot7\cdot6} \\[6pt]
&= \sqrt{7056}\\[12pt]
&= 84
\end{align}
$$
- - - 

We now prove Heron's formula $(4)$ by using the [law of cosines](../law-of-cosines/) to eliminate the angle from the expression for the area. In the triangle shown in the figure, $\gamma$ is the [angle](../angles-and-angular-measure/) between the sides $a=BC$ and $b=CA,$ opposite the side $c=AB.$ The altitude to side $b$ is $h=a\sin(\gamma).$ From $(1)$ and the law of cosines, we obtain:

$$ \tag{7}
\begin{align}
A &= \frac{1}{2}ab\sin(\gamma) \\[6pt]
\cos(\gamma) &= \frac{a^2+b^2-c^2}{2ab}
\end{align}
$$

To eliminate the angle $\gamma$ from $(7),$ we write the first equation in $(7)$ as:

$$4A=2ab\sin(\gamma) \tag{8}$$

Squaring both sides of $(8)$ and substituting $1-\cos^2(\gamma)$ for $\sin^2(\gamma)$ gives:

$$ \tag{9}
\begin{align}
16A^2 &= (2ab)^2\sin^2(\gamma) \\[6pt]
&= (2ab)^2-(2ab\cos(\gamma))^2 \\[6pt]
&= (2ab)^2-(a^2+b^2-c^2)^2 \\[6pt]
&= \bigl(c^2-(a-b)^2\bigr)\bigl((a+b)^2-c^2\bigr)
\end{align}
$$

Factoring the differences of squares in $(9)$ gives four factors, one of which is the perimeter of the triangle:

$$a+b+c=2s \tag{10}$$

The other three factors are obtained by subtracting $2a,$ $2b$ and $2c,$ respectively, from $2s$:

$$ \tag{11}
\begin{align}
c-a+b &= (a+b+c)-2a = 2(s-a) \\[6pt]
c+a-b &= (a+b+c)-2b = 2(s-b) \\[6pt]
a+b-c &= (a+b+c)-2c = 2(s-c)
\end{align}
$$

Using $(10)$ and the three identities in $(11),$ we can express the product of each pair of factors in terms of the semiperimeter:

$$ \tag{12}
\begin{align}
c^2-(a-b)^2 &= (c-a+b)(c+a-b) \\[6pt]
&= 4(s-a)(s-b) \\[6pt]
(a+b)^2-c^2 &= (a+b-c)(a+b+c) \\[6pt]
&= 4s(s-c)
\end{align}
$$

Substituting the two expressions from $(12)$ into $(9)$ gives $(4)$:

$$
\begin{align}
16A^2 &= 4(s-a)(s-b)\cdot 4s(s-c) \\[6pt]
      &= 16s(s-a)(s-b)(s-c) \\[6pt]
A^2   &= s(s-a)(s-b)(s-c) \\[6pt]
A     &= \sqrt{s(s-a)(s-b)(s-c)}
\end{align}
$$
- - -

Heron's formula $(4),$ which we have just proved, is symmetric in the side lengths of the triangle. Indeed, interchanging $a,$ $b$ and $c$ leaves the semiperimeter unchanged and merely reorders the factors $s-a,$ $s-b$ and $s-c,$ preserving the product under the radical in $(4).$ Moreover, multiplying all the lengths by a number $\lambda\gt 0$ gives a triangle similar to the original one. If $s'$ and $A'$ denote the new semiperimeter and area, respectively, then $(4)$ gives:

$$ \tag{13}
\begin{align}
s' &= \lambda s \\[6pt]
A'^2 &= s'(s'-\lambda a)(s'-\lambda b)(s'-\lambda c) \\[6pt]
&= \lambda^4s(s-a)(s-b)(s-c) \\[6pt]
&= \lambda^4A^2 \\[6pt]
A' &= \lambda^2A
\end{align}
$$

Thus $(13)$ shows that doubling the side lengths quadruples the area.

- - -

We now examine how $(4)$ simplifies for an isosceles triangle whose sides satisfy:

$$ \tag{14}
\begin{align}
a &= b = l \\[6pt]
c &= d \\[6pt]
0 &\lt d \lt 2l
\end{align}
$$

The semiperimeter is:

$$s=l+\frac{d}{2} \tag{15}$$

Since $a=b=l,$ it follows from $(15)$ that $s-a=s-b=\frac{d}{2}.$ Equation $(4)$ becomes:

$$ \tag{16}
\begin{align}
A &= \sqrt{\left(l+\frac{d}{2}\right)\frac{d^2}{4}\left(l-\frac{d}{2}\right)} \\[6pt]
&= \frac{d}{4}\sqrt{4l^2-d^2}
\end{align}
$$

Finally, in an equilateral triangle the base also has length $l,$ so setting $d=l$ in $(16)$ gives the area in terms of the side length alone:

$$ \tag{17}
\begin{align}
A &= \frac{l}{4}\sqrt{4l^2-l^2} \\[6pt]
&= \frac{\sqrt{3}}{4}l^2
\end{align}
$$

## Altitude and inradius

Once we know the area, we can calculate other measurements of the triangle without finding its angles. From $(1),$ the altitude to side $b$ is given by

$$h=\frac{2A}{b}$$

To find the radius $r$ of the triangle's inscribed circle, we join its center to the three vertices. The three resulting triangles have bases $a,$ $b$ and $c$ and the same altitude $r,$ since the center lies at a distance $r$ from each side.

![IMG. 2](svg/herons-formula-2.svg)

Adding their areas gives:

$$ \tag{18}
\begin{align}
A &= \frac{ar}{2}+\frac{br}{2}+\frac{cr}{2} \\[6pt]
&= \frac{a+b+c}{2}r=sr
\end{align}
$$

Dividing $(18)$ by $s$ and using $(4)$ also gives an expression for $r$ in terms of the side lengths alone:

$$ \tag{19}
\begin{align}
r &= \frac{A}{s} \\[6pt]
&= \sqrt{\frac{(s-a)(s-b)(s-c)}{s}}
\end{align}
$$

In the preceding example, the triangle had area $A=84$ and semiperimeter $s=21.$ The altitude to the side of length $b=14$ is therefore:

$$h=\frac{2\cdot84}{14}=12$$

From $(19),$ the radius of the inscribed circle is

$$r=\frac{84}{21}=4$$
