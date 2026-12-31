---
title: Polar Equation of a Line
source: https://algebrica.org/polar-equation-of-a-line/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - lines
  - polar-coordinates
---

## Definition

We have seen that the [equation of a line](../lines/) $r$ in Cartesian coordinates $x$ and $y$ can be written in the following implicit form:

$$ \tag{1}
\begin{align}
ax+by+c &= 0
\end{align}
$$

The coefficients $a,$ $b$ and $c$ are [real numbers](../real-numbers/), with at least one of $a$ and $b$ non-zero. If $b\neq 0,$ which means that the line is not vertical, we can solve $(1)$ for $y$ and write the equation in the following explicit form:

$$
\begin{align}
y &= mx+q
\end{align}
$$

In addition to these two representations, we can also express the equation of the same line in [polar coordinates](../polar-coordinates/), and to derive it we start from the implicit form $(1),$ which also covers vertical lines. We first place the pole $O$ at the origin of the [Cartesian coordinate system](../the-cartesian-coordinate-plane/) and take the positive $x$-axis as the polar axis. If a point $P$ has polar coordinates $(\rho,\theta),$ with $\rho\geq 0,$ we know that its Cartesian coordinates are:

$$ \tag{3}
\begin{align}
x &= \rho\cos\theta \\[6pt]
y &= \rho\sin\theta
\end{align}
$$

Substituting the expressions for $x$ and $y$ given in $(3)$ into $(1)$ gives the following polar equation of the line:

$$ \tag{4}
\rho(a\cos\theta+b\sin\theta)+c = 0
$$

## Lines and the pole

We can use $(4)$ to determine whether a ray from $O$ intersects $r$ and, if so, how far from the pole they intersect. Suppose that $r$ does not pass through the pole, so that $c\neq 0.$ If the coefficient of $\rho$ vanishes, $(4)$ reduces to $c=0$ and therefore has no solutions. Otherwise, we obtain the following identity for $\rho$:

$$ \tag{5}
\begin{align}
\rho &= -\frac{c}{a\cos\theta+b\sin\theta}
\end{align}
$$

If $c$ and the denominator in $(5)$ have opposite signs, the quotient is positive and gives the distance from the pole to the point where the ray determined by $\theta$ intersects $r.$ If they have the same sign, the quotient is negative and so cannot represent a distance, which by definition is always non-negative.

![IMG. 1](svg/polar-equation-of-a-line-2.svg)

In this case it is the opposite ray that intersects $r,$ since replacing $\theta$ with $\theta+\pi$ changes the sign of the denominator. Finally, when the denominator vanishes, the line containing the two rays is [parallel](../parallel-and-perpendicular-lines/) to $r.$

- - -

Consider now what changes when the line passes through the pole. In this case $c=0$ and $(4)$ holds for $\rho=0$ whatever the value of $\theta.$ These pairs of polar coordinates all represent the same point $O,$ and to find the other points on $r$ we can divide both sides of $(4)$ by $\rho$ to obtain the following equation in the angular coordinate alone:

$$ \tag{6}
\begin{align}
a\cos\theta+b\sin\theta &= 0
\end{align}
$$

If we choose a point on $r$ other than $O$ and denote its angular coordinate by $\theta_0,$ then, since $\theta_0$ satisfies $(6),$ so does $\theta_0+\pi.$ Thus, as we let $\rho$ vary from $0$ to $+\infty$ with $\theta_0$ fixed, we trace out one of the two rays into which $O$ divides $r,$ and by repeating the same procedure with $\theta_0+\pi$ we trace out the other. Since the two rays together form the whole line, we can write its polar equation in the form:

$$ \tag{7}
\begin{align}
\theta &= \theta_0+k\pi,\quad k\in\mathbb{Z},\quad \rho\geq 0
\end{align}
$$

For example, for the line $y=x$ equation $(6)$ becomes:

$$\sin\theta-\cos\theta=0$$

Choosing $\theta_0=\pi/4$ in $(7)$ and restricting ourselves to the [interval](../intervals/) $[0,2\pi),$ we obtain the angles $\pi/4$ and $5\pi/4,$ which correspond to the rays extending from the pole into the first and third quadrants, respectively.

## Normal form

We return to the first case discussed in the previous section, in which the line $r$ does not pass through the pole, and consider how to determine its polar equation from the coordinates of just one point on $r,$ the point closest to the pole. We first draw the perpendicular from $O$ to $r$ and denote its [point of intersection](../intersection-of-two-lines/) with $r$ by $H.$ The polar coordinates of $H$ are $(p,\alpha),$ where $p=|OH|$ and $\alpha$ is the [angle](../angles-and-angular-measure/) that the ray $OH$ makes with the polar axis.

![IMG. 2](svg/polar-equation-of-a-line-1.svg)

We shall prove that a point $P$ with polar coordinates $(\rho,\theta)$ lies on $r$ if and only if its coordinates satisfy the following equation, called the polar equation of the line in normal form:

$$ \tag{8}
\begin{align}
\rho\cos(\theta-\alpha) &= p
\end{align}
$$

Suppose that $P$ lies on $r.$ Since $r$ is perpendicular to $OH$ at $H,$ the [orthogonal projection](../distance-from-a-point-to-a-line/) of $P$ onto $OH$ is $H.$ The directed angle from $OH$ to $OP$ is $\theta-\alpha,$ so we have:

$$|OH|=|OP|\cos(\theta-\alpha) \tag{9}$$

Substituting $p$ for $|OH|$ and $\rho$ for $|OP|$ in $(9)$ gives $(8).$ Conversely, if $(8)$ holds, the orthogonal projection of $P$ onto the line $OH$ lies on the ray $OH$ at a distance $p$ from $O$ and therefore coincides with $H.$ It follows that $P$ lies on the perpendicular to $OH$ through $H,$ that is, on $r.$ This proves both implications. We now consider how to use $(8)$ to determine which rays from $O$ intersect $r.$ Since $p\gt 0$ and $\rho\gt 0,$ it follows from $(8)$ that $\cos(\theta-\alpha)\gt 0.$ We can therefore divide both sides by this value and write $(8)$ in explicit form as follows:

$$ \tag{10}
\begin{align}
\rho &= \frac{p}{\cos(\theta-\alpha)}
\end{align}
$$

Since the [cosine](../sine-and-cosine/) is positive for $-\pi/2\lt\theta-\alpha\lt\pi/2,$ adding $\alpha$ to all three parts of the [inequality](../inequalities/) gives the following interval (up to integer multiples of $2\pi$):

$$ \tag{11}
\begin{align}
\alpha-\frac{\pi}{2} &\lt \theta \lt \alpha+\frac{\pi}{2}
\end{align}
$$

For $\theta=\alpha,$ equation $(10)$ gives $\rho=p$ and we recover the point $H,$ whereas the cosine approaches zero from above and $\rho$ tends to $+\infty$ as $\theta$ approaches either endpoint of the interval $(11)$ from within. At the two endpoints, the rays from $O$ are perpendicular to $OH$ and hence parallel to $r.$

We can obtain $p$ and $\alpha$ directly from the coefficients of the Cartesian equation $(1).$ Suppose that $c\lt 0.$ If $c\gt 0,$ we need only multiply both sides of the equation by $-1.$ We then have the following relations:

$$ \tag{12}
\begin{align}
\cos\alpha &= \frac{a}{\sqrt{a^2+b^2}} \\[6pt]
\sin\alpha &= \frac{b}{\sqrt{a^2+b^2}} \\[6pt]
p &= \frac{|c|}{\sqrt{a^2+b^2}}
\end{align}
$$

## Example

Let us find the polar equation of the following line:

$$3x+4y-10=0$$

We shall also calculate the distance from the pole to the point where the line intersects the positive $x$-axis. Since $c=-10,$ we can apply the formulae in $(12)$ directly. The length of the normal [vector](../vectors/) $(3,4)$ is:

$$\sqrt{3^2+4^2}=5$$

We therefore obtain:

$$ \tag{13}
\begin{align}
\cos\alpha &= \frac{3}{5} \\[6pt]
\sin\alpha &= \frac{4}{5} \\[6pt]
p &= \frac{10}{5}=2
\end{align}
$$

The first two equalities in $(13)$ show that the sine and cosine of $\alpha$ are both positive, so $H$ lies in the first quadrant. Since $\tan\alpha=4/3,$ we can choose $\alpha=\arctan(4/3).$ Substituting into $(8)$ gives the polar equation of the line in normal form:

$$ \tag{14}
\begin{align}
\rho\cos\left(\theta-\arctan\frac{4}{3}\right) &= 2
\end{align}
$$

The positive $x$-axis coincides with the polar axis, so we set $\theta=0$ in $(14).$ Since $\cos(-\alpha)=\cos\alpha,$ equation $(13)$ gives the following value of $\rho$:

$$\rho=2/(3/5)=10/3$$

Setting $y=0$ in the Cartesian equation of the line gives $3x-10=0,$ from which $x=10/3,$ so the point of intersection has Cartesian coordinates $(10/3,0)$ and is at a distance of $10/3$ from the pole.
