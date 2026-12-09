---
title: Mean or Expected Value of a Random Variable
source: https://algebrica.org/mean-or-expected-value-of-a-random-variable/
license: CC BY-NC 4.0
tags:
  - expected-value
  - mean
  - probability
  - random-variables
  - statistics
---

## Mean and expected value of a random variable

The expected value of a random variable is the [mean](../introduction-to-the-mean/) of its probability distribution. For example, let $X$ be the outcome of a roll of a six-sided die for which each outcome has probability $1/6.$ In this case, the expected value is the [arithmetic mean](../arithmetic-mean/):

$$E(X) = \frac{1+2+3+4+5+6}{6} = 3.5 \tag{1}$$

The value $3.5$ takes all six possible outcomes of the roll into account. The sample mean uses only the observed outcomes, so if three rolls give $2,$ $4,$ and $6,$ their mean is:

$$(2+4+6)/3=4$$

Formally, consider a random variable $X$ defined on a [probability space](../probability/) in which $\Omega$ is the set of possible outcomes, $\omega$ denotes a single outcome, and $P$ is the measure that assigns each event its probability. If $X$ is integrable, that is, if $E(|X|) \lt +\infty,$ its expected value is finite and is given by:

$$\mu = E(X) = \int_{\Omega} X(\omega) \ dP(\omega) \tag{2}$$

The strong law of large numbers describes the relationship between the sample mean and the expected value. For our purposes, it suffices to know that if $X$ is integrable and $X_1,X_2,\ldots$ are independent random variables with the same distribution as $X,$ their mean converges with probability one to the expected value:

$$\lim_{n\to\infty}\frac{X_1+\cdots+X_n}{n}=E(X) \tag{3}$$

For a [discrete random variable](../discrete-random-variables/), definition $(2)$ applies just as it did to the die in $(1)$: we multiply each possible value $x$ of $X$ by its probability $f(x)=P(X=x)$ and add the products:

$$\mu = E(X) = \sum_x x f(x) \tag{4}$$

When $X$ has a [probability density](../continuous-random-variables/) $f,$ the sum in $(4)$ becomes the [integral](../improper-integrals/) of $xf(x),$ and the mean is given by:

$$\mu = E(X) = \int_{-\infty}^{+\infty} x f(x) \ dx \tag{5}$$

To examine some properties of the mean, suppose that $X$ and $Y$ are integrable random variables defined on the same probability space. By monotonicity, if $X \ge Y,$ then:

$$E(X) \ge E(Y) \tag{6}$$

If we multiply a random variable $X$ by a real constant $c,$ the expected value of the resulting variable is given by:

$$E(cX) = cE(X) \tag{7}$$

Finally, the expected value of the sum of two random variables equals the sum of their expected values:

$$E(X + Y) = E(X) + E(Y) \tag{8}$$

This identity also holds when $X$ and $Y$ are dependent. Combining additivity, homogeneity, and the identity $E(c) = c,$ we obtain $E(aX + b) = aE(X) + b$ for any real constants $a$ and $b.$

## Examples

To calculate the mean in a discrete example, we select two parts at random from a manufacturing process in which each part has a probability of $0.1$ of being defective. Assume that whether one part is defective is independent of whether the other is defective. If $X$ is the [number of defective parts](../binomial-distribution/) among the two selected, what is its expected value? The possible values of $X$ are $0,$ $1,$ and $2,$ so we can write its probability distribution in the following table:

| $x$ | $0$ | $1$ | $2$ |
|:--:|:--:|:--:|:--:|
| $f(x)$ | $0.9^2$ | $2 \cdot 0.1 \cdot 0.9$ | $0.1^2$ |
| $f(x)$ | $0.81$ | $0.18$ | $0.01$ |

To calculate the mean, we substitute the probabilities from the table into $(4)$:

$$
\begin{align}
\mu = E(X) &= 0 \cdot 0.81 + 1 \cdot 0.18 + 2 \cdot 0.01 \\[6pt]
    &= 0 + 0.18 + 0.02 \\[6pt]
    &= 0.20
\end{align}
$$

In a sample of two parts, the expected number of defective parts is $0.2.$

- - -

For a continuous example, we calculate the mean lifetime of a light bulb whose lifetime ranges from $0$ to $25$ hours. Let $X$ denote its lifetime in hours and suppose it has the following probability density:

$$
f(x) =
\begin{cases}
\dfrac{2x}{25^2} & 0 \le x \le 25 \\[6pt]
0 & \text{elsewhere}
\end{cases}
$$

To calculate the mean lifetime, we apply $(5)$ to the density. Since $f(x)$ is zero outside the [interval](../intervals/) $[0,25],$ it suffices to integrate between the endpoints:

$$
\begin{align}
E(X) &= \int_0^{25} x \cdot \frac{2x}{25^2} \ dx \\[6pt]
     &= \frac{2}{25^2} \int_0^{25} x^2 \ dx \\[6pt]
     &= \frac{2}{25^2} \left[\frac{x^3}{3}\right]_0^{25} \\[6pt]
     &= \frac{50}{3} \tag{9}
\end{align}
$$

Equation $(9)$ gives a mean lifetime of approximately $16.67$ hours.

## Expected value of a function of two random variables

Formulas $(4)$ and $(5)$ also extend to a quantity that depends on two random variables and has the form:

$$Z=g(X,Y)$$

Suppose that $g$ is measurable and that $E(|Z|) \lt +\infty.$ To calculate $E(Z),$ we use the joint distribution of $X$ and $Y.$ In the discrete case, each value $g(x,y)$ is weighted by the probability $f_{X,Y}(x,y)=P(X=x,Y=y)$ of the corresponding pair. The expected value is therefore:

$$E(Z) = \sum_x \sum_y g(x,y) f_{X,Y}(x,y) \tag{10}$$

If the pair $(X,Y)$ has a joint density $f_{X,Y},$ the sum in $(10)$ becomes a double integral:

$$
\begin{align}
E(Z) &= \iint_{\mathbb{R}^2} g(x,y) f_{X,Y}(x,y) \ dy \ dx \\[6pt]
     &= \int_{-\infty}^{+\infty} \left(\int_{-\infty}^{+\infty} g(x,y) f_{X,Y}(x,y) \ dy\right) \ dx \tag{11}
\end{align}
$$

Consider, for example, a bag containing three tokens numbered $1$ to $3.$ We draw a token at random, return it to the bag, and draw again. If $X$ and $Y$ are the two numbers drawn, what is the average [distance](../absolute-value/) between them, where the distance is $Z=|X-Y|?$ The nine possible [ordered pairs](../cartesian-product/) are equally likely, so each has probability $1/9.$ The table gives the value of $|x-y|$ for each pair:

| $x$ | $y=1$ | $y=2$ | $y=3$ |
|:--:|:--:|:--:|:--:|
| $1$ | $0$ | $1$ | $2$ |
| $2$ | $1$ | $0$ | $1$ |
| $3$ | $2$ | $1$ | $0$ |

Reading the entries in the table, we find that the distance is $0$ in three cases, $1$ in four cases, and $2$ in the remaining two. Applying $(10)$ gives:

$$E(Z)=0\cdot\frac{3}{9}+1\cdot\frac{4}{9}+2\cdot\frac{2}{9}=\frac{8}{9} \tag{12}$$

Equation $(12)$ shows that the two numbers drawn are, on average, just under $1$ unit apart.

- - -

Consider a rectangle with base $X$ and height $Y,$ both measured in meters. The two measurements are independent and [uniformly distributed](../uniform-distribution/), the base from $1$ to $2$ meters and the height from $1$ to $3$ meters. What is the expected value of the area $Z=XY?$ A uniform density is constant on its interval, and the area under its graph must equal $1.$ For the base, the interval has length $2-1=1,$ so the density is $1,$ while for the height, the interval has length $3-1=2,$ so the density is $1/2.$ Since $X$ and $Y$ are independent, the joint density for pairs satisfying $1\le x\le 2$ and $1\le y\le 3$ is given by:

$$f_{X,Y}(x,y)=1\cdot(1/2)=1/2$$

The joint density is zero outside these intervals. Applying $(11)$ gives:

$$
\begin{align}
E(Z) &= \int_1^2 \left(\int_1^3 \frac{xy}{2} \ dy\right) \ dx \\[6pt]
     &= \int_1^2 \frac{x}{2}\left[\frac{y^2}{2}\right]_1^3 \ dx \\[6pt]
     &= \int_1^2 2x \ dx = \left[x^2\right]_1^2 = 3 \tag{13}
\end{align}
$$

The mean area of the rectangle is therefore $3$ square meters.
