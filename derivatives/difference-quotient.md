---
title: Difference Quotient
source: https://algebrica.org/difference-quotient/
license: CC BY-NC 4.0
tags:
  - average-rate-of-change
  - derivatives
  - difference-quotient
  - monotonicity
  - numerical-differentiation
  - secant-line
---
## Definition

Let $y=f(x)$ be a [function](../functions/) defined on an [interval](../intervals/) $[a,b],$ and let $c$ and $c+h$ be two [real numbers](../real-numbers/) in that interval, with $h \neq 0.$ The difference quotient of $f$ at $c$ for an increment $h$ is the ratio of the change in the function to the change in the independent variable, written as follows:

$$\frac{\Delta y}{\Delta x} = \frac{f(c+h)-f(c)}{h} \tag{1}$$

Writing the same two coordinates as $x_0=c$ and $x_1=c+h,$ or as $x=c$ and $x+\Delta x=c+h,$ gives the following equivalent forms of $(1)$:

$$
\begin{align}
\frac{\Delta y}{\Delta x} &= \frac{f(x_1)-f(x_0)}{x_1-x_0} \\[6pt]
&= \frac{f(x+\Delta x)-f(x)}{\Delta x}
\end{align}
$$

To interpret $(1)$ geometrically, consider two points on the graph of the function:

$$
\begin{align}
&A(c, f(c)) \\[6pt]
&B(c+h, f(c+h)) \tag{2}
\end{align}
$$

The coordinates of $A$ and $B$ in $(2)$ show that the difference quotient $(1)$ is the slope of the secant line $AB.$ Using the coordinates of $A,$ we can therefore write its equation:

$$
\begin{align}
y-f(c) &= \frac{f(c+h)-f(c)}{h}(x-c) \tag{3}
\end{align}
$$

![IMG. 1](svg/difference-quotient-1.svg)

For $c \in (a,b),$ hold $A$ fixed and let $h$ approach zero to see how the slope of the secant line $(3)$ changes. If the slope has a finite [limit](../limits/), that limit is the [derivative](../derivatives/) of $f$ at $c$:

$$
\begin{align}
f'(c) &= \lim_{h \to 0} \frac{f(c+h)-f(c)}{h} \tag{4}
\end{align}
$$

The derivative thus gives the instantaneous rate of change of the function at any such point $c$ and the slope of the tangent line to the graph at $A.$ In physics, the difference quotient $(1)$ can be used to describe the motion of a body along a straight line. If $s(t)$ denotes the position of the body at time $t,$ its [average velocity](../velocity/) between $t$ and $t+h$ is the displacement in the numerator divided by the elapsed time in the denominator:

$$
\begin{align}
v_{\mathrm{avg}} &= \frac{s(t+h)-s(t)}{h} \tag{5}
\end{align}
$$

If $s$ is differentiable at $t,$ it follows from $(4)$ that as $h \to 0,$ the average velocity in $(5)$ approaches the instantaneous velocity $v(t)=s'(t).$ Consider, for example, the position function $s(t)=5t^2,$ with $s$ measured in meters and $t$ in seconds. Since $s(2)=20,$ applying $(5)$ to the interval $[2,2+h]$ gives:

$$
\begin{align}
v_{\mathrm{avg}} &= \frac{5(2+h)^2-20}{h} \\[6pt]
&= \frac{20h+5h^2}{h} \\[6pt]
&= 20+5h \tag{6}
\end{align}
$$

As $h$ approaches zero, $20+5h$ approaches $20,$ so the instantaneous velocity is $v(2)=20\ \mathrm{m/s}.$

## Difference quotient and monotonicity

The difference quotient is related to the [monotonicity](../increasing-and-decreasing-functions/) of a function because its sign indicates whether the function value increases, decreases, or stays the same as the input increases. Consider two points $x_0$ and $x_1$ in an interval $I$ with $x_0 \lt x_1.$ Since the increment $x_1-x_0$ is positive, the difference quotient has the same sign as the change $f(x_1)-f(x_0),$ so $f$ is nondecreasing on $I$ if and only if the following inequality holds for every $x_0,x_1 \in I$ with $x_0 \lt x_1$:

$$
\begin{align}
\frac{f(x_1)-f(x_0)}{x_1-x_0} &\geq 0 \tag{7}
\end{align}
$$

Reversing the inequality in $(7)$ gives the corresponding criterion for nonincreasing functions. As an example, consider the function:

$$f(x)=x^3 \tag{8}$$

The graph of $(8)$ suggests that the function is strictly increasing on all of $\mathbb{R}:$

![Graph of the cubic function](svg/difference-quotient-2.svg)

To verify this using $(7),$ take $x_0 \lt x_1,$ factor the difference of cubes in the numerator, and [complete the square](../completing-the-square/):

