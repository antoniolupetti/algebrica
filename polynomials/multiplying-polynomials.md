---
title: Multiplying Polynomials
source: https://algebrica.org/multiplying-polynomials/
license: CC BY-NC 4.0
tags:
  - distributive-property
  - foil-method
  - multiplication-of-polynomials
  - notable-products
  - polynomial
  - polynomial-degree
  - polynomial-ring
---

## Definition

Consider two [polynomials](../polynomials/) of degrees $n$ and $m$ respectively:

$$ \tag{1}
\begin{align}
P(x) &= \sum_{i=0}^{n} a_i x^i \\[6pt]
Q(x) &= \sum_{j=0}^{m} b_j x^j
\end{align}
$$

To calculate the product of the polynomials in $(1),$ we observe that:

$$a_i x^i \cdot b_j x^j = a_i b_j x^{i+j} \tag{2}$$

By $(2),$ we obtain the coefficient of $x^k$ by summing the products $a_i b_j$ over all pairs of indices such that $i+j=k.$ Setting $j=k-i$ and taking $a_i=0$ for $i \gt n$ and $b_j=0$ for $j \gt m,$ we obtain the multiplication formula:

$$ \tag{3}
(P \cdot Q)(x) = \sum_{k=0}^{n+m} \left( \sum_{i=0}^{k} a_i b_{k-i} \right) x^k
$$

For two nonzero polynomials with [real](../real-numbers/) or [complex](../complex-numbers/) coefficients, the degree of the product is the sum of the degrees of the two factors:

$$
\deg(P \cdot Q) = n+m = \deg P + \deg Q \tag{4}
$$

If either factor is zero, the product is also zero. In practice, to multiply the polynomials in $(1)$ without writing out the double sum in $(3),$ we can apply the distributive property by multiplying each term of $P(x)$ by every term of $Q(x)$ as in $(2)$ and adding the coefficients of like terms. If we include terms with zero coefficients, we obtain $(n+1)(m+1)$ products, and since the [exponents](../powers/) $i+j$ range from $0$ to $n+m,$ at most $n+m+1$ [monomials](../monomials/) remain after we combine like terms. For example, multiplying $x^2+2x+1$ by $x-2$ gives $3 \cdot 2 = 6$ products:

$$
\begin{align}
(x^2+2x+1)(x-2) &= x^3-2x^2+2x^2-4x+x-2 \\[6pt]
                &= x^3-3x-2
\end{align}
$$

As with [addition and subtraction](../adding-and-subtracting-polynomials/), we illustrate the column method for multiplication by calculating $(x+2)(x+3).$ We multiply $x+3$ first by $x$ and then by $2$ and write the two products on separate lines, aligning terms of the same degree before adding each column:

$$
\begin{array}{rcrrr}
x(x+3) & = & x^2 & +3x & \\[6pt]
2(x+3) & = &     &  2x & +6 \\[6pt]
\hline
(x+2)(x+3) & = & x^2 & +5x & +6
\end{array}
$$


## Algebraic properties

In general, if $R$ is a [commutative ring with identity](../rings/) and $P,Q,S$ are polynomials in $R[x],$ multiplication distributes over addition on both the left and the right, so the following identities hold:

$$ \tag{5}
\begin{align}
P \cdot (Q+S) &= PQ+PS \\[6pt]
(P+Q) \cdot S &= PS+QS
\end{align}
$$

The commutative and associative properties also hold:

$$ \tag{6}
\begin{align}
PQ &= QP \\[6pt]
(PQ) \cdot S &= P \cdot (QS)
\end{align}
$$

The constant polynomial $1$ is the multiplicative identity, since the following equality holds for every $P \in R[x]$:

$$
P \cdot 1 = 1 \cdot P = P \tag{7}
$$

Since the polynomials form an [abelian group](../groups/) under addition, properties $(5),$ $(6)$ and $(7)$ imply that $R[x]$ is a commutative ring with identity. Applying the distributive property $(5)$ twice to the product of two [binomials](../binomials/), we obtain:

$$ \tag{8}
\begin{align}
(a+b)(c+d) &= a(c+d)+b(c+d) \\[6pt]
           &= ac+ad+bc+bd
\end{align}
$$

