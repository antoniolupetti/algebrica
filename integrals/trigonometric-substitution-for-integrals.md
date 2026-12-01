---
title: Trigonometric Substitution for Integrals
source: https://algebrica.org/trigonometric-substitution-for-integrals/
license: CC BY-NC 4.0
tags:
  - antiderivative
  - completing-the-square
  - indefinite-integral
  - integration
  - integration-by-substitution
  - pythagorean-identity
  - right-triangle
  - trigonometric-substitution
---
## Introduction

Trigonometric substitution allows us to evaluate [integrals involving the square root of a quadratic expression](../integrals-of-irrational-functions/) by introducing a variable $\theta$ and choosing a [substitution](../integration-by-substitution/) $x = \phi(\theta)$ so that a trigonometric identity turns the radicand into a perfect square. For $a \gt 0,$ the radical has one of the following three standard forms:

$$
\begin{align}
\sqrt{a^2 - x^2} &\qquad x \in [-a, a] \tag{1}\\[6pt]
\sqrt{x^2 + a^2} &\qquad x \in \mathbb{R} \tag{2}\\[6pt]
\sqrt{x^2 - a^2} &\qquad x \in (-\infty, -a] \cup [a, +\infty) \tag{3}
\end{align}
$$

To choose a substitution, we factor $a^2$ out of the radicand, which in $(1)$ leaves the factor $1-(x/a)^2,$ which suggests setting $x/a=\sin\theta.$ The same reasoning, applied to the [Pythagorean identities](../pythagorean-identity/), leads us to use the [tangent](../tangent-and-cotangent/) in $(2)$ and the [secant](../secant-and-cosecant/) in $(3):$

$$
\begin{align}
x = a\sin\theta &\qquad 1 - \sin^2\theta = \cos^2\theta \\[6pt]
x = a\tan\theta &\qquad 1 + \tan^2\theta = \sec^2\theta \\[6pt]
x = a\sec\theta &\qquad \sec^2\theta - 1 = \tan^2\theta
\end{align}
$$

For each interval of integration, we choose a range of values for $\theta$ on which the substitution is [invertible](../inverse-function/) and the sign of the function being squared can be determined. For example, in $(1)$ we take $\theta \in [-\pi/2,\pi/2],$ where $\cos\theta \geq 0,$ so the radical reduces to $a\cos\theta.$

In practice, the expression under the [square root](../radicals/) rarely appears in one of the standard forms above. A common preliminary step is to [complete the square](../completing-the-square/) in a quadratic expression $ax^2 + bx + c$ to reduce it to one of the standard cases. For example, to complete the square in $x^2 + 4x + 5,$ we write:

$$
\begin{align}
x^2 + 4x + 5 &= (x^2 + 4x + 4) + 1 \\[6pt]
             &= (x + 2)^2 + 1
\end{align}
$$

Setting $u = x + 2$ puts the radical in the form $(2)$ with $a = 1:$

$$
\begin{align}
\sqrt{x^2 + 4x + 5} &= \sqrt{(x + 2)^2 + 1} \\[6pt]
                    &= \sqrt{u^2 + 1}
\end{align}
$$

In terms of this variable, we can then use the substitution $u = \tan\theta.$ The substitutions chosen for $(1),$ $(2)$ and $(3)$ also have a geometric interpretation. If $y$ denotes the value of the radical, squaring gives the equations of three [conics](../introduction-to-conics/), one [circle](../circumference/) and two hyperbolas:

$$
\begin{align}
x^2 + y^2 &= a^2 \tag{4}\\[6pt]
y^2 - x^2 &= a^2 \tag{5}\\[6pt]
x^2 - y^2 &= a^2 \tag{6}
\end{align}
$$

Since $y$ is a square root, we consider only the part of each conic for which $y \geq 0.$

- - -

In the first quadrant, the equations of the conics $(4)$–$(6)$ can also be read as relations among the side lengths of a [right triangle](../right-triangle-trigonometry/). When $0 \lt x \lt a,$ equation $(4)$ gives $x$ and $y$ as the lengths of the legs and $a$ as the length of the hypotenuse.

