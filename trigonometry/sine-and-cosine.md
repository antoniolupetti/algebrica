---
title: Sine and Cosine
source: https://algebrica.org/sine-and-cosine/
license: CC BY-NC 4.0
tags:
  - cosine
  - sine
  - trigonometric-functions
  - trigonometry
  - unit-circle
---

## Definition and construction

Consider a [directed angle](../angles-and-angular-measure/) $\theta$ with vertex at the origin $O$ and initial side along the positive horizontal axis. Its terminal side meets the [unit circle](../unit-circle/) at the point $P,$ and the circle has equation:

$$x^2+y^2=1 \tag{1}$$

The sine of $\theta$ is the vertical coordinate of $P.$ In the first quadrant, as shown in the figure, this coordinate is the length of the segment $\overline{OQ},$ where $Q$ is the projection of $P$ onto the vertical axis. Since the radius $\overline{OP}$ has unit length, we have:

$$
\sin(\theta) = \frac{\overline{OQ}}{\overline{OP}} = \frac{\overline{OQ}}{1} = y_P \tag{2}
$$

![IMG. 1](svg/sine-and-cosine-1.svg)

Similarly, the cosine of $\theta$ is the horizontal coordinate of $P.$ In the first quadrant, it equals the length of the segment $\overline{OR},$ where $R$ is the projection of $P$ onto the horizontal axis. Thus:

$$
\cos(\theta) = \frac{\overline{OR}}{\overline{OP}} = \frac{\overline{OR}}{1} = x_P \tag{3}
$$

![IMG. 2](svg/sine-and-cosine-2.svg)

Equations $(2)$ and $(3)$ identify the sine and cosine of $\theta$ with the vertical and horizontal coordinates of $P,$ respectively, but we still need to specify which value of $\theta$ corresponds to each point on the upper semicircle. When the angle is measured in radians, this value is the length of the arc from $(1,0)$ to $P$ along the semicircle. Since we have yet to define arc length, we can obtain the same measure from the area of the corresponding sector, which we can calculate using a [definite integral](../definite-integrals/). When $P$ reaches $(-1,0),$ the angle is a straight angle and the sector covers the entire upper half of the disk. Solving $(1)$ for $y$ gives:

$$y=\sqrt{1-x^2} \tag{4}$$

The integral of the function in $(4)$ from $-1$ to $1$ is therefore the area of the upper half of the disk. We now define $\pi$ as twice this area:

$$
\pi := 2\int_{-1}^{1}\sqrt{1-x^2} \ dx \tag{5}
$$

When the rotating radius reaches an arbitrary point $P=(x,\sqrt{1-x^2})$ on the upper semicircle, we can determine the area $A(x)$ of the sector swept out from $(1,0).$ For a given point $P,$ its horizontal coordinate $x$ is the lower limit of integration. If $t$ denotes the horizontal coordinate as it varies from $x$ to $1,$ then by $(4)$ the height of the semicircle at $t$ is $\sqrt{1-t^2}.$ Integrating this height from $x$ to $1$ gives the area between the semicircle and the horizontal axis over this interval. To obtain the area of the sector, we add the area of the triangle with vertices $O,$ $P,$ and $(x,0),$ taking it with the sign of $x,$ to obtain:

$$
A(x) = \int_x^1 \sqrt{1-t^2} \ dt + \frac{x\sqrt{1-x^2}}{2} \tag{6}
$$

![IMG. 3](svg/sine-and-cosine-5.svg)

To see how $A(x)$ varies as $x$ increases, we [differentiate](../derivatives/) $(6)$ on the interval $-1 \lt x \lt 1$ to obtain:

$$
\begin{align}
A'(x) &= -\sqrt{1-x^2} + \frac{1-2x^2}{2\sqrt{1-x^2}} \notag \\[6pt]
      &= -\frac{1}{2\sqrt{1-x^2}} \tag{7}
\end{align}
$$

