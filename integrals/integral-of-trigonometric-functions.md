---
title: Integral of Trigonometric Functions
source: https://algebrica.org/integral-of-trigonometric-functions/
license: CC BY-NC 4.0
tags:
  - antiderivative
  - indefinite-integral
  - integration
  - integration-by-substitution
  - power-reduction
  - pythagorean-identity
  - trigonometric-functions
  - trigonometric-identities
---
## Introduction

Integrals involving trigonometric functions such as [sine](../sine-function/), [cosine](../cosine-function/), tangent, and [cotangent](../cotangent-function/) can be quite difficult to evaluate. As with integrals in general, evaluating them usually requires a few basic techniques for rewriting the integrand in a form that is easier to integrate. This page presents the standard methods for the most common cases, which suffice for a large proportion of trigonometric integrals.

The first step is to memorize the [antiderivatives](../indefinite-integrals/) of the elementary trigonometric functions, since the calculations that follow rely on them. The table below gives a brief summary for reference.

[class="table-1"]

|     |                                                                                      |
| --- | ------------------------------------------------------------------------------------ |
| 1.  | $$\int \sin x \ dx = -\cos x + c$$                                                   |
| 2.  | $$\int \cos x \ dx = \sin x + c$$                                                    |
| 3.  | $$\int \tan x \ dx = -\ln \mid \cos x \mid + c$$                                     |
| 4.  | $$\int \cot x \ dx = \ln \mid \sin x \mid + c$$                                      |
| 5.  | $$\int \sec x \ dx = \ln \mid \sec x + \tan x \mid + c$$                             |
| 6.  | $$\int \csc x \ dx = \ln \mid \csc x - \cot x  \mid + c$$                            |

[/class]

## Integrals of trigonometric powers with even $n$

We begin with a simple and fairly common case in which the integrand is an [integer power](../powers/) of sine or cosine, such as $\sin^4x,$ and its antiderivative is not immediately apparent. The general form of these integrals is:

$$\int \sin^{n} x \ dx \qquad \int \cos^{n} x \ dx \tag{1}$$

First suppose that the exponent $n$ is even. In this case, we can simplify the integral by rewriting the squares of sine and cosine using the following [power-reduction formulas](../trigonometric-identities/):

$$\sin^{2} x = \frac{1 - \cos 2x}{2} \tag{2}$$

$$\cos^{2} x = \frac{1 + \cos 2x}{2} \tag{3}$$

As an example, we apply $(3)$ to the following integral:

$$\int 2\cos^{4}x \ dx$$

We can rewrite the power of cosine in the integrand as follows:

$$
\begin{align}
\cos^4 x &= (\cos^2 x)^2 \\[6pt]
         &= \left(\frac{1+\cos 2x}{2}\right)^2 \\[6pt]
         &= \frac{1}{4}\left(1+2\cos 2x+\cos^2 2x\right) \tag{4}
\end{align}
$$

Applying $(3)$ to the squared cosine in $(4)$ gives:

$$
\begin{align}
\cos^4 x &= \frac{1}{4}\left(1+2\cos 2x+\frac{1+\cos 4x}{2}\right) \\[6pt]
         &= \frac{3}{8}+\frac{1}{2}\cos 2x+\frac{1}{8}\cos 4x
\end{align}
$$

We now multiply by the factor of $2$ in the integrand and integrate term by term to obtain:

$$
\begin{align}
\int 2\cos^4 x \ dx
  &= \int \left(\frac{3}{4}+\cos 2x+\frac{1}{4}\cos 4x\right) \ dx \\[6pt]
  &= \frac{3}{4}x+\frac{1}{2}\sin 2x+\frac{1}{16}\sin 4x+c
\end{align}
$$

Formulas $(2)$ and $(3)$ also allow us to compare the [definite integrals](../definite-integrals/) of $\sin^2 x$ and $\cos^2 x$ over the interval $[0,\pi].$ The two expressions differ only in the sign of the term involving $\cos 2x,$ whose integral over this interval is zero:

$$
\begin{align}
\int_0^\pi \cos 2x \ dx
  &= \left[\frac{\sin 2x}{2}\right]_0^\pi \\[6pt]
  &= \frac{\sin 2\pi-\sin 0}{2} = 0
\end{align}
$$

In both cases, only the constant term contributes:

$$
\begin{align}
\int_0^\pi \sin^2 x \ dx
  &= \frac{1}{2}\int_0^\pi 1 \ dx - \frac{1}{2}\int_0^\pi \cos 2x \ dx = \frac{\pi}{2} \\[6pt]
\int_0^\pi \cos^2 x \ dx
  &= \frac{1}{2}\int_0^\pi 1 \ dx + \frac{1}{2}\int_0^\pi \cos 2x \ dx = \frac{\pi}{2}
