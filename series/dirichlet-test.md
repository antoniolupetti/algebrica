---
title: Dirichlet's Test
source: https://algebrica.org/dirichlet-test/
license: CC BY-NC 4.0
tags:
  - convergence
  - dirichlet-test
  - partial-sums
  - series
  - summation-by-parts
---

## Statement of Dirichlet's test

Dirichlet's test establishes the convergence of a [series](../series/) of the following form:

$$\sum a_n b_n \tag{1}$$

It applies when the partial sums of the coefficients $a_n$ are bounded and the weights $b_n$ [decrease to zero](../monotone-sequences/). The test therefore applies even to series whose terms change sign without the strict alternation required by the [alternating series test](../leibniz-criterion/). To state the test, consider two real [sequences](../sequences/) $(a_n)$ and $(b_n)$ and let $A_n$ denote the sum of the first $n$ terms of $(a_n).$ Suppose that the following condition holds for every $n\geq 1$:

$$b_n \geq b_{n+1}\geq 0 \tag{2}$$

Suppose also that $b_n$ tends to zero:

$$\lim_{n\to\infty}b_n = 0 \tag{3}$$

Finally, suppose that there is a constant $M\gt 0$ such that the following inequality holds for every $n\geq 1$:

$$|A_n| = \left|\sum_{k=1}^{n}a_k\right|\leq M \tag{4}$$

Dirichlet's test states that under hypotheses $(2),$ $(3)$ and $(4),$ the following series converges:

$$
\begin{align}
\sum_{n=1}^{\infty}a_n b_n \tag{5}
\end{align}
$$

Let us apply Dirichlet's test to a series whose terms have the same absolute values as those of the [harmonic series](../harmonic-series/), but in which each pair of positive terms is followed by a pair of negative terms:

$$
\begin{align}
1+\frac12-\frac13-\frac14+\frac15+\frac16-\frac17-\frac18+\cdots \tag{6}
\end{align}
$$

Taking the [absolute value](../absolute-value/) of each term in $(6)$ gives the following sequence of weights:

$$
\begin{align}
(b_n)_{n\geq 1}
&=\left(|1|,\left|\frac12\right|,\left|-\frac13\right|,\left|-\frac14\right|,\ldots\right) \notag \\[6pt]
&=\left(1,\frac12,\frac13,\frac14,\ldots\right) \tag{7}
\end{align}
$$

By $(7),$ the weights $b_n=1/n$ decrease to zero, and since the sign in $(6)$ changes every two terms, the alternating series test does not apply. In this case we can use Dirichlet's test by taking the repeating signs $+1,+1,-1,-1$ as the coefficients $a_n.$ The first four partial sums are:

$$
\begin{align}
A_1 &= 1 \notag \\[6pt]
A_2 &= 1+1=2 \notag \\[6pt]
A_3 &= 1+1-1=1 \notag \\[6pt]
A_4 &= 1+1-1-1=0 \tag{8}
\end{align}
$$

Since every four consecutive coefficients sum to zero, the partial sums cycle through the values in $(8)$ in the same order. Thus $(4)$ holds with $M=2,$ and since the weights $b_n=1/n$ satisfy conditions $(2)$ and $(3),$ Dirichlet's test gives the convergence of $(6).$

- - -

To prove Dirichlet's test, we apply the [Cauchy criterion](../cauchy-convergence-criterion-series/) to the series $(5)$ and show that by taking $p$ sufficiently large we can make the following absolute value arbitrarily small for all $q\geq p$:
$$\left|\sum_{k=p}^{q}a_k b_k\right|$$

First fix $p$ and, for $k\geq p,$ let $C_k$ denote the sum of the terms of $(a_n)$ from index $p$ through index $k.$ Setting $A_0=0$ and $C_{p-1}=0,$ we obtain from $(4)$:

$$
\begin{align}
C_k &= \sum_{j=p}^{k}a_j=A_k-A_{p-1} \notag \\[6pt]
|C_k| &\leq |A_k|+|A_{p-1}|\leq 2M \tag{9}
\end{align}
$$

To use $(9)$ in the sum of products, write each term $a_k$ as the difference $C_k-C_{k-1}.$ Splitting the sum in two and shifting the index in the second sum gives the following formula:

$$
\begin{align}
\sum_{k=p}^{q}a_k b_k
&=\sum_{k=p}^{q}C_k b_k-\sum_{k=p-1}^{q-1}C_k b_{k+1} \notag \\[6pt]
&=C_q b_q+\sum_{k=p}^{q-1}C_k(b_k-b_{k+1}) \tag{10}
\end{align}
$$

