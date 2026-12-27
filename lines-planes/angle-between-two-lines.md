---
title: Angle Between Two Lines
source: https://algebrica.org/angle-between-two-lines/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - angle-between-lines
  - determinants
  - dot-product
  - gram-matrix
  - slope
  - trigonometry
  - vectors
---
## Finding the angle from the slopes

As we have seen, two distinct [lines](../lines/) in the plane are either parallel or intersecting. When two lines intersect, they form two pairs of vertical angles. We denote the measure of the smaller angle by $\theta,$ which equals $\pi/2$ if the lines are perpendicular. We measure the [angles of inclination](../angles-and-angular-measure/) $\theta_1$ and $\theta_2$ counterclockwise from the positive $x$-axis, with $0\le\theta_1\le\theta_2\lt\pi,$ and denote their difference by $\varphi=\theta_2-\theta_1.$ In the first figure, $\varphi$ is acute and therefore equals the angle between the lines, so $\theta=\varphi.$

![IMG. 1](svg/lines-2.svg)

Suppose neither line is vertical and denote their respective [slopes](../lines/) as follows:

$$ \tag{1}
\begin{align}
m_1 &= \tan\theta_1 \\[6pt]
m_2 &= \tan\theta_2
\end{align}
$$

To express $\tan\varphi$ in terms of the slopes, we use the [formula for the tangent of the difference of two angles](../trigonometric-identities/):

$$\tan(\alpha-\beta)=\frac{\tan\alpha-\tan\beta}{1+\tan\alpha\tan\beta} \tag{2}$$

If we also assume that $\varphi\ne\pi/2,$ we can apply $(2)$ with $\alpha=\theta_2$ and $\beta=\theta_1$ to obtain:

$$ \tag{3}
\begin{align}
\tan\varphi &= \tan(\theta_2-\theta_1) \\[6pt]
 &= \frac{\tan\theta_2-\tan\theta_1}{1+\tan\theta_1\tan\theta_2}
\end{align}
$$

In the first figure, $(3)$ gives $\tan\theta$ directly. In the second figure, however, the difference $\varphi=\theta_2-\theta_1$ is obtuse. The angle between the lines is therefore the angle adjacent to $\varphi,$ labeled $\theta$ in the figure.

![IMG. 2](svg/angle-between-two-lines-2.svg)

Since the two angles are supplementary, $\theta=\pi-\varphi$ and $\tan\theta=-\tan\varphi.$ In this case, $\tan\varphi$ is negative, so $\tan\theta=|\tan\varphi|$ holds in both configurations. Substituting into $(3)$ the values given by $(1),$ we obtain:

$$\tan\theta=\left|\frac{m_2-m_1}{1+m_1m_2}\right| \tag{4}$$

If $m_1=m_2,$ the lines are parallel and $(4)$ gives $\theta=0.$ The denominator vanishes when $m_1m_2=-1,$ that is, when the lines are perpendicular. If one line is vertical, we use the inclinations $\pi/2$ and $\alpha$ of the two lines to obtain $\theta=|\pi/2-\alpha|.$ As an example, we apply $(4)$ to the lines:

$$ \tag{5}
\begin{align}
2x-y-4 &= 0 \\[6pt]
3x+4y-12 &= 0
\end{align}
$$

Solving for $y$ gives $m_1=2$ and $m_2=-3/4,$ so:

$$ \tag{6}
\begin{align}
\tan\theta &= \left|\frac{-3/4-2}{1+2(-3/4)}\right|=\frac{11}{2}
\end{align}
$$

To find the angle from $(6),$ we take the [arctangent](../arctangent-and-arccotangent/) and obtain $\theta=\arctan(11/2)\approx 1.391$ radians, or approximately $79.70^\circ.$

## Finding the angle from implicit equations

If the equations of the lines are in [implicit form](../lines/), we can calculate the angle between them directly from the coefficients of the two equations. Let $r$ and $s$ denote the lines with equations:

$$
\begin{align}
r&: ax+by+c=0 \\[6pt]
s&: a'x+b'y+c'=0
\end{align}
$$

For the two equations to represent lines, we must have $(a,b)\ne(0,0)$ and $(a',b')\ne(0,0).$ Suppose first that $b\ne 0$ and $b'\ne 0.$ In this case, the slopes are:

$$
\begin{align}
m_1 &= -\frac{a}{b} \\[6pt]
m_2 &= -\frac{a'}{b'}
\end{align}
$$

If the lines are not perpendicular, we substitute these values into $(4)$ and multiply the numerator and denominator by $bb'$ to obtain:

$$ \tag{7}
\begin{align}
\tan\theta
&=\left|\frac{-a'/b'+a/b}{1+aa'/(bb')}\right| \\[6pt]
&=\left|\frac{ab'-a'b}{aa'+bb'}\right|
\end{align}
$$

