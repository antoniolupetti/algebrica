---
title: Normal Distribution
source: https://algebrica.org/normal-distribution/
license: CC BY-NC 4.0
tags:
  - central-limit-theorem
  - continuous-random-variables
  - expected-value
  - normal-distribution
  - probability
  - probability-density-function
  - standard-normal-distribution
  - statistics
  - variance
---
## Definition

The normal distribution, also called the Gaussian distribution, is a continuous probability distribution for a [continuous random variable](../continuous-random-variables/) $X$ whose values cluster around a central value, with larger deviations occurring less frequently. We write:

$$X \sim \mathcal{N}(\mu, \sigma^{2})\tag{1}$$

A random variable $X$ with this distribution is called normal or Gaussian, and its probability density function is given by:

$$\mathcal{N}(x; \mu, \sigma) = \frac{1}{\sqrt{2\pi}\sigma} e^{-\frac{(x-\mu)^{2}}{2\sigma^{2}}} \tag{2}$$

The [mean](../introduction-to-the-mean/) $\mu\in\mathbb{R}$ determines the center of the curve, while the [standard deviation](../variance/) $\sigma\gt 0$ determines its width, as the figure shows:

![IMG. 1](svg/normal-distribution-1.svg)

The line $x=\mu$ divides the area under the curve into two equal parts. By symmetry, $P(X\lt\mu)=P(X\gt\mu)=1/2.$ The curve has two [inflection points](../maximum-minimum-and-inflection-points/) at the following values of $x$:

$$
\begin{align}
x &= \mu - \sigma \\[6pt]
x &= \mu + \sigma
\end{align}
$$

The density also tends to zero in both tails, so the $x$-axis is a [horizontal asymptote](../asymptotes/). Varying $\mu$ shifts the curve along the horizontal axis without changing its shape. To summarize, the distribution in $(1)$ has mean:

$$E(X) = \mu \tag{3}$$

Its variance is given by:

$$\mathrm{Var}(X) = \sigma^{2} \tag{4}$$

From $(4),$ its standard deviation is:

$$\mathrm{SD}(X) = \sigma \tag{5}$$

As noted above, the area under the curve is one and can be calculated by taking the [improper integral](../improper-integrals/) of the density in $(2)$ over the entire real line:

$$\frac{1}{\sqrt{2\pi}\sigma} \int_{-\infty}^{+\infty} e^{-\frac{(x-\mu)^{2}}{2\sigma^{2}}} \ dx = 1 \tag{6}$$

Integrating the density from $x_0$ to $x_1$ gives the probability that $X$ falls in this interval. In the figure, this probability corresponds to the shaded area:

![IMG. 2](svg/normal-distribution-2.svg)

From $(2)$ we obtain:

$$ \tag{7}
\begin{align}
P(x_0 \lt X \lt x_1) &= \int_{x_0}^{x_1} \mathcal{N}(x; \mu, \sigma) \ dx \\[6pt]
&= \frac{1}{\sqrt{2\pi}\sigma} \int_{x_0}^{x_1} e^{-\frac{(x-\mu)^{2}}{2\sigma^{2}}} \ dx
\end{align}
$$

Since the [normal density](../gaussian-function/) has no elementary [antiderivative](../indefinite-integrals/), the probability in $(7)$ can be approximated by [numerical integration](../numerical-integration/).

## Standard normal distribution

The normal distribution in $(1)$ can be transformed into the standard normal distribution, which has mean $0$ and standard deviation $1.$ This transformation uses the standardized variable $Z,$ defined by:

$$Z = \frac{X - \mu}{\sigma} \tag{8}$$

The inverse of $(8),$ $X=\mu+\sigma Z,$ gives the original value of $X$ directly. Since an affine transformation of a normal variable, such as the one in $(8),$ is itself normal, we can write the distribution of the standardized variable as:

$$Z \sim \mathcal{N}(0,1)\tag{9}$$

For any interval $[x_0, x_1],$ such as the one shown in the figure above, the following integral gives the area under the curve and hence the probability:

$$P(x_0 \lt X \lt x_1) = \frac{1}{\sqrt{2\pi}\sigma} \int_{x_0}^{x_1} e^{-\frac{(x-\mu)^{2}}{2\sigma^{2}}} \ dx \tag{10}$$

Setting $z=(x-\mu)/\sigma$ in the integral in $(10),$ as in $(8),$ gives the following limits of integration:

$$
\begin{align}
z_0 &= \frac{x_0-\mu}{\sigma} \notag \\[6pt]
z_1 &= \frac{x_1-\mu}{\sigma} \tag{11}
\end{align}
$$

Since $dx=\sigma \ dz,$ the factor $\sigma$ cancels with the one in the denominator of $(10),$ giving:

$$\tag{12}
\begin{align}
P(x_0 \lt X \lt x_1)
&= \frac{1}{\sqrt{2\pi}}\int_{z_0}^{z_1} e^{-z^2/2} \ dz \\[12pt]
&= P(z_0 \lt Z \lt z_1)
\end{align}
$$

To calculate the probability in $(12),$ we therefore subtract the cumulative probability at $z_0$ from the cumulative probability at $z_1.$

## Cumulative distribution function

