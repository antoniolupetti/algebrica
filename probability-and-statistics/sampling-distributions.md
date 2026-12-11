---
title: Sampling Distributions
source: https://algebrica.org/sampling-distributions/
license: CC BY-NC 4.0
tags:
  - sampling-distributions
  - statistics
---

## Definition of a sample

In some statistical problems, the size of the population or the difficulty of collecting the data makes it impractical to examine every member of the population. In such cases, we collect observations on units drawn from the population. These observations form the sample. Random selection reduces the risk of bias arising from the choice of units. This process is called sampling. For a given sampling method and sample size, the sampling distribution of a statistic is the [probability distribution](../probability/) of the values it takes across samples.

A statistic is a function of the sample data, so if we repeatedly draw samples of the same size from the same population, its value can vary from one sample to the next according to its sampling distribution.

## Sample mean

One example of a statistic is the [sample mean](../arithmetic-mean/), which we use to estimate the population mean and which, for a sample of $n$ observations $X_1,\ldots,X_n,$ is given by:

$$
\begin{align}
\overline{X} &= \frac{1}{n} \sum_{i=1}^{n} X_i \tag{1}
\end{align}
$$

To see how the calculation works, consider the following sample of five observations:

| $i$ | 1 | 2 | 3 | 4 | 5 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| $X_i$ | 4 | 6 | 5 | 7 | 8 |

In the table, each index $i$ corresponds to the observed value of $X_i.$ Applying $(1)$ to these values gives an estimate of $6$ for the population mean:

$$
\begin{align}
\overline{X} &= \frac{1}{5}(4 + 6 + 5 + 7 + 8) \\[6pt]
&= \frac{30}{5} = 6
\end{align}
$$

By the [central limit theorem](../central-limit-theorem/), if the observations are independent and drawn from the same population with mean $\mu$ and finite [variance](../variance/) $\sigma^2 \gt 0,$ then for sufficiently large $n$ the distribution of the sample mean $\overline{X}$ is approximately normal with mean $\mu$ and variance $\sigma^2/n.$ To express this result, we introduce the following standardized variable:

$$
Z = \frac{\overline{X} - \mu}{\sigma / \sqrt{n}} \tag{2}
$$

As $n$ increases, the distribution of $Z$ converges to the [standard normal distribution](../normal-distribution/) $\mathcal{N}(0,1),$ regardless of the shape of the population distribution. The sample size $n$ needed for a good approximation depends on the population, although the following guidelines are commonly used:

+ For many distributions with finite variance, $n \ge 30$ is a common rule of thumb.
+ If the population distribution is close to normal, the approximation can be good even for $n \lt 30.$
+ If the distribution is highly skewed or has outliers, more than $100$ observations may be needed.

Keep in mind that increasing the sample size generally improves the normal approximation to the distribution of the sample mean. Processing more observations can take longer, however, so when choosing the sample size it is worth considering whether the gain in accuracy justifies the additional computational cost.

- - -

Consider a company that manufactures industrial machines whose operating lifetimes follow a [normal distribution](../normal-distribution/) with a mean of $5000$ hours and a standard deviation of $200$ hours. We want to calculate the probability that a random sample of $25$ machines has a mean lifetime of less than $4950$ hours. As discussed above, since the individual lifetimes are independent and normally distributed, the sample mean $\overline{X}$ is also normally distributed, with mean and standard deviation, both in hours, given by:

$$
\begin{align}
\mu &= 5000 \notag \\[6pt]
\frac{\sigma}{\sqrt{n}} &= \frac{200}{\sqrt{25}} = 40 \tag{3}
\end{align}
$$

Applying $(2)$ to the threshold of $4950$ hours using the values in $(3),$ we obtain:

$$
z = \frac{4950 - 5000}{40} = \frac{-50}{40} = -1.25
$$

The threshold is therefore $1.25$ standard deviations below the [expected value](../mean-or-expected-value-of-a-random-variable/) of the sample mean, so we can express the probability we seek in terms of $Z$ as follows:

$$
P(\overline{X} \lt 4950) = P(Z \lt -1.25) \tag{4}
$$

From the standard normal table, we find that the probability that the $25$ machines have a mean lifetime of less than $4950$ hours is approximately $10.56\%:$

$$
P(Z \lt -1.25) \approx 0.1056 \tag{5}
$$

In the standard normal table, we read the probability in $(5)$ at the intersection of the row labeled $-1.2$ (the value through the first decimal place) and the column labeled $0.05$ (corresponding to the hundredths digit). For a fuller explanation of this method, I suggest consulting the [entry on the standard normal table](../standard-normal-z-table/).

## Sample mode and median

The sample mode is the value that occurs most frequently in a sample and thus identifies the value shared by the largest number of observations. Formally, if $f(x_i)$ denotes the frequency of the value $x_i$ in the sample $X,$ then a value $x_k$ is a mode when its frequency satisfies the following condition:

$$
f(x_k) = \max_{x_i} f(x_i) \tag{6}
$$

For example, consider a sample of seven observations:

|  $i$  |  1  |  2  |  3  |  4  |  5  |  6  |  7  |
| :---: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| $X_i$ |  4  |  6  |  5  |  6  |  8  |  6  |  7  |

Since $6$ occurs three times and each of the other values occurs only once, the sample mode is $6.$ Notice that the mode depends on the frequencies of the individual values and need not be unique, since if two or more values share the highest frequency, each is a mode and the distribution is said to be multimodal.

To find the [sample median](../median-and-quantiles/), we order the observations and locate the center of the sample, meaning that at least half the observations are less than or equal to the median and at least half are greater than or equal to it. If $x_1,\ldots,x_n$ are the observations in increasing order, the sample median is given by:

$$ \tag{7}
\tilde{x} =
\begin{cases}
x_{\frac{n+1}{2}}, & \text{if } n \text{ is odd} \\[6pt]
\frac{1}{2}\left(x_{\frac{n}{2}} + x_{\frac{n}{2}+1}\right), & \text{if } n \text{ is even}
\end{cases}
$$

To calculate the sample median, consider a sample with the following observations:

| $i$ | 1 | 2 | 3 | 4 | 5 | 6 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| $X_i$ | 4 | 5 | 6 | 8 | 9 | 10 |

First we order the observations from smallest to largest (as they already appear in the table), then consider the sample size $n,$ which in this case is even. The median is therefore the [arithmetic mean](../arithmetic-mean/) of the two middle values, which occupy the third and fourth positions, giving a median of $7$:

$$
\begin{align}
\tilde{x} &= \frac{1}{2}\left(x_{\frac{n}{2}} + x_{\frac{n}{2}+1}\right) \\[6pt]
&= \frac{1}{2}(x_3 + x_4) \\[6pt]
&= \frac{1}{2}(6 + 8) = 7
\end{align}
$$

Keep in mind that the median is a more robust measure of central tendency than the mean, particularly when the data contain outliers or have a skewed distribution.

## Sample variance and standard deviation

We now turn to the sample variance, which measures how widely the observations are dispersed around the sample mean. For [random variables](../continuous-random-variables/) $X_1, X_2, \ldots, X_n,$ with $n \ge 2,$ the sample variance $S^2$ is defined by the following formula, in which $\overline{X}$ is the sample mean and $n$ is the sample size:

$$ \tag{8}
S^2 = \frac{1}{n - 1} \sum_{i=1}^{n} (X_i - \overline{X})^2
$$

A large value in $(8)$ indicates that the observations are widely dispersed, whereas a small variance indicates that they are more closely concentrated around the mean. An equivalent form of $(8)$ allows us to calculate the sample variance without explicitly computing the mean:

$$ \tag{9}
S^2 = \frac{1}{n(n - 1)} \left[ n \sum_{i=1}^{n} X_i^2 - \left( \sum_{i=1}^{n} X_i \right)^2 \right]
$$

Equation $(9)$ is convenient when the sum of the observations and the sum of their squares are already known. With $(9)$ in hand, we can define the sample standard deviation as follows:

$$ \tag{10}
S = \sqrt{S^2} = \sqrt{\frac{1}{n - 1} \sum_{i=1}^{n} (X_i - \overline{X})^2}
$$

The sample range measures the full width of the interval spanned by the data and is particularly sensitive to extreme values. We calculate it as the difference between the largest and smallest observations in the sample, using the formula:

$$ \tag{11}
R = X_{\max} - X_{\min}
$$

For example, consider the sample of five observations in the following table:

| $i$ | 1 | 2 | 3 | 4 | 5 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| $X_i$ | 12 | 9 | 15 | 11 | 13 |

The largest value is $15$ and the smallest is $9,$ so $(11)$ gives a sample range of $R=15-9=6.$