The constant terms $c$ and $c'$ do not appear in $(7)$ because, as we have seen, changing the constant term in the equation of a line changes its position but leaves its direction unchanged. Equation $(7)$ also holds when one of the lines is vertical, and to see why, we assume that $b=0$ and $b'\ne 0.$ When $a'\ne 0,$ the line $s$ has slope $m_2\ne 0$ and, denoting its inclination by $\alpha,$ we can calculate the [tangent](../tangent-and-cotangent/) as follows:

$$ \tag{8}
\begin{align}
\tan\theta&=\left|\tan\left(\frac{\pi}{2}-\alpha\right)\right| \\[6pt]
&=\frac{1}{|m_2|}=\left|\frac{b'}{a'}\right|
\end{align}
$$

We obtain the same result as in $(8)$ by setting $b=0$ in $(7).$ If, on the other hand, $a'=0,$ the line $s$ is horizontal and the two lines are perpendicular. Finally, if both lines are vertical, $b=b'=0$ and $(7)$ gives $\theta=0.$

## Finding the angle using the dot product

To include the case of perpendicular lines, which $(7)$ excludes, we use the [dot product](../vectors/). For any two distinct points $P=(x_1,y_1)$ and $Q=(x_2,y_2)$ on $r,$ we have:

$$
\begin{align}
ax_1+by_1+c &= 0 \\[6pt]
ax_2+by_2+c &= 0
\end{align}
$$

Subtracting the first equation from the second gives:

$$a(x_2-x_1)+b(y_2-y_1)=0$$

As the figure shows, the horizontal displacement from $P$ to $Q$ is $x_2-x_1$ and the vertical displacement is $y_2-y_1.$ These differences are the two [components of the vector](../vectors/) $\overrightarrow{PQ}.$

![IMG. 3](svg/angle-between-two-lines-3.svg)

In the equation of $r,$ the coefficients of $x$ and $y$ are $a$ and $b,$ respectively. We take these as the components of the vector $\vec{n}_1=(a,b).$ To calculate the dot product of $\vec{n}_1$ and $\overrightarrow{PQ},$ we multiply $a$ by $x_2-x_1$ and $b$ by $y_2-y_1$ and add the two products to obtain the left-hand side of the preceding equation:

$$
\begin{align}
\vec{n}_1\cdot\overrightarrow{PQ}
&=(a,b)\cdot(x_2-x_1,y_2-y_1) \\[6pt]
&=a(x_2-x_1)+b(y_2-y_1)=0
\end{align}
$$

Since the dot product is zero, $\vec{n}_1$ is perpendicular to $\overrightarrow{PQ}$ and hence to the line $r$ through $P$ and $Q.$ Similarly, $\vec{n}_2=(a',b')$ is perpendicular to $s.$ Rotating $r$ and $s$ through a quarter turn in the same direction gives us the directions of the two normals without changing the angle $\theta$ between the lines. If we reverse the direction of one of the normal vectors, however, the angle between the vectors becomes its supplement. The angle $\alpha$ between $\vec{n}_1$ and $\vec{n}_2$ can therefore be either $\theta$ or $\pi-\theta.$ Since the [cosines](../sine-and-cosine/) of supplementary angles are negatives of each other and $\cos\theta\ge 0,$ we need only take the [absolute value](../absolute-value/) of $\cos\alpha.$ By the definition of the dot product, we obtain:

$$ \tag{9}
\begin{align}
\cos\theta &= |\cos\alpha| \\[6pt]
&=\frac{|\vec{n}_1\cdot\vec{n}_2|}{\|\vec{n}_1\|\|\vec{n}_2\|} \\[6pt]
&=\frac{|aa'+bb'|}{\sqrt{a^2+b^2}\sqrt{a'^2+b'^2}}
\end{align}
$$

It follows from $(9)$ that the two lines are perpendicular if and only if $aa'+bb'=0.$ Returning to the lines in $(5),$ we find that their normal vectors are $\vec{n}_1=(2,-1)$ and $\vec{n}_2=(3,4).$ From $(9)$ we obtain:

$$
\begin{align}
\cos\theta&=\frac{|2\cdot 3-1\cdot 4|}{\sqrt{4+1}\sqrt{9+16}} \\[6pt]
&=\frac{2}{5\sqrt{5}}
\end{align}
$$

As expected, the angle between the lines is the same as the one we found using their slopes:

$$\theta=\arccos\left(2/(5\sqrt{5})\right)\approx 79.70^\circ$$

## Matrix interpretation

To interpret $(7)$ in terms of [matrices](../matrices/), observe that its numerator is the absolute value of the [determinant](../determinant/) of the matrix $A$ we used to study the [intersection of two lines](../intersection-of-two-lines/). Arranging the coefficients of $x$ and $y$ in the two equations as rows gives:

$$
\begin{align}
A&=\begin{pmatrix}a&b\\[6pt]a'&b'\end{pmatrix} \\[6pt]
\det A&=ab'-a'b
\end{align}
$$

