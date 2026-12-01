---
title: Gaussian Integral
source: https://algebrica.org/gaussian-integral/
license: CC BY-NC 4.0
tags:
  - gaussian-function
  - gaussian-integral
  - improper-integrals
  - polar-coordinates
---

## Definition and convergence

The Gaussian integral is the [improper integral](../improper-integrals/) of the function $e^{-x^2}$ over the real line, and its value is given by the following formula:

$$
\begin{align}
I=\int_{-\infty}^{+\infty}e^{-x^2} \ dx=\sqrt{\pi} \tag{1}
\end{align}
$$

At $x=0$ the integrand takes its maximum value $e^0=1,$ since the exponent $-x^2$ is negative for every $x\neq 0.$ As $|x|\to+\infty,$ the value of $e^{-x^2}$ approaches zero, but since the interval of integration is unbounded, this alone does not guarantee that the area under the curve in $(1)$ is finite:

![IMG. 1](svg/gaussian-integral-1.svg)

For this reason, before evaluating the integral, we show that it converges. The integrand is [even](../even-and-odd-functions/), so it suffices to study it on the positive half-line. The function is continuous and hence integrable on $[0,1],$ and for $x\geq 1$ we have $x^2\geq x,$ which gives the following inequality:

$$0\lt e^{-x^2}\leq e^{-x}$$

By the [comparison test for improper integrals](../convergence-tests-for-improper-integrals/), we can therefore write:

$$
\begin{align}
\int_1^{+\infty}e^{-x^2} \ dx
&\leq \int_1^{+\infty}e^{-x} \ dx=e^{-1} \tag{2}
\end{align}
$$

Inequality $(2)$ ensures convergence on the positive half-line and, by symmetry, on the negative half-line as well. To evaluate $I,$ we write $I^2$ as the product of two copies of the same integral, one with respect to $x$ and the other with respect to $y.$ This gives a double integral in [Cartesian coordinates](../the-cartesian-coordinate-plane/):

$$
\begin{align}
I^2
&=\left(\int_{-\infty}^{+\infty}e^{-x^2} \ dx\right)
  \left(\int_{-\infty}^{+\infty}e^{-y^2} \ dy\right) \\[6pt]
&=\iint_{\mathbb{R}^2}e^{-(x^2+y^2)} \ dx \ dy \tag{3}
\end{align}
$$

In $(3)$ we introduce [polar coordinates](../polar-coordinates/) by setting:

$$
\begin{align}
x &= r\cos\theta \notag \\[6pt]
y &= r\sin\theta \tag{4}
\end{align}
$$

By $(4),$ the exponent reduces to $-r^2.$ To see how the product $dx \ dy$ changes, consider a small annular sector. Its area is approximately the product of its thickness and the length of its inner arc. At a distance $r$ from the origin, an angle $d\theta$ subtends an arc of length $r \ d\theta.$ In differential form, for a thickness $dr,$ we have:

$$dA=r \ dr \ d\theta \tag{5}$$

To integrate over the entire plane, we let the radius $r$ range from $0$ to $+\infty$ and the angle $\theta$ from $0$ to $2\pi.$ Using $(4)$ and $(5),$ we can rewrite $(3)$ as follows:

$$
\begin{align}
I^2=\int_0^{2\pi}\left(\int_0^{+\infty}e^{-r^2}r \ dr\right) \ d\theta \tag{6}
\end{align}
$$

We can evaluate the inner integral in $(6)$ by [substitution](../integration-by-substitution/), taking $u=r^2$ and $du=2r \ dr$ with the same limits of integration, which gives:

$$
\begin{align}
\int_0^{+\infty}e^{-r^2}r \ dr
&=\frac{1}{2}\int_0^{+\infty}e^{-u} \ du
=\frac{1}{2} \tag{7}
\end{align}
$$

Substituting $(7)$ into $(6)$ now gives:

$$
\begin{align}
I^2 &= \int_0^{2\pi}\frac{1}{2} \ d\theta = \pi \tag{8}
\end{align}
$$

Since the integrand $e^{-x^2}$ is strictly positive for every $x,$ its integral $I$ is also positive, so $(8)$ gives $I=\sqrt{\pi},$ as stated in $(1).$

## Scaling, symmetry, and translation

Starting from $(1),$ we can determine how the area under the [Gaussian function](../gaussian-function/) changes when we vary the horizontal scale. Consider the [exponential function](../exponential-function/):

$$e^{-ax^2} \tag{9}$$

For a positive coefficient $a$ in $(9),$ the graph becomes narrower if $a\gt 1$ and wider if $0\lt a\lt 1.$ To apply $(1),$ we want to write the integrand in the form $e^{-t^2},$ and since $ax^2=(\sqrt{a}x)^2,$ we can set $t=\sqrt{a}x,$ so that $dx=dt/\sqrt{a}.$ To see how this substitution affects the limits of integration, observe that $\sqrt{a}\gt 0,$ so the limits remain unchanged. We therefore obtain:

$$
\begin{align}
\int_{-\infty}^{+\infty}e^{-ax^2} \ dx
&=\frac{1}{\sqrt{a}}\int_{-\infty}^{+\infty}e^{-t^2} \ dt \\[6pt]
&=\sqrt{\frac{\pi}{a}} \tag{10}
\end{align}
$$

Equation $(10)$ gives the area under the curve for $a\gt 0.$ If $a\leq 0,$ then $e^{-ax^2}\geq 1$ on the entire real line and the integral diverges.

