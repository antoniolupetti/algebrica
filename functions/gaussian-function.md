---
title: Gaussian Function
source: https://algebrica.org/gaussian-function/
license: CC BY-NC 4.0
tags:
  - exponential-function
  - functions
  - gaussian-function
  - improper-integrals
  - normal-distribution
  - probability-density-function
---

## Definition

A Gaussian function of a real variable is defined by the following formula, with three real parameters $a,$ $b,$ and $c,$ where $c \neq 0:$

$$f(x) = ae^{-\frac{(x-b)^{2}}{2c^{2}}} \tag{1}$$

Throughout, we assume $a \gt 0$ and $c \gt 0.$ The graph of $(1)$ is a bell-shaped curve of height $a,$ centered at $x=b,$ that widens as $c$ increases:

![IMG. 1](svg/gaussian-function-1.svg)

To transform the bell-shaped curve in the figure into a curve of unit height centered at $t=0,$ we set $t=(x-b)/c$ and divide $(1)$ by $a$ to obtain the reduced form of the Gaussian:

$$g(t)=e^{-t^{2}/2} \tag{2}$$

To recover the graph of $f,$ we map each point $(t,g(t))$ to the following point:

$$(b+ct,ag(t)) \tag{3}$$

+ The [domain of the function](../determining-the-domain-of-a-function/) is all of $\mathbb{R}.$
+ Since $a \gt 0$ and the [exponential](../exponential-function/) is positive, $f(x) \gt 0$ for every $x.$
+ The [range of the function](../functions/) is the interval $(0, a].$
+ The graph is symmetric about the line $x = b.$
+ The [limits](../limits/) at $\pm \infty$ are both $0,$ so the $x$-axis is a [horizontal asymptote](../asymptotes/) of the function.

In $(1),$ the exponent is zero at $x=b$ and negative elsewhere, so $f(b)=a$ is the maximum value of the function. At infinity, both tails approach zero faster than any exponential $e^{-k|x|}$ with $k \gt 0,$ that is:

$$\lim_{|x| \to +\infty} f(x)e^{k|x|} = 0 \tag{4}$$

## Derivative, monotonicity, inflection points, and concavity

To determine where the Gaussian is [increasing or decreasing](../increasing-and-decreasing-functions/), we differentiate $(1)$ using the [chain rule](../chain-rule/), which gives:

$$
\begin{align}
f'(x) &= ae^{-\frac{(x-b)^2}{2c^2}}\left(-\frac{x-b}{c^2}\right) \\[6pt]
      &= -\frac{x-b}{c^2}f(x) \tag{5}
\end{align}
$$

Since $f(x) \gt 0,$ it follows from $(5)$ that the Gaussian is strictly increasing for $x \lt b$ and strictly decreasing for $x \gt b,$ and that its maximum at $x=b$ is its only stationary point. To locate the [inflection points](../maximum-minimum-and-inflection-points/), we need to find where the [second derivative](../higher-order-derivatives/) changes sign, so we differentiate $(5)$ using the [product rule](../differentiation-rules/) and substitute the expression for $f'(x)$ to obtain:

$$
\begin{align}
f''(x) &= -\frac{f(x)}{c^2}-\frac{x-b}{c^2}f'(x) \\[6pt]
       &= -\frac{f(x)}{c^2}+\frac{(x-b)^2}{c^4}f(x) \\[6pt]
       &= \frac{f(x)}{c^4}\bigl((x-b)^2-c^2\bigr) \tag{6}
\end{align}
$$

Since $f(x) \gt 0,$ equation $(6)$ gives $f''(x)=0$ when $(x-b)^2=c^2,$ that is, at $x=b-c$ and $x=b+c.$ The sign of the second derivative on the three intervals is given by:

$$
\begin{align}
f''(x) &\lt 0 && \text{for } b-c \lt x \lt b+c \tag{7} \\[6pt]
f''(x) &\gt 0 && \text{for } x \lt b-c \text{ or } x \gt b+c \tag{8}
\end{align}
$$

The graph is therefore [concave downward](../convexity-and-concavity-of-functions/) on the interval in $(7)$ and concave upward on the two intervals in $(8).$ The two inflection points thus have $x$-coordinates $b-c$ and $b+c$ and, by $(1),$ the same $y$-coordinate $ae^{-1/2}.$

## Measuring the width of the bell curve

As we saw in the definition, the width of the bell curve depends on the parameter $c$ in $(1).$ One measure of its width is the distance between the two points where the graph meets the line $y=a/2,$ halfway up the curve. To find their $x$-coordinates, we set $f(x)=a/2$ in $(1),$ divide by $a,$ and take the [logarithm](../logarithms/) of both sides:

$$
\begin{align}
e^{-\frac{(x-b)^2}{2c^2}} &= \frac12 \\[6pt]
-\frac{(x-b)^2}{2c^2} &= -\ln 2 \\[6pt]
x &= b\pm c\sqrt{2\ln 2} \tag{9}
\end{align}
$$

In $(9),$ the minus sign gives the $x$-coordinate of the point to the left of $b,$ the plus sign gives that of the point to the right, and the distance between the two points is called the full width at half maximum (FWHM):

$$
\begin{align}
\mathrm{FWHM} &= \left(b+c\sqrt{2\ln 2}\right)-\left(b-c\sqrt{2\ln 2}\right) \\[6pt]
              &= 2c\sqrt{2\ln 2} \tag{10}
\end{align}
$$

Equation $(10)$ therefore shows that the width depends only on $c,$ while the height $a$ and the position $b$ of the maximum have no effect on this measurement.

## Area under a Gaussian curve

Having found the width, we now calculate the area $A$ under the Gaussian curve by reducing the integral of $(1)$ to the [Gaussian integral](../gaussian-integral/) with the [substitution](../integration-by-substitution/):

$$t=(x-b)/(c\sqrt{2})$$

The exponent in $(1)$ then becomes $-t^2,$ and the differential is $dx=c\sqrt{2} \ dt,$ which gives:

$$
\begin{align}
A &= \int_{-\infty}^{+\infty} ae^{-\frac{(x-b)^2}{2c^2}} \ dx \\[6pt]
  &= ac\sqrt{2}\int_{-\infty}^{+\infty}e^{-t^2} \ dt \\[6pt]
  &= ac\sqrt{2\pi} \tag{11}
\end{align}
$$

Equation $(11)$ thus shows that the area is proportional to the height $a$ and to the parameter $c$ that determines the width of the curve:

![IMG. 2](svg/gaussian-function-2.svg)

In probability theory, the Gaussian function is used as a density to describe the distribution of a [random variable](../continuous-random-variables/), and the [area under its curve](../finding-areas-by-integration/) over an interval gives the probability that the variable takes a value in that interval. Since the total probability is $1,$ we choose the height $a$ so that the total area is also $A=1,$ which by $(11)$ gives $a=1/(c\sqrt{2\pi}).$ Substituting this value into $(1)$ gives the density of the normal distribution with mean $b$ and standard deviation $c,$ as discussed in the separate entry on the [normal distribution](../normal-distribution/):

$$f(x)=\frac{1}{c\sqrt{2\pi}}e^{-\frac{(x-b)^2}{2c^2}} \tag{12}$$

## Products and convolutions

Consider two Gaussians of the form $(1)$ with heights $a_1,a_2,$ centers $b_1,b_2,$ and width parameters $c_1,c_2.$ Their product is obtained by multiplying the values of the two functions at the same $x$-coordinate:

$$
\begin{align}
f_1(x)f_2(x)
&=\left(a_1e^{-\frac{(x-b_1)^2}{2c_1^2}}\right)
  \left(a_2e^{-\frac{(x-b_2)^2}{2c_2^2}}\right) \\[6pt]
&=a_1a_2e^{-\frac{(x-b_1)^2}{2c_1^2}-\frac{(x-b_2)^2}{2c_2^2}}
\end{align}
$$

To write the product in the form $(1),$ we collect the terms in $x^2$ and $x$ in the exponent. Comparing them with the corresponding terms in $-(x-b)^2/(2c^2)$ gives the following relations for the width and center:

$$
\begin{align}
\frac{1}{c^2} &= \frac{1}{c_1^2}+\frac{1}{c_2^2} \notag \\[6pt]
\frac{b}{c^2} &= \frac{b_1}{c_1^2}+\frac{b_2}{c_2^2} \tag{13}
\end{align}
$$

With $c$ and $b$ determined by $(13),$ the two exponents differ only by a constant, so the product is a Gaussian with center $b$ and height $f_1(b)f_2(b),$ given by:

$$f_1(x)f_2(x)=f_1(b)f_2(b)e^{-\frac{(x-b)^2}{2c^2}} \tag{14}$$

It follows from $(13)$ that $c$ is smaller than both $c_1$ and $c_2,$ so the product has a narrower bell curve than either of the original Gaussians. For two independent normal random variables with densities $f_1$ and $f_2,$ the density of their sum is given by the convolution:

$$(f_1*f_2)(x)=\int_{-\infty}^{+\infty}f_1(t)f_2(x-t) \ dt \tag{15}$$

The sum of the two variables is normally distributed with mean $b_1+b_2$ and [variance](../variance-and-covariance-of-a-random-variable/) $c_1^2+c_2^2.$ Its standard deviation $\sqrt{c_1^2+c_2^2}$ exceeds both $c_1$ and $c_2,$ so the bell curve of the convolution is wider than either of the original curves.
