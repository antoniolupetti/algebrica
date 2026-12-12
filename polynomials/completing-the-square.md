---
title: Completing the Square
source: https://algebrica.org/completing-the-square/
license: CC BY-NC 4.0
tags:
  - completing-the-square
  - discriminant
  - quadratic-equation
  - quadratic-formula
  - vertex-form
---

## Definition of the method

Completing the square is a technique for rewriting a [quadratic polynomial](../polynomials/) in a form in which the variable appears only in the square of a [binomial](../binomials/). To see what this means, consider a quadratic polynomial in standard form, with $a \neq 0:$

$$ \tag{1}
p(x) = ax^2 + bx + c
$$

Our aim is to find two real constants $h$ and $k,$ determined by the coefficients in $(1),$ such that $p(x)$ can be written in the following form:

$$
p(x) = a(x + h)^2 + k \tag{2}
$$

To find these two constants from the coefficients in $(1),$ we begin by rewriting the expression as follows:

$$ \tag{3}
p(x) = a\left(x^2 + \frac{b}{a}x\right) + c
$$

We first seek the value of $h$ for which the expansion of $(x+h)^2$ has the same quadratic and linear terms as the expression in parentheses in $(3).$ Expanding the square gives:

$$ \tag{4}
(x+h)^2 = x^2 + 2hx + h^2
$$

We want the addition of $h^2$ to the expression in parentheses in $(3)$ to give the square in $(4):$

$$
x^2 + \frac{b}{a}x + h^2 = (x+h)^2
$$

To find $h,$ we substitute the expansion from $(4)$ on the right and subtract $x^2+h^2$ from both sides:

$$
\begin{align}
x^2 + \frac{b}{a}x + h^2 &= x^2 + 2hx + h^2 \\[6pt]
\frac{b}{a}x &= 2hx
\end{align}
$$

The two sides must be equal for every $x,$ so the coefficient of $x$ must be the same on both sides, giving:

$$ \tag{5}
\begin{align}
2h &= \frac{b}{a} \\[6pt]
h &= \frac{b}{2a}
\end{align}
$$

To complete the square, we add and subtract $h^2$ to obtain:

$$ \tag{6}
\begin{align}
p(x) &= a\left(x^2 + \frac{b}{a}x + h^2 - h^2\right) + c \\[6pt]
     &= a\left[x^2 + \frac{b}{a}x + \left(\frac{b}{2a}\right)^2 - \left(\frac{b}{2a}\right)^2\right] + c
\end{align}
$$

The first three terms inside the brackets in $(6)$ form the [square of a binomial](../notable-products/):

$$
x^2+\frac{b}{a}x+\left(\frac{b}{2a}\right)^2
= \left(x+\frac{b}{2a}\right)^2 \tag{7}
$$

Substituting $(7)$ into $(6)$ gives:

$$
\begin{align}
p(x) &= a\left[\left(x+\frac{b}{2a}\right)^2-\frac{b^2}{4a^2}\right]+c \\[6pt]
     &= a\left(x+\frac{b}{2a}\right)^2+c-\frac{b^2}{4a}
\end{align}
$$

Comparing the last expression with $a(x+h)^2+k$ in $(2)$ gives the values of the two constants:

$$\tag{8}
\begin{align}
h &= \frac{b}{2a} \\[6pt]
k &= c-\frac{b^2}{4a}
\end{align}
$$

With the values of $h$ and $k$ from $(8),$ we have rewritten the polynomial in $(1)$ in the form $(2)$ and thus completed the square. To illustrate the geometric interpretation of the method, consider the following polynomial, written in the form $(1):$

$$ \tag{9}
x^2 + 6x + 9
$$

Each term in $(9)$ is the area of a region within a single square. In the figure, $x^2$ is the area of the square of side $x,$ $6x$ is the combined area of the two rectangles (one at the bottom and one on the right), each measuring $x \times 3,$ and $9$ is the area of the remaining square at the bottom, which has side length $3.$

![IMG. 1](svg/completing-the-square-1.svg)


Together these regions form a larger square of side $x + 3,$ which explains the following identity, with the area of the square written on the right as its side length times itself:

