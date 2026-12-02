---
title: Telescoping Series
source: https://algebrica.org/telescoping-series/
license: CC BY-NC 4.0
tags:
  - partial-fractions
  - partial-sums
  - series
  - telescoping-series
---
## Definition

Consider a [series](../series/) of the following form:

$$\sum_{k=1}^{\infty} a_k \tag{1}$$

The series $(1)$ is called a telescoping series if its general term can be written as the difference between two consecutive terms of an auxiliary [sequence](../sequences/) $\{b_k\}$ as follows:

$$
a_k = b_k - b_{k+1} \tag{2}
$$

For example, the following series is telescoping:

$$\sum_{k=1}^{\infty} 2^{-k}$$

Indeed, if we set $b_k = 2^{1-k},$ we can write its general term in the form $(2):$

$$
\frac{1}{2^k} = \frac{1}{2^{k-1}} - \frac{1}{2^k} = b_k - b_{k+1}
$$

Now consider the partial sum $S_n$ obtained from $(2):$

$$S_n = \sum_{k=1}^{n} (b_k - b_{k+1}) \tag{3}$$

In $(3),$ each term from $b_2$ to $b_n$ appears with a minus sign in one summand and a plus sign in the next, so these terms cancel in pairs. Equation $(3)$ therefore gives:

$$ \tag{4}
\begin{align}
S_n &= (b_1 - b_2) + (b_2 - b_3) + \dots + (b_n - b_{n+1}) \notag \\[6pt]
    &= b_1 - b_{n+1}
\end{align}
$$

Since $b_1$ is constant, it follows from $(4)$ that the partial sums have a [finite limit](../convergent-and-divergent-sequences/) if and only if the sequence $\{b_n\}$ converges. If we denote its limit by $L,$ we can express the sum of the series as follows:

$$
\begin{align}
\sum_{k=1}^{\infty} (b_k - b_{k+1}) &= \lim_{n \to \infty} S_n \notag \\[6pt]
&= \lim_{n \to \infty} (b_1 - b_{n+1}) = b_1 - L \tag{5}
\end{align}
$$

The intermediate terms cancel in every partial sum, even when the series diverges.

Consider, for example, the sum of the first $99$ terms of Mengoli's series:

$$\sum_{k=1}^{\infty} \frac{1}{k(k+1)} \tag{6}$$

We can write this partial sum as follows:

$$
S_{99} = \frac{1}{1 \cdot 2} + \frac{1}{2 \cdot 3} + \dots + \frac{1}{99 \cdot 100}
$$

To write the general term in the form $(2),$ observe that the two factors in the denominator of each summand differ by one. We can therefore replace the numerator $1$ with $(k+1)-k$ and split the expression into two fractions:

$$
\begin{align}
\frac{1}{k(k+1)} &= \frac{(k+1)-k}{k(k+1)} \notag \\[6pt]
&= \frac{1}{k} - \frac{1}{k+1} \tag{7}
\end{align}
$$

Equation $(7)$ shows that $b_k = 1/k,$ so $(4)$ gives $S_n = 1 - 1/(n+1).$ For the first $99$ terms, this gives:

$$
S_{99} = 1 - \frac{1}{100} = \frac{99}{100} \tag{8}
$$

Since $1/(n+1)$ tends to zero as $n \to \infty,$ taking the limit of the partial sums shows that the series $(6)$ converges to $1$:

$$
\begin{align}
\sum_{k=1}^{\infty} \frac{1}{k(k+1)} &= \lim_{n \to \infty} S_n \notag \\[6pt]
&= \lim_{n \to \infty} \left(1 - \frac{1}{n+1}\right) = 1 \tag{9}
\end{align}
$$

The convergence of Mengoli's series $(6)$ allows us to apply the [comparison test](../series-with-positive-terms/). Suppose that the following inequalities hold for all sufficiently large $k$:

$$0 \leq a_k \leq \frac{1}{k(k+1)}$$

By the comparison test, the series $\sum_{k=1}^{\infty} a_k$ also converges.

## Terms whose indices differ by a fixed integer

For the series $(6),$ we saw that the decomposition $(7)$ gives a difference between consecutive terms with indices $k$ and $k+1.$ More generally, fix an integer $p \geq 1,$ and consider the case where the indices differ by $p.$ We can express this generalization of $(2)$ as follows:

$$
a_k = b_k - b_{k+p} \tag{10}
$$

