---
title: Newton's Inequalities
source: https://algebrica.org/newton-inequalities/
license: CC BY-NC 4.0
tags:
  - elementary-symmetric-polynomials
  - newton-inequalities
  - polynomial-roots
  - vieta-formulas
---

## Definition

To introduce Newton's inequalities, we begin with a quadratic [polynomial](../polynomials/) with real coefficients and $a\neq 0,$ written in standard form:

$$ax^2+bx+c \tag{1}$$

When the polynomial in $(1)$ has two [real roots](../roots-of-a-polynomial/), its [discriminant](../quadratic-equations/) $\Delta$ is nonnegative. If we denote the roots by $r$ and $s,$ [Vieta's formulas](../vieta-formulas/) give:

$$
\begin{align}
b^2-4ac &= a^2(r+s)^2-4a^2rs \\[6pt]
        &= a^2(r-s)^2 \tag{2}
\end{align}
$$

Since $a^2(r-s)^2\geq 0,$ equation $(2)$ gives $b^2-4ac\geq 0,$ and hence $b^2\geq 4ac.$ Newton's inequalities extend this comparison to every three consecutive coefficients of a polynomial of degree greater than two when all its roots are real. Consider a polynomial $P$ of degree $n\geq 2$ with real coefficients, and let $a_k$ denote the coefficient of $x^k.$ To obtain the corresponding normalized coefficient $c_k$ of $P,$ we divide $a_k$ by the [binomial coefficient](../binomial-coefficient/) $\binom{n}{k}$ for $0\leq k\leq n,$ giving:

$$
\begin{align}
P(x) &= \sum_{k=0}^{n}a_kx^k \\[6pt]
c_k &= \frac{a_k}{\binom{n}{k}}\tag{3}
\end{align}
$$

If all the roots of $P$ are real, the normalized coefficients defined in $(3)$ satisfy Newton's inequalities, given by the following formula for each index $k=1,\ldots,n-1:$

$$
c_k^2\geq c_{k-1}c_{k+1} \tag{4}
$$

To prove $(4),$ we seek an inequality relating a polynomial $Q$ to its [first two derivatives](../higher-order-derivatives/), since a suitable choice of $Q$ allows us to recover the three consecutive coefficients of $P$ we wish to compare from the values of $Q$ and its derivatives at zero. Let $Q$ be a polynomial of degree $m\geq 2$ with real roots $r_1,\ldots,r_m$ counted with multiplicity. For each real $x$ distinct from the roots, we obtain the following identities:

$$
\begin{align}
\frac{Q'(x)}{Q(x)} &= \sum_{i=1}^{m}\frac{1}{x-r_i} \\[6pt]
\frac{Q''(x)}{Q(x)}-\left(\frac{Q'(x)}{Q(x)}\right)^2
&= -\sum_{i=1}^{m}\frac{1}{(x-r_i)^2} \tag{5}
\end{align}
$$

Applying the [Cauchy-Schwarz inequality](../cauchy-schwarz-inequality/) to the numbers $1/(x-r_i)$ and the corresponding sequence of $m$ ones gives:

$$
\left(\sum_{i=1}^{m}\frac{1}{x-r_i}\right)^2
\leq m\sum_{i=1}^{m}\frac{1}{(x-r_i)^2} \tag{6}
$$

Substituting $(5)$ into $(6)$ and multiplying by $Q(x)^2,$ we obtain:

$$
(m-1)Q'(x)^2\geq mQ(x)Q''(x) \tag{7}
$$

Inequality $(7)$ also holds when $Q(x)=0,$ since the right-hand side vanishes and the left-hand side is a square multiplied by the positive number $m-1.$ To use $(7)$ to compare the coefficients of $P,$ we take $Q=P^{(k-1)},$ a polynomial of degree $m=n-k+1$ whose roots are all real. Indeed, each differentiation reduces the multiplicity of each repeated root by one, and [Rolle's theorem](../rolle-theorem/) guarantees at least one point between any two consecutive distinct roots where the derivative vanishes. This accounts for all the roots of the derivative, and we can repeat the argument until we reach $Q.$ With this choice of $Q,$ we can evaluate $(7)$ at zero to isolate the three coefficients of $P.$ After $j$ differentiations, the terms of degree less than $j$ disappear, the term $a_jx^j$ becomes $j!a_j,$ and the terms of higher degree vanish at zero, so:

$$P^{(j)}(0)=j!a_j \tag{8}$$

To apply $(7),$ it is convenient to express the derivatives directly in terms of the normalized coefficients. Substituting $a_j=\binom{n}{j}c_j$ into $(8)$ gives $P^{(j)}(0)=\frac{n!}{(n-j)!}c_j.$ For $j=k-1$ the factor is $A=n!/m!,$ since $n-(k-1)=m.$ For the next two derivative orders the denominator decreases to $(m-1)!$ and then to $(m-2)!,$ giving:

$$
\begin{align}
Q(0) &= A c_{k-1} \\[6pt]
Q'(0) &= m A c_k \\[6pt]
Q''(0) &= m(m-1) A c_{k+1} \tag{9}
\end{align}
$$

Substituting $(9)$ into $(7)$ at zero gives:

$$
(m-1)m^2 A^2 c_k^2 \geq (m-1)m^2 A^2 c_{k-1}c_{k+1} \tag{10}
$$

Since $m\geq 2$ and $A\gt 0,$ the common factor $(m-1)m^2A^2$ is positive, so we can divide both sides of $(10)$ by it to obtain $c_k^2\geq c_{k-1}c_{k+1},$ which proves $(4)$ for every $k=1,\ldots,n-1.$

- - -

We now use Newton's inequalities in $(4)$ to show how the coefficients alone can rule out three real roots for a cubic polynomial. Consider the following polynomial:

$$P(x)=x^3+bx^2+cx+d$$

Its normalized coefficients, in ascending order of powers, are $d,c/3,b/3,1.$ Applying $(4)$ first with $k=1$ and then with $k=2$ gives two necessary conditions for all three roots to be real:

$$
\begin{align}
c^2 &\geq 3bd \tag{11}\\[6pt]
b^2 &\geq 3c \tag{12}
\end{align}
$$

As an example, consider the polynomial:

$$P(x)=x^3-6x^2+13x-8 \tag{13}$$

The left-hand side of $(12)$ is $36$ and the right-hand side is $39,$ so the fact that $36$ is less than $39$ rules out the possibility that all three roots are real. Since the polynomial in $(13)$ is cubic and has real coefficients, it must therefore have one real root and two [complex conjugate roots](../quadratic-equations-with-complex-solutions/).

We can now ask whether conditions $(11)$ and $(12)$ are sufficient to guarantee three real roots. Consider the following example:

$$x^3+1 \tag{14}$$

In $(14)$ we have $b=c=0$ and $d=1,$ so $(11)$ and $(12)$ both reduce to $0\geq 0,$ yet the equation $x^3+1=0$ is equivalent to $x^3=-1,$ which has just one real solution, $x=-1.$ We conclude that even when both of Newton's inequalities hold, they do not guarantee that the cubic polynomial has three real roots.

## Symmetric sums

An alternative formulation of $(4)$ uses symmetric sums. Given $n$ real numbers $u_1,\ldots,u_n,$ let $e_k$ denote the sum of all products of $k$ terms with distinct indices, and set $e_0=1.$ In the expansion of the following product, $e_k$ is the coefficient of $x^{n-k}:$

$$
\prod_{i=1}^{n}(x+u_i)=\sum_{k=0}^{n}e_kx^{n-k} \tag{15}
$$

In $(15)$ each coefficient $e_k$ is the sum of $\binom{n}{k}$ products. Their mean is the normalized coefficient of $x^{n-k}:$

$$E_k=\frac{e_k}{\binom{n}{k}} \tag{16}$$

The polynomial in $(15)$ has real roots $-u_i,$ so for $1\leq k\leq n-1,$ inequality $(4)$ gives:

$$
E_k^2\geq E_{k-1}E_{k+1} \tag{17}
$$

For three numbers $u,v,w$ and $k=1,$ inequality $(17)$ compares the square of the [arithmetic mean](../arithmetic-mean/) with the mean of the pairwise products. Since $(16)$ gives $E_0=1,$ the difference between the two sides is:

$$
\begin{align}
E_1^2-E_2
&=\left(\frac{u+v+w}{3}\right)^2-\frac{uv+uw+vw}{3} \\[6pt]
&=\frac{(u-v)^2+(u-w)^2+(v-w)^2}{18} \tag{18}
\end{align}
$$

The squares in the numerator of $(18)$ all vanish when $u=v=w,$ which is therefore the condition for equality.

> For positive numbers, Newton's inequalities imply Maclaurin's inequalities: $E_1\geq E_2^{1/2}\geq\cdots\geq E_n^{1/n}.$ The first term is the arithmetic mean of the given numbers and the last is their [geometric mean](../geometric-mean/).