For $a\gt 0,$ the function in $(9)$ is even, so its graph is symmetric about the vertical axis and the area under the curve to the right of the origin equals the area to the left. The integral over the positive half-line therefore equals half the value in $(10):$

$$
\begin{align}
\int_0^{+\infty}e^{-ax^2} \ dx
=\frac{1}{2}\sqrt{\frac{\pi}{a}} \tag{11}
\end{align}
$$

Finally, consider a horizontal translation that moves the center of the Gaussian from $0$ to $b\in\mathbb{R},$ as illustrated below:

![Horizontal translation of the Gaussian](svg/gaussian-integral-2.svg)

To calculate the area under the translated curve, we again use a substitution, setting $u=x-b,$ so that $du=dx$ and the limits of integration remain unchanged. This gives the integral in $(10):$

$$
\begin{align}
\int_{-\infty}^{+\infty}e^{-a(x-b)^2} \ dx
&=\int_{-\infty}^{+\infty}e^{-au^2} \ du \\[6pt]
&=\sqrt{\frac{\pi}{a}} \tag{12}
\end{align}
$$

Since the curve is symmetric about the line $x=b,$ the area on either side of $b$ is half the value given by $(12):$

$$
\begin{align}
\int_{-\infty}^{b}e^{-a(x-b)^2} \ dx
&=\int_b^{+\infty}e^{-a(x-b)^2} \ dx \\[6pt]
&=\frac{1}{2}\sqrt{\frac{\pi}{a}} \tag{13}
\end{align}
$$

## Gaussian moments

We now calculate the moments of the Gaussian centered at the origin, that is, integrals of the following form, with $a\gt 0$ and $n$ a nonnegative integer:

$$
\begin{align}
\int_{-\infty}^{+\infty} x^n e^{-ax^2} \ dx \tag{14}
\end{align}
$$

These integrals converge absolutely because, as $|x|\to+\infty,$ the exponential factor decays faster than any inverse power of $|x|.$ When $n$ is odd, the integrand is also odd and its integral over the real line is zero. When $n$ is even, we return to $(10)$ and set:

$$
\begin{align}
J(a) &= \int_{-\infty}^{+\infty} e^{-ax^2} \ dx
      = \sqrt{\frac{\pi}{a}} \tag{15}
\end{align}
$$

Differentiating the integrand with respect to $a$ introduces a factor of $-x^2.$ For any fixed $a_0\gt 0$ and all $a\geq a_0/2,$ the absolute value of the derivative satisfies the following inequality:

$$x^2e^{-ax^2}\leq x^2e^{-a_0x^2/2} \tag{16}$$

The upper bound in $(16)$ is integrable and independent of $a,$ so we can differentiate under the integral sign at $a_0$ to obtain the second moment:

$$
\begin{align}
\int_{-\infty}^{+\infty}x^2e^{-ax^2} \ dx
&=-J'(a)=\frac{\sqrt{\pi}}{2a^{3/2}} \tag{17}
\end{align}
$$

In general, to find the moment of order $2m,$ with $m\geq 1,$ we differentiate $(10)$ a total of $m$ times to obtain the following identity, in which the double factorial $(2m-1)!!$ denotes the product of the odd integers from $1$ to $2m-1.$

$$
\begin{align}
\int_{-\infty}^{+\infty}x^{2m}e^{-ax^2} \ dx
&=(-1)^m J^{(m)}(a) \\[6pt]
&=\frac{(2m-1)!!}{(2a)^m}\sqrt{\frac{\pi}{a}} \tag{18}
\end{align}
$$

## Quadratic exponent

Equation $(12)$ also applies when the exponent is written in the following quadratic form, where $a\gt 0$ and $p,q\in\mathbb{R}$:

$$-ax^2+px+q \tag{19}$$

An exponent of the form $(19)$ thus gives rise to integrals of the following type:

$$
\begin{align}
\int_{-\infty}^{+\infty} e^{-ax^2+px+q} \ dx \tag{20}
\end{align}
$$

To apply $(12)$ to the integral in $(20),$ we need to express the exponent as $-a(x-b)^2$ plus a constant, so we [complete the square](../completing-the-square/) in $(19):$

$$
\begin{align}
-ax^2+px+q
&=-a\left(x-\frac{p}{2a}\right)^2+q+\frac{p^2}{4a} \tag{21}
\end{align}
$$

The term $q+p^2/(4a)$ in $(21)$ is independent of $x,$ so its exponential can be factored out of the integral, and we can apply $(12)$ to the remaining integral with center $b=p/(2a)$ to obtain:

$$
\begin{align}
\int_{-\infty}^{+\infty}e^{-ax^2+px+q} \ dx
&=e^{q+p^2/(4a)}\sqrt{\frac{\pi}{a}} \tag{22}
\end{align}
$$

Consider $(22)$ with $a=2,$ $p=4,$ and $q=0.$ By $(21)$ the exponent can be written as $-2(x-1)^2+2,$ so we can factor out $e^2$ and apply $(12)$ to the Gaussian centered at $x=1$ to obtain:

$$
\begin{align}
\int_{-\infty}^{+\infty}e^{-2x^2+4x} \ dx
&=e^2\int_{-\infty}^{+\infty}e^{-2(x-1)^2} \ dx \\[6pt]
&=e^2\sqrt{\frac{\pi}{2}} \tag{23}
\end{align}
$$
