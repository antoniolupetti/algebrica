---
title: Geometric Series
source: https://algebrica.org/geometric-series/
license: CC BY-NC 4.0
tags:
  - common-ratio
  - convergence
  - geometric-series
  - series
---
## Definition of a geometric series

A geometric series is the sum of the terms of a [geometric sequence](../geometric-sequence/) in which each term after the first is obtained by multiplying the preceding term by a constant $r,$ called the common ratio. If we denote the first term by $a$ and assume that $a,r\in\mathbb{R},$ the series takes the following form:

$$
\sum_{n=0}^{\infty} ar^n = a+ar+ar^2+ar^3+\dots \tag{1}
$$

When $a=0$ in $(1),$ all the terms are zero, so the sum is zero for every $r,$ whereas for $a\ne 0$ the series converges if and only if $|r|\lt 1,$ in which case its sum is:

$$\sum_{n=0}^{\infty} ar^n = \frac{a}{1-r} \tag{2}$$

To derive $(2),$ we set $a=1$ in $(1)$ and compute the [partial sum](../series/) $s_n$ of the first $n+1$ terms:

$$
s_n = \sum_{k=0}^{n} r^k = 1+r+r^2+\dots+r^n \tag{3}
$$

Multiplying both sides of $(3)$ by $r,$ we obtain

$$
r s_n = r+r^2+\dots+r^n+r^{n+1} \tag{4}
$$

Subtracting $(4)$ from $(3),$ we cancel the terms from $r$ through $r^n$ and obtain:

$$(1-r)s_n=1-r^{n+1} \tag{5}$$

For $r\ne 1,$ dividing both sides of $(5)$ by $1-r$ gives the following partial sum:

$$
s_n = \frac{1-r^{n+1}}{1-r} \tag{6}
$$

In the general case $(1),$ we factor out $a$ and apply $(6)$:

$$
\begin{align}
\sum_{k=0}^{n} ar^k &= a\sum_{k=0}^{n} r^k \notag \\[6pt]
&= a\frac{1-r^{n+1}}{1-r} \tag{7}
\end{align}
$$

If $r=1,$ each of the first $n+1$ terms equals $a,$ so their sum is:

$$s_n = (n+1)a$$

Together with $(7),$ this determines the partial sum for every common ratio $r.$

## Convergence, divergence, and oscillation

The partial sums of $(1)$ may [converge to a finite limit](../convergent-and-divergent-sequences/), tend to infinity, or oscillate without approaching a limit. To determine when the series converges, we examine how the limit of its partial sums depends on $r.$ We first assume that $a\ne 0$ and distinguish three cases:

$$
\begin{align}
|r| &\lt 1 \tag{8} \\[6pt]
r &\ge 1 \tag{9} \\[6pt]
r &\le -1 \tag{10}
\end{align}
$$

In case $(8),$ the partial sums in $(7)$ approach a finite limit because $r^{n+1}$ tends to zero, so the series converges to the sum given in $(2)$:

$$
\begin{align}
\sum_{k=0}^{\infty} ar^k
&= \lim_{n\to\infty} a\frac{1-r^{n+1}}{1-r} \notag \\[6pt]
&= \frac{a}{1-r} \notag
\end{align}
$$

In case $(9),$ since $r\ge 1,$ all the terms have the same sign as $a$ and their [absolute values](../absolute-value/) are at least $|a|,$ so the absolute value of the partial sum satisfies the inequality:

$$|s_n|\ge (n+1)|a|\tag{11}$$

By $(11),$ the series diverges to $+\infty$ when $a\gt 0$ and to $-\infty$ when $a\lt 0.$

There are two possibilities in case $(10).$ When $r=-1,$ the terms $a$ and $-a$ cancel in pairs, so the even-indexed partial sums equal $a$ and the odd-indexed partial sums are zero. When $r\lt -1,$ the factor $r^{n+1}$ alternates in sign and grows without bound in absolute value. It follows from $(7)$ that if $a\gt 0,$ the even-indexed partial sums tend to $+\infty$ and the odd-indexed partial sums tend to $-\infty.$ If $a\lt 0,$ the two limits are reversed. For both $r=-1$ and $r\lt -1,$ the sequence of partial sums $s_n$ has no limit and the series diverges by oscillation.

To see how the partial sums oscillate when $r\lt -1,$ we set $a=1$ and $r=-2$ in $(1)$ to obtain the series:

$$
\sum_{k=0}^{\infty}(-2)^k = 1-2+4-8+16-\dots
$$

Formula $(7)$ gives the partial sum:

$$s_n=\frac{1-(-2)^{n+1}}{3} \tag{12}$$

In $(12),$ the even-indexed partial sums increase toward $+\infty,$ beginning with $1,3,11,\dots,$ while the odd-indexed partial sums decrease toward $-\infty,$ beginning with $-1,-5,-21,\dots.$ Since the two subsequences have different limits, the sequence of partial sums has no limit and the series diverges by oscillation.

- - -

As an example, we compute the sum of the following series:

$$
S = \sum_{n=0}^{\infty} \frac{3^n+4^n}{5^n} \tag{13}
$$

We first split the general term of $(13)$ as follows:

$$
\frac{3^n+4^n}{5^n}
= \left(\frac{3}{5}\right)^n + \left(\frac{4}{5}\right)^n
$$

We can therefore express $(13)$ as the sum of two geometric series, each with first term $1,$ whose common ratios $3/5$ and $4/5$ satisfy $(8),$ so both series converge. To compute $S,$ we apply $(2)$ to each series and use the linearity of summation to add the results, obtaining the sum $15/2$:

$$
\begin{align}
S &= \sum_{n=0}^{\infty}\left(\frac{3}{5}\right)^n
   + \sum_{n=0}^{\infty}\left(\frac{4}{5}\right)^n \notag \\[6pt]
  &= \frac{1}{1-\frac{3}{5}} + \frac{1}{1-\frac{4}{5}} \notag \\[6pt]
  &= \frac{5}{2}+5 = \frac{15}{2} \notag
\end{align}
$$

## Applications of geometric series

Geometric series have several practical applications. For instance, treating the common ratio $r$ in $(2)$ as a variable $x$ gives us a first example of a [power series](../power-series/). In general, a power series centered at $x_0$ has the following form:

$$
\sum_{n=0}^{\infty} c_n(x-x_0)^n \tag{14}
$$

Setting $x_0=0$ and $c_n=1$ for every $n$ in $(14)$ gives the geometric series with first term $1$ and common ratio $x,$ whose sum for $|x|\lt 1$ is given by $(2)$:

$$
\sum_{n=0}^{\infty} x^n = \frac{1}{1-x} \tag{15}
$$

By $(8),$ the interval of convergence of $(15)$ is $(-1,1),$ so its radius of convergence is $1.$ Geometric series are also useful for studying other series by comparison. Suppose we have a series of the form:

$$\sum u_n \tag{16}$$

If $0\le u_n\le Cq^n$ for all sufficiently large $n,$ with $C\gt 0$ and $0\lt q\lt 1,$ then $(16)$ converges by [comparison](../series-with-positive-terms/) with the geometric series $\sum Cq^n.$ This bound underlies the [ratio](../ratio-test-for-series-convergence/) and [root tests](../root-test-for-series-convergence/) discussed in their respective entries. If instead, from some index onward, each term $u_n$ is at least as large as the corresponding term of a divergent geometric series with positive terms, then $\sum u_n$ also diverges to $+\infty.$

Another application of $(2)$ is to express a [repeating decimal](../rational-numbers/) as a fraction in lowest terms. Consider $0.\overline{12},$ where the first block of digits $12$ contributes twelve hundredths and each successive block contributes one hundredth as much as the preceding one. We can express this repeating decimal as the following series:

$$
0.\overline{12} = \frac{12}{100}+\frac{12}{100^2}+\dots
= \sum_{n=1}^{\infty}\frac{12}{100^n} \tag{17}
$$

Series $(17)$ has first term $12/100$ and common ratio $1/100,$ and since the ratio satisfies $(8),$ we can apply $(2)$ to obtain the equivalent fraction $4/33$:

$$
\begin{align}
0.\overline{12}
&= \frac{12/100}{1-1/100} \notag \\[6pt]
&= \frac{12}{99} = \frac{4}{33} \tag{18}
\end{align}
$$

If the repeating block has $m$ digits, each repetition shifts the block $m$ places to the right. The geometric series representing the repeating part therefore has common ratio $10^{-m}.$ Its sum is rational by $(2)$ and remains rational when we add any nonrepeating part, which has finitely many digits.
