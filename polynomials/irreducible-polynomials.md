---
title: Irreducible Polynomials
source: https://algebrica.org/irreducible-polynomials/
license: CC BY-NC 4.0
tags:
  - coefficient-field
  - factor-theorem
  - irreducible-polynomial
  - polynomial-factorization
  - polynomial-root
---

## Definition

A [polynomial](../polynomials/) $P(x)$ of positive degree with coefficients in a [field](../fields/) $\mathbb{F}$ is said to be irreducible over $\mathbb{F}$ if it cannot be written as a product of two polynomials of positive degree with coefficients in the same field. The reason for requiring the coefficients to lie in the same field is as follows. Consider, for example, the following polynomial:

$$2x^2-1 \tag{1}$$

We know that factoring a quadratic polynomial requires two linear factors because the degrees of the factors add up. If both factors had [rational](../rational-numbers/) coefficients, the [roots](../roots-of-a-polynomial/) of $2x^2-1$ would also be rational. However, solving the equation $2x^2-1=0$ gives two [irrational](../irrational-numbers/) roots:

$$x_{1,2}=\pm\frac{\sqrt{2}}{2}\tag{2}$$

The polynomial in $(1)$ is therefore irreducible over $\mathbb{Q},$ whereas over $\mathbb{R}$ it admits the following [factorization](../unique-factorization-of-polynomials/):

$$
\begin{align}
2x^2-1 &= 2\left(x-\frac{\sqrt{2}}{2}\right)\left(x+\frac{\sqrt{2}}{2}\right) \tag{3}
\end{align}
$$

The factorization in $(3)$ is complete because every linear polynomial is irreducible. Indeed, the [product of two polynomials](../multiplying-polynomials/) of positive degree has degree at least $2.$ We now prove that a polynomial of degree two or three is irreducible over $\mathbb{F}$ if and only if it has no roots in $\mathbb{F}.$ If $r\in\mathbb{F}$ is a root of $P,$ the factor theorem discussed in the article on [polynomial division](../polynomial-division/) allows us to write:

$$
\begin{align}
P(x) &= (x-r)Q(x) \tag{4}
\end{align}
$$

Since the quotient $Q$ in $(4)$ has degree $\deg P-1,$ both factors have positive degree and hence $P$ is reducible. Conversely, if $P$ is reducible, at least one of the two factors must be linear. Indeed, if both had degree at least $2,$ we would have $\deg P\geq 2+2=4,$ contrary to our assumption. The linear factor has the form $ax+b$ with $a\neq 0,$ so $-b/a$ is a root of $P$ in $\mathbb{F}.$ We apply the criterion we have just proved to the following polynomial:

$$x^3-2 \tag{5}$$

By the [rational root theorem](../synthetic-division/), since the leading coefficient in $(5)$ is $1,$ the only possible rational roots are the integer divisors of $-2,$ namely $1,-1,2$ and $-2,$ but none of these numbers equals $2$ when cubed, so $x^3-2$ is irreducible over $\mathbb{Q}.$ One important point to remember is that for polynomials of degree four or higher, the absence of roots in the field is no longer sufficient to guarantee irreducibility. Consider, for example, the polynomial:

$$x^4+x^2+1\tag{6}$$

Adding and subtracting $x^2$ in $(6)$ gives the following [difference of squares](../notable-products/):

$$
\begin{align}
x^4+x^2+1 &= (x^2+1)^2-x^2 \notag \\[6pt]
           &= (x^2+x+1)(x^2-x+1) \tag{7}
\end{align}
$$

Both factors in $(7)$ have [discriminant](../quadratic-formula/) $-3$ and are therefore irreducible over $\mathbb{R}.$ Thus the polynomial in $(6)$ is reducible over $\mathbb{R}$ even though it has no real roots.

- - -

We now prove that the only irreducible polynomials over $\mathbb{C}$ are linear polynomials, whereas over $\mathbb{R}$ the irreducible polynomials also include quadratic polynomials with negative discriminant. By the [fundamental theorem of algebra](../roots-of-a-polynomial/), every polynomial of positive degree with complex coefficients has at least one complex root. If the degree is greater than one, we can therefore use $(4)$ to write the polynomial as a product of two factors of positive degree in $\mathbb{C}[x].$