\end{align}
$$

## Integrals of trigonometric powers with odd $n$

If $n=2k+1$ for some nonnegative integer $k,$ we can set aside one factor of $\sin x$ and rewrite the remaining $2k$ factors using the [Pythagorean identity](../pythagorean-identity/):

$$
\begin{align}
\int \sin^{n} x \ dx &= \int \sin x (\sin^{2}x)^{k} \ dx \\[6pt]
                     &= \int \sin x (1 - \cos^{2}x)^{k} \ dx
\end{align}
$$

We now [integrate by substitution](../integration-by-substitution/), setting $u = \cos x$ and $du = -\sin x \ dx.$ This gives the integral of a [polynomial](../polynomials/) in $u,$ which we can evaluate directly. As another example, let us evaluate the following integral:

$$
\begin{align}
\int \cos^5 x \ dx
  &= \int \cos^4 x \cos x \ dx \\[6pt]
  &= \int (1-\sin^2 x)^2 \cos x \ dx
\end{align}
$$

Since $\cos x \ dx$ is the [differential](../differential-of-a-function/) of $\sin x,$ we set $u=\sin x$ and $du=\cos x \ dx,$ which gives:

$$
\begin{align}
\int (1-u^2)^2 \ du
  &= \int (1-2u^2+u^4) \ du \\[6pt]
  &= u-\frac{2}{3}u^3+\frac{1}{5}u^5+c \\[6pt]
  &= \sin x-\frac{2}{3}\sin^3 x+\frac{1}{5}\sin^5 x+c
\end{align}
$$

## Products of powers of sine and cosine

A more general case arises when sine and cosine appear together in integrals of the form:

$$\int \sin^{m} x \cos^{n} x \ dx \tag{5}$$

If $n$ is odd, we set aside a factor of $\cos x$ and let $u=\sin x.$ If $m$ is odd, we set aside a factor of $\sin x$ and let $u=\cos x.$ When both exponents are odd, either choice works. Consider an example of the form $(5)$:

$$\int \sin^{2} x \cos^{3} x \ dx$$

The exponent of cosine is odd, so we set aside a factor of $\cos x$ and rewrite the remaining even power of cosine in terms of sine:

$$\int \sin^{2} x \cos^{3} x \ dx = \int \sin^{2} x \cdot \cos^{2} x \cdot \cos x \ dx$$

Using the identity $\cos^{2}x = 1 - \sin^{2}x,$ we can write the integral as:

$$\int \sin^{2} x (1 - \sin^{2}x) \cdot \cos x \ dx$$

The factor $\cos x \ dx$ is the differential of $\sin x,$ so we set $u = \sin x$ and $du = \cos x \ dx$ to obtain the integral of a polynomial in $u$:

$$\int u^{2}(1 - u^{2}) \ du = \int (u^{2} - u^{4}) \ du$$

Integrating term by term gives:

$$\frac{1}{3}u^{3} - \frac{1}{5}u^{5} + c$$

Finally, substituting $u = \sin x$ back into the result gives:

$$\frac{1}{3}\sin^{3}x - \frac{1}{5}\sin^{5}x + c$$

When both exponents are even, we can reduce the powers using formulas $(2)$ and $(3).$ Consider the following integral:

$$\int \sin^{2}x \cos^{2}x \ dx$$

Here the product is the square of $\sin x\cos x,$ so it is convenient to use the double-angle formula for sine:

$$\sin x \cos x = \frac{1}{2}\sin 2x$$

Squaring both sides and applying $(2)$ to the angle $2x,$ we obtain:

$$
\begin{align}
\sin^{2}x \cos^{2}x &= \frac{1}{4}\sin^{2}2x \\[6pt]
                    &= \frac{1-\cos 4x}{8}
\end{align}
$$

We can now evaluate the integral:

$$
\begin{align}
\int \sin^{2}x \cos^{2}x \ dx
  &= \int \frac{1-\cos 4x}{8} \ dx \\[6pt]
  &= \frac{1}{8}\int 1 \ dx - \frac{1}{8}\int \cos 4x \ dx \\[6pt]
  &= \frac{x}{8} - \frac{1}{8}\cdot\frac{\sin 4x}{4} + c \\[6pt]
  &= \frac{x}{8} - \frac{\sin 4x}{32} + c
\end{align}
$$

## Powers of tangent and secant

We now consider how to evaluate several integrals involving the [tangent function](../tangent-function/). In particular, to integrate an integer power $\tan^n x$ with $n\geq 2,$ we look for a way to separate a factor of $\tan^2 x$ and rewrite it using the identity:

$$\tan^2 x = \sec^2 x - 1 \tag{6}$$

For $\tan^3 x,$ for example, $(6)$ gives:

$$\tan^3 x = \tan x\sec^2 x - \tan x$$

In the first integral we set $u=\tan x,$ and since $du=\sec^2 x \ dx,$ the product $\tan x\sec^2 x \ dx$ becomes $u \ du.$ The integral then takes the form:

$$
\begin{align}
\int \tan^3 x \ dx
  &= \int \tan x\sec^2 x \ dx - \int \tan x \ dx \\[6pt]
  &= \int u \ du + \ln|\cos x| \\[6pt]
  &= \frac{u^2}{2} + \ln|\cos x| + c \\[6pt]
  &= \frac{\tan^2 x}{2} + \ln|\cos x| + c
\end{align}
$$

For $\tan^4 x$ we can use the same procedure with $(6)$ to obtain:

$$
\begin{align}
\int \tan^4 x \ dx
  &= \int \tan^2 x\sec^2 x \ dx - \int \tan^2 x \ dx \\[6pt]
  &= \frac{\tan^3 x}{3} - \int (\sec^2 x-1) \ dx \\[6pt]
  &= \frac{\tan^3 x}{3} - \tan x + x + c
\end{align}
$$

- - -

When an odd power of tangent is multiplied by a positive integer power of [secant](../secant-function/), it is convenient to set aside the factor $\sec x\tan x$ because it is the [derivative](../derivatives/) of $\sec x.$ The remaining power of tangent has an even exponent and can be written in terms of secant using $(6).$ For example:

$$
\begin{align}
\tan^3 x\sec^4 x
  &= \tan^2 x\sec^3 x(\sec x\tan x) \\[6pt]
  &= (\sec^2 x-1)\sec^3 x(\sec x\tan x)
\end{align}
$$

Setting $u=\sec x$ gives $du=\sec x\tan x \ dx,$ while the product $(\sec^2 x-1)\sec^3 x$ becomes $(u^2-1)u^3.$ The integral then takes the form:

$$
\begin{align}
\int \tan^3 x\sec^4 x \ dx
  &= \int (u^2-1)u^3 \ du \\[6pt]
  &= \int (u^5-u^3) \ du \\[6pt]
  &= \frac{u^6}{6}-\frac{u^4}{4}+c \\[6pt]
  &= \frac{\sec^6 x}{6}-\frac{\sec^4 x}{4}+c
\end{align}
$$

- - -

Next, consider a power of secant that we can rewrite as follows:

$$\sec^3 x=\sec x\sec^2 x$$

The second factor has antiderivative $\tan x,$ so we can [integrate by parts](../integration-by-parts/) with $u=\sec x$ and $dv=\sec^2 x \ dx,$ using $du=\sec x\tan x \ dx$ to obtain:

$$
\begin{align}
\int \sec^3 x \ dx
  &= \sec x\tan x-\int \sec x\tan^2 x \ dx \\[6pt]
  &= \sec x\tan x-\int \sec^3 x \ dx+\int \sec x \ dx
\end{align}
$$

In the second line we used $(6).$ We now add $\int \sec^3 x \ dx$ to both sides. This gives twice the original integral on the left, while the term $-\int \sec^3 x \ dx$ cancels on the right:

$$2\int \sec^3 x \ dx = \sec x\tan x + \int \sec x \ dx$$

To integrate secant, we set $u=\sec x+\tan x.$ Its derivative is $\sec x\tan x+\sec^2 x=\sec x(\sec x+\tan x),$ so $\sec x \ dx=du/u.$ It follows that:

$$\int \sec x \ dx=\int \frac{du}{u}=\ln|\sec x+\tan x|+c$$

Substituting this antiderivative and dividing by two gives:

$$\int \sec^3 x \ dx=\frac{1}{2}\left(\sec x\tan x+\ln|\sec x+\tan x|\right)+c$$

For the cube of [cosecant](../cosecant-function/), we choose $u=\csc x$ and $dv=\csc^2 x \ dx.$ In this case, $v=-\cot x$ and $du=-\csc x\cot x \ dx.$ Integrating by parts and substituting $\cot^2 x=\csc^2 x-1,$ we obtain:

$$
\begin{align}
\int \csc^3 x \ dx
  &= -\csc x\cot x-\int \csc x\cot^2 x \ dx \\[6pt]
  &= -\csc x\cot x-\int \csc^3 x \ dx+\int \csc x \ dx
\end{align}
$$

To integrate cosecant, we set $u=\csc x-\cot x.$ Since $du=\csc x(\csc x-\cot x) \ dx,$ an antiderivative of cosecant is $\ln|\csc x-\cot x|.$ Collecting the two integrals of the cube on the left and dividing by two gives:

$$\int \csc^3 x \ dx=\frac{1}{2}\left(-\csc x\cot x+\ln|\csc x-\cot x|\right)+c$$