The acronym FOIL (First, Outer, Inner, Last) summarizes $(8)$ and helps us remember the order of the products: we obtain $ac$ by multiplying the first terms, $ad$ by multiplying the outer terms, $bc$ by multiplying the inner terms and $bd$ by multiplying the last terms. The [FOIL method](../binomials/) applies to the product of two binomials. In other cases, we apply the distributive property directly.

For special cases of $(8),$ such as the square of a binomial and the product of the sum of two terms and their difference, see the entry on [notable products](../notable-products/) and the [binomial theorem](../binomial-theorem/), which gives the expansion of a binomial power of the form $(a+b)^n$ for any nonnegative [integer](../integers/) $n.$

## Polynomials in several variables

To extend $(2)$ to several variables, we add the exponents of each variable separately. We first collect the nonnegative integer exponents into a multi-index $\alpha=(\alpha_1,\dots,\alpha_n)$ and write:

$$x^\alpha=x_1^{\alpha_1}\cdots x_n^{\alpha_n}$$ 

Let $R$ be a commutative ring with identity and consider two polynomials in $R[x_1,\dots,x_n]$ written as finite sums:

$$ \tag{9}
\begin{align}
P &= \sum_{\alpha} a_{\alpha} x^{\alpha} \\[6pt]
Q &= \sum_{\beta} b_{\beta} x^{\beta}
\end{align}
$$

As in $(3),$ we obtain the coefficient of $x^\gamma$ by summing the products $a_\alpha b_\beta$ over all pairs of multi-indices such that $\alpha+\beta=\gamma,$ where we add multi-indices component by component. For the polynomials in $(9)$ we obtain:

$$
P \cdot Q = \sum_{\gamma} \left( \sum_{\alpha+\beta=\gamma} a_{\alpha} b_{\beta} \right) x^{\gamma} \tag{10}
$$

As in the single-variable case, multiplication satisfies properties $(5),$ $(6)$ and $(7).$ Moreover, when $R$ is an [integral domain](../rings/), the total degree of the product of two nonzero polynomials is the sum of their total degrees, as in $(4).$

## Examples

We now work through a few examples of polynomial multiplication, starting with the following polynomials:

$$
\begin{align}
P(x) &= 3x^2 - 2x + 4 \\[6pt]
Q(x) &= x^2 + 1
\end{align}
$$

Using the distributive property $(5),$ we multiply each term of $P(x)$ by $Q(x)$ and add the coefficients of terms of the same degree:

$$ \tag{11}
\begin{align}
P(x)Q(x) &= 3x^2Q(x) - 2xQ(x) + 4Q(x) \\[6pt]
         &= 3x^4 + 3x^2 \\[6pt]
         &\quad - 2x^3 - 2x \\[6pt]
         &\quad + 4x^2 + 4 \\[6pt]
         &= 3x^4 - 2x^3 + 7x^2 - 2x + 4
\end{align}
$$

Next, consider the following polynomials:

$$
\begin{align}
P(x) &= 3x^2 \\[6pt]
Q(x) &= x^3 - 5x^2 + 2x - 7
\end{align}
$$

By $(2),$ we multiply each coefficient of $Q(x)$ by $3$ and increase the exponent of each term by $2$:

$$ \tag{12}
\begin{align}
P(x)Q(x) &= 3x^2(x^3 - 5x^2 + 2x - 7) \\[6pt]
         &= 3x^5 - 15x^4 + 6x^3 - 21x^2
\end{align}
$$

Finally, consider two polynomials in two variables:

$$
\begin{align}
P(x,y) &= x + 2y \\[6pt]
Q(x,y) &= x^2 - xy + y^2
\end{align}
$$

We apply the distributive property as in $(11),$ grouping terms with the same exponents of $x$ and $y$:

$$ \tag{13}
\begin{align}
P(x,y)Q(x,y) &= x(x^2-xy+y^2) + 2y(x^2-xy+y^2) \\[6pt]
             &= x^3 - x^2y + xy^2 \\[6pt]
             &\quad + 2x^2y - 2xy^2 + 2y^3 \\[6pt]
             &= x^3 + x^2y - xy^2 + 2y^3
\end{align}
$$

The monomials $x^2y$ and $xy^2$ both have total degree $3,$ but they are not [like terms](../monomials/) because the exponents of the two variables differ.
