---
title: Distance from a Point to a Line
source: https://algebrica.org/distance-from-a-point-to-a-line/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - distance-point-line
  - line-equation
  - normal-vector
---
## Definition

The distance from a point to a [line](../lines/) is the length of the segment joining an arbitrary point $P$ to the foot of the perpendicular from that point to the line. Consider the [explicit form](../lines/) of the equation of a line:

$$ \tag{1}
\begin{align}
y &= mx+q
\end{align}
$$

Fix a point $P(x_P,y_P)$ in the [plane](../the-cartesian-coordinate-plane/) and draw the perpendicular to $r$ through $P.$ Let $H$ denote the point where this perpendicular meets $r.$ The distance from $P$ to $r$ is the length of the segment $PH.$

![IMG. 1](svg/lines-1.svg)

To calculate this distance, we write the equation of $r$ in [implicit form](../lines/). Subtracting $y$ from both sides gives $0=mx+q-y.$ Interchanging the two sides and rearranging the terms, we obtain:

$$ \tag{2}
\begin{align}
mx-y+q &= 0
\end{align}
$$

Setting $a=m,$ $b=-1$ and $c=q,$ we can rewrite $(2)$ in the general implicit form, which we recall is given by the following expression:

$$ \tag{3}
\begin{align}
ax+by+c &= 0
\end{align}
$$

Using the coefficients in $(3),$ we can express the distance from $P$ to $r$ by the formula

$$ \tag{4}
\begin{align}
d(P,r) &= \frac{|ax_P+by_P+c|}{\sqrt{a^2+b^2}}
\end{align}
$$

If we multiply the equation of $r$ by a nonzero constant, both the numerator and the denominator in $(4)$ are multiplied by the [absolute value](../absolute-value/) of that constant. The distance therefore remains unchanged.

To express the distance directly in terms of the coefficients in the explicit equation $y=mx+q,$ we substitute $a=m,$ $b=-1$ and $c=q$ into the preceding formula to obtain:

$$ \tag{5}
\begin{align}
d(P,r) &= \frac{|mx_P-y_P+q|}{\sqrt{m^2+1}}
\end{align}
$$

To prove $(4),$ we determine the [coordinates](../the-cartesian-coordinate-plane/) of $H$ and calculate the length of the segment $PH.$ To do so, we seek a [vector](../vectors/) perpendicular to the line $r$ and choose a point $Q(x_Q,y_Q)$ on $r$ distinct from $H.$


![IMG. 2](svg/distance-from-a-point-to-a-line-2.svg)


Since the coordinates of $Q(x_Q,y_Q)$ and $H(x_H,y_H)$ satisfy $(3),$ subtracting the equation for $Q$ from the equation for $H$ gives:

$$ \tag{6}
\begin{align}
(ax_H+by_H+c)-(ax_Q+by_Q+c) &= 0 \\[6pt]
a(x_H-x_Q)+b(y_H-y_Q) &= 0
\end{align}
$$

The last equality in $(6)$ shows that the [dot product](../vectors/) of $\mathbf{n}=(a,b)$ and $\overrightarrow{QH}$ is zero, where $\overrightarrow{QH}$ is given by:

$$\overrightarrow{QH}=(x_H-x_Q,y_H-y_Q)$$

The vector $\mathbf{n}$ is therefore perpendicular to $\overrightarrow{QH}$ and hence to the line $r.$ Since $P$ and $H$ lie on the perpendicular to $r$ with [direction vector](../vector-and-parametric-equations-of-a-line/) $\mathbf{n},$ we can choose a [real number](../real-numbers/) $t$ such that:

$$\overrightarrow{PH}=t\mathbf{n} \tag{7}$$

Writing the vectors in $(7)$ in terms of their [components](../vectors/), we obtain:

$$
\begin{align}
\overrightarrow{PH} &= (x_H-x_P,y_H-y_P) \\[6pt]
t\mathbf{n} &= (ta,tb)
\end{align}
$$

Equating the corresponding components of $\overrightarrow{PH}$ and $t\mathbf{n}$ now gives:

$$ \tag{8}
\begin{align}
x_H-x_P &= ta \\[6pt]
y_H-y_P &= tb
\end{align}
$$

From $(8)$ we obtain the coordinates of $H,$ which are given by:

$$ \tag{9}
\begin{align}
x_H &= x_P+ta \\[6pt]
y_H &= y_P+tb
\end{align}
$$

To determine $t,$ we require that $H$ lie on $r.$ Substituting the coordinates of $H$ found in $(9)$ into the equation $(3)$ of the line $r,$ we obtain:

