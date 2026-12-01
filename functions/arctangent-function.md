---
title: Arctangent Function
source: https://algebrica.org/arctangent-function/
license: CC BY-NC 4.0
tags:
  - arctangent
  - derivatives
  - inverse-trigonometric-functions
  - trigonometry
---
 
## Definition and properties

The arctangent is the [inverse](../inverse-function/) of the [tangent](../tangent-function/) restricted to the principal interval $\left(-\pi/2,\pi/2\right)$ and assigns to each real number $x$ the unique angle in this interval whose tangent is $x.$ Formally, the function is defined as follows:

$$
\begin{align}
\arctan &: \mathbb{R} \to \left(-\frac{\pi}{2}, \frac{\pi}{2}\right) \tag{1}
\end{align}
$$

The graph of $(1)$ is the reflection of the principal branch of the tangent across the line $y=x.$

![Graph of the arctangent function](svg/arctangent-function-1.svg)


These properties follow from the definition of the arctangent and the interval in $(1).$

+ Domain: $\mathbb{R}$
+ Range: $(-\pi/2,\pi/2)$
+ Periodicity: the function is not periodic.
+ Parity: the function is [odd](../even-and-odd-functions/), that is, $\arctan(-x)=-\arctan(x).$
+ Monotonicity: strictly increasing throughout its domain
+ Only zero: $x=0$
+ Maximum and minimum: the function attains neither endpoint of its range.

