---
title: Beta Distribution
source: https://algebrica.org/beta-distribution/
license: CC BY-NC 4.0
tags:
  - beta-distribution
  - beta-function
  - continuous-random-variables
  - expected-value
  - gamma-function
  - normal-approximation
  - probability
  - probability-density-function
  - statistics
  - uniform-distribution
  - variance
---
## Definition

The beta distribution is a continuous probability distribution on the [open interval](../intervals/) $(0, 1)$ with two positive parameters, $\alpha$ and $\beta,$ that determine the shape of its [probability density](../continuous-random-variables/) on this interval:

$$f(x; \alpha, \beta) = \frac{x^{\alpha - 1}(1 - x)^{\beta - 1}}{B(\alpha, \beta)} \tag{1}$$

The denominator $B(\alpha, \beta)$ in the density formula $(1)$ can be expressed in terms of the [gamma function](../gamma-distribution/) using the identity:

$$B(\alpha, \beta) = \dfrac{\Gamma(\alpha)\Gamma(\beta)}{\Gamma(\alpha + \beta)}$$

For $\alpha \gt 0$ and $\beta \gt 0,$ the beta function is defined by the following integral:

$$B(\alpha, \beta) = \int_0^1 t^{\alpha - 1}(1 - t)^{\beta - 1} \ dt \tag{2}$$

By $(2),$ the denominator in $(1)$ is the integral of the numerator over $(0, 1),$ so:

$$\int_0^1 f(x; \alpha, \beta) \ dx = 1 \tag{3}$$

Integrating the density in $(1)$ from $0$ to $x,$ where $0 \le x \le 1,$ gives the [cumulative distribution function](../continuous-random-variables/):

$$
\begin{align}
F(x; \alpha, \beta) &= P(X \le x) \notag \\[6pt]
&= \frac{1}{B(\alpha, \beta)} \int_0^x t^{\alpha - 1}(1 - t)^{\beta - 1} \ dt \tag{4}
\end{align}
$$

The ratio in $(4)$ is the regularized incomplete beta function, denoted by:

$$I_x(\alpha, \beta) \tag{5}$$

Since the density is zero outside $(0, 1),$ the cumulative distribution function equals $0$ for $x \le 0$ and $1$ for $x \ge 1.$ To examine the shape of the density in $(1),$ we fix $\alpha$ and $\beta$ and write:

$$f(x) = f(x; \alpha, \beta)$$

Since $B(\alpha, \beta)$ is constant with respect to $x,$ we can multiply both sides of $(1)$ by $B(\alpha, \beta)$ and [differentiate the product](../differentiation-rules/) on the right to obtain:

$$
\begin{align}
B(\alpha, \beta) f'(x)
&= (\alpha - 1)x^{\alpha - 2}(1 - x)^{\beta - 1} \notag \\[6pt]
&\quad - (\beta - 1)x^{\alpha - 1}(1 - x)^{\beta - 2} \notag \\[6pt]
&= x^{\alpha - 2}(1 - x)^{\beta - 2}
\big[(\alpha - 1)(1 - x) - (\beta - 1)x\big] \tag{6}
\end{align}
$$

It follows from $(6)$ that $f'(x)$ has the same sign as the expression in square brackets. When the parameters are both greater than $1$ or both less than $1,$ this expression changes sign at its only zero:

$$x_0 = \frac{\alpha - 1}{\alpha + \beta - 2} \tag{7}$$

+ If $\alpha \gt 1$ and $\beta \gt 1,$ the density reaches its [maximum](../maximum-minimum-and-inflection-points/) at the point $x_0$ given by $(7),$ which is therefore its unique mode.
+ If $0 \lt \alpha \lt 1$ and $0 \lt \beta \lt 1,$ the density has a minimum at $x_0$ and its graph is U-shaped.
+ If one parameter is greater than or equal to $1$ and the other is less than or equal to $1,$ with $(\alpha, \beta) \neq (1, 1),$ the density is [monotonic](../increasing-and-decreasing-functions/).
+ If $\alpha = \beta = 1,$ the density is constant.

Since $B(\alpha, \beta) = B(\beta, \alpha),$ interchanging the parameters in $(1)$ is equivalent to replacing $x$ with $1-x,$ as the following identity shows:

$$f(x; \beta, \alpha) = f(1-x; \alpha, \beta) \tag{8}$$

