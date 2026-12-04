---
title: Logarithmic Differentiation
source: https://algebrica.org/logarithmic-differentiation/
license: CC BY-NC 4.0
tags:
  - chain-rule
  - derivatives
  - logarithmic-differentiation
  - logarithms
---
## The logarithmic derivative

Logarithmic differentiation uses the [derivative](../derivatives/) of $\ln|f(x)|$ to find the derivative of a function $f,$ so that before differentiating we can use the [properties of logarithms](../logarithms/) to turn products into sums, quotients into differences, and exponents into coefficients. In some cases this considerably simplifies the calculation. To illustrate the method, consider a differentiable function $f$ that is nonzero throughout an open interval $I.$ Applying the [chain rule](../chain-rule/) to $\ln|f(x)|$ gives the formula for logarithmic differentiation:

$$
\begin{align}
\frac{d}{dx}\ln|f(x)| &= \frac{f'(x)}{f(x)} \tag{1}
\end{align}
$$

The quotient on the right-hand side of $(1)$ is called the logarithmic derivative of $f.$ The [absolute value](../absolute-value/) on the left allows the formula to apply to both negative and positive values of $f,$ since if $f(x) \lt 0,$ then $|f(x)|=-f(x)$ and differentiating $\ln(-f(x))$ gives:

$$
\frac{d}{dx}\ln(-f(x)) = \frac{-f'(x)}{-f(x)} = \frac{f'(x)}{f(x)} \tag{2}
$$

Multiplying both sides of $(1)$ by $f(x)$ gives the following expression for the derivative of the function:

$$
\begin{align}
f'(x) &= f(x)\frac{d}{dx}\ln|f(x)| \tag{3}
\end{align}
$$

For two differentiable functions $u$ and $v$ that are nonzero throughout an interval, the logarithmic derivative of their product is the following sum:

$$
\begin{align}
\frac{d}{dx}\ln|uv| &= \frac{d}{dx}\left(\ln|u|+\ln|v|\right) \\[6pt]
&= \frac{u'}{u}+\frac{v'}{v} \tag{4}
\end{align}
$$

Formula $(4)$ extends to a product of [powers](../powers/) with constant exponents. Let $u_1,\ldots,u_m$ be positive differentiable functions on the same interval and let $\alpha_1,\ldots,\alpha_m$ be real constants. The product has the form:

$$
\begin{align}
y &= \prod_{j=1}^{m}u_j(x)^{\alpha_j} \tag{5}
\end{align}
$$

Taking the logarithm turns the product in $(5)$ into a sum in which the exponents $\alpha_j$ are constant coefficients. Differentiating term by term and multiplying by $y$ gives:

$$
\begin{align}
\ln y &= \sum_{j=1}^{m}\alpha_j\ln u_j(x) \\[6pt]
\frac{y'}{y} &= \sum_{j=1}^{m}\alpha_j\frac{u_j'(x)}{u_j(x)} \\[6pt]
y' &= y\sum_{j=1}^{m}\alpha_j\frac{u_j'(x)}{u_j(x)} \tag{6}
\end{align}
$$

Formula $(6)$ therefore lets us differentiate the product in $(5)$ without applying the [product rule](../differentiation-rules/) repeatedly, since we need only find the logarithmic derivative of each base to complete the calculation.

In $(6)$ the exponents are constant. Now consider $y=f(x)^{g(x)},$ where $f$ and $g$ are differentiable on an interval throughout which $f(x)\gt 0.$ Taking logarithms gives $\ln y=g(x)\ln f(x).$ Since $g(x)$ also depends on $x,$ we use the product rule to differentiate the right-hand side. It then follows from $(1)$ that:

$$
\begin{align}
\frac{y'}{y} &= g'(x)\ln f(x)+g(x)\frac{f'(x)}{f(x)} \\[6pt]
y' &= f(x)^{g(x)}\left[g'(x)\ln f(x)+g(x)\frac{f'(x)}{f(x)}\right] \tag{7}
\end{align}
$$

## Examples

Consider the following [polynomial](../polynomials/):

$$
y = (x-1)^3(x+2)^2 \tag{8}
$$

First we need to determine where the function is nonzero, which we can read off from its factors: $x\neq 1$ and $x\neq -2.$ At these points we can take the logarithm of its absolute value and use the rules for the logarithm of a product and of a power to obtain:

$$
\ln|y| = 3\ln|x-1|+2\ln|x+2| \tag{9}
$$

To find $y'$ using $(3),$ we differentiate the right-hand side of $(9)$ and multiply the result by the polynomial in $(8).$ This gives:

$$
\begin{align}
y' &= (x-1)^3(x+2)^2\left(\frac{3}{x-1}+\frac{2}{x+2}\right) \\[6pt]
&= (x-1)^2(x+2)\left[3(x+2)+2(x-1)\right] \\[6pt]
&= (x-1)^2(x+2)(5x+4) \tag{10}
\end{align}
$$

In this example, logarithmic differentiation provides an alternative to the product rule by reducing the calculation to differentiating the sum in $(9).$

- - -

For the product in $(8),$ taking logarithms turned the factors into terms of a sum. Consider how the calculation changes when the original function is a quotient:

$$
\begin{align}
y &= \frac{\sqrt{x+1}}{x^2+1} \tag{11}
\end{align}
$$

On the interval $(-1,+\infty)$ the function $y$ is positive, so we can apply $(1).$ Taking the logarithm turns the quotient in $(11)$ into a difference and the exponent of the radical into a coefficient, giving:

$$
\begin{align}
\ln y &= \frac{1}{2}\ln(x+1)-\ln(x^2+1) \tag{12}
\end{align}
$$

Differentiating $(12)$ and substituting the expression in $(11)$ for $y$ gives:

$$
\begin{align}
\frac{y'}{y} &= \frac{1}{2(x+1)}-\frac{2x}{x^2+1} \\[6pt]
y' &= \frac{\sqrt{x+1}}{x^2+1}
\left(\frac{1}{2(x+1)}-\frac{2x}{x^2+1}\right) \tag{13}
\end{align}
$$

- - -

Suppose we want to use $(1)$ to find the derivative of a function in which the exponent also depends on $x,$ with $x\gt 0$:

$$
y = x^x \tag{14}
$$

Since $x^x$ is positive for $x\gt 0,$ we can take the logarithm of both sides of $(14)$ and write $\ln y=x\ln x.$ Differentiating both sides using $(1)$ gives:

$$
\begin{align}
\frac{y'}{y} &= \ln x + x\frac{1}{x} = \ln x+1 \\[6pt]
y' &= x^x(\ln x+1) \tag{15}
\end{align}
$$