For real $x,$ the arctangent can be expressed in terms of the [complex logarithm](../complex-logarithm/). To obtain this expression, we set $w=\arctan(x)$ and use [Euler's formula](../eulers-formula/) for the sine and cosine to derive the following identities:

$$
\begin{align}
x &= \tan(w)=-i\frac{e^{2iw}-1}{e^{2iw}+1} \\[6pt]
(1-ix)e^{2iw} &= 1+ix \\[6pt]
e^{2iw} &= \frac{1+ix}{1-ix} \tag{2}
\end{align}
$$

By $(1),$ we have $-\pi\lt 2w\lt\pi,$ so $2w$ is the principal argument of $e^{2iw}.$ Since $e^{2iw}$ has modulus $1,$ its principal logarithm is $\mathrm{Log}(e^{2iw})=2iw.$ Applying $\mathrm{Log}$ to both sides of $(2)$ and dividing by $2i$ gives:

$$
\begin{align}
\arctan(x) &= -\frac{i}{2}\mathrm{Log}\left(\frac{1+ix}{1-ix}\right) \tag{3}
\end{align}
$$

## Limits and horizontal asymptotes

Since the arctangent is increasing, its limits at infinity are the endpoints of the interval in $(1):$

$$\tag{4}
\begin{align}
\lim_{x\to+\infty}\arctan(x) &= \frac{\pi}{2} \\[6pt]
\lim_{x\to-\infty}\arctan(x) &= -\frac{\pi}{2}
\end{align}
$$

By $(4),$ the lines $y=\pi/2$ and $y=-\pi/2$ are [horizontal asymptotes](../asymptotes/) of the graph and are the reflections across $y=x$ of the vertical asymptotes of the principal branch of the tangent.

The arctangent satisfies the following [standard limit](../remarkable-limits/):

$$
\begin{align}
\lim_{x\to 0}\frac{\arctan(x)}{x} &= 1 \tag{5}
\end{align}
$$

This follows from the standard limit:

$$ \tag{6}
\begin{align}
\lim_{t\to 0}\frac{\tan(t)}{t} &= 1
\end{align}
$$

Setting $t=\arctan(x)$ in $(6)$ gives $x=\tan(t),$ and by continuity $t\to 0$ as $x\to 0.$ We can therefore evaluate the limit in $(5)$ in a few steps:

$$
\begin{align}
\lim_{x\to 0}\frac{\arctan(x)}{x}
&= \lim_{t\to 0}\frac{t}{\tan(t)} \\[6pt]
&= \frac{1}{\displaystyle\lim_{t\to 0}\frac{\tan(t)}{t}} = 1
\end{align}
$$

## Derivative, monotonicity and convexity

By $(5),$ the derivative of the arctangent at the origin is $1.$ More generally, for every $x\in\mathbb{R}$ the derivative is given by:

$$
\begin{align}
\frac{d}{dx}\arctan(x) &= \frac{1}{1+x^2} \tag{7}
\end{align}
$$

The derivative is positive on $\mathbb{R},$ so the arctangent is strictly increasing and has no stationary points or local extrema. Since the derivative is at most $1,$ the [mean value theorem](../lagrange-theorem/) gives the following inequality for all $a,b\in\mathbb{R},$ showing that the function is Lipschitz continuous:

$$ \tag{8}
\begin{align}
|\arctan(b)-\arctan(a)| &\leq |b-a|
\end{align}
$$

It follows that the arctangent is [uniformly continuous](../uniform-continuity/) on all of $\mathbb{R}.$ To study its [convexity](../convexity-and-concavity-of-functions/), we differentiate $(7)$ to obtain:

$$
\begin{align}
\frac{d^2}{dx^2}\arctan(x) &= -\frac{2x}{(1+x^2)^2} \tag{9}
\end{align}
$$

Since the denominator in $(9)$ is positive, the second derivative has the same sign as $-x,$ so the arctangent is convex for $x\lt 0$ and concave for $x\gt 0,$ with an [inflection point](../maximum-minimum-and-inflection-points/) at the origin.

## Integrals

We now turn to integrals involving the arctangent, starting with the following integral obtained from $(7)$:

$$
\begin{align}
\arctan(x) &= \int_0^x\frac{dt}{1+t^2} \tag{10}
\end{align}
$$

Using $(10)$ and the limits in $(4),$ we obtain the value of the [improper integral](../improper-integrals/) over the entire real line:

$$ \tag{11}
\begin{align}
\int_{-\infty}^{+\infty}\frac{dx}{1+x^2}
&= \frac{\pi}{2}-\left(-\frac{\pi}{2}\right)=\pi
\end{align}
$$

To find an [antiderivative](../indefinite-integrals/) of the arctangent itself, we [integrate by parts](../integration-by-parts/), differentiating $\arctan(x),$ and then [substitute](../integration-by-substitution/) $u=1+x^2$ with $du=2x \ dx$ to obtain:

$$
\begin{align}
\int\arctan(x) \ dx
&= x\arctan(x)-\int\frac{x}{1+x^2} \ dx \\[6pt]
&= x\arctan(x)-\frac{1}{2}\ln(1+x^2)+C \tag{12}
\end{align}
$$

Since the arctangent is odd, its [definite integral](../definite-integrals/) over any bounded interval symmetric about the origin is zero.

## Arctangent series

To derive the [Maclaurin series](../taylor-series/) for the arctangent, we expand the integrand in $(10)$ as a [geometric series](../geometric-series/) with common ratio $-t^2,$ which for $|t|\lt 1$ gives:

$$
\begin{align}
\frac{1}{1+t^2} &= \sum_{n=0}^{\infty}(-1)^n t^{2n} \tag{13}
\end{align}
$$

For fixed $x$ with $|x|\lt 1,$ we have $|t|\leq |x|\lt 1$ throughout the interval between $0$ and $x.$ The geometric series in $(13)$ therefore converges uniformly on this interval and can be integrated term by term with respect to $t.$ From $(10)$ we obtain:

$$
\begin{align}
\arctan(x) &= \sum_{n=0}^{\infty}(-1)^n\frac{x^{2n+1}}{2n+1} \tag{14} \\[6pt]
&= x-\frac{x^3}{3}+\frac{x^5}{5}-\frac{x^7}{7}+\cdots
\end{align}
$$

At $x=1$ the series in $(14)$ converges by the [alternating series test](../leibniz-criterion/), and its [interval of convergence](../power-series/) is $[-1,1]$. To determine its sum at this endpoint, we use the fact that the same series sums to $\arctan(x)$ for $0\leq x\lt 1.$ Abel's theorem allows us to take the limit from the left, and continuity of the arctangent gives:

$$
\begin{align}
\sum_{n=0}^{\infty}\frac{(-1)^n}{2n+1}
&= 1-\frac{1}{3}+\frac{1}{5}-\frac{1}{7}+\cdots \\[6pt]
&= \lim_{x\to 1^-}\arctan(x)=\arctan(1)=\frac{\pi}{4} \tag{15}
\end{align}
$$