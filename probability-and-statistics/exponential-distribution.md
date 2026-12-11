---
title: Exponential Distribution
source: https://algebrica.org/exponential-distribution/
license: CC BY-NC 4.0
tags:
  - continuous-random-variables
  - expected-value
  - exponential-distribution
  - gamma-distribution
  - memoryless-property
  - probability-density-function
  - survival-function
  - variance
---
## Definition

A [continuous random variable](../continuous-random-variables/) $X$ has an exponential distribution with parameter $\lambda \gt 0$ if its probability density is given by:

$$
f(x;\lambda) =
\begin{cases}
\lambda e^{-\lambda x} & \text{if } x \ge 0 \\[6pt]
0 & \text{if } x \lt 0
\end{cases}
\tag{1}
$$

At $x=0,$ the graph of the density starts at its maximum value, $f(0;\lambda)=\lambda.$ As $x$ increases, the density decreases exponentially toward zero:

![IMG. 1](svg/exponential-distribution-1.svg)

To find the area under the curve, we integrate the density $(1)$ from zero to $+\infty$ and obtain a value of 1, just as for the [normal distribution](../normal-distribution/):

$$
\begin{align}
\int_{-\infty}^{+\infty} f(x;\lambda) \ dx
&= \int_0^{+\infty} \lambda e^{-\lambda x} \ dx \notag \\[6pt]
&= \lim_{b\to+\infty}\left(1-e^{-\lambda b}\right) = 1 \tag{2}
\end{align}
$$

If customers arrive at a service counter according to a [Poisson process](../poisson-distribution/) with constant rate $\lambda,$ the density $(1)$ describes the waiting time between consecutive arrivals, and $\lambda$ is the mean number of arrivals per unit time. The same model describes the lifetime of a light bulb, or of a component more generally, if its instantaneous failure rate is assumed to be constant and equal to $\lambda.$ In both examples, the mean waiting time is the reciprocal of the rate $\lambda,$ so the [mean](../mean-or-expected-value-of-a-random-variable/) of an exponential distribution is given by:

$$\mu = E(X) = \frac{1}{\lambda} \tag{3}$$

To prove $(3),$ recall that the mean of a continuous random variable $X$ with density $f$ is obtained by integrating the product of $x$ and $f(x):$

$$\mu = E(X) = \int_{-\infty}^{+\infty} x f(x) \ dx$$

Since the exponential density in $(1)$ is zero for $x \lt 0,$ we need only integrate over $x \geq 0$ to obtain:

$$
\begin{align}
E(X) &= \int_0^{+\infty} x\lambda e^{-\lambda x} \ dx \\[6pt]
&= \left[-xe^{-\lambda x}\right]_0^{+\infty}
   + \int_0^{+\infty} e^{-\lambda x} \ dx \\[6pt]
&= \left[-\frac{e^{-\lambda x}}{\lambda}\right]_0^{+\infty}
 = \frac{1}{\lambda}
\end{align}
$$

We now calculate the [variance](../variance-and-covariance-of-a-random-variable/), which for a continuous random variable $X$ with density $f$ and mean $\mu$ is given by:

$$
\begin{align}
\sigma^2 = \mathrm{Var}(X)
&= \int_{-\infty}^{+\infty} (x-\mu)^2 f(x) \ dx \notag \\[6pt]
&= E(X^2)-\mu^2 \tag{4}
\end{align}
$$

The mean in $(4)$ is already known from $(3).$ To calculate $E(X^2),$ we multiply the density $(1)$ by $x^2$ and [integrate by parts](../integration-by-parts/):

$$
\begin{align}
E(X^2) &= \int_0^{+\infty} x^2\lambda e^{-\lambda x} \ dx \notag \\[6pt]
       &= \left[-x^2e^{-\lambda x}\right]_0^{+\infty}
          + 2\int_0^{+\infty} xe^{-\lambda x} \ dx \notag \\[6pt]
       &= \frac{2}{\lambda}E(X) = \frac{2}{\lambda^2} \tag{5}
