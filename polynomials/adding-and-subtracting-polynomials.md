---
title: Adding and Subtracting Polynomials
source: https://algebrica.org/adding-and-subtracting-polynomials/
license: CC BY-NC 4.0
tags:
  - addition-of-polynomials
  - multivariate-polynomial
  - polynomial
  - polynomial-ring
  - subtraction-of-polynomials
---

## Definition

Consider two [polynomials](../polynomials/) $P(x)$ and $Q(x)$ of the following form:

$$
\begin{align}
P(x) &= \sum_{k=0}^{n} a_k x^k \notag \\[6pt]
Q(x) &= \sum_{k=0}^{m} b_k x^k \tag{1}
\end{align}
$$

Set $a_k=0$ for $k \gt n$ and $b_k=0$ for $k \gt m.$ We obtain the sum and difference of the polynomials in $(1)$ by adding and subtracting, respectively, the coefficients of terms of the same degree:

$$ \tag{2}
P(x) \pm Q(x) = \sum_{k=0}^{\max(n,m)} (a_k \pm b_k) x^k
$$

If $\deg P=n$ and $\deg Q=m,$ no [power](../powers/) of $x$ in $(2)$ has an exponent greater than $\max\{n,m\}.$ It follows that:

$$ \tag{3}
\deg\bigl(P(x) \pm Q(x)\bigr) \leq \max\{n,m\}
$$

If all the coefficients vanish, the result is the [zero polynomial](../polynomials/), for which we set $\deg 0=-\infty.$

To apply $(2),$ it is convenient to write the polynomials one below the other, aligning terms of the same degree. In the following example, we write out the zero coefficients of $x^2$ in $P(x)$ and of $x$ in $Q(x)$:

$$
\begin{align}
P(x) &= 4x^3 &&+ 0x^2 &&+ 2x &&- 7 \notag \\[6pt]
Q(x) &= x^3 &&- 5x^2 &&+ 0x &&+ 3 \tag{4}
\end{align}
$$

Adding the coefficients in each column of $(4)$ gives:

$$
\begin{align}
P(x) + Q(x)
  &= (4+1)x^3 + (0-5)x^2 + (2+0)x + (-7+3) \notag \\[6pt]
  &= 5x^3 - 5x^2 + 2x - 4 \tag{5}
\end{align}
$$

To find the difference, we add the negative of each coefficient of $Q(x)$ to the corresponding coefficient of $P(x)$:

$$
\begin{align}
P(x) - Q(x)
  &= (4-1)x^3 + (0+5)x^2 + (2-0)x + (-7-3) \notag \\[6pt]
  &= 3x^3 + 5x^2 + 2x - 10 \tag{6}
\end{align}
$$

The coefficients of $x^3$ in $(5)$ and $(6)$ are $5$ and $3,$ respectively. The sum and the difference therefore both have degree $3,$ so equality holds in $(3).$

## Algebraic properties

Let $R$ be a [ring](../rings/) and let $R[x]$ be the ring of polynomials in the variable $x$ with coefficients in $R.$ Since we add the coefficients of like powers of $x$ in $(2),$ addition in $R[x]$ inherits the commutative law $(7)$ and the associative law $(8)$ from $R.$ Thus, for all $P,Q,S \in R[x],$ we have:

$$
\begin{align}
P+Q &= Q+P \tag{7} \\[6pt]
(P+Q)+S &= P+(Q+S) \tag{8}
\end{align}
$$

The zero polynomial is the additive identity, and we obtain the additive inverse of $P$ by changing the sign of each coefficient. Indeed, for the polynomial $P$ in $(1),$ we have:

$$
\begin{align}
P+0 &= P \tag{9} \\[6pt]
P+(-P) &= \sum_{k=0}^{n} \bigl(a_k+(-a_k)\bigr)x^k = 0 \tag{10}
\end{align}
$$

By properties $(7)$ through $(10),$ the set $R[x]$ is an [abelian group](../groups/) under addition. Subtraction is defined as addition of the additive inverse:

$$
P-Q = P+(-Q) \tag{11}
$$

In general, subtraction is neither commutative nor associative. For example, applying $(11)$ in the ring $\mathbb{Z}[x]$ of polynomials in $x$ with [integer](../integers/) coefficients gives:

$$
\begin{align}
2x-x &= x \neq -x = x-2x \tag{12} \\[6pt]
(x-1)-1 &= x-2 \neq x = x-(1-1) \tag{13}
\end{align}
$$

The inequalities $(12)$ and $(13)$ hold because $1 \neq -1$ in $\mathbb{Z}.$ If, on the other hand, every element of $R$ is its own additive inverse, then $-Q=Q$ and $(11)$ implies that $P-Q=P+Q.$ In this case, subtraction is also commutative and associative.

Finally, [multiplication](../multiplying-polynomials/) distributes over addition on both the left and the right:

$$
\begin{align}
P(Q+S) &= PQ+PS \tag{14} \\[6pt]
(P+Q)S &= PS+QS \tag{15}
\end{align}
$$

If $R$ is commutative, multiplication in $R[x]$ is also commutative. Reversing the order of the factors gives the right distributive law $(15)$ from the left distributive law $(14)$ and vice versa.

## Polynomials in several variables

We now consider polynomials in several variables, recalling that two [monomials](../monomials/) are like terms if and only if each variable has the same exponent in both. To extend $(2)$ to $n$ variables, we collect the exponents, all of which are nonnegative integers, into an $n$-tuple $\alpha=(\alpha_1,\dots,\alpha_n),$ called a multi-index, and write:

$$
x^\alpha = x_1^{\alpha_1}\cdots x_n^{\alpha_n} \tag{16}
$$

Consider a commutative ring $R$ and two polynomials $P,Q \in R[x_1,\dots,x_n].$ To compare the coefficients of like terms, we must collect the multi-indices that occur in at least one of the two polynomials into a single [finite set](../sets/) $I.$ Assigning a coefficient of zero to each missing term, we can write both polynomials in the notation of $(16)$:

$$
\begin{align}
P &= \sum_{\alpha\in I} a_\alpha x^\alpha \notag \\[6pt]
Q &= \sum_{\alpha\in I} b_\alpha x^\alpha \tag{17}
\end{align}
$$

Since both sums in $(17)$ range over the same set $I,$ we can add or subtract the coefficients corresponding to each multi-index to obtain:

$$
P \pm Q = \sum_{\alpha\in I} (a_\alpha \pm b_\alpha)x^\alpha \tag{18}
$$

Since the operations in $(18)$ are performed on individual coefficients in $R,$ properties $(7)$ through $(10)$ also hold for polynomials in several variables. We apply $(18)$ to find the sum of two polynomials in $x$ and $y$:

$$
\begin{align}
P(x,y) &= 3x^2y + 2xy - y^2 + 4 \notag \\[6pt]
Q(x,y) &= x^2y - xy + 5y^2 - 1 \tag{19}
\end{align}
$$

In $(19),$ the terms $xy$ and $y^2$ have the same degree but correspond to the multi-indices $(1,1)$ and $(0,2).$ We therefore keep the two terms separate and obtain:

$$
\begin{align}
P+Q &= (3+1)x^2y + (2-1)xy + (-1+5)y^2 + (4-1) \notag \\[6pt]
    &= 4x^2y + xy + 4y^2 + 3
\end{align}
$$

## Examples

Consider the following two quadratic polynomials and find their sum:

$$
\begin{align}
P(x) &= x^2 + 3x - 1 \notag \\[6pt]
Q(x) &= 2x^2 - x + 5 \notag
\end{align}
$$

Adding the coefficients of terms of the same degree as in $(2)$ gives:

$$
\begin{align}
P(x)+Q(x) &= (1+2)x^2 + (3-1)x + (-1+5) \notag \\[6pt]
          &= 3x^2 + 2x + 4
\end{align}
$$

Now consider two polynomials with the same coefficient of $x^2$ and find their difference:

$$
\begin{align}
P(x) &= 2x^2 + 3x - 1 \notag \\[6pt]
Q(x) &= 2x^2 - x + 5 \notag
\end{align}
$$

The quadratic terms cancel in the difference, so the inequality in $(3)$ is strict:

$$
\begin{align}
P(x)-Q(x) &= (2-2)x^2 + (3+1)x + (-1-5) \notag \\[6pt]
          &= 4x - 6
\end{align}
$$

Now consider two polynomials of different degrees and find their sum:

$$
\begin{align}
P(x) &= x^2 + 3x - 1 \notag \\[6pt]
Q(x) &= 2x^4 - x + 5 \notag
\end{align}
$$

Combining the linear terms and the constant terms gives:

$$
\begin{align}
P(x)+Q(x) &= 2x^4 + x^2 + (3-1)x + (-1+5) \notag \\[6pt]
          &= 2x^4 + x^2 + 2x + 4
\end{align}
$$

Now consider the following polynomials in two variables:

$$
\begin{align}
P(x,y) &= x^2 + 2xy - y \notag \\[6pt]
Q(x,y) &= -x^2 + 2xy + y \notag
\end{align}
$$

Applying $(18)$ to find the sum and the difference gives:

$$
\begin{align}
P+Q &= (1-1)x^2 + (2+2)xy + (-1+1)y \\[6pt]
    &= 4xy \\[6pt]
P-Q &= (1+1)x^2 + (2-2)xy + (-1-1)y \\[6pt]
    &= 2x^2 - 2y
\end{align}
$$

Finally, consider two polynomials in three variables:

$$
\begin{align}
P(x,y,z) &= xyz + 2xz - yz \notag \\[6pt]
Q(x,y,z) &= xyz + 2xy + yz \notag
\end{align}
$$

Combining like terms gives the sum and the difference, respectively:

$$
\begin{align}
P+Q &= (1+1)xyz + 2xz + 2xy + (-1+1)yz \\[6pt]
    &= 2xyz + 2xz + 2xy \\[6pt]
P-Q &= (1-1)xyz + 2xz - 2xy + (-1-1)yz \\[6pt]
    &= 2xz - 2xy - 2yz
\end{align}
$$
