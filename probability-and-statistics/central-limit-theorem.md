---
title: Central Limit Theorem
source: https://algebrica.org/central-limit-theorem/
license: CC BY-NC 4.0
tags:
  - central-limit-theorem
  - expected-value
  - normal-distribution
  - probability
  - sample-mean
  - variance
---
## Statement

Let $X_1,X_2,\ldots$ be independent and identically distributed random variables with mean $\mu$ and finite [variance](../variance-and-covariance-of-a-random-variable/) $\sigma^2\gt 0.$ The central limit theorem states that as $n$ increases, the standardized sum of the first $n$ variables converges in distribution to the [standard normal distribution](../normal-distribution/). The variables may also have a [discrete distribution](../discrete-random-variables/). We write the sum of the first $n$ variables as:

$$S_n=X_1+\cdots+X_n$$

As we know, the [expected value](../mean-or-expected-value-of-a-random-variable/) $E(\cdot)$ is linear, so the mean of the sum is the sum of the means. Since the terms in $S_n$ are independent, their variances also add. This gives:

$$
\begin{align}
E(S_n) &= n\mu \notag \\[6pt]
\mathrm{Var}(S_n) &= n\sigma^2 \tag{1}
\end{align}
$$

To standardize $S_n,$ we therefore subtract $n\mu$ and divide by the [standard deviation](../variance/) $\sigma\sqrt{n}.$ If $\Phi$ denotes the cumulative distribution function of the standard normal distribution, as discussed in the entry on that distribution, the theorem states that the following holds for every $z\in\mathbb{R}$:

$$\lim_{n\to\infty}P\left(\frac{S_n-n\mu}{\sigma\sqrt{n}}\le z\right)=\Phi(z) \tag{2}$$

In practice, $(2)$ lets us approximate probabilities for the sum $S_n$ by those of a normal distribution with the mean and variance in $(1),$ with an error that depends on $n$ and on the distribution of the summands. For example, consider the [sample mean](../arithmetic-mean/):

$$\bar X_n=\frac{S_n}{n}$$

From $(1)$ we obtain a mean of $\mu$ and a variance of $\sigma^2/n.$ Standardizing $\bar X_n$ therefore gives the same variable as in $(2)$:

$$\frac{\bar X_n-\mu}{\sigma/\sqrt{n}}=\frac{S_n-n\mu}{\sigma\sqrt{n}} \tag{3}$$

As an example of how the theorem applies, suppose a courier depot processes $200$ parcels in one shift. Assume that their weights are independent and have the same distribution, with a mean of $12$ kg and a standard deviation of $5$ kg. We want to estimate the probability that the total weight of all $200$ parcels, denoted by $S_{200},$ exceeds $2500$ kg. First, we use $(1)$ to find the mean and standard deviation of the total weight:

$$
\begin{align}
E(S_{200}) &= 200\cdot 12=2400 \notag \\[6pt]
\mathrm{SD}(S_{200}) &= 5\sqrt{200}\approx 70.71 \tag{4}
\end{align}
$$

The threshold of $2500$ kg exceeds the mean by $2500-2400=100$ kg. To express this difference in standard deviations, we divide it by the standard deviation of the total weight in $(4),$ obtaining $100/(5\sqrt{200})=\sqrt{2}\approx 1.41.$ Applying $(2)$ to the right tail gives:

$$
\begin{align}
P(S_{200}\gt 2500)
&\approx 1-\Phi\left(\frac{2500-2400}{5\sqrt{200}}\right) \notag \\[6pt]
&=1-\Phi(\sqrt{2})\approx 0.0786 \tag{5}
\end{align}
$$

From $(5),$ we estimate that the probability of the total weight exceeding $2500$ kg is about $7.9\%.$
