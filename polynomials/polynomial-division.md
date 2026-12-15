---
title: Polynomial Division
source: https://algebrica.org/polynomial-division/
license: CC BY-NC 4.0
tags:
  - division-algorithm
  - euclidean-algorithm
  - factor-theorem
  - long-division
  - polynomial
  - polynomial-gcd
  - rational-function
  - remainder-theorem
---
## Definition

Like [Euclidean division](../euclidean-division/) of [integers](../integers/), polynomial division allows us to write the dividend as the sum of a multiple of the divisor and a remainder. Consider the [ring](../rings/) $\mathbb{R}[x]$ of [polynomials](../polynomials/) in the variable $x$ with [real coefficients](../real-numbers/). Given a dividend $P(x)$ and a divisor $D(x)\neq 0$ in $\mathbb{R}[x],$ there is a unique quotient $Q(x)$ and a unique remainder $R(x)$ in the same ring satisfying the following identity:

$$
\begin{align}
P(x) &= Q(x)D(x) + R(x) \tag{1}
\end{align}
$$

In $(1)$ the remainder $R(x)$ must be zero or have degree strictly less than that of $D(x).$ In the first case, $P(x)=Q(x)D(x),$ so the division is exact and we say that $D(x)$ divides $P(x).$ More generally, this result holds in the polynomial ring $F[x]$ over any [field](../fields/) $F.$

When $P=0$ or $\deg P \lt \deg D,$ equation $(1)$ holds with $Q=0$ and $R=P$, whereas if $\deg P=n\geq m=\deg D,$ the remainder cannot contribute to the term of degree $n$ in the dividend. The [product](../multiplying-polynomials/) $Q(x)D(x)$ must therefore have degree $n,$ so it follows that:

$$
\begin{align}
\deg Q(x) &= \deg P(x)-\deg D(x)=n-m \tag{2}
\end{align}
$$

Having established in $(2)$ what the degree of the quotient must be, we prove the existence of $Q(x)$ and $R(x)$ by [induction](../principle-of-mathematical-induction/) on the degree of the dividend. For $n\geq m,$ we want to subtract a multiple $T(x)D(x)$ of the divisor from $P(x)$ to cancel the leading term $a_nx^n.$ If $b_mx^m$ is the leading term of $D(x),$ we therefore choose:

$$
\begin{align}
T(x) &= \frac{a_nx^n}{b_mx^m} = \frac{a_n}{b_m}x^{n-m} \tag{3}
\end{align}
$$

Since $b_m\neq 0,$ the ratio $a_n/b_m$ is defined in $F.$ We set:

$$
\begin{align}
P_1(x) &= P(x)-T(x)D(x) \tag{4}
\end{align}
$$

With our choice of $T(x)$ in $(3)$, the term $a_nx^n$ cancels in the [subtraction](../adding-and-subtracting-polynomials/), and if $P_1=0,$ we have already verified $(1)$ for a zero dividend. Otherwise, $\deg P_1 \lt \deg P$ and $(1)$ holds by the induction hypothesis. Writing $Q_1(x)$ and $R(x)$ for the quotient and remainder in the division of $P_1(x)$ by $D(x),$ we obtain the following equality from $(4)$:

$$
\begin{align}
P(x) &= T(x)D(x)+Q_1(x)D(x)+R(x) \notag \\[6pt]
     &= \big(T(x)+Q_1(x)\big)D(x)+R(x) \tag{5}
\end{align}
$$

Comparing $(5)$ with $(1)$ gives:

$$Q(x)=T(x)+Q_1(x) \tag{6}$$

Equation $(5)$, with the quotient defined by $(6)$, completes the proof of existence. To prove uniqueness, suppose that $P(x)$ has two representations of the form $(1)$ with the same divisor $D(x)$ and that each remainder is zero or has degree less than that of $D(x)$:

$$
\begin{align}
P(x) &= Q_1(x) \cdot D(x) + R_1(x) \notag \\[6pt]
     &= Q_2(x) \cdot D(x) + R_2(x) \tag{7}
\end{align}
$$

Subtracting the two equations in $(7)$ gives:

$$(Q_1(x) - Q_2(x)) \cdot D(x) = R_2(x) - R_1(x)\tag{8}$$

If $Q_1\neq Q_2,$ the left-hand side of $(8)$ is a nonzero polynomial of degree at least $\deg D.$ The difference $R_2-R_1,$ on the other hand, is either zero or satisfies $\deg(R_2-R_1)\lt\deg D.$ In either case, the equality is impossible. It follows that $Q_1=Q_2$ and, by $(8)$, that $R_1=R_2.$ This proves the uniqueness of the quotient and remainder.

- - -

We now consider two applications of $(1)$. The first concerns [rational functions](../rational-functions/). For all values of $x$ for which $D(x)\neq 0,$ we can divide both sides of $(1)$ by $D(x)$ to obtain:

$$
\begin{align}
\frac{P(x)}{D(x)} &= Q(x)+\frac{R(x)}{D(x)} \tag{9}
\end{align}
$$

When the remainder is nonzero, $R(x)/D(x)$ is a proper fraction, meaning that the numerator has lower degree than the denominator. Equation $(9)$ thus allows us to separate the polynomial part of an improper rational function before proceeding with [partial fraction decomposition](../partial-fraction-decomposition/). Consider, for example, the following improper fraction:

$$
\frac{2x^3-3x^2+x-5}{x-2}
$$

Dividing the numerator by the denominator gives a quotient of $2x^2+x+3$ and a remainder of $1.$ For $x\neq 2$ we can therefore write:

$$
\begin{align}
\frac{2x^3-3x^2+x-5}{x-2} &= 2x^2+x+3+\frac{1}{x-2} \tag{10}
\end{align}
$$

Multiplying both sides of $(10)$ by $x-2$ recovers the relationship between the dividend, divisor, quotient and remainder in $(1)$.

A second application of $(1)$ is to compute the [greatest common divisor](../greatest-common-divisor/) of two polynomials. Every common divisor of $P$ and $D$ also divides $R=P-QD.$ Conversely, every common divisor of $D$ and $R$ also divides $P=QD+R.$ The two pairs therefore have the same common divisors, which gives the identity:

$$
\begin{align}
\gcd(P,D) &= \gcd(D,R) \tag{11}
\end{align}
$$

In $(11)$ we take the greatest common divisor to be [monic](../unique-factorization-of-polynomials/), meaning that its leading coefficient is $1.$ This identity is the basis of the [Euclidean algorithm](../euclidean-division/).

## Algebraic properties

The uniqueness of the quotient and remainder in $(1)$ implies that for a fixed divisor $D\neq 0,$ both the quotient and the remainder depend [linearly](../linear-maps/) on the dividend. Indeed, applying $(1)$ to $P_1$ and $P_2$ with the same divisor gives the following identity for any $\alpha,\beta\in\mathbb{R}$:

$$
\begin{align}
\alpha P_1+\beta P_2
&= \alpha(Q_1D+R_1)+\beta(Q_2D+R_2) \notag \\[6pt]
&= (\alpha Q_1+\beta Q_2)D+(\alpha R_1+\beta R_2) \tag{12}
\end{align}
$$

In $(12)$ the sum $\alpha R_1+\beta R_2$ is zero or has degree less than that of $D.$ It is therefore the remainder, and the quotient is $\alpha Q_1+\beta Q_2.$ In particular, if we add a multiple $AD$ of the divisor to the dividend, the quotient becomes $Q+A$ and the remainder stays the same. Indeed, for any polynomial $A$ we have:

$$
\begin{align}
P+AD &= (Q+A)D+R \tag{13}
\end{align}
$$

If instead we multiply the divisor by a constant $\lambda\neq 0,$ equation $(1)$ becomes:

$$
\begin{align}
P &= \frac{Q}{\lambda}(\lambda D)+R \tag{14}
\end{align}
$$

Since $\lambda D$ has the same degree as $D,$ the remainder in $(14)$ is still $R,$ while the quotient is $Q/\lambda.$ We now examine what happens when we multiply both the dividend and the divisor by the same polynomial $A\neq 0.$ This gives:

$$
\begin{align}
AP &= Q(AD)+AR \tag{15}
\end{align}
$$

If $R\neq 0,$ the degrees of the remainder and the divisor both increase by $\deg A,$ so $\deg(AR)\lt\deg(AD).$ Equation $(15)$ shows that the quotient remains $Q$ and the remainder becomes $AR.$ We now examine how the remainder changes when we multiply only the dividend by another polynomial. Returning to the polynomials $P_1$ and $P_2$ in $(12)$, we can write their [product](../multiplying-polynomials/) as follows:

$$
\begin{align}
P_1P_2 &= (Q_1D+R_1)(Q_2D+R_2) \notag \\[6pt]
       &= (Q_1Q_2D+Q_1R_2+Q_2R_1)D+R_1R_2 \tag{16}
\end{align}
$$

By $(16)$, $P_1P_2$ and $R_1R_2$ differ by a multiple of $D$ and therefore have the same remainder by $(13)$. If $R_1R_2$ is zero or has degree less than that of $D,$ it is already the remainder we seek, but in all other cases we need only divide $R_1R_2$ by $D$ and take the remainder.


## Polynomial long division

We now look at how to divide two polynomials by long division, using the property in $(13)$ that allows us to subtract a multiple of the divisor from the dividend without changing the remainder. We start with the dividend $P(x)$ and set $Q(x)=0.$ At each step we proceed as follows:

+ Before dividing, we check whether the current dividend is zero or has degree less than that of $D(x).$ If so, it is the remainder $R(x)$ and the process ends.
+ Otherwise, we divide the leading term of the current dividend by that of $D(x)$ and add the result to the quotient $Q(x).$
+ We multiply the term we have just found by $D(x)$ and subtract the product from the current dividend. We repeat the process using the difference as the new dividend.