The two graphs are therefore [reflections](../transformations-of-functions/) of each other across the line $x = 1/2,$ which is an axis of symmetry of the density when $\alpha = \beta.$ In probabilistic terms, $(8)$ implies that if $X \sim \mathrm{Beta}(\alpha, \beta),$ then $1-X \sim \mathrm{Beta}(\beta, \alpha).$ The figure below shows the case $0 \lt \alpha = \beta \lt 1,$ in which the density reaches its global minimum at the midpoint $x_0 = 1/2,$ as follows from $(7).$ By $(8),$ the two arms of the U are symmetric, and the density tends to $+\infty$ both as $x \to 0^+$ and as $x \to 1^-.$

![IMG. 1](svg/beta-distribution-1.svg)

For $\alpha = \beta \gt 1,$ the derivative in $(6)$ changes from positive to negative at the same midpoint $x_0 = 1/2,$ which in this case is the unique mode.

![IMG. 2](svg/beta-distribution-2.svg)

When $\alpha$ and $\beta$ are both large, the beta distribution can be approximated by a [normal distribution](../normal-distribution/) with the same mean and variance:

$$
\begin{align}
\mu &= \frac{\alpha}{\alpha + \beta} \notag \\[6pt]
\sigma^2 &= \frac{\alpha\beta}{(\alpha + \beta)^2(\alpha + \beta + 1)} \tag{9}
\end{align}
$$

For the symmetric case shown in the figure, setting $\alpha = \beta = k$ in $(9)$ gives:

$$\mathrm{Beta}(k,k) \approx \mathcal{N}\!\left(\frac{1}{2}, \frac{1}{4(2k + 1)}\right) \tag{10}$$

The mean equals the mode $x_0 = 1/2,$ while the variance decreases like $1/(8k).$ As $k$ increases, the distribution therefore becomes more concentrated around the midpoint.

## Mean of the beta distribution

The [mean](../mean-or-expected-value-of-a-random-variable/) of a beta-distributed random variable depends on the parameters $\alpha$ and $\beta$ and is given by the following integral:

$$\mu = E(X) = \int_{0}^{1} x f(x; \alpha, \beta) \ dx = \frac{\alpha}{\alpha + \beta} \tag{11}$$

To prove $(11),$ we first substitute the expression for the probability density into the integral:

$$E(X) = \int_{0}^{1} x \frac{x^{\alpha - 1} (1 - x)^{\beta - 1}}{B(\alpha, \beta)} \ dx$$

Taking the constant outside the integral and adding the exponents of $x$ gives:

$$E(X) = \frac{1}{B(\alpha, \beta)} \int_{0}^{1} x^{\alpha} (1 - x)^{\beta - 1} \ dx$$

The integral on the right is the beta function $B(\alpha + 1, \beta),$ so the mean can be written as:

$$E(X) = \frac{B(\alpha + 1, \beta)}{B(\alpha, \beta)} \tag{12}$$

To evaluate the ratio in $(12),$ we express the beta function in terms of the gamma function:

$$B(\alpha, \beta) = \frac{\Gamma(\alpha)\Gamma(\beta)}{\Gamma(\alpha + \beta)}$$

When we substitute these expressions for the two beta function values in $(12),$ the common factor $\Gamma(\beta)$ cancels. Applying the identity $\Gamma(c+1)=c\Gamma(c)$ to the two remaining ratios, with $c=\alpha$ and $c=\alpha+\beta,$ respectively, gives the value in $(11):$

$$
\begin{align}
E(X) &= \frac{\Gamma(\alpha+1)\Gamma(\beta)}{\Gamma(\alpha+\beta+1)}
         \cdot \frac{\Gamma(\alpha+\beta)}{\Gamma(\alpha)\Gamma(\beta)} \notag \\[6pt]
&= \frac{\Gamma(\alpha+1)}{\Gamma(\alpha)}
   \cdot \frac{\Gamma(\alpha+\beta)}{\Gamma(\alpha+\beta+1)} \notag \\[6pt]
&= \frac{\alpha\Gamma(\alpha)}{\Gamma(\alpha)}
   \cdot \frac{\Gamma(\alpha+\beta)}{(\alpha+\beta)\Gamma(\alpha+\beta)} \notag \\[6pt]
&= \frac{\alpha}{\alpha+\beta}
\end{align}
$$

## Variance of the beta distribution

We now derive the [variance](../variance-and-covariance-of-a-random-variable/) of the beta distribution. Recall the following expression for the variance of a continuous distribution:

$$\sigma^2 = \mathrm{Var}(X) = E(X^2) - [E(X)]^2 \tag{13}$$

We first calculate $E(X^2)$ by integrating $x^2$ times the density in $(1):$

$$
\begin{align}
E(X^2) &= \int_{0}^{1} x^2 f(x; \alpha, \beta) \ dx \\[6pt]
&= \frac{1}{B(\alpha, \beta)} \int_{0}^{1} x^{\alpha + 1} (1 - x)^{\beta - 1} \ dx \\[18pt]
&= \frac{B(\alpha + 2, \beta)}{B(\alpha, \beta)} \tag{14}
\end{align}
$$

