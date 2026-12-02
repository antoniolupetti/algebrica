---
title: Standard Normal Z Table
source: https://algebrica.org/standard-normal-z-table/
license: CC BY-NC 4.0
tags:
  - continuous-random-variables
  - cumulative-distribution-function
  - normal-distribution
  - probability
  - standard-normal-distribution
  - statistics
  - z-score
---
## Standard normal table

As we saw in the entry on the [normal distribution](../normal-distribution/), if $X$ has distribution $\mathcal{N}(\mu, \sigma^2),$ we can define a standardized variable $Z$ as follows:

$$
\begin{align}
Z &= \frac{X-\mu}{\sigma} \tag{1}
\end{align}
$$

For any $\mu$ and $\sigma \gt 0,$ the variable $Z$ defined by $(1)$ has the standard normal distribution $\mathcal{N}(0,1),$ with [mean](../mean-or-expected-value-of-a-random-variable/) $0$ and [standard deviation](../variance-and-covariance-of-a-random-variable/) $1.$ Standardization therefore allows us to use a single table, called the $Z$ table, to find probabilities and critical values for any normal distribution. For each value of $z,$ the table gives the cumulative probability to the left of $z,$ which is the value of the standard normal [cumulative distribution function](../continuous-random-variables/) $\Phi$ at $z:$

$$\Phi(z) = P(Z \le z) \tag{2}$$

Thus $(2)$ gives the area under the standard normal curve from $-\infty$ to $z.$

![IMG. 1](svg/standard-normal-z-table-1.svg)

As we know, the point $z$ contributes no area under the curve because a continuous distribution assigns zero probability to any single point, so we can write:

$$P(Z = z) = 0\tag{3}$$

By $(3),$ the cumulative probability is the same whether we include or exclude the endpoint $z,$ so the following equality holds:

$$P(Z \lt z) = P(Z \le z) \tag{4}$$

Let us look at the layout of the $Z$ table, which in its full form covers a wide range of $z$ values. Here is an excerpt:

| z   | .00   | .01   | .02   | .03   | .04   | .05   | .06   | .07   | .08   | ... |
|-----|-------|-------|-------|-------|-------|-------|-------|-------|-------|-----|
| 0.0 | .5000 | .5040 | .5080 | .5120 | .5160 | .5199 | .5239 | .5279 | .5319 | ... |
| 0.1 | .5398 | .5438 | .5478 | .5517 | .5557 | .5596 | .5636 | .5675 | .5714 | ... |
| 0.2 | .5793 | .5832 | .5871 | .5910 | .5948 | .5987 | .6026 | .6064 | .6103 | ... |
| 0.3 | .6179 | .6217 | .6255 | .6293 | .6331 | .6368 | .6406 | .6443 | .6480 | ... |
| 0.4 | .6554 | .6591 | .6628 | .6664 | .6700 | .6736 | .6772 | .6808 | .6844 | ... |
| 0.5 | .6915 | .6950 | .6985 | .7019 | .7054 | .7088 | .7123 | .7157 | .7190 | ... |
| 0.6 | .7257 | .7291 | .7324 | .7357 | .7389 | .7422 | .7454 | .7486 | .7517 | ... |
| 0.7 | .7580 | .7611 | .7642 | .7673 | .7704 | .7734 | .7764 | .7794 | .7823 | ... |
| 0.8 | .7881 | .7910 | .7939 | .7967 | .7995 | .8023 | .8051 | .8078 | .8106 | ... |
| 0.9 | .8159 | .8186 | .8212 | .8238 | .8264 | .8289 | .8315 | .8340 | .8365 | ... |
| 1.0 | .8413 | .8438 | .8461 | .8485 | .8508 | .8531 | .8554 | .8577 | .8599 | ... |
| ... | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ... |

To read the table, use the integer part of $z$ and its first decimal digit to find the row, then use the second decimal digit to find the column and read the cumulative probability $\Phi(z)$ at their intersection. To see how this works, we look up the cumulative probability to the left of $z = 0.16.$ In $0.16,$ the tenths digit is $1$ and the hundredths digit is $6,$ so we use row $0.1$ and column $0.06.$ At their intersection we find $\Phi(0.16) \approx 0.5636,$ which means that the probability that $Z$ is less than or equal to $0.16$ is about $56.36\%.$

| z   | .00   | .01   | .02   | .03   | .04   | .05   | .06   | .07   | .08   | ... |
|-----|-------|-------|-------|-------|-------|-------|-------|-------|-------|-----|
| 0.0 | .5000 | .5040 | .5080 | .5120 | .5160 | .5199 | .5239 | .5279 | .5319 | ... |
| 0.1 | .5398 | .5438 | .5478 | .5517 | .5557 | .5596 | .5636 | .5675 | .5714 | ... |
| ... | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ... |

The following figure shows this probability as the [area under the curve](../definite-integrals/) to the left of $z=0.16:$

$$P(Z \lt 0.16) \approx 0.5636 \tag{5}$$

![IMG. 2](svg/standard-normal-z-table-2.svg)

Since the total area under the normal curve is $1,$ we find the area to the right of $0.16$ by subtracting the area to its left, calculated in $(5),$ from the total. The probability that $Z$ exceeds $0.16$ is therefore:

$$
\begin{align}
P(Z \gt 0.16) &= 1 - \Phi(0.16) \\[6pt]
&\approx 1 - 0.5636 = 0.4364 \tag{6}
\end{align}
$$