![Fig. 1](svg/trigonometric-substitution-for-integrals-1.svg)

Taking $\theta$ to be the angle opposite the side of length $x,$ we can read the following ratios from the figure:

$$
\begin{align}
\sin\theta &= \frac{x}{a} \\[6pt]
\cos\theta &= \frac{y}{a} = \frac{\sqrt{a^2-x^2}}{a}
\end{align}
$$

For the [hyperbola](../hyperbola/) $(5)$ we have $x^2+a^2=y^2.$ When $x \gt 0,$ the hypotenuse has length $y,$ and taking $\theta$ opposite the side of length $x$ gives $\tan\theta=x/a.$ For $(6)$ the relation is $a^2+y^2=x^2.$ When $x \gt a,$ the hypotenuse has length $x,$ and taking $\theta$ to be the acute angle adjacent to the side of length $a$ gives $\sec\theta=x/a.$

## The form $\sqrt{a^2 - x^2}$

We now examine $(1)$ in more detail, with the radical giving the vertical coordinate of a point on the upper semicircle defined by $(4).$ To express both coordinates in terms of $\theta,$ we set:

$$
x = a\sin\theta \qquad -\frac{\pi}{2} \leq \theta \leq \frac{\pi}{2} \tag{7}
$$

Under the substitution $(7),$ the factor $1-\sin^2\theta=\cos^2\theta$ appears under the square root. The cosine is nonnegative on the chosen interval, so we obtain:

$$
\begin{align}
\sqrt{a^2-x^2} &= \sqrt{a^2(1-\sin^2\theta)} \\[6pt]
               &= a|\cos\theta| \\[6pt]
               &= a\cos\theta \tag{8}
\end{align}
$$

To integrate the radical in $(8),$ we obtain $dx=a\cos\theta \ d\theta$ from $(7).$ The product of the radical and the [differential](../differential-of-a-function/) is therefore $a^2\cos^2\theta \ d\theta.$ The [double-angle formula for cosine](../trigonometric-identities/) allows us to integrate term by term:

$$
\begin{align}
\int \sqrt{a^2-x^2} \ dx
    &= a^2\int \cos^2\theta \ d\theta \\[6pt]
    &= \frac{a^2}{2}\int (1+\cos 2\theta) \ d\theta \\[6pt]
    &= \frac{a^2}{2}\theta+\frac{a^2}{4}\sin 2\theta+c \tag{9}
\end{align}
$$

To express $(9)$ in terms of $x,$ we find the angle from $(7)$ and use $(8)$ in the double-angle formula for sine:

$$
\begin{align}
\theta &= \arcsin\left(\frac{x}{a}\right) \\[6pt]
\sin 2\theta &= 2\sin\theta\cos\theta
              = \frac{2x\sqrt{a^2-x^2}}{a^2}
\end{align}
$$

Evaluating the integral therefore gives:

$$
\int \sqrt{a^2-x^2} \ dx
= \frac{x}{2}\sqrt{a^2-x^2}+\frac{a^2}{2}\arcsin\left(\frac{x}{a}\right)+c
$$

## The form $\sqrt{x^2 + a^2}$

For $(2),$ the triangle associated with the hyperbola $(5)$ suggests the substitution $\tan\theta=x/a.$ To extend it to every $x\in\mathbb{R},$ we choose the interval on which the tangent increases from $-\infty$ to $+\infty:$

$$
x=a\tan\theta \qquad -\frac{\pi}{2}\lt\theta\lt\frac{\pi}{2} \tag{10}
$$

Applying the identity $1+\tan^2\theta=\sec^2\theta$ to the radical gives:

$$
\begin{align}
\sqrt{x^2+a^2} &= a\sqrt{1+\tan^2\theta} \\[6pt]
               &= a|\sec\theta| \\[6pt]
               &= a\sec\theta \tag{11}