In $(10)$ the term with index $p-1$ vanishes because $C_{p-1}=0,$ while for $p\leq k\lt q$ the two terms containing $C_k$ combine to give $C_k(b_k-b_{k+1}).$ By $(2),$ both $b_q$ and the differences $b_k-b_{k+1}$ are nonnegative, so the [triangle inequality](../triangle-inequality/) and the bound $|C_k|\leq 2M$ from $(9)$ give:

$$
\begin{align}
\left|\sum_{k=p}^{q}a_k b_k\right|
&\leq 2M\left(b_q+\sum_{k=p}^{q-1}(b_k-b_{k+1})\right) \notag \\[6pt]
&=2M(b_q+b_p-b_q)=2M b_p \tag{11}
\end{align}
$$

In $(11)$ the sum of the differences [telescopes](../telescoping-series/) to $b_p-b_q.$ Adding $b_q$ leaves $b_p,$ giving the bound $2M b_p.$ Given $\varepsilon\gt 0,$ condition $(3)$ lets us choose $N$ such that $2M b_p\lt\varepsilon$ for every $p\geq N.$ By $(11),$ the absolute value of the sum from $p$ to $q$ is then less than $\varepsilon$ for all $q\geq p\geq N.$ The Cauchy criterion therefore gives the convergence of $(5),$ completing the proof.

## Remainder estimate

Let us now see what $(11)$ tells us about the error when we stop after the term with index $n.$ Let $S$ denote the sum of the series and $S_n$ its partial sum, and set $p=n+1$ in $(11)$ before taking the following limit:

$$
\begin{align}
|S-S_n|
&=\lim_{q\to\infty}\left|\sum_{k=n+1}^{q}a_k b_k\right|
\leq 2M b_{n+1} \tag{12}
\end{align}
$$

The factor $2M$ comes from the bound on the sums $C_k$ in $(9).$ A more precise description of the coefficients can give a smaller upper bound. To see how this works for an alternating series, set:

$$a_k=(-1)^{k-1}$$

Whatever the starting index $p,$ the signs cancel in pairs in a block of even length, while in a block of odd length only the first sign remains. It follows that $|C_k|\leq 1$ for every $k\geq p.$ When the weights $b_k$ satisfy conditions $(2)$ and $(3),$ Dirichlet's test therefore gives the convergence of the alternating series. Moreover, using $1$ in place of $2M$ in $(11)$ and taking the limit as in $(12)$ yields:

$$
\begin{align}
\left|S-\sum_{k=1}^{n}(-1)^{k-1}b_k\right|\leq b_{n+1} \tag{13}
\end{align}
$$

The alternating series remainder estimate $(13)$ shows that the error is at most the absolute value of the first omitted term.

## Example

We use Dirichlet's test to show that the following series converges:

$$
\begin{align}
\sum_{n=1}^{\infty}\frac{\sin n}{n} \tag{14}
\end{align}
$$

Since $(14)$ has the form $(5),$ we set:

$$
\begin{align}
a_n &= \sin n \notag \\[6pt]
b_n &= \frac{1}{n} \notag
\end{align}
$$

The weights $1/n$ are positive and decrease to zero, so conditions $(2)$ and $(3)$ hold. It remains to check that the following partial sums satisfy $(4):$

$$A_n=\sum_{k=1}^{n}\sin k$$

To calculate $A_n,$ we express the sine in terms of a difference of two cosines using the [trigonometric addition and subtraction formulas](../trigonometric-identities/):

$$
\begin{align}
2\sin\left(\tfrac12\right)\sin k
&=\cos\left(k-\tfrac12\right)-\cos\left(k+\tfrac12\right) \tag{15}
\end{align}
$$

When we sum $(15)$ over $k$ from $1$ to $n,$ the cosine with a negative sign at index $k$ cancels with the cosine with a positive sign at the next index, leaving only the first and last terms:

$$
\begin{align}
2\sin\left(\tfrac12\right)A_n
&=\cos\left(\tfrac12\right)-\cos\left(n+\tfrac12\right) \tag{16}
\end{align}
$$

Since the absolute value of every cosine is at most $1$ and $\sin(1/2)\gt 0,$ it follows from $(16)$ that:

$$
\begin{align}
|A_n| &\leq \frac{2}{2\sin(1/2)}
       =\frac{1}{\sin(1/2)} \tag{17}
\end{align}
$$

The upper bound in $(17)$ is independent of $n,$ so $(4)$ also holds and the series $(14)$ converges.