If the coefficients are real and the degree is greater than two, a single real root suffices to reach the same conclusion in $\mathbb{R}[x].$ If there are no real roots, each root $z=\alpha+i\beta$ has a [complex conjugate](../complex-numbers/) $\overline{z}$ that is also a root. Since the two roots are distinct, the corresponding linear factors are [coprime](../greatest-common-divisor-of-polynomials/) and their product divides $P.$ Expanding the product gives a polynomial with real coefficients:

$$
\begin{align}
(x-z)(x-\overline{z}) &= (x-\alpha)^2+\beta^2 \tag{8}
\end{align}
$$

Dividing $P$ by the polynomial in $(8)$ gives a quotient with real coefficients of degree $\deg P-2\gt 0,$ so $P$ is reducible in this case as well, which completes the proof.

## Examples

We write the following polynomial as a product of irreducible factors over $\mathbb{R}$ and $\mathbb{C}:$

$$P(x)=x^3+x^2+x+1 \tag{9}$$

Since the terms in $(9)$ are consecutive powers of $x,$ multiplying by $x-1$ gives:

$$
\begin{align}
(x-1)P(x) &= x^4-1 \notag \\[6pt]
           &= (x-1)(x+1)(x^2+1) \tag{10}
\end{align}
$$

Cancelling the factor $x-1$ in $(10)$ then gives:

$$P(x)=(x+1)(x^2+1) \tag{11}$$

The factorization we have just obtained is complete over $\mathbb{R}$ because $x^2+1$ has negative discriminant. To find the roots of $P$ in $\mathbb{C},$ we return to the first identity in $(10):$

$$(x-1)P(x)=x^4-1 \tag{12}$$

The [solutions](../roots-of-unity/) of $x^4=1$ are $1,$ $-1,$ $i$ and $-i.$ At $x=1$ only the factor $x-1$ vanishes because $P(1)=4.$ For each of the other three solutions, the factor $x-1$ is nonzero, so $P(x)$ must vanish. The [factor theorem](../polynomial-division/) therefore gives the following factorization over $\mathbb{C}:$

$$P(x)=(x+1)(x-i)(x+i) \tag{13}$$

- - -

We now examine how the factorization into irreducible factors changes with the field of coefficients. Consider the following polynomial:

$$Q(x)=x^4+1 \tag{14}$$

Over $\mathbb{R}$ we add and subtract $2x^2$ in $(14)$ to [complete the square](../completing-the-square/) and obtain a difference of squares:

$$
\begin{align}
Q(x) &= x^4+2x^2+1-2x^2 \notag \\[6pt]
     &= (x^2+1)^2-(\sqrt{2}x)^2 \notag \\[6pt]
     &= (x^2-\sqrt{2}x+1)(x^2+\sqrt{2}x+1) \tag{15}
\end{align}
$$

Both factors in $(15)$ have discriminant $2-4=-2$ and are therefore irreducible over $\mathbb{R}.$ To factor them over $\mathbb{C}$ we solve the two [quadratic equations](../quadratic-equations-with-complex-solutions/) and obtain the following roots:

$$
\begin{align}
x^2-\sqrt{2}x+1=0 &\implies x_{1,2}=\frac{\sqrt{2}\pm i\sqrt{2}}{2} \notag \\[6pt]
x^2+\sqrt{2}x+1=0 &\implies x_{3,4}=\frac{-\sqrt{2}\pm i\sqrt{2}}{2} \tag{16}
\end{align}
$$

Each of the four roots in $(16)$ corresponds to a linear factor, so over $\mathbb{C}$ we obtain:

$$Q(x)=(x-x_1)(x-x_2)(x-x_3)(x-x_4) \tag{17}$$

It remains to determine whether $Q$ is reducible over $\mathbb{Q}.$ If it were, we could write it as a product of two monic polynomials of positive degree with rational coefficients because $Q$ is monic. Since $Q$ has no real roots, it cannot have a linear factor. The degrees add up to $4,$ so both factors would be quadratic and, having no real roots, would be irreducible over $\mathbb{R}.$ By the [unique factorization theorem](../unique-factorization-of-polynomials/), the two factors would have to coincide, up to order, with those in $(15).$ In both factors, however, the coefficient of $x$ is irrational, so $Q$ is irreducible over $\mathbb{Q}.$