To find the area between $0$ and $0.16,$ we subtract from $\Phi(0.16)$ the area to the left of $0,$ which is $0.5$ by symmetry about the vertical axis, giving:

$$
\begin{align}
P(0 \lt Z \lt 0.16) &= \Phi(0.16) - \Phi(0) \\[6pt]
&\approx 0.5636 - 0.5 = 0.0636 \tag{7}
\end{align}
$$

By the same symmetry, the area between $-0.16$ and $0$ equals the area between $0$ and $0.16,$ so we double the result in $(7)$ to obtain the probability for the entire interval:

$$
\begin{align}
P(-0.16 \lt Z \lt 0.16) &= 2P(0 \lt Z \lt 0.16) \\[6pt]
&\approx 2 \cdot 0.0636 = 0.1272 \tag{8}
\end{align}
$$

## Combining table values

We can now extend the calculations in the preceding example to a threshold $a$ or an [interval](../intervals/) with endpoints $a \lt b.$ As in $(6),$ we find the area to the right of $a$ by subtracting the area to its left from the total area of $1:$

$$
\begin{align}
P(Z \gt a) &= 1-\Phi(a) \tag{9}
\end{align}
$$

To find the area between $a$ and $b,$ we proceed as in $(7)$ and subtract the area to the left of $a$ from the area to the left of $b:$

$$
\begin{align}
P(a \lt Z\le b) &= \Phi(b)-\Phi(a) \tag{10}
\end{align}
$$

If the table lists only nonnegative values and an endpoint is negative, we can use symmetry to find the cumulative probability at that endpoint. For $z \gt 0,$ the area to the left of $-z$ equals the area to the right of $z,$ which by $(9)$ is $1-\Phi(z).$ For example, applying $(10)$ with $a=-1.37$ and $b=2.01$ gives:

$$
\begin{align}
P(-1.37 \lt Z\le 2.01) &= \Phi(2.01)-\Phi(-1.37) \\[6pt]
&= \Phi(2.01)+\Phi(1.37)-1 \\[6pt]
&\approx 0.9778+0.9147-1 = 0.8925 \tag{11}
\end{align}
$$

## Example

As an example, suppose a battery's running time is normally distributed with mean $\mu = 8.0$ hours and standard deviation $\sigma = 1.2$ hours, and we want to find the probability that a battery lasts less than $6.5$ hours. We therefore standardize using $(1),$ which gives:

$$z = \frac{x - \mu}{\sigma}$$

For $x = 6.5$ hours, the standardized value is therefore:

$$z = \frac{6.5 - 8.0}{1.2} = \frac{-1.5}{1.2} = -1.25$$

The required probability is thus $P(Z \lt -1.25) = \Phi(-1.25).$ We now look up this value in the $Z$ table:

| z     | .00   | .01   | .02   | .03   | .04   | .05   | .06   | .07   | .08   | ... |
|--------|-------|-------|-------|-------|-------|-------|-------|-------|-------|-----|
| -1.0   | .1587 | .1562 | .1539 | .1515 | .1492 | .1469 | .1446 | .1423 | .1401 | ... |
| -1.2   | .1151 | .1131 | .1112 | .1093 | .1075 | .1056 | .1038 | .1020 | .1003 | ... |
| -1.3   | .0968 | .0951 | .0934 | .0918 | .0901 | .0885 | .0869 | .0853 | .0838 | ... |
| ...    | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ... |

For $z=-1.25,$ we read the required probability at the intersection of row $-1.2$ and column $0.05:$

$$
\begin{align}
P(X \lt 6.5) &= P(Z \lt -1.25) \approx 0.1056 \tag{12}
\end{align}
$$

Thus, in the figure, the probability given by $(12)$ corresponds to the area under the standard normal curve to the left of $-1.25.$

![IMG. 3](svg/standard-normal-z-table-3.svg)

If the table lists only nonnegative values of $z,$ we look up $\Phi(1.25)\approx 0.8944.$ By symmetry, the area to the left of $-1.25$ equals the area to the right of $1.25,$ so we recover the value in $(12):$

$$
\begin{align}
\Phi(-1.25) &= 1-\Phi(1.25) \\[6pt]
&\approx 1-0.8944 = 0.1056 \tag{13}
\end{align}
$$

Our calculation therefore gives a probability of about $10.56\%$ that a battery lasts less than $6.5$ hours.

- - -

In the battery example, we started with $z$ and looked up the cumulative probability. If instead we know the probability $\alpha$ and want to find the value of $z$ for which the area to its left equals $\alpha,$ we read the table in reverse. The value we seek is the [quantile](../median-and-quantiles/) of order $\alpha$ of the standard normal distribution, defined by the following equation:

$$
\begin{align}
\Phi(z_\alpha) &= P(Z\le z_\alpha)=\alpha \tag{14}
\end{align}
$$

For example, when $\alpha=0.85,$ we look through the table for the probability closest to $0.85$ and find $0.8508$ at the intersection of row $1.0$ and column $0.04,$ giving $z_{0.85}\approx 1.04.$

| z   | .00   | .01   | .02   | .03   | .04   | .05   | .06   | .07   | .08   | ... |
|-----|-------|-------|-------|-------|-------|-------|-------|-------|-------|-----|
| 0.9 | .8159 | .8186 | .8212 | .8238 | .8264 | .8289 | .8315 | .8340 | .8365 | ... |
| 1.0 | .8413 | .8438 | .8461 | .8485 | .8508 | .8531 | .8554 | .8577 | .8599 | ... |
| ... | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ... |