When $D(x)=x-c,$ we can use [Ruffini's rule](../synthetic-division/), which works with the coefficients of the dividend alone. To see how long division works in practice, consider the following polynomials:

$$
\begin{align}
P(x) &= x^3+x^2+x+2 \notag \\[6pt]
D(x) &= x^2+1 \tag{17}
\end{align}
$$

We arrange the terms in $(17)$ in descending order of degree, with the dividend on the left and the divisor on the right:

$$
\begin{array}{rrrr|rr}
x^3 & +x^2 & +x & +2 & x^2 & +1
\end{array}
$$

Dividing $x^3$ by $x^2$ gives $x,$ the first term of the quotient, and to eliminate $x^3$ we subtract the product $xD(x)=x^3+x$ from the dividend:

$$
\begin{array}{rrrr|rr}
 x^3 & +x^2 & +x & +2 & x^2 & +1 \\
-x^3 &      & -x &    & x   &    \\
     &  x^2 &    & +2 &     &
\end{array}
$$

The new dividend $x^2+2$ and the divisor have the same leading term, so the second term of the quotient is $x^2/x^2=1.$ We therefore subtract $D(x)$ from the new dividend:

$$
\begin{array}{rrrr|rr}
 x^3 & +x^2 & +x & +2 & x^2 & +1 \\
-x^3 &      & -x &    & x   & +1 \\
     &  x^2 &    & +2 &     &    \\
     & -x^2 &    & -1 &     &    \\
     &      &    &  1 &     &
\end{array}
$$

We stop because the constant polynomial $1$ has degree $0,$ which is less than the degree of the divisor. With $Q(x)=x+1$ and $R(x)=1,$ equation $(1)$ becomes:

$$
\begin{align}
x^3+x^2+x+2 &= (x+1)(x^2+1)+1 \tag{18}
\end{align}
$$

As the example in $(18)$ shows, the procedure is the same as in ordinary long division of integers, except that we build up the quotient term by term rather than digit by digit.


## The remainder theorem and the factor theorem

When the divisor has the form $x-c,$ the remainder theorem allows us to find the remainder without carrying out long division. The theorem states that for every $P(x)\in\mathbb{R}[x]$ and every $c\in\mathbb{R},$ the remainder when $P(x)$ is divided by $x-c$ is $P(c).$ To prove this, we first observe that the divisor has degree $1,$ so the remainder is either zero or of degree $0.$ In either case, the remainder $R(x)$ is a constant, which we denote by $r,$ so $(1)$ takes the following form:

$$
\begin{align}
P(x) &= Q(x)(x-c)+r \tag{19}
\end{align}
$$

If in $(19)$ we set $x=c,$ the term containing the quotient vanishes, leaving only the remainder:

$$
\begin{align}
P(c) &= Q(c)(c-c)+r = r \tag{20}
\end{align}
$$

Since the division is exact if and only if the remainder is zero, $(20)$ implies the factor theorem, which states that the polynomial $x-c$ is a [factor](../unique-factorization-of-polynomials/) of $P(x)$ if and only if $P(c)=0,$ that is, if $c$ is a [root](../roots-of-a-polynomial/) of $P(x).$ We now apply both theorems to determine whether $x-2$ is a factor of the polynomial:

$$
\begin{align}
P(x) &= 2x^3-3x^2+x-5 \tag{21}
\end{align}
$$

By $(20)$, we find the remainder by setting $x=2$ in $(21)$:

$$
\begin{align}
P(2) &= 2\cdot 2^3-3\cdot 2^2+2-5 \notag \\[6pt]
     &= 16-12+2-5 = 1 \tag{22}
\end{align}
$$

To verify the remainder found in $(22)$ and compute the quotient as well, we carry out long division:

$$
\begin{array}{rrrr|rr}
 2x^3 & -3x^2 &  +x & -5 & x    & -2   \\
-2x^3 & +4x^2 &     &    & 2x^2 & +x+3 \\
      &   x^2 &  +x & -5 &      &      \\
      &  -x^2 & +2x &    &      &      \\
      &       &  3x & -5 &      &      \\
      &       & -3x & +6 &      &      \\
      &       &     &  1 &      &
\end{array}
$$

Dividing $2x^3,$ $x^2$ and $3x$ in turn by $x,$ we obtain the three terms of the quotient $Q(x)=2x^2+x+3.$ With $r=1,$ equation $(19)$ becomes:

$$
\begin{align}
2x^3-3x^2+x-5 &= (2x^2+x+3)(x-2)+1 \tag{23}
\end{align}
$$

The remainder in $(23)$ agrees with the value $P(2)=1$ calculated in $(22)$, and since the remainder is nonzero, $x-2$ is not a factor of $P(x).$