\end{align}
$$

Substituting the values of $\mu$ and $E(X^2)$ from $(3)$ and $(5),$ respectively, into $(4)$ gives:

$$\sigma^2 = \frac{2}{\lambda^2}-\left(\frac{1}{\lambda}\right)^2 = \frac{1}{\lambda^2} \tag{6}$$

By $(6),$ the [standard deviation](../variance/) is $\sigma=1/\lambda,$ which equals the mean waiting time.

## Properties

We now consider some properties of the exponential distribution, beginning with its survival function $S(x),$ which gives the probability that the waiting time $X$ exceeds a given value $x.$ Recall that the [cumulative distribution function](../continuous-random-variables/) $F(x)=P(X\le x)$ gives the probability that the event occurs by time $x,$ so the survival function gives the complementary probability and can be written as:

$$S(x)=P(X\gt x)=1-F(x) \tag{7}$$

For $x\ge 0,$ the probability in $(7)$ equals the area under the curve in $(1)$ to the right of $x$ and can therefore be calculated as follows:

$$
\begin{align}
S(x) &= \int_x^{+\infty} \lambda e^{-\lambda u} \ du \notag \\[6pt]
     &= \left[-e^{-\lambda u}\right]_x^{+\infty} = e^{-\lambda x} \tag{8}
\end{align}
$$

Another fundamental feature of the exponential distribution is the memoryless property. In practice, if an event has not occurred by time $s,$ the remaining waiting time has the same distribution as the original waiting time. To prove this, we use the definition of [conditional probability](../probability/) and the survival function $(8)$ to obtain:

$$
\begin{align}
P(X\gt s+t\mid X\gt s)
&= \frac{S(s+t)}{S(s)} \notag \\[6pt]
&= \frac{e^{-\lambda(s+t)}}{e^{-\lambda s}} \notag \\[12pt]
&= e^{-\lambda t}=P(X\gt t) \tag{9}
\end{align}
$$

Among continuous distributions of nonnegative waiting times, the exponential distribution is the only one that satisfies $(9)$ for every $s,t\ge 0.$ Returning to the light bulb example, suppose its lifetime $X,$ measured in hours, follows an exponential distribution with failure rate $\lambda=0.002$ per hour. From the survival function $(8),$ we obtain the probability that the bulb lasts more than $400$ hours:

$$P(X\gt 400)=S(400)=e^{-0.002\cdot 400}=e^{-0.8}\approx 44.9\%$$

By the memoryless property $(9),$ this is also the probability that a bulb still working after $200$ hours will last more than another $400$ hours. To calculate the probability that the bulb fails between $200$ and $600$ hours, we subtract the probability that it lasts more than $600$ hours from the probability that it lasts more than $200$ hours to obtain:

$$
\begin{align}
P(200\lt X\lt 600) &= S(200)-S(600) \\[6pt]
&= e^{-0.4}-e^{-1.2} \approx 36.9\%
\end{align}
$$

## Relation to the gamma distribution

Finally, it is worth seeing how the exponential distribution can be derived from the [gamma distribution](../gamma-distribution/). For $x\gt 0,$ the density of the gamma distribution with shape parameter $\alpha\gt 0$ and scale parameter $\beta\gt 0$ is given by:

$$g(x;\alpha,\beta)=\frac{x^{\alpha-1}e^{-x/\beta}}{\beta^\alpha\Gamma(\alpha)} \tag{10}$$

When we set $\alpha=1$ in $(10),$ both $x^{\alpha-1}$ and $\Gamma(1)$ equal one. Writing $\lambda=1/\beta,$ we recover the exponential density $(1):$

$$
\begin{align}
g(x;1,\beta) &= \frac{1}{\beta}e^{-x/\beta} \notag \\[6pt]
             &= \lambda e^{-\lambda x} \tag{11}
\end{align}
$$

By $(3),$ the scale parameter $\beta=1/\lambda$ in this case equals the mean waiting time.
