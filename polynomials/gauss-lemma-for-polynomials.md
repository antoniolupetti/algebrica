---
title: Gauss's Lemma for Polynomials
source: https://algebrica.org/gauss-lemma-for-polynomials/
license: CC BY-NC 4.0
tags:
  - gauss-lemma
  - integer-polynomial
  - irreducible-polynomial
  - polynomial-content
  - polynomial-factorization
  - primitive-polynomial
---

## Definition

Gauss's lemma states that the product of two primitive [polynomials](../polynomials/) with integer coefficients is primitive. A nonzero polynomial with integer coefficients is primitive if the [greatest common divisor](../greatest-common-divisor/) of its coefficients is $1.$ In general, the positive greatest common divisor of the coefficients of a nonzero polynomial $A\in\mathbb{Z}[x]$ is called the content of $A$ and is denoted by $c(A).$ Dividing all the coefficients by $c(A)$ gives a primitive polynomial $A_0,$ called the primitive part of $A$ (not to be confused with [antiderivatives](../indefinite-integrals/) in integration problems). For example, since the greatest common divisor of $12,$ $10$ and $2$ is $2,$ we can write:

$$
\begin{align}
A(x) &= 12x^2+10x+2 \notag \\[6pt]
     &= 2(6x^2+5x+1) \tag{1}
\end{align}
$$

In $(1)$ the content is $2$ and the primitive part is $6x^2+5x+1.$ To prove the lemma, let $A$ and $B$ be two primitive polynomials in $\mathbb{Z}[x]$ (recall that $\mathbb{Z}[x]$ is the [ring](../rings/) of polynomials in the variable $x$ with integer coefficients). Suppose for the sake of contradiction that $c(AB)\gt 1.$ Then some prime number $p$ would divide $c(AB)$ and hence every coefficient of $AB.$ We now reduce the coefficients of both polynomials [modulo](../modulo-operator/) $p,$ replacing each coefficient by its residue class in the [field](../fields/) $\mathbb{F}_p.$ Since $A$ and $B$ are primitive, each has at least one coefficient that is not divisible by $p,$ so their reductions, which we denote by $\overline{A}$ and $\overline{B},$ are both nonzero. Since reduction modulo $p$ preserves sums and products, our assumption gives:

$$
\begin{align}
\overline{A}\overline{B} &= \overline{AB}=0 \tag{2}
\end{align}
$$

Equation $(2)$ is impossible because the product of the leading coefficients of $\overline{A}$ and $\overline{B}$ is nonzero in $\mathbb{F}_p,$ so no prime divides all the coefficients of $AB,$ which proves the lemma. The lemma allows us to compute the content of a product even when the two polynomials are not necessarily primitive. For two nonzero polynomials $A$ and $B$ with integer coefficients, we obtain:

$$
\begin{align}
AB &= (c(A)A_0)(c(B)B_0)=c(A)c(B)A_0B_0 \tag{3}
\end{align}
$$

By Gauss's lemma, $A_0B_0$ is primitive, so $c(AB)=c(A)c(B).$ Consider, for example, the following primitive polynomials:

$$
\begin{align}
A(x) &= 2x+3 \notag \\[6pt]
B(x) &= 3x+2 \notag
\end{align}
$$

By Gauss's lemma, we know even before [multiplying the polynomials](../multiplying-polynomials/) that their product will be primitive, and indeed we obtain:

$$(2x+3)(3x+2)=6x^2+13x+6 \tag{4}$$

In $(4)$ the greatest common divisor of $6,$ $13$ and $6$ is $1,$ so the product $6x^2+13x+6$ is primitive.

- - -

When studying the [factorization of a polynomial](../unique-factorization-of-polynomials/) with integer coefficients, it is often convenient to work with rational coefficients because in $\mathbb{Q}[x]$ we can perform [Euclidean division](../polynomial-division/) by any nonzero polynomial. We must first determine, however, whether a primitive irreducible polynomial can become reducible when we pass from $\mathbb{Z}$ to $\mathbb{Q}.$ Gauss's lemma rules out precisely this possibility. In fact, we can prove that a primitive polynomial $P$ of positive degree is irreducible in $\mathbb{Z}[x]$ if and only if it is irreducible in $\mathbb{Q}[x].$

We begin by observing that the only units in $\mathbb{Z}[x]$ are $1$ and $-1.$ Since $P$ is primitive, no other integer constant divides $P,$ so a nontrivial factorization in $\mathbb{Z}[x]$ has two factors of positive degree and is also valid in $\mathbb{Q}[x].$ Conversely, suppose that $P=FG,$ where $F$ and $G$ have positive degree and rational coefficients, and choose two positive [integers](../integers/) $m$ and $n$ that clear the denominators of $F$ and $G,$ respectively. Setting $A=mF$ and $B=nG,$ we obtain from $(3)$:

$$
\begin{align}
mnP &= AB=c(A)c(B)A_0B_0 \tag{5}
\end{align}
$$

Since $P$ and $A_0B_0$ are primitive, comparing the contents of the two sides of $(5)$ gives:

$$mn=c(A)c(B) \tag{6}$$

Dividing $(5)$ by $mn$ and using $(6)$ gives $P=A_0B_0,$ where both factors have integer coefficients and the same degrees as $F$ and $G,$ respectively, which completes the proof of the equivalence.

We apply the procedure just described to the primitive part of the polynomial in $(1).$ To find its [roots](../roots-of-a-polynomial/), we solve the equation:

$$6x^2+5x+1=0$$

The [quadratic formula](../quadratic-formula/) gives:

$$
\begin{align}
x_{1,2} &= \frac{-5\pm\sqrt{5^2-4\cdot 6\cdot 1}}{2\cdot 6} \notag \\[6pt]
        &= \frac{-5\pm 1}{12} \tag{7}
\end{align}
$$

The solutions are:

$$
\begin{align}
x_1 &= -\frac{4}{12}=-\frac{1}{3} \notag \\[6pt]
x_2 &= -\frac{6}{12}=-\frac{1}{2} \tag{8}
\end{align}
$$

Each root $x_i$ in $(8)$ corresponds to the monic factor $x-x_i,$ so the two factors are:

$$
\begin{align}
x-x_1 &= x+\frac{1}{3} \notag \\[6pt]
x-x_2 &= x+\frac{1}{2} \tag{9}
\end{align}
$$

Since the leading coefficient $6$ is the product of the two denominators, we can use it to obtain a factorization in $\mathbb{Z}[x]$ as follows:

$$
\begin{align}
6x^2+5x+1 &= 6\left(x+\frac{1}{3}\right)\left(x+\frac{1}{2}\right) \notag \\[6pt]
           &= (3x+1)(2x+1) \tag{10}
\end{align}
$$

The factors $3x+1$ and $2x+1$ are thus irreducible in $\mathbb{Q}[x]$ because they have degree one. Since they are primitive, they are also irreducible in $\mathbb{Z}[x].$