As in the calculation of the mean, we express the ratio in $(14)$ in terms of the gamma function. Applying the recurrence twice gives $\Gamma(c+2)=(c+1)\Gamma(c+1)=(c+1)c\Gamma(c).$ After canceling the common factor $\Gamma(\beta),$ we use this identity with $c=\alpha$ and $c=\alpha+\beta:$

$$
\begin{align}
E(X^2) &= \frac{\Gamma(\alpha+2)\Gamma(\beta)}{\Gamma(\alpha+\beta+2)}
          \cdot \frac{\Gamma(\alpha+\beta)}{\Gamma(\alpha)\Gamma(\beta)} \notag \\[18pt]
&= \frac{\Gamma(\alpha+2)}{\Gamma(\alpha)}
   \cdot \frac{\Gamma(\alpha+\beta)}{\Gamma(\alpha+\beta+2)} \notag \\[12pt]
&= \frac{(\alpha+1)\alpha\Gamma(\alpha)}{\Gamma(\alpha)}
   \cdot \frac{\Gamma(\alpha+\beta)}{(\alpha+\beta+1)(\alpha+\beta)\Gamma(\alpha+\beta)} \notag \\[12pt]
&= \frac{\alpha(\alpha+1)}{(\alpha+\beta)(\alpha+\beta+1)} \tag{15}
\end{align}
$$

Next, we calculate $[E(X)]^2$ by squaring the mean obtained in $(11):$

$$[E(X)]^2 = \left(\frac{\alpha}{\alpha+\beta}\right)^2 = \frac{\alpha^2}{(\alpha+\beta)^2} \tag{16}$$

Substituting $(15)$ and $(16)$ into $(13)$ and bringing the two fractions to a common denominator gives:

$$
\begin{align}
\sigma^2 &= \frac{\alpha(\alpha+1)}{(\alpha+\beta)(\alpha+\beta+1)}
             - \frac{\alpha^2}{(\alpha+\beta)^2} \notag \\[12pt]
&= \frac{\alpha\big[(\alpha+1)(\alpha+\beta)-\alpha(\alpha+\beta+1)\big]}
        {(\alpha+\beta)^2(\alpha+\beta+1)} \notag \\[6pt]
&= \frac{\alpha\beta}{(\alpha+\beta)^2(\alpha+\beta+1)} \tag{17}
\end{align}
$$

## Special cases and related distributions

The following special cases show how, as $\alpha$ and $\beta$ vary, probability can be spread uniformly over $(0,1)$ or concentrated near one or both endpoints. Consider the case $\alpha=\beta=1$ in $(1),$ where both exponents are zero and $B(1,1)=1.$ This gives the [uniform distribution](../uniform-distribution/) on $(0,1),$ for which $(11)$ and $(17)$ give:

$$f(x;1,1)=1 \qquad \mu=\frac{1}{2} \qquad \sigma^2=\frac{1}{12} \tag{18}$$

The uniform density on $(a,b),$ equal to $1/(b-a)$ on the interval and zero elsewhere, thus reduces to $(18)$ when $a=0$ and $b=1.$ If both parameters decrease to $1/2,$ the mean stays at $1/2$ and the variance increases to $1/8.$ Since $B(1/2,1/2)=\pi,$ equation $(1)$ gives the density of the arcsine distribution:

$$f\left(x;\tfrac{1}{2},\tfrac{1}{2}\right)=\frac{1}{\pi\sqrt{x(1-x)}} \tag{19}$$

The denominator in $(19)$ reaches its maximum at the midpoint and tends to zero at both endpoints. The density therefore has a minimum at $x=1/2$ and increases without bound toward both endpoints, as in the first figure. The parameters $\alpha=2$ and $\beta=1$ give an example of a monotonic density, since $B(2,1)=1/2$ and the density increases linearly. If we interchange the parameters, $(8)$ gives the decreasing triangular density on the same interval:

$$
\begin{align}
f(x;2,1) &= 2x \notag \\[6pt]
f(x;1,2) &= f(1-x;2,1)=2(1-x) \tag{20}
\end{align}
$$

If $U$ and $V$ are independent [gamma random variables](../gamma-distribution/) with respective shape parameters $\alpha$ and $\beta$ and the same scale parameter, then the ratio of $U$ to the sum $U+V$ has a beta distribution:

$$\frac{U}{U+V}\sim\mathrm{Beta}(\alpha,\beta) \tag{21}$$