$$ \tag{10}
\begin{align}
a(x_P+ta)+b(y_P+tb)+c &= 0 \\[6pt]
t(a^2+b^2) &= -(ax_P+by_P+c)
\end{align}
$$

Since $a^2+b^2\gt 0,$ we can solve $(10)$ for $t$:

$$ \tag{11}
\begin{align}
t&=-\frac{ax_P+by_P+c}{a^2+b^2}
\end{align}
$$

Finally, applying the formula for the [distance between two points](../the-cartesian-coordinate-plane/) to $P$ and $H$ gives the following formula, which proves $(4)$:

$$ \tag{12}
\begin{align}
|PH| &= \sqrt{(ta)^2+(tb)^2} \\[6pt]
     &= |t|\sqrt{a^2+b^2} \\[6pt]
     &= \frac{|ax_P+by_P+c|}{\sqrt{a^2+b^2}}
\end{align}
$$

The point $H$ found in the proof is called the orthogonal projection of $P$ onto the line $r.$ We now express its coordinates in terms of those of $P$ and the coefficients in the equation of $r.$ Substituting the value of $t$ found in $(11)$ into $(9),$ we obtain:

$$ \tag{13}
\begin{align}
x_H &= x_P-a\frac{ax_P+by_P+c}{a^2+b^2} \\[6pt]
y_H &= y_P-b\frac{ax_P+by_P+c}{a^2+b^2}
\end{align}
$$

- - -

As an example, consider the following line in explicit form:

$$ \tag{14}
\begin{align}
y &= x-1
\end{align}
$$

We want to determine the distance from the point $P(4,1)$ to the line in $(14)$ and the coordinates of its orthogonal projection $H$ onto $r.$ To apply $(4),$ we must write the equation of the line in implicit form, which gives:

$$
\begin{align}
x-y-1 &= 0
\end{align}
$$

This gives the coefficients $a=1,$ $b=-1$ and $c=-1,$ and substituting them along with the coordinates $x_P=4$ and $y_P=1$ into $(4)$ gives the distance:

$$ \tag{15}
\begin{align}
d &= \frac{|4-1-1|}{\sqrt{1^2+(-1)^2}} =\sqrt{2}
\end{align}
$$

To determine the coordinates of $H,$ we evaluate the ratio in $(13)$:

$$
\begin{align}
\frac{ax_P+by_P+c}{a^2+b^2} &= \frac{4-1-1}{1^2+(-1)^2} = 1
\end{align}
$$

Substituting this value into $(13)$ gives:

$$
\begin{align}
x_H &= 4-1=3 \\[6pt]
y_H &= 1-(-1)=2
\end{align}
$$

The point $H(3,2)$ lies on the line $r$ because substituting $x=3$ and $y=2$ into the equation $y=x-1$ gives $2=3-1,$ or $2=2.$

## Distance between two parallel lines

Finally, we show how to apply $(4)$ to calculate the distance between two [parallel lines](../angle-between-two-lines/) $r$ and $s.$ Since the coefficients of $x$ and $y$ in the two equations are proportional, we can multiply one of the equations by a nonzero constant to obtain:

$$ \tag{16}
\begin{align}
r&:\ ax+by+c_1=0 \\[6pt]
s&:\ ax+by+c_2=0
\end{align}
$$

We prove that the distance from a point on $r$ to $s$ is independent of the choice of point. Choose an arbitrary point $P(x_P,y_P)$ on $r.$ The first equation in $(16)$ gives $ax_P+by_P=-c_1.$ Applying $(4)$ to the line $s,$ we obtain:

$$ \tag{17}
\begin{align}
d(P,s) &= \frac{|ax_P+by_P+c_2|}{\sqrt{a^2+b^2}} \\[6pt]
&= \frac{|c_2-c_1|}{\sqrt{a^2+b^2}}
\end{align}
$$

The last expression in $(17)$ is independent of the coordinates of $P,$ which proves that all points on $r$ are at the same distance from $s$ and that this common distance is the distance between the two lines.

Returning to the previous example, we have the line $r$ with equation:

$$r : x-y-1=0$$

We calculate its distance from the parallel line $s$ with the following equation:

$$s : 2x-2y-6=0$$

To write both equations in the form $(16),$ we divide both sides of the equation of $s$ by $2$ to obtain:

$$x-y-3=0$$
Thus $c_1=-1$ and $c_2=-3,$ and it follows from $(17)$ that:

$$
\begin{align}
d(r,s) &= \frac{|-3-(-1)|}{\sqrt{1^2+(-1)^2}} \\[6pt]
&= \frac{2}{\sqrt{2}}=\sqrt{2}
\end{align}
$$

Since the point $P(4,1)$ lies on $s,$ the distance between the two lines equals the distance from $P$ to $r$ calculated in $(15).$
