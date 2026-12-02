---
title: Dirichlet Function
source: https://algebrica.org/dirichlet-function/
license: CC BY-NC 4.0
tags:
  - differentiability
  - discontinuity
  - lebesgue-integration
  - riemann-integrability
---
## Definition

The Dirichlet function $D : \mathbb{R} \to \{0, 1\}$ is the indicator function $\mathbf{1}_{\mathbb{Q}}$ of the set of [rational numbers](../rational-numbers/). Recall that the indicator function of a [set](../sets/) $A,$ denoted by $\mathbf{1}_A,$ takes the value $1$ when $x$ belongs to $A$ and $0$ otherwise. The Dirichlet function therefore takes the value $1$ when $x$ is rational and $0$ when $x$ is [irrational](../irrational-numbers/). Formally, its definition is:

$$ \tag{1}
D(x) = \mathbf{1}_{\mathbb{Q}}(x) =
\begin{cases}
1 & \text{if } x \in \mathbb{Q} \\[6pt]
0 & \text{if } x \in \mathbb{R} \setminus \mathbb{Q}
\end{cases}
$$

The function defined by $(1)$ has the following properties:

+ Its [domain](../determining-the-domain-of-a-function/) is all of $\mathbb{R}$
+ Its range is the set $\{0, 1\}$
+ The function is bounded, with $0 \leq D(x) \leq 1$ for every $x \in \mathbb{R}$
+ The function is [even](../even-and-odd-functions/), so $D(-x) = D(x).$

Definition $(1)$ also determines the [periods](../functions/) of $D.$ If $r$ is rational, then $x+r$ is rational if and only if $x$ is rational, so the following identity holds for every $x$:

$$D(x+r)=D(x) \tag{2}$$ 
Conversely, if $r$ is a period, setting $x=0$ in $(2)$ gives the following equality, which implies that $r$ is rational:

$$D(r)=D(0)=1$$

The periods of the function are therefore precisely the nonzero rational numbers, and it has no fundamental period because a fundamental period is by definition the smallest positive period, whereas every rational number $r \gt 0$ gives another rational number $r/2$ satisfying $0 \lt r/2 \lt r.$

To examine the [continuity](../continuous-functions/) of $D,$ fix a point $x_0 \in \mathbb{R}.$ Since the rational and irrational numbers are both [dense](../topology-of-the-real-line/) in the [real line](../real-numbers/), the function takes both values in $(1)$ in every neighborhood of $x_0.$ Thus, for every $\delta \gt 0$ we can choose a point $x$ satisfying both conditions:

$$
\begin{gathered}
0 \lt |x-x_0| \lt \delta \\[6pt]
|D(x)-D(x_0)| = 1
\end{gathered} \tag{3}
$$

If $D$ were continuous at $x_0,$ then for every $\varepsilon \gt 0$ we could choose a neighborhood of $x_0$ in which the following inequality holds for every point $x$:

$$|D(x)-D(x_0)| \lt \varepsilon$$

We choose $\varepsilon=1/2$ because it is smaller than the difference of $1$ that occurs in every neighborhood by $(3),$ and observe that however small we make $\delta,$ the neighborhood contains a point $x$ satisfying:

$$
|D(x)-D(x_0)| = 1 \gt \frac{1}{2} = \varepsilon \tag{4}
$$

Inequality $(4)$ contradicts the condition for continuity at $x_0,$ and since $x_0$ is arbitrary, we conclude that $D$ is [discontinuous everywhere](../discontinuities-of-real-functions/) and hence nowhere [differentiable](../derivatives/). The same argument shows that the [limit](../limits/) of $D(x)$ as $x \to x_0$ fails to exist at every point $x_0,$ because the function is always $1$ along the rationals and always $0$ along the irrationals.

Although it is discontinuous at every point, the Dirichlet function can also be obtained from continuous functions by taking two successive limits:

$$D(x) = \lim_{k \to \infty} \lim_{j \to \infty} \cos^{2j}(k!\pi x) \tag{5}$$

Equation $(5)$ shows that the Dirichlet function can be obtained from continuous functions by taking two successive [pointwise limits](../sequence-of-functions/). A single pointwise limit would give a function of Baire class one, whose points of continuity form a dense set in $\mathbb{R}.$ Since $D$ is discontinuous everywhere, its Baire class is exactly two.

## Riemann and Lebesgue integrability

To see how the density of the rational and irrational numbers, already used to prove that $D$ is discontinuous, determines the [Darboux sums](../definite-integrals/), consider a partition $P$ of $[a,b]$ with $a \lt b.$ On each [subinterval](../intervals/), $D$ takes both values in $(1),$ so its minimum is $0$ and its maximum is $1.$ Multiplying each [minimum or maximum](../supremum-and-infimum/) by the length of the corresponding subinterval and summing the products gives:

$$
\begin{align}
L(D,P) &= 0 \notag \\[6pt]
U(D,P) &= b-a \tag{6}
\end{align}
$$

By the [Darboux criterion](../riemann-integrability-criteria/), $D$ would be Riemann integrable if the difference between the two sums could be made arbitrarily small, but $(6)$ shows that this difference is $b-a \gt 0$ for every partition, so $D$ is not Riemann integrable on $[a,b].$

The function $D$ is, however, Lebesgue integrable because the points at which it equals $1$ form a [countable](../cardinality-and-countable-sets/) set and therefore have measure zero. Since the integral of the indicator function of a set equals the measure of that set, integrating over any measurable set $E \subseteq \mathbb{R}$ amounts to finding the measure of the rational numbers in $E.$ Thus, denoting Lebesgue measure by $\lambda,$ we obtain the following equality:

$$
\int_E D(x) \ d\lambda = \lambda(E \cap \mathbb{Q}) = 0 \tag{7}
$$

Taking $E=\mathbb{R}$ in $(7)$ shows that $D$ is Lebesgue integrable on the entire real line as well.