$$
\begin{align}
\frac{x_1^3-x_0^3}{x_1-x_0}
&= x_0^2+x_0x_1+x_1^2 \\[6pt]
&= \left(x_0+\frac{x_1}{2}\right)^2+\frac{3}{4}x_1^2 \tag{9}
\end{align}
$$

The two terms in the last line of $(9)$ are nonnegative and vanish simultaneously only when $x_0=x_1=0.$ For $x_0 \lt x_1,$ the quotient is therefore positive, and $f$ is strictly increasing on $\mathbb{R}.$ By the [mean value theorem](../lagrange-theorem/), if $f$ is continuous on $[x_0,x_1]$ and differentiable on its interior, there is at least one point $\xi \in (x_0,x_1)$ at which the derivative $f'(\xi)$ equals the difference quotient in $(7).$

## Examples

The next two examples illustrate how to calculate a difference quotient. Consider a simple [polynomial](../polynomials/) function:

$$f(x)=3x^2-x$$

For this example, take $c=1$ as the starting point and compare $f(1)=3\cdot 1^2-1=2$ with the value of the function at $1+h.$ Applying $(1)$ and expanding the square gives a common factor of $h$ in the numerator, which we can cancel because $h \neq 0,$ giving the following difference quotient:

$$
\begin{align}
\frac{f(1+h)-f(1)}{h}
&= \frac{3(1+h)^2-(1+h)-2}{h} \\[6pt]
&= \frac{h(3h+5)}{h} \\[6pt]
&= 3h+5 \tag{10}
\end{align}
$$

For another example, consider the function:

$$g(x)=\sqrt{x}$$

Taking $c=4$ gives $g(4)=2,$ and the admissible increments satisfy $h \geq -4$ and $h \neq 0.$ To obtain a factor of $h$ in the numerator, multiply both numerator and denominator by the conjugate of the numerator, $\sqrt{4+h}+2,$ which gives the difference quotient:

$$
\begin{align}
\frac{g(4+h)-g(4)}{h}
&= \frac{\sqrt{4+h}-2}{h} \\[6pt]
&= \frac{(4+h)-4}{h(\sqrt{4+h}+2)} \\[6pt]
&= \frac{1}{\sqrt{4+h}+2} \tag{11}
\end{align}
$$

Taking the limit as $h \to 0$ in $(10)$ and $(11)$ gives the derivatives $f'(1)=5$ and $g'(4)=1/4,$ respectively, by definition $(4).$

- - -

In the preceding examples, we held one point on the secant line fixed. If we instead choose two points on the graph whose coordinates $x-h$ and $x+h$ are symmetric about $x,$ the slope of the secant line is called the symmetric difference quotient. For every $h \neq 0$ such that both coordinates lie in the domain of $f,$ we have:

$$
\begin{align}
\frac{f(x+h)-f(x-h)}{(x+h)-(x-h)}
&= \frac{f(x+h)-f(x-h)}{2h} \tag{12}
\end{align}
$$

When $f$ is differentiable at $x,$ the limit of $(12)$ as $h \to 0$ is $f'(x).$ The converse is false, as the [absolute value](../absolute-value/) function $f(x)=|x|$ shows: its graph has a [corner](../points-of-non-differentiability/) at the origin. For every $h \neq 0,$ the symmetric difference quotient in $(12)$ is:

$$
\begin{align}
\frac{f(h)-f(-h)}{2h}
&= \frac{|h|-|-h|}{2h}=0 \tag{13}
\end{align}
$$

At the origin, the ordinary difference quotient in $(1)$ is $|h|/h,$ which equals $-1$ for $h \lt 0$ and $1$ for $h \gt 0.$ The two one-sided limits differ, so $f'(0)$ does not exist even though the limit of $(13)$ is zero.

## Numerical approximation of the derivative

We now consider how to approximate the derivative numerically when only the values of a function at a few points are known. If a function $f$ is differentiable at an interior point $x$ of its domain, the difference quotients $(1)$ and $(12)$ both approach $f'(x)$ as $h \to 0.$ For a fixed value of $h,$ however, the two estimates can differ in value and hence in accuracy. To see this, consider the following [function](../exponential-function/):

$$f(x)=e^x \tag{14}$$

The derivative of $(14)$ at $x=0$ is $f'(0)=1.$ Taking $h=0.1,$ the difference quotients $(1)$ and $(12)$ give different values:

$$
\begin{align}
\frac{e^{0.1}-1}{0.1} &\approx 1.05171 \\[6pt]
\frac{e^{0.1}-e^{-0.1}}{0.2} &\approx 1.00167 \tag{15}
\end{align}
$$

The estimate in $(15)$ obtained from the symmetric difference quotient $(12)$ is therefore closer to the exact derivative, $1,$ than the estimate obtained from $(1).$
