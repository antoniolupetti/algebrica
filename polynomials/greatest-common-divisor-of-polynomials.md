---
title: Greatest Common Divisor of Polynomials
source: https://algebrica.org/greatest-common-divisor-of-polynomials/
license: CC BY-NC 4.0
tags:
  - bezout-identity
  - coprime-polynomials
  - divisibility
  - euclidean-algorithm
  - greatest-common-divisor
  - polynomial-division
  - polynomial-gcd
---
## Definition

The greatest common divisor (GCD) of two [polynomials](../polynomials/) $A$ and $B,$ not both zero, is the monic polynomial (that is, the polynomial whose highest-degree term has coefficient $1$) that divides both and is divisible by every common divisor of the two, and we denote it by:

$$\gcd(A,B)$$

In the [ring](../rings/) $\mathbb{R}[x]$ of polynomials in the variable $x$ with [real coefficients](../real-numbers/), if both $A$ and $B$ are exactly divisible by $C,$ we call $C$ a common divisor and write $C\mid A$ and $C\mid B.$ However, $kC$ also divides both polynomials for every nonzero constant $k\in\mathbb{R},$ so to single out a unique polynomial among these multiples, we choose the one whose highest-degree term has coefficient $1,$ as specified in the definition above. As an example, consider the following polynomials and compute their GCD:

$$
\begin{align}
A(x) &= 2(x-1)^3(x+2) \notag \\[6pt]
B(x) &= 3(x-1)^2(x+2)^2 \tag{1}
\end{align}
$$

Factoring out $(x-1)^2(x+2)$ from both polynomials in $(1)$ leaves $2(x-1)$ and $3(x+2),$ respectively, which have no common factor of positive degree. Since the factor we have taken out has leading coefficient $1,$ we obtain:

$$\gcd(A,B)=(x-1)^2(x+2)$$

To compute the GCD of two nonzero polynomials, we compare the exponents of each [monic irreducible factor](../unique-factorization-of-polynomials/) common to both factorizations and choose the smaller exponent because it gives the highest power of that factor that divides both polynomials. More formally, given two polynomials $A,B\in\mathbb{R}[x],$ not both zero, the monic polynomial $G=\gcd(A,B)$ satisfies the following conditions for every nonzero $C\in\mathbb{R}[x]$:

$$
\begin{align}
&G\mid A \quad \text{and} \quad G\mid B \notag \\[6pt]
&C\mid A \quad \text{and} \quad C\mid B \quad \Longrightarrow \quad C\mid G \tag{2}
\end{align}
$$

Since every common divisor divides $G,$ none can have degree greater than that of $G.$ To prove uniqueness, suppose that two monic polynomials $G$ and $H$ satisfy $(2).$ Since both are common divisors of $A$ and $B,$ the second condition implies that:

$$
\begin{align}
G &\mid H \notag \\[6pt]
H &\mid G \notag
\end{align}
$$

The two polynomials therefore have the same degree, and the quotient of $G$ by $H$ is a constant. Since both have leading coefficient $1,$ the quotient is also $1,$ so $G=H.$

Before computing the greatest common divisor in practice, observe that its value depends only on the common divisors of the two polynomials. These divisors remain unchanged if we reverse the order of the polynomials or multiply each by a nonzero constant. The following equalities therefore hold for all nonzero $\alpha,\beta\in\mathbb{R}$:

$$
\begin{align}
\gcd(A,B) &= \gcd(B,A) \notag \\[6pt]
\gcd(\alpha A,\beta B) &= \gcd(A,B) \tag{3}
\end{align}
$$

Consider the case in which $B\mid A$ and $B\neq 0,$ so that every divisor of $B$ also divides $A.$ To obtain the greatest common divisor, we need only divide $B$ by its leading coefficient $b,$ and since every nonzero polynomial divides the zero polynomial, the same reasoning applies to the pair $(B,0).$ Thus we obtain:

$$
\begin{align}
\gcd(A,B) &= \gcd(B,0)=\frac{B}{b} \quad \text{if } B\mid A \tag{4}
\end{align}
$$

If the [division](../polynomial-division/) of $A$ by $B$ is exact, $(4)$ gives the greatest common divisor directly, whereas if the remainder is nonzero, we can apply the Euclidean algorithm.

## Euclidean algorithm

The Euclidean algorithm allows us to compute the greatest common divisor without factoring the polynomials. We first divide $A$ by $B,$ where $B\neq 0,$ and denote the quotient by $Q$ and the remainder by $R$:

$$
\begin{align}
A &= QB+R \quad \text{where } R=0 \quad \text{or } \deg R \lt \deg B \tag{5}
\end{align}
$$

If the remainder in $(5)$ is nonzero, we divide $B$ by $R.$ We can replace the two original polynomials by the divisor and the remainder without changing the greatest common divisor because the following equality holds:

$$
\begin{align}
\gcd(A,B) &= \gcd(B,R) \tag{6}
\end{align}
$$