If $\det A=0,$ the two rows are proportional and the lines are parallel or coincident. The denominator in $(7)$ is the absolute value of the dot product of the rows of $A,$ which vanishes if and only if the lines are perpendicular. Since the two rows of the matrix $A$ are the normal vectors $\vec{n}_1$ and $\vec{n}_2,$ we can calculate their dot product and their squared [norms](../vectors/) by multiplying $A$ by its [transpose](../matrices/). The resulting matrix is called the Gram matrix and is given by:

$$
\begin{align}
G&=AA^T \\[6pt]
&=\begin{pmatrix}
a^2+b^2 & aa'+bb' \\[6pt]
aa'+bb' & a'^2+b'^2
\end{pmatrix}
\end{align}
$$

The diagonal entries $G_{11}$ and $G_{22}$ are the squared norms of the normal vectors, while $G_{12}=G_{21}$ is their dot product. We can therefore rewrite $(9)$ in the form:

$$\cos\theta=\frac{|G_{12}|}{\sqrt{G_{11}G_{22}}}\tag{10}$$

To derive $(7)$ from the Gram matrix, recall that the tangent is given by $\tan\theta=\sin\theta/\cos\theta$ and that, having found the cosine in $(10),$ we now need to find the sine. To do so, we observe that:

$$\det G=\det A\det A^T=(\det A)^2$$

Equation $(10)$ and the [Pythagorean identity](../pythagorean-identity/) give the following equality:

$$
\begin{align}
\sin^2\theta&=1-\frac{G_{12}^2}{G_{11}G_{22}} \\[6pt]
&=\frac{G_{11}G_{22}-G_{12}^2}{G_{11}G_{22}} =\frac{(\det A)^2}{G_{11}G_{22}}
\end{align}
$$

Since $\theta$ lies between $0$ and $\pi/2,$ we take the nonnegative square root to obtain:

$$\sin\theta=\frac{|\det A|}{\sqrt{G_{11}G_{22}}}$$

If $G_{12}\ne 0,$ dividing the sine by the cosine gives us equation $(7).$ For the lines in the preceding example, we have:

$$
\begin{align}
A&=\begin{pmatrix}2&-1\\[6pt]3&4\end{pmatrix} \quad \quad
G=\begin{pmatrix}5&2\\[6pt]2&25\end{pmatrix}
\end{align}
$$

In the ratio of the sine to the cosine, we can cancel the common denominator $\sqrt{G_{11}G_{22}}.$ Substituting the values from the example gives:

$$
\begin{align}
\tan\theta &= \frac{|\det A|}{|G_{12}|} \\[6pt]
&= \frac{|2\cdot 4-(-1)\cdot 3|}{|2\cdot 3+(-1)\cdot 4|} \\[6pt]
&= \frac{|8+3|}{|6-4|}=\frac{11}{2}
\end{align}
$$

This agrees with the result in $(6).$

## Angle between two lines in space

Finding the angle between two lines in space is slightly more involved because the lines may be skew, meaning that they do not lie in the same plane. To define the angle in this case, we fix a point $O$ and draw two lines through $O,$ each parallel to one of the given lines. The angle between the resulting lines depends only on their directions and is therefore independent of the choice of $O.$ When the two lines have the same direction, we set $\theta=0.$

We now let $\vec{u}$ and $\vec{v}$ denote [direction vectors](../vector-and-parametric-equations-of-a-line/) of the two lines so that we can calculate the angle directly from their dot product. We thus obtain:

$$\cos\theta=\frac{|\vec{u}\cdot\vec{v}|}{\|\vec{u}\|\|\vec{v}\|}\tag{11}$$

As an example, let us find the angle between the lines with the following [parametric equations](../vector-and-parametric-equations-of-a-line/):

$$
\begin{align}
r&:\ (x,y,z)=(t,t,0) \\[6pt]
s&:\ (x,y,z)=(h,0,1+h)
\end{align}
$$

The two lines have direction vectors:

$$ \tag{12}
\begin{align}
\vec{u} &= (1,1,0) \\[6pt]
\vec{v} &= (1,0,1)
\end{align}
$$

Since the vectors in $(12)$ are not proportional, the two lines are not parallel. We now check whether they have a point in common. If they did, equating the $y$- and $z$-coordinates would give $t=0$ and $h=-1,$ respectively. For these parameter values, the corresponding $x$-coordinates are $0$ and $-1,$ so the lines have no point in common and are skew. Applying $(11)$ gives:

$$
\begin{align}
\cos\theta&=\frac{|1\cdot 1+1\cdot 0+0\cdot 1|}{\sqrt{2}\sqrt{2}} \\[6pt]
&=\frac{1}{2}
\end{align}
$$

The angle between the two skew lines is therefore $\theta=\pi/3,$ or $60^\circ.$