We now introduce the cumulative distribution function to express the cumulative probability used in calculating $(12).$ For the standard normal variable $Z,$ this function is denoted by $\Phi$ and gives, for each $z\in\mathbb{R},$ the probability that $Z$ is less than or equal to $z$:

$$
\begin{align}
\Phi(z) &= P(Z \le z) \notag \\[6pt]
        &= \frac{1}{\sqrt{2\pi}}\int_{-\infty}^{z} e^{-t^2/2} \ dt \tag{13}
\end{align}
$$

In this notation, the probability in $(12)$ is $P(z_0\lt Z\lt z_1)=\Phi(z_1)-\Phi(z_0).$

To write the integral in $(13)$ in terms of the error function, recall its definition:

$$\mathrm{erf}(x)=\frac{2}{\sqrt{\pi}}\int_0^x e^{-u^2} \ du \tag{14}$$

As we saw earlier, the integral of the density in $(13)$ from $-\infty$ to $0$ is $1/2,$ and substituting $u=t/\sqrt{2}$ in the integral from $0$ to $z$ puts it in the form of $(14),$ giving:

$$
\begin{align}
\Phi(z) &= \frac{1}{2}+\frac{1}{\sqrt{\pi}}\int_0^{z/\sqrt{2}} e^{-u^2} \ du \notag \\[6pt]
        &= \frac{1}{2}\left(1+\mathrm{erf}\left(\frac{z}{\sqrt{2}}\right)\right) \tag{15}
\end{align}
$$

At $z=0,$ equation $(15)$ gives $\Phi(0)=1/2,$ and by symmetry the area to the left of $-z$ equals the area to the right of $z,$ so:

$$\Phi(-z)=1-\Phi(z) \tag{16}$$

Identity $(16)$ is important because it allows us to use a [standard normal table](../standard-normal-z-table/) even when it lists values only for $z\ge 0.$ In general, for a variable $X\sim\mathcal{N}(\mu,\sigma^2),$ we can standardize the threshold $x$ as in $(8)$ and read off the corresponding cumulative probability, given by:

$$P(X\le x)=\Phi\left(\frac{x-\mu}{\sigma}\right) \tag{17}$$

## Quantiles

In $(17)$ we obtained the cumulative probability from a given threshold, but in some problems the probability $\alpha\in(0,1)$ is known and we seek the threshold, which is given by the inverse of $\Phi$:

$$z_\alpha=\Phi^{-1}(\alpha)$$

This threshold is called the $\alpha$-quantile of the standard normal distribution and satisfies:

$$P(Z\le z_\alpha)=\Phi(z_\alpha)=\alpha \tag{18}$$

In practice, the quantile $z_\alpha$ is the argument corresponding to the value $\alpha$ in a table of $\Phi.$ The following [quantiles](../median-and-quantiles/) are among those most commonly used in interval estimation:

| $\alpha$   | $0.90$ | $0.95$  | $0.975$ | $0.99$ | $0.995$ |
| ---------- | ------ | ------- | ------- | ------ | ------- |
| $z_\alpha$ | $1.28$ | $1.645$ | $1.96$  | $2.33$ | $2.58$  |

For example, we can use the table to find the value $t\ge 0$ for which the interval $[-t,t]$ contains $95\%$ of the probability. Again using the symmetry in $(16),$ we have:

$$
\begin{align}
P(|Z|\le t) &= \Phi(t)-\Phi(-t) \notag \\[6pt]
            &= 2\Phi(t)-1 \tag{19}
\end{align}
$$

Setting $2\Phi(t)-1=0.95$ in $(19)$ gives $\Phi(t)=0.975,$ and looking up this value in the table gives $t=z_{0.975}\approx 1.96.$

## Three-sigma rule

We now consider the three-sigma rule, which follows by setting $t=1,2,3$ in $(19)$ to obtain the probabilities that a normal variable $X$ lies within one, two, or three standard deviations of its mean.

![IMG. 3](svg/normal-distribution-3.svg)

In the figure, the areas under the curve can be read from the mean outward:

+ The interval $[\mu-\sigma,\mu+\sigma]$ contains about $68\%$ of the probability, split by symmetry into two areas of about $34.1\%$ each.
+ Extending the interval to $\mu\pm2\sigma$ adds about $13.6\%$ on each side, bringing the total probability to about $95\%.$
+ Extending it to $\mu\pm3\sigma$ adds about $2.1\%$ more on each side, bringing the total to about $99.7\%.$

These percentages are given by the following standard normal probabilities:

$$
\begin{align}
P(|Z|\le 1) &= 2\Phi(1)-1 \approx 68.27\% \\[6pt]
P(|Z|\le 2) &= 2\Phi(2)-1 \approx 95.45\% \\[6pt]
P(|Z|\le 3) &= 2\Phi(3)-1 \approx 99.73\%
\end{align}
$$

Beyond three standard deviations from the mean, about $0.3\%$ of the probability remains, split equally between the two tails. In some problems this probability is negligible.

The normal distribution can also approximate a [discrete distribution](../discrete-random-variables/). For example, a [binomial variable](../binomial-distribution/) is the sum of $n$ independent [Bernoulli variables](../bernoulli-distribution/) with the same probability of success $p.$ By the [central limit theorem](../central-limit-theorem/), if $0\lt p\lt 1$ is fixed and $n$ increases, the standardized binomial distribution converges in distribution to the standard normal.