$$ \tag{10}
x^2 + 6x + 9 = (x + 3)^2
$$

In the figure, $x$ represents a positive length. Expanding the square shows that $(10)$ holds for every [real](../real-numbers/) value of $x.$ We can therefore use it to solve the equation $x^2+6x+9=0:$

$$
\begin{align}
(x+3)^2 &= 0 \\[6pt]
x+3 &= 0 \\[6pt]
x &= -3 \tag{11}
\end{align}
$$
- - -

To find the vertex of the [parabola](../parabola/) defined by the quadratic polynomial in $(1),$ observe from $(2)$ that $p$ reaches its minimum or maximum (depending on whether the graph opens upward or downward, as determined by the sign of $a$) when the square $(x+h)^2$ is zero. This happens when $x=-h,$ and substituting this value into $(2)$ gives $p(-h)=k.$ The vertex therefore has coordinates $(-h,k).$ We can also use $(2)$ to find where the parabola meets the $x$-axis and hence determine the [roots of the polynomial](../roots-of-a-polynomial/) by setting $p(x)=0$ to obtain:

$$
\begin{align}
a(x+h)^2+k &= 0 \\[6pt]
(x+h)^2 &= -\frac{k}{a} \tag{12}
\end{align}
$$

Equation $(12)$ has real solutions only if $-k/a\ge 0,$ in which case the $x$-coordinates of the points of intersection are given by:

$$x=-h\pm\sqrt{-k/a} \tag{13}$$

We have thus expressed the vertex and any real roots in terms of $h$ and $k.$

## Derivation of the quadratic formula

To derive the [quadratic formula](../quadratic-formula/), we set $p(x)=0$ in $(1),$ divide both sides by $a,$ and move the constant term to the right-hand side:

$$ \tag{14}
x^2 + \frac{b}{a}x = -\frac{c}{a}
$$

Adding $\left(\dfrac{b}{2a}\right)^{2}$ to both sides completes the square on the left:

$$\tag{15}
x^2 + \frac{b}{a}x + \left(\frac{b}{2a}\right)^{2} = \left(\frac{b}{2a}\right)^{2} - \frac{c}{a}
$$

In $(15)$ we write the left-hand side as a square and bring the terms on the right to the common denominator $4a^2.$ Multiplying both sides by $4a^2$ then gives:

$$ \tag{16}
\begin{align}
\left(x+\frac{b}{2a}\right)^2 &= \frac{b^2-4ac}{4a^2} \\[6pt]
(2ax+b)^2 &= b^2-4ac
\end{align}
$$

Solving $(16)$ for $x$ gives the roots:

$$
\begin{align}
2ax+b &= \pm\sqrt{b^2-4ac} \\[6pt]
x &= \frac{-b\pm\sqrt{b^2-4ac}}{2a}
\end{align}
$$

To see the method in practice, consider the following [quadratic equation](../quadratic-equations/):

$$ \tag{17}
3x^2 - 4x - 1 = 0
$$

To complete the square in $(17),$ we move the constant term to the right and divide by $3$ so that the coefficient of $x^2$ is $1:$

$$
\begin{align}
3x^2-4x &= 1 \\[6pt]
x^2-\frac{4}{3}x &= \frac{1}{3}
\end{align}
$$

The coefficient of $x$ is now $-4/3,$ and half of it is $-2/3.$ To obtain the square of $x-2/3,$ we therefore add $(-2/3)^2$ to both sides, giving:

$$
\begin{align}
x^2-\frac{4}{3}x+\frac{4}{9} &= \frac{1}{3}+\frac{4}{9} \\[6pt]
\left(x-\frac{2}{3}\right)^2 &= \frac{7}{9} \tag{18}
\end{align}
$$

Since the right-hand side of $(18)$ is positive, taking the square root and accounting for both signs gives the two real solutions of $(17):$

$$
\begin{align}
x-\frac{2}{3} &= \pm\frac{\sqrt{7}}{3} \\[6pt]
x_{1,2} &= \frac{2\pm\sqrt{7}}{3}
\end{align}
$$