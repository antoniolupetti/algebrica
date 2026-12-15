---
title: The Synthetic Division Method
source: https://algebrica.org/synthetic-division/
license: CC BY-NC 4.0
tags:
  - factoring
  - factor-theorem
  - polynomial
  - rational-root-theorem
  - remainder-theorem
  - ruffinis-rule
  - synthetic-division
---
## Introduction

Synthetic division, also known as Ruffini's rule, is a very useful method for factoring [polynomials](../polynomials/) and simplifying the solution of [equations](../polynomial-equations/) of degree greater than two, especially when they cannot be reduced directly to [quadratic equations](../quadratic-equations/), [monomials](../monomials/), or [trinomials](../trinomials/) in standard form. The method allows us to find the quotient $Q(x)$ and the remainder $R$ when we divide a polynomial $P(x)$ of degree $n \geq 1$ by a [binomial](../binomials/) of the form $x - r.$ By the [remainder theorem](../polynomial-division/), we have:

$$ \tag{1}
\begin{align}
P(x) &= (x - r)Q(x) + R \\[6pt]
R &= P(r)
\end{align}
$$

If $r$ is a [root](../roots-of-a-polynomial/) of $P(x),$ then the binomial $x - r$ is a factor of $P(x)$ and we can write:

$$ \tag{2}
P(x) = (x - r) Q(x)
$$

In $(2),$ $Q(x)$ is a polynomial of degree $n - 1,$ and to find all solutions of $P(x) = 0$ other than $r,$ it suffices to solve the [equation](../equations/) $Q(x) = 0.$ To obtain the [factorization](../unique-factorization-of-polynomials/) in $(2),$ however, we must first find a root $r$ of $P(x),$ and when the coefficients are [integers](../integers/), we can use the [rational root theorem](../roots-of-a-polynomial/) to determine which fractions to try. We begin by writing $P(x)$ in the following form, with $a_n \neq 0$:

$$
P(x) = a_nx^n + a_{n-1}x^{n-1} + \dotsb + a_1x + a_0 \tag{3}
$$

If $a_0 = 0,$ we already have a root, $r = 0,$ whereas if $a_0 \neq 0,$ every rational root of the polynomial in $(3),$ expressed as a [fraction in lowest terms](../rational-numbers/), satisfies the following conditions:

$$
r = \frac{p}{q}, \quad p \mid a_0, \quad q \mid a_n \tag{4}
$$

Recall that, in general, for two integers $p$ and $a$ with $p \neq 0,$ the notation $p \mid a$ is read as "$p$ divides $a$" and means that $a$ is an integer multiple of $p.$ In $(4)$ we therefore choose the numerator $p$ from the positive and negative divisors of the constant term $a_0$ and the denominator $q$ from the positive divisors of the leading coefficient $a_n.$ Of the fractions obtained in this way with $p$ and $q$ [coprime](../greatest-common-divisor/), the rational roots are those for which the following equation holds:

$$P(p/q) = 0 \tag{5}$$

To illustrate how the method works in practice, we consider a concrete example and look for a divisor of the following polynomial:

$$
P(x) = x^3 - 6x^2 + 11x - 6 \tag{6}
$$

We first look for a rational root of this polynomial, which by the rational root theorem must have the form $r=p/q$ specified in $(4),$ where $p$ divides the constant term $a_0 = -6$ and $q$ divides the leading coefficient $a_3 = 1.$ Since the only divisors of $1$ are $\pm 1,$ the set of possible roots is:

$$
r \in \{\, \pm 1,\ \pm 2,\ \pm 3,\ \pm 6 \,\}
$$

To determine which candidates are actually roots, we substitute each value into $P(x)$ and check whether it satisfies the equation. Trying $x = 1$ shows that $1$ is a root:

$$ \tag{7}
\begin{align}
P(1) &= 1^3 - 6 \cdot 1^2 + 11 \cdot 1 - 6 \\[6pt]
     &= 1 - 6 + 11 - 6 \\[6pt]
     &= 0
\end{align}
$$

We have thus found the factor $(x-r)$ in $(2)$ and can now use the method to divide $P(x)$ by $(x - 1).$ We begin setting up the table by writing the coefficients of $P(x)$ in the top row in descending order of degree. If a power of the variable were missing, we would write $0$ in place of its coefficient. On the left, one row down, we write the value of the root found in $(7),$ namely $1.$ We leave the bottom row blank for now:

$$
\begin{array}{c|cccc}
  & 1 & -6 & 11 & -6 \\[4pt]
1 &   &    &    &    \\[4pt]
\hline
  &   &    &    &
\end{array}
$$

We now bring down the leading coefficient unchanged as the first entry in the bottom row:

$$
\begin{array}{c|cccc}
  & 1 & -6 & 11 & -6 \\[4pt]
1 &   &    &    &    \\[4pt]
\hline
  & 1 &    &    &
\end{array}
$$

We then multiply the root $1$ by the value we just wrote in the bottom row, namely $1,$ and write the product in the middle row under the next coefficient:

$$
\begin{array}{c|cccc}
  & 1 & -6 & 11 & -6 \\[4pt]
1 &   &  1 &    &    \\[4pt]
\hline
  & 1 &    &    &
\end{array}
$$

We now add the coefficient in the top row and the product in the middle row $(-6 + 1)$ and write the result $-5$ in the bottom row:

$$
\begin{array}{c|cccc}
  & 1 & -6 & 11 & -6 \\[4pt]
1 &   &  1 &    &    \\[4pt]
\hline
  & 1 & -5 &    &
\end{array}
$$

Once again, we multiply the root $1$ on the left by the new entry $-5$ in the bottom row and write the product under the next coefficient:

$$
\begin{array}{c|cccc}
  & 1 & -6 & 11 & -6 \\[4pt]
1 &   &  1 & -5 &    \\[4pt]
\hline
  & 1 & -5 &    &
\end{array}
$$

We repeat the addition, adding the coefficient $11$ to the product $-5$ obtained in the previous step, and write the result in the bottom row:

$$
\begin{array}{c|cccc}
  & 1 & -6 & 11 & -6 \\[4pt]
1 &   &  1 & -5 &    \\[4pt]
\hline
  & 1 & -5 &  6 &
\end{array}
$$

For the last column, we again multiply the root $1$ by the sum $6$ and write the result under the coefficient $-6$:

$$
\begin{array}{c|cccc}
  & 1 & -6 & 11 & -6 \\[4pt]
1 &   &  1 & -5 &  6 \\[4pt]
\hline
  & 1 & -5 &  6 &
\end{array}
$$

Finally, we add the last coefficient and the product we just obtained to find the last entry in the bottom row, which is the remainder of the division:

$$
\begin{array}{c|cccc}
  & 1 & -6 & 11 & -6 \\[4pt]
1 &   &  1 & -5 &  6 \\[4pt]
\hline
  & 1 & -5 &  6 &  0
\end{array}
$$

In this case the remainder is zero, confirming that $x = 1$ is a root of $P(x)$ and that $(x - 1)$ is a factor of the polynomial. The first three entries in the bottom row are the coefficients of the quotient $Q(x),$ so we can rewrite $(6)$ in the form given in $(2)$ as follows:

$$
P(x) = (x - 1)(x^2 - 5x + 6)
$$

The equation $P(x) = 0$ is now easier to solve. We know that the root of the first factor is $1,$ and for the second factor we need only use [elementary factoring techniques](../factoring-quadratic-equations/) to express it as the product of two binomials:
$$
x^2 - 5x + 6 = (x - 2)(x - 3)
$$

The roots of $P(x)$ are therefore $1,$ $2,$ and $3.$ Bear in mind that the remainder in the final step is not always zero. If the remainder is nonzero, the candidate is not a root of the polynomial, so we must repeat the procedure with another candidate from the list given by the rational root theorem. If none of the candidates makes the polynomial zero, there are no rational roots.

- - -

In general, synthetic division is very useful because the sequence of operations requires one multiplication and one addition for each coefficient after the first. Its [arithmetic complexity](../big-o-notation/) is therefore linear, $O(n),$ where $n$ is the degree of the polynomial. The cost grows in proportion to the number of coefficients, so division by $x - r$ is quite efficient even for polynomials of high degree.

If we compare this method with [polynomial long division](../polynomial-division/), we find that long division also has linear complexity when the divisor is of degree one.

## Examples

In the following examples, we show the completed table for brevity and omit the individual steps. We begin by dividing the polynomial $P(x)$ by the polynomial $D(x)$:

$$ \tag{8}
\begin{align}
P(x) &= 3x^3 + 9x^2 - x - 14 \\[6pt]
D(x) &= x + 2
\end{align}
$$

Solving $x + 2 = 0$ gives us $x = -2,$ the root of the divisor. We use this value to complete the following table:

$$
\begin{array}{c|cccc}
   & 3 &  9 & -1 & -14 \\[4pt]
-2 &   & -6 & -6 &  14 \\[4pt]
\hline
   & 3 &  3 & -7 &   0
\end{array}
$$

We now look for the rational roots of the following polynomial:

$$
P(x) = x^3 - 4x^2 + 5x - 2 \tag{9}
$$

Since the leading coefficient is $1,$ the rational root theorem tells us that the candidates are the divisors of the constant term $-2,$ namely $\pm 1$ and $\pm 2.$ We first try $r = -1$ and divide the polynomial in $(9)$ by $x + 1$ to obtain:

$$
\begin{array}{c|cccc}
   & 1 & -4 &  5 &  -2 \\[4pt]
-1 &   & -1 &  5 & -10 \\[4pt]
\hline
   & 1 & -5 & 10 & -12
\end{array}
$$

The remainder is $-12,$ so $-1$ is not a root of $P(x).$ We then try $r = 1$ and divide the same polynomial by $x - 1$:

$$
\begin{array}{c|cccc}
  & 1 & -4 &  5 & -2 \\[4pt]
1 &   &  1 & -3 &  2 \\[4pt]
\hline
  & 1 & -3 &  2 &  0
\end{array}
$$

This time the remainder is zero, so $1$ is a root of $P(x).$ By factoring the quotient $x^2 - 3x + 2,$ we can rewrite the polynomial in $(9)$ as follows:

$$
\begin{align}
P(x) &= (x - 1)(x^2 - 3x + 2) \\[6pt]
     &= (x - 1)^2(x - 2)
\end{align}
$$

The polynomial therefore has a [double root](../roots-of-a-polynomial/) at $x = 1$ and a simple root at $x = 2.$