We repeat the step in $(6)$ as long as the remainder is nonzero. Once the division is exact, $(4)$ gives the greatest common divisor as the quotient of the last divisor by its leading coefficient. To illustrate the procedure, we apply it to the following polynomials:

$$
\begin{align}
A(x) &= x^3-2x+1 \notag \\[6pt]
B(x) &= x^2-1 \tag{7}
\end{align}
$$

To eliminate the term $x^3$ from $A(x)$ in $(7),$ we [subtract](../adding-and-subtracting-polynomials/) $xB(x)$ and then divide $B(x)$ by the remainder $1-x$ from the first division, obtaining:

$$
\begin{align}
A(x) &= xB(x)+(1-x) \notag \\[6pt]
B(x) &= -(x+1)(1-x) \tag{8}
\end{align}
$$

The second division in $(8)$ is exact, and since the leading coefficient of $1-x$ is $-1,$ reversing the sign gives:

$$\gcd(A,B)=x-1 \tag{9}$$

This is the same procedure we use to compute the [greatest common divisor](../greatest-common-divisor/) of two [integers](../integers/), except that for integers we take the [absolute value](../absolute-value/) of the last divisor, whereas for polynomials we divide it by its leading coefficient.

## Coprime polynomials

Two polynomials $A$ and $B$ are said to be coprime if their only common divisors are the nonzero constants. Since the only monic constant is $1,$ this condition is equivalent to requiring that:

$$
\begin{align}
G &= \gcd(A,B) = 1 \tag{10}
\end{align}
$$

In general, dividing two polynomials, not both zero, by their greatest common divisor $G$ yields two coprime polynomials. Indeed, if the quotients had a common factor $C$ of positive degree, then $GC$ would also divide both original polynomials and would have degree greater than that of $G.$ Dividing the polynomials in $(7)$ by the greatest common divisor $x-1$ found in $(9),$ we obtain:

$$
\begin{align}
\frac{A(x)}{x-1} &= x^2+x-1 \notag \\[6pt]
\frac{B(x)}{x-1} &= x+1 \tag{11}
\end{align}
$$

To verify that the two quotients in $(11)$ are coprime, it suffices to observe that the first has value $-1$ at $x=-1$ and is therefore [not divisible](../roots-of-a-polynomial/) by $x+1.$

## Bézout's identity

Bézout's identity states that the greatest common divisor $G$ of two polynomials $A,B\in\mathbb{R}[x],$ not both zero, can be expressed as a linear combination of $A$ and $B$ with polynomial coefficients. In other words, there are two polynomials $S$ and $T,$ called Bézout coefficients, such that:

$$
\begin{align}
S(x)A(x)+T(x)B(x) &= G(x) \tag{12}
\end{align}
$$

If $A$ and $B$ are coprime, then by $(10)$ the right-hand side of $(12)$ is $1,$ and if $SA+TB=1,$ every common divisor of $A$ and $B$ also divides $1$ and is therefore constant. We can compute the coefficients $S$ and $T$ by working backward through the divisions in the Euclidean algorithm. Solving $(5)$ for the remainder at each step and substituting successively, we can express the last divisor as a linear combination of the original polynomials, and dividing both sides by the leading coefficient of this divisor gives $(12).$ In the example in $(8),$ we need only isolate the remainder $1-x$ and reverse its sign to obtain the greatest common divisor in $(9)$:

$$
\begin{align}
1-x &= A(x)-xB(x) \notag \\[6pt]
x-1 &= -A(x)+xB(x) \tag{13}
\end{align}
$$

From $(13)$ we obtain $S(x)=-1$ and $T(x)=x.$ For another example that illustrates how to proceed when several substitutions are needed, consider the following polynomials:

$$
\begin{align}
A(x) &= x^3+2x+1 \notag \\[6pt]
B(x) &= x^2+1 \tag{14}
\end{align}
$$

We apply the Euclidean algorithm to the polynomials in $(14)$:

$$
\begin{align}
A(x) &= xB(x)+(x+1) \notag \\[6pt]
B(x) &= (x-1)(x+1)+2 \notag \\[6pt]
x+1 &= \frac{x+1}{2}\cdot 2 \tag{15}
\end{align}
$$

The last nonzero remainder is $2.$ We isolate it in the second line of $(15)$ and substitute the expression from the first line for $x+1$:

$$
\begin{align}
2 &= B(x)-(x-1)(x+1) \notag \\[6pt]
  &= B(x)-(x-1)\big(A(x)-xB(x)\big) \notag \\[6pt]
  &= (1-x)A(x)+(x^2-x+1)B(x) \tag{16}
\end{align}
$$

We divide both sides of $(16)$ by $2$ to obtain the monic greatest common divisor:

$$
\begin{align}
\frac{1-x}{2}A(x)+\frac{x^2-x+1}{2}B(x) &= 1 \tag{17}
\end{align}
$$

Comparing $(17)$ with $(12)$ gives $S(x)=(1-x)/2$ and $T(x)=(x^2-x+1)/2.$ The right-hand side is $1,$ so the polynomials in $(14)$ are coprime.