\end{align}
$$

Differentiating $(10)$ gives $dx=a\sec^2\theta \ d\theta,$ and to return to $x$ after integration, we use $(10)$ to obtain $\theta=\arctan(x/a)$ and $(11)$ to express the secant as $\sec\theta=\sqrt{x^2+a^2}/a.$ As an example, consider the following integral:

$$\int \frac{dx}{\sqrt{x^2+a^2}}$$

Using the differential obtained from $(10)$ and substituting $(11)$ into the denominator gives:

$$
\begin{align}
\int \frac{dx}{\sqrt{x^2+a^2}}
    &= \int \frac{a\sec^2\theta}{a\sec\theta} \ d\theta \\[6pt]
    &= \int \sec\theta \ d\theta \tag{12}
\end{align}
$$

To integrate the secant, observe that the [derivative](../derivatives/) of $\sec\theta+\tan\theta$ is:

$$\sec\theta\tan\theta+\sec^2\theta$$

We can therefore write $(12)$ as:

$$
\begin{align}
\int \sec\theta \ d\theta
    &= \int \frac{\sec\theta\tan\theta+\sec^2\theta}{\sec\theta+\tan\theta} \ d\theta \\[6pt]
    &= \ln|\sec\theta+\tan\theta|+c \tag{13}
\end{align}
$$

Equations $(10)$ and $(11)$ give:

$$\sec\theta+\tan\theta=\frac{\sqrt{x^2+a^2}+x}{a}$$

Since $a\gt 0,$ we have $\sqrt{x^2+a^2}\gt |x|$ for every $x\in\mathbb{R}.$ The sum $x+\sqrt{x^2+a^2}$ is therefore positive, and in $(13)$ we can write:

$$
\begin{align}
\ln|\sec\theta+\tan\theta|
    &= \ln\left(\frac{x+\sqrt{x^2+a^2}}{a}\right) \\[6pt]
    &= \ln\left(x+\sqrt{x^2+a^2}\right)-\ln a
\end{align}
$$

Absorbing $-\ln a$ into the constant of integration gives:

$$
\int \frac{dx}{\sqrt{x^2+a^2}}=\ln\left(x+\sqrt{x^2+a^2}\right)+c
$$

## The form $\sqrt{x^2 - a^2}$

For $(3),$ the triangle associated with the hyperbola $(6)$ suggests setting $x=a\sec\theta.$ Differentiating this relation and applying the identity $\sec^2\theta-1=\tan^2\theta$ to the radical gives:

$$
\begin{align}
dx &= a\sec\theta\tan\theta \ d\theta \tag{14}\\[6pt]
\sqrt{x^2-a^2} &= a\sqrt{\sec^2\theta-1}
                 = a|\tan\theta| \tag{15}
\end{align}
$$

For $x\geq a$ we choose $0\leq\theta\lt\pi/2,$ so that $|\tan\theta|=\tan\theta$ in $(15).$ For $x\leq -a$ we choose $\pi/2\lt\theta\leq\pi,$ where $|\tan\theta|=-\tan\theta.$ As an example, consider the following integral:

$$\int \frac{dx}{\sqrt{x^2-a^2}}$$

We find an [antiderivative](../indefinite-integrals/) on the positive branch, where the denominator is nonzero for $x\gt a.$ On this interval $\tan\theta\gt 0,$ so the factor $a\tan\theta$ cancels when we divide $(14)$ by $(15),$ leaving the secant integral already evaluated in $(13):$

$$
\begin{align}
\int \frac{dx}{\sqrt{x^2-a^2}}
    &= \int \frac{a\sec\theta\tan\theta}{a\tan\theta} \ d\theta \\[6pt]
    &= \int \sec\theta \ d\theta \\[6pt]
    &= \ln(\sec\theta+\tan\theta)+c
\end{align}
$$

On this branch the secant and the tangent are both positive, and their sum is $(x+\sqrt{x^2-a^2})/a.$ Returning to $x$ and absorbing $-\ln a$ into the constant of integration gives:

$$
\int \frac{dx}{\sqrt{x^2-a^2}}
= \ln\left(x+\sqrt{x^2-a^2}\right)+c \qquad (x\gt a)
$$

For $x\lt -a$ the sum $x+\sqrt{x^2-a^2}$ is negative because $\sqrt{x^2-a^2}\lt |x|.$ With the [absolute value](../absolute-value/), the formula holds on both branches:

$$
\int \frac{dx}{\sqrt{x^2-a^2}}
= \ln\left|x+\sqrt{x^2-a^2}\right|+c \qquad (|x|\gt a)
$$

The constant $c$ can be chosen independently on each of the two intervals.

## Completing the square under the radical

In the preceding examples, the radical was already in one of the three standard forms, but in practice the quadratic expression under the square root is often a general [trinomial](../trinomials/), and the appropriate substitution becomes apparent only after completing the square. As an example, consider the following integral:

$$
\int \frac{dx}{\sqrt{x^2+4x+5}} \tag{16}
$$

The radical in the denominator of $(16)$ is not yet in one of the forms $(1)$–$(3).$ To complete the square in the radicand, observe that $4x$ is twice the product of $x$ and $2.$ The square of $x+2$ therefore contains the terms $x^2$ and $4x,$ but its constant term is $4.$ Writing $5=4+1$ and grouping the first three terms into a perfect square gives:

$$
\begin{align}
x^2+4x+5 &= (x^2+4x+4)+1 \\[6pt]
         &= (x+2)^2+1
\end{align}
$$

Setting $u=x+2$ now puts the radical in the form $(2)$ with $a=1.$ Since $du=dx,$ we can use the antiderivative already found with the substitution $(10)$ and then return to $x:$

$$
\begin{align}
\int \frac{dx}{\sqrt{x^2+4x+5}}
    &= \int \frac{du}{\sqrt{u^2+1}} \\[6pt]
    &= \ln\left(u+\sqrt{u^2+1}\right)+c \\[6pt]
    &= \ln\left(x+2+\sqrt{x^2+4x+5}\right)+c
\end{align}
$$

## Changing the limits of integration in a definite integral

When one of the forms $(1),$ $(2)$ or $(3)$ occurs in a [definite integral](../definite-integrals/), remember that a trigonometric substitution also requires a change in the limits of integration. For each limit in $x,$ we find the corresponding value of $\theta$ on the chosen branch. As an example, consider the following integral:

$$
\int_{1}^{\sqrt{3}} \frac{dx}{\sqrt{4-x^2}}
$$

The radical has the form $(1)$ with $a=2,$ so we set $x=2\sin\theta$ as in $(7).$ On the interval $[-\pi/2,\pi/2]$ the inverse relation is $\theta=\arcsin(x/2),$ which gives the new limits:

$$
\begin{align}
x=1 &\quad\Longrightarrow\quad \theta=\arcsin(1/2)=\frac{\pi}{6} \\[6pt]
x=\sqrt{3} &\quad\Longrightarrow\quad \theta=\arcsin(\sqrt{3}/2)=\frac{\pi}{3}
\end{align}
$$

Since $dx=2\cos\theta \ d\theta$ and $(8)$ gives $\sqrt{4-x^2}=2\cos\theta,$ the factor $2\cos\theta$ cancels throughout the interval of integration, and we can evaluate the antiderivative directly at the new limits to obtain:

$$
\begin{align}
\int_{1}^{\sqrt{3}} \frac{dx}{\sqrt{4-x^2}}
    &= \int_{\pi/6}^{\pi/3} \frac{2\cos\theta}{2\cos\theta} \ d\theta \\[6pt]
    &= \int_{\pi/6}^{\pi/3} 1 \ d\theta \\[6pt]
    &= \frac{\pi}{3}-\frac{\pi}{6}=\frac{\pi}{6}
\end{align}
$$