In the sum of the first $n$ terms of $(10),$ the term $b_{k+p}$ appears with a minus sign in the $k$th summand and a plus sign in the summand with index $k+p$ whenever $k+p \leq n.$ When $n \geq p,$ the first $p$ terms remain with a plus sign and the last $p$ with a minus sign after cancellation, so the partial sum becomes:

$$
\begin{align}
S_n &= \sum_{j=1}^{n} b_j - \sum_{j=p+1}^{n+p} b_j \notag \\[6pt]
    &= \sum_{j=1}^{p} b_j - \sum_{j=1}^{p} b_{n+j} \tag{11}
\end{align}
$$

Since the first sum in $(11)$ is constant, the series converges if and only if the second sum has a finite limit. In particular, if $b_n \to L,$ each of its $p$ terms tends to $L,$ and we obtain:

$$
\sum_{k=1}^{\infty} (b_k - b_{k+p}) = \sum_{j=1}^{p} b_j - pL \tag{12}
$$

For example, if we replace $k+1$ with $k+2$ in the denominator in $(6),$ the two factors differ by two, and since $(k+2)-k=2,$ the [partial fraction decomposition](../partial-fraction-decomposition/) becomes:

$$
\frac{1}{k(k+2)} = \frac{1}{2}\left(\frac{1}{k} - \frac{1}{k+2}\right) \tag{13}
$$

Factoring out $1/2$ as in $(13)$ allows us to apply $(12)$ with $p=2$ and $b_k=1/k,$ so, since $b_k \to 0,$ only $b_1$ and $b_2$ contribute to the sum:

$$
\begin{align}
\sum_{k=1}^{\infty} \frac{1}{k(k+2)} &= \frac{1}{2}(b_1+b_2) \notag \\[6pt]
&= \frac{1}{2}\left(1+\frac{1}{2}\right) = \frac{3}{4} \tag{14}
\end{align}
$$

- - -

We now consider how to calculate a partial sum when the general term contains a [factorial](../factorial/). Take, for example, the following sum:

$$
S_n = \sum_{k=1}^{n} (k^2+1)k!
$$

As in $(13),$ we want to express each summand as a difference, this time using the following relation between consecutive factorials:

$$
(k+1)k! = (k+1)!
$$

To obtain the product on the left, we rewrite the coefficient of $k!$ as follows:

$$
\begin{align}
(k^2+1)k! &= \bigl[k(k+1)-(k-1)\bigr]k! \notag \\[6pt]
&= k(k+1)!-(k-1)k! \tag{15}
\end{align}
$$

If we set $c_k=(k-1)k!,$ the difference in $(15)$ becomes $c_{k+1}-c_k.$ When we sum from $1$ to $n,$ the intermediate terms cancel, and since $c_1=0,$ we obtain:

$$
\begin{align}
S_n &= \sum_{k=1}^{n}(c_{k+1}-c_k) \notag \\[6pt]
&= c_{n+1}-c_1 = n(n+1)! \tag{16}
\end{align}
$$

It follows from $(16)$ that $S_n \to +\infty$ as $n \to \infty,$ so the series diverges.

## Telescoping products

As we saw in the sum $(16),$ the intermediate terms cancel because they appear with opposite signs. A similar cancellation occurs in a product when the same factors appear in the numerator and denominator. For example, for $N \geq 2,$ let us calculate the following partial product:

$$
P_N = \prod_{k=2}^{N} \frac{k^2}{k^2-1} \tag{17}
$$

Factoring the [difference of squares](../notable-products/) in the denominator in $(17)$ allows us to express each factor as a product of two ratios:

$$
\frac{k^2}{k^2-1} = \frac{k}{k-1} \cdot \frac{k}{k+1} \tag{18}
$$

Grouping the ratios in $(18)$ into two products, we see that in the first product each numerator cancels with the next denominator, while in the second each denominator cancels with the next numerator:

$$
\begin{align}
\prod_{k=2}^{N} \frac{k}{k-1}
&= \frac{2}{1} \cdot \frac{3}{2} \cdots \frac{N}{N-1} = N \notag \\[6pt]
\prod_{k=2}^{N} \frac{k}{k+1}
&= \frac{2}{3} \cdot \frac{3}{4} \cdots \frac{N}{N+1} = \frac{2}{N+1} \tag{19}
\end{align}
$$

Multiplying the results in $(19)$ gives $P_N = 2N/(N+1),$ and taking the limit of the partial products gives the value of the infinite product:

$$
\prod_{k=2}^{\infty} \frac{k^2}{k^2-1} = \lim_{N \to \infty} \frac{2N}{N+1} = 2 \tag{20}
$$
