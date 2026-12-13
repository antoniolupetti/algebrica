---
title: Polynomials
source: https://algebrica.org/polynomials/
license: CC BY-NC 4.0
tags:
  - degree-of-a-polynomial
  - end-behavior
  - polynomial
  - polynomial-equation
  - polynomial-function
---

## Definition

A polynomial in one variable with real coefficients is a finite sum of [monomials](../monomials/) and can be written in the following form:

$$P(x) = a_{n}x^{n}+a_{n-1}x^{n-1}+\dotsb +a_{1}x+a_{0} \tag{1}$$

In $(1)$ the exponent $n$ is a nonnegative [integer](../integers/) and $a_0,a_1,\ldots,a_n\in\mathbb{R}$ are the coefficients of the polynomial. The coefficient $a_0$ is called the constant term. If $a_k\neq 0,$ the monomial $a_kx^k$ has degree $k.$ The exponents give the positions of the coefficients in the [sequence](../sequences/) $(a_0,a_1,\ldots,a_n,0,0,\ldots)$ that uniquely determines the polynomial, so two polynomials are equal if and only if their coefficients agree for every [power](../powers/) of $x.$ More generally, the coefficients of a polynomial may belong to any [field](../fields/) $\mathbb{F},$ and we write $\mathbb{F}[x]$ for the [set](../sets/) of all polynomials in $x$ with coefficients in $\mathbb{F}$ (we will consider only polynomials in $\mathbb{R}[x]$).

The degree of a nonzero polynomial is the largest integer $k$ for which $a_k\neq 0$ and is denoted by $\deg P$ or $\deg P(x).$ For example, the following polynomial has degree $3$ because the highest exponent with a nonzero coefficient is $3:$

$$P(x) = 2x^3 - 5x^2 + 3x - 7$$

In $(1),$ if $P$ is nonzero, we choose $n$ so that $a_n\neq 0.$ In this case, $n$ is the degree of the polynomial and $a_n$ is its leading coefficient. A constant polynomial $P(x)=c$ with $c\neq 0$ has degree zero. For the zero polynomial, we set $\deg 0=-\infty$ by convention. In general, the degree constrains the shape of the [graph of a polynomial](../polynomial-function/). For example, the graph of a first-degree polynomial is a [straight line](../lines/) of the form:

$$y = mx + q \tag{2}$$

In $(2),$ $m$ is the slope and $q$ is the vertical intercept. For example, the equation $y=2x+1$ has the following graph:

![IMG. 1](svg/polynomials-1.svg)

The graph of a second-degree polynomial, on the other hand, is a [parabola](../parabola/) of the form:

$$y = ax^2 + bx + c \tag{3}$$

The sign of $a$ determines whether the parabola opens upward or downward, the coefficients $a,$ $b$ and $c$ determine its vertex, and $c$ is the vertical intercept. For example, the following graph shows the parabola $y=x^2+4x-4,$ which opens upward because the coefficient of $x^2$ is positive.

![IMG. 2](svg/polynomials-2.svg)

The graph of a third-degree, or cubic, polynomial is a cubic curve of the form:

$$y = ax^3 + bx^2 + cx + d  \tag{4}$$

As we will see later, the sign of $a$ determines the end behavior of the curve and $d$ is the vertical intercept. For example, the graph of $y=x^3-3x$ passes through the [origin](../the-cartesian-coordinate-plane/) and has a [local maximum](../maximum-minimum-and-inflection-points/) at $A(-1,2)$ and a local minimum at $B(1,-2):$

![IMG. 3](svg/polynomials-4.svg)

In addition to classifying polynomials by degree, we can classify them by the number of nonzero terms that remain after we combine like terms. A polynomial with one, two or three terms is called a [monomial](../monomials/), a [binomial](../binomials/) or a [trinomial](../trinomials/), respectively. Consider the following polynomials, for example:

$$
\begin{align}
&x^3 \tag{5} \\[6pt]
&x^3-3x \tag{6} \\[6pt]
&x^3-3x+2 \tag{7}
\end{align}
$$

The polynomial in $(5)$ is a monomial, the one in $(6)$ is a binomial and the last one, in $(7),$ is a trinomial, all of degree three because the leading term in each is $x^3.$

## Operations on polynomials

We now examine some properties of polynomials that are useful when working with polynomial expressions. We begin with the following polynomials:

$$
\begin{align}
P(x) &= \sum_{k=0}^{n} a_k x^k \\[6pt]
Q(x) &= \sum_{k=0}^{m} b_k x^k
\end{align}
$$

To find the [sum or difference of two polynomials](../adding-and-subtracting-polynomials/), we add or subtract the coefficients of like powers of $x$:

$$(P \pm Q)(x) = \sum_{k=0}^{\max(n,m)} (a_k \pm b_k) x^k \tag{8}$$

It follows from $(8)$ that the degree of the sum or difference is at most the larger of the degrees of the two polynomials:

$$\deg(P\pm Q)\leq\max(\deg P,\deg Q)$$

The degree drops only if the two polynomials have the same degree and their leading terms cancel.

Consider, for example, two cubic polynomials with real coefficients:

$$
\begin{align}
P(x) &= 2x^3 - 3x + 1 \\[6pt]
Q(x) &= x^3 + 4x^2 + 5x - 6
\end{align}
$$

Since $P(x)$ has no quadratic term ($a_2 = 0$), applying $(8)$ gives:

$$
\begin{align}
(P + Q)(x) &= (2 + 1)x^3 + (0 + 4)x^2 + (-3 + 5)x + (1 - 6) \\[6pt]
&= 3x^3 + 4x^2 + 2x - 5
\end{align}
$$

We now consider how to find the [product of two polynomials](../multiplying-polynomials/) of the form $(1).$ We multiply each term of $P$ by each term of $Q,$ and since the exponents add, the coefficient of $x^k$ is the sum of the products $a_j b_{k-j}.$ Taking the coefficients of all powers above the degree of each polynomial to be zero, we obtain:

$$(P \cdot Q)(x) = \sum_{k=0}^{n+m} \left( \sum_{j=0}^{k} a_j b_{k-j} \right) x^k \tag{9}$$

When both factors are nonzero polynomials, the degree of their product satisfies the following identity:

$$\deg(P \cdot Q) = \deg P + \deg Q \tag{10}$$

Consider, for example, the following first-degree and second-degree polynomials:

$$
\begin{align}
P(x) &= x + 2 \\[6pt]
Q(x) &= x^2 + 3x + 1
\end{align}
$$

Applying the [distributive property](../properties-of-real-numbers/) and combining like terms, we obtain:

$$
\begin{align}
(P \cdot Q)(x) &= x(x^2 + 3x + 1) + 2(x^2 + 3x + 1) \\[6pt]
&= x^3 + 3x^2 + x + 2x^2 + 6x + 2 \\[6pt]
&= x^3 + 5x^2 + 7x + 2
\end{align}
$$

We now consider the division of a polynomial $P$ by a nonzero polynomial $D.$ In general, we can write $P$ as the sum of a multiple of $D$ and a remainder, with a unique pair of polynomials $Q$ and $R,$ the quotient and remainder respectively, satisfying:

$$P(x) = D(x)Q(x) + R(x) \tag{11}$$

The remainder $R$ is either zero or of degree strictly less than that of the divisor $D.$ Moreover, for every $x$ such that $D(x)\neq 0,$ dividing both sides of $(11)$ by $D(x)$ gives the following expression for the [rational function](../rational-functions/):

$$\frac{P(x)}{D(x)} = Q(x) + \frac{R(x)}{D(x)} \tag{12}$$

The entry on [polynomial division](../polynomial-division/) explains in detail how to find the quotient and remainder in $(11)$ and $(12).$

## End behavior

In the preceding graphs, both branches of the parabola point upward, whereas the cubic falls to the left and rises to the right. To explain this difference, we need only consider the leading term $a_nx^n$ of the polynomial in $(1).$ Indeed, for every $k\lt n,$ the ratio of $a_kx^k$ to $a_nx^n$ tends to zero:

$$\lim_{|x|\to\infty}\frac{a_kx^k}{a_nx^n}=\lim_{|x|\to\infty}\frac{a_k}{a_nx^{n-k}}=0 \tag{13}$$

If $n$ is positive and even, $x^n$ tends to $+\infty$ in both directions, whereas if $n$ is odd, $x^n$ tends to $-\infty$ on the left and to $+\infty$ on the right. A negative leading coefficient reverses the signs of both [limits](../limits/). The table summarizes the four cases for $n\geq 1.$

| Degree $n$ | $a_n$ | $x \to -\infty$ | $x \to +\infty$ | Direction | End behavior |
|---|---|---|---|---|---|
| even | $\gt 0$ | $+\infty$ | $+\infty$ | same | $\nwarrow$ $\nearrow$ |
| even | $\lt 0$ | $-\infty$ | $-\infty$ | same | $\swarrow$ $\searrow$ |
| odd | $\gt 0$ | $-\infty$ | $+\infty$ | opposite | $\swarrow$ $\nearrow$ |
| odd | $\lt 0$ | $+\infty$ | $-\infty$ | opposite | $\nwarrow$ $\searrow$ |

To illustrate the first row of the table, consider the following polynomial:

$$P(x)=x^4-4x^2+3$$

Since the degree is even and the leading coefficient is positive, $P(x)$ tends to $+\infty$ both as $x\to-\infty$ and as $x\to+\infty.$ As the graph shows, the curve has a local maximum between its two minima.

![IMG. 4](svg/polynomials-5.svg)

| Degree $n$ | $a_n$ | $x \to -\infty$ | $x \to +\infty$ | Direction | End behavior |
|---|---|---|---|---|---|
| even | $\gt 0$ | $+\infty$ | $+\infty$ | same | $\nwarrow$ $\nearrow$ |

We now turn to the third row of the original table and consider the polynomial:

$$Q(x)=x^3+5x^2+5x+1$$

This polynomial has odd degree and a positive leading coefficient, so it tends to $-\infty$ as $x\to-\infty$ and to $+\infty$ as $x\to+\infty.$

![IMG. 5](svg/polynomials-3.svg)

| Degree $n$ | $a_n$ | $x \to -\infty$ | $x \to +\infty$ | Direction | End behavior |
|---|---|---|---|---|---|
| odd | $\gt 0$ | $-\infty$ | $+\infty$ | opposite | $\swarrow$ $\nearrow$ |

Every polynomial of odd degree with a positive leading coefficient behaves this way, falling to the left and rising to the right. The degree and the leading coefficient determine both limits at infinity because $a_nx^n$ [dominates](../hierarchy-of-growth-rates/) all lower-degree terms as $|x|$ increases.