Equation $(7)$ shows that $A'(x)\lt 0$ for $-1\lt x\lt 1,$ and since $A$ is [continuous](../continuous-functions/) at the endpoints as well, it decreases strictly on the entire interval $[-1,1],$ from $A(-1)=\pi/2$ to $A(1)=0.$ This range of horizontal coordinates covers the entire upper semicircle, while angles between $\pi$ and $2\pi$ correspond to points on the lower semicircle obtained by reflection across the horizontal axis.

In the unit disk, the radian measure of a central angle is twice the area of its sector. Given $\theta\in[0,\pi],$ we seek the point $P$ on the upper semicircle that determines a sector of area $\theta/2.$ By the [intermediate value theorem](../intermediate-value-theorem/), $A$ takes this value, and the strict monotonicity established in $(7)$ ensures that it does so at exactly one horizontal coordinate $x,$ the cosine of $\theta:$

$$
\cos\theta := A^{-1}\left(\frac{\theta}{2}\right) \tag{8}
$$

Similarly, the sine of $\theta$ is the vertical coordinate of $P,$ and since this coordinate is nonnegative on the upper semicircle, equation $(1)$ gives:

$$
\sin\theta = \sqrt{1-\cos^2\theta} \tag{9}
$$

From $(9)$ we obtain the [fundamental trigonometric identity](../pythagorean-identity/), which expresses the [Pythagorean theorem](../pythagorean-theorem/) on the unit circle and can be written as follows:

$$\sin^2\theta + \cos^2\theta = 1 \tag{10}$$

Adding an integer number of full turns brings $P$ back to the same point on the unit circle, so its coordinates repeat with period $2\pi$:

$$
\begin{aligned}
\sin(\theta+2\pi k) &= \sin\theta \quad k\in\mathbb{Z} \\[6pt]
\cos(\theta+2\pi k) &= \cos\theta \quad k\in\mathbb{Z}
\end{aligned} \tag{11}
$$

Thus, to calculate the sine and cosine of any angle $\theta,$ it suffices to consider the unique angle $\theta'\in[0,2\pi)$ that differs from $\theta$ by an [integer](../integers/) multiple of $2\pi.$ If $0\leq\theta'\leq\pi,$ definitions $(8)$ and $(9)$ apply, whereas if $\pi\lt\theta'\lt 2\pi,$ the point corresponding to $\theta'$ is the reflection across the horizontal axis of the point corresponding to $2\pi-\theta'.$ This reflection preserves the horizontal coordinate and reverses the sign of the vertical coordinate, so:

$$
\begin{aligned}
\sin\theta' &= -\sin(2\pi - \theta') \\[6pt]
\cos\theta' &= \cos(2\pi - \theta')
\end{aligned} \tag{12}
$$

## Trigonometric identities

Several basic [identities](../trigonometric-identities/) relate the sine and cosine of an angle and underlie many of the trigonometric manipulations used in solving problems. Among the most common are the double-angle and angle addition formulas:

$$
\begin{aligned}
&\sin(2x) = 2\sin(x)\cos(x) \\[6pt]
&\cos(2x) = \cos^{2}(x) - \sin^{2}(x) \\[6pt]
&\cos(2x) = 1 - 2\sin^{2}(x) \\[6pt]
&\cos(2x) = 2\cos^{2}(x) - 1 \\[6pt]
&\sin(x+y) = \sin(x)\cos(y) + \cos(x)\sin(y) \\[6pt]
&\cos(x+y) = \cos(x)\cos(y) - \sin(x)\sin(y)
\end{aligned} \tag{13}
$$

Writing $3x=2x+x,$ we can combine the angle addition and double-angle formulas to derive the triple-angle formulas. For example, to express $\cos(3x)$ in terms of $\cos(x)$ alone, we use the fourth identity in $(13)$ and replace $\sin^2(x)$ with $1-\cos^2(x)$ using the Pythagorean identity, which gives:

$$
\begin{align}
\cos(3x) &= \cos(2x)\cos(x)-\sin(2x)\sin(x) \notag \\[6pt]
         &= (2\cos^2(x)-1)\cos(x)-2\sin^2(x)\cos(x) \notag \\[6pt]
         &= \cos(x)\bigl[2\cos^2(x)-1-2(1-\cos^2(x))\bigr] \notag \\[6pt]
         &= 4\cos^3(x)-3\cos(x) \tag{14}
\end{align}
$$

The same procedure applies to the sine, this time using the third identity in $(13)$ to obtain:

$$
\begin{align}
\sin(3x) &= \sin(2x)\cos(x)+\cos(2x)\sin(x) \notag \\[6pt]
         &= 2\sin(x)\cos^2(x)+(1-2\sin^2(x))\sin(x) \notag \\[6pt]
         &= \sin(x)\bigl[2(1-\sin^2(x))+1-2\sin^2(x)\bigr] \notag \\[6pt]
         &= 3\sin(x)-4\sin^3(x) \tag{15}
\end{align}
$$

## Special values

The following tables give the sine values for commonly used angles, expressed in radians:

$$
\begin{align}
x &= -\pi/2  &\quad& \sin(-\pi/2) = -1 \\[6pt]
x &= -\pi/3  &\quad& \sin(-\pi/3) = -\sqrt{3}/2 \\[6pt]
x &= -\pi/4  &\quad& \sin(-\pi/4) = -\sqrt{2}/2 \\[6pt]
x &= -\pi/6  &\quad& \sin(-\pi/6) = -1/2 \\[6pt]
x &= 0       &\quad& \sin(0) = 0 \\[6pt]
x &= \pi/6   &\quad& \sin(\pi/6) = 1/2 \\[6pt]
x &= \pi/4   &\quad& \sin(\pi/4) = \sqrt{2}/2 \\[6pt]
x &= \pi/3   &\quad& \sin(\pi/3) = \sqrt{3}/2 \\[6pt]
x &= \pi/2   &\quad& \sin(\pi/2) = 1
\end{align}
$$

The corresponding cosine values are:

$$
\begin{align}
x &= -\pi/2  &\quad& \cos(-\pi/2) = 0 \\[6pt]
x &= -\pi/3  &\quad& \cos(-\pi/3) = 1/2 \\[6pt]
x &= -\pi/4  &\quad& \cos(-\pi/4) = \sqrt{2}/2 \\[6pt]
x &= -\pi/6  &\quad& \cos(-\pi/6) = \sqrt{3}/2 \\[6pt]
x &= 0       &\quad& \cos(0) = 1 \\[6pt]
x &= \pi/6   &\quad& \cos(\pi/6) = \sqrt{3}/2 \\[6pt]
x &= \pi/4   &\quad& \cos(\pi/4) = \sqrt{2}/2 \\[6pt]
x &= \pi/3   &\quad& \cos(\pi/3) = 1/2 \\[6pt]
x &= \pi/2   &\quad& \cos(\pi/2) = 0
\end{align}
$$

## Sine and cosine functions

So far, we have described the sine and cosine of an angle in terms of the coordinates of the point $P$ on the unit circle. We can therefore define sine and cosine as [functions](../functions/). In particular, to graph the sine function, we plot $x$ on the horizontal axis and the vertical coordinate of $P$ on the vertical axis, obtaining the sine wave $y=\sin(x),$ with amplitude $1$ and period $2\pi.$

![IMG. 4](svg/sine-and-cosine-3.svg)

Some properties of the function are:

+ [Domain](../determining-the-domain-of-a-function/): $x \in \mathbb{R}$
+ Range: $y \in \mathbb{R} : -1 \leq y \leq 1$
+ Periodicity: periodic in $x$ with period $2 \pi$
+ Parity: [odd](../even-and-odd-functions/), $\sin(-x) = -\sin(x)$

By the same reasoning, we can define the cosine function $f(x) = \cos(x),$ which assigns to each angle $x,$ measured in radians, its cosine. Its graph is a periodic wave with period $2 \pi$ and amplitude 1, oscillating between -1 and 1.

![IMG. 5](svg/sine-and-cosine-4.svg)

The main properties of the cosine function are:

+ Domain: $x \in \mathbb{R}$
+ Range: $y \in \mathbb{R} : -1 \leq y \leq 1$
+ Periodicity: periodic in $x$ with period $2\pi$
+ Parity: [even](../even-and-odd-functions/), $\cos(-x) = \cos(x)$

> The individual entries on the [sine function](../sine-function/) and the [cosine function](../cosine-function/) give a detailed treatment of each, including special values, [limits](../limits/), [derivatives](../derivatives/), and [integrals](../indefinite-integrals/).

## Further remarks

Sine and cosine allow us to express a [complex number](../complex-numbers/) in [trigonometric form](../complex-numbers-trigonometric-form/) starting from its algebraic form, which we recall here:

$$z=a+bi \tag{16}$$

For $z\ne 0,$ let $r=\sqrt{a^2+b^2}$ be the modulus of $z$ and $\theta$ one of its arguments, that is, a directed angle from the positive real axis to the ray from the origin through $z.$ The real and imaginary parts are $a=r\cos\theta$ and $b=r\sin\theta,$ respectively. Substituting into $(16)$ gives:

$$z=r(\cos\theta+i\sin\theta) \tag{17}$$

For $z=0,$ the modulus is zero and the argument is undefined.


- - -

Sine and cosine are essential in integration, particularly in the technique known as [trigonometric substitution](../trigonometric-substitution-for-integrals/), in which expressions of the following forms are simplified by substituting a suitable trigonometric function for $x$:

$$
\begin{aligned}
\sqrt{a^2 - x^2} \\[6pt]
\sqrt{x^2 + a^2} \\[6pt]
\sqrt{x^2 - a^2}
\end{aligned} \tag{18}
$$

Consider, for example, the following integral:

$$
I=\int \frac{1}{\sqrt{4-x^2}} \ dx \tag{19}
$$

The integrand is defined for $-2\lt x\lt 2,$ and for these values we make the following substitution, choosing $-\pi/2\lt\theta\lt\pi/2$ so that $\cos\theta$ is positive:

$$
\begin{align}
x &= 2\sin\theta \notag \\[6pt]
dx &= 2\cos\theta \ d\theta \notag \\[6pt]
\sqrt{4-x^2} &= 2\sqrt{1-\sin^2\theta}=2\cos\theta \tag{20}
\end{align}
$$

Substituting the differential and the radical from $(20)$ into $(19)$ gives:

$$
\begin{align}
I &= \int \frac{2\cos\theta}{2\cos\theta} \ d\theta \\[6pt]
  &= \theta+C
\end{align}
$$

The substitution gives $\theta=\arcsin(x/2),$ so $I=\arcsin(x/2)+C.$

- - -

Integration also gives a way to describe the orthogonality of sine and cosine. For positive integers $n$ and $m,$ the following relations hold on the interval $[-\pi,\pi]:$

$$
\begin{aligned}
\int_{-\pi}^{\pi} \sin(nx)\cos(mx) \ dx &= 0 \\[6pt]
\int_{-\pi}^{\pi} \cos(nx)\cos(mx) \ dx &=
\begin{cases}
\pi & n = m \\
0 & n \ne m
\end{cases} \\[6pt]
\int_{-\pi}^{\pi} \sin(nx)\sin(mx) \ dx &=
\begin{cases}
\pi & n = m \\
0 & n \ne m
\end{cases}
\end{aligned} \tag{21}
$$

Two functions are orthogonal when their [inner product](../inner-product-spaces/) is zero. The integrals in $(21)$ are examples of the inner product of continuous real-valued functions on $[-\pi,\pi],$ defined by:

$$ \tag{22}
\langle f,g\rangle=\int_{-\pi}^{\pi} f(x)g(x) \ dx
$$