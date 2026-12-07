---
title: "Integration by Substitution: Practice Problems"
source: https://algebrica.org/integration-by-substitution-practice-problems/
license: CC BY-NC 4.0
tags:
  - change-of-variable
  - definite-integral
  - indefinite-integral
  - integration-by-substitution
---

This collection of integrals worked out by [substitution](../integration-by-substitution/) gives you practice applying the theory presented in the article on the method. Try the problems in order and work toward the answer on your own, consulting the solutions only if you get stuck on a particular step. This approach helps you develop the mathematical intuition you need to become comfortable with the method.

[class="table-1 -right"]

|                                                                        |                         |
| ---------------------------------------------------------------------- | ----------------------- |
| $$1. \quad \displaystyle\int 4x(x^2+5)^3 \ dx$$                        | [Solution](#s0fae1fab) |
| $$2. \quad \displaystyle\int 2x\sqrt{4x-5} \ dx$$                      | [Solution](#sa4b2c31f) |
| $$3. \quad \displaystyle\int \frac{x^3}{\sqrt{1-x^4}} \ dx$$           | [Solution](#s43085bda) |
| $$4. \quad \displaystyle\int 2x^3\sin(x^4) \ dx$$                      | [Solution](#s45952974) |
| $$5. \quad \displaystyle\int \frac{\cos(\sqrt{x})}{\sqrt{x}} \ dx$$    | [Solution](#s58e2b8b7) |
| $$6. \quad \displaystyle\int \frac{dx}{x(\ln x)^m}$$ | [Solution](#s2a94a134) |
| $$7. \quad \displaystyle\int \frac{e^x+e^{-x}}{e^x-e^{-x}} \ dx$$      | [Solution](#se526f42b) |
| $$8. \quad \displaystyle\int \sec^2 x\tan^5 x \ dx$$                   | [Solution](#s94fc7d22) |
| $$9. \quad \displaystyle\int \frac{1}{x+x\ln x} \ dx$$                 | [Solution](#s43c5abcb) |
| $$10. \quad \displaystyle\int \frac{1}{x}\tan(\ln x) \ dx$$             | [Solution](#sa32814e2) |
| $$11. \quad \displaystyle\int \frac{dx}{x^3+x}$$                       | [Solution](#saa99ee1b) |
| $$12. \quad \displaystyle\int \frac{dx}{1+\cot x}$$                    | [Solution](#s459a0e2e) |
| $$13. \quad \displaystyle\int \frac{\sin x\cos x}{1+\sin^2 x} \ dx$$   | [Solution](#s154c4d59) |
| $$14. \quad \displaystyle\int \frac{\sin^{-1}x}{\sqrt{1-x^2}} \ dx$$   | [Solution](#sa49731f3) |
| $$15. \quad \displaystyle\int_1^2 x^2(x^3+1)^{10} \ dx$$               | [Solution](#sf552be8f) |
| $$16. \quad \displaystyle\int_1^{\sqrt{2}} x2^{-x^2} \ dx$$            | [Solution](#sd892db9e) |
| $$17. \quad \displaystyle\int_0^{\sqrt{3}} \frac{4x}{\sqrt{x^2+1}} \ dx$$ | [Solution](#sed22bf4d) |
| $$18. \quad \displaystyle\int_{\pi/6}^{\pi/4} 2\sin(2x) \ dx$$         | [Solution](#s26e9a592) |
| $$19. \quad \displaystyle\int_0^1 \frac{e^{\sqrt{x}}}{\sqrt{x}} \ dx$$ | [Solution](#s2b8db4a0) |
| $$20. \quad \displaystyle\int_1^e \frac{\ln(\ln x)}{x} \ dx$$          | [Solution](#s3c9d517c) |
 
[/class]

## Exercise 1

We begin with a simple exercise by evaluating the following integral:

$$
\begin{align}
\int 4x(x^2+5)^3 \ dx \tag{1}
\end{align}
$$

In $(1),$ one factor is raised to the third power. We can put it in the form $u^n$ using the following substitution:

$$u=x^2+5 \tag{2}$$

We now use $(2)$ to find the differential of $u$ and then solve for $dx$:

$$
\begin{align}
du &= 2x \ dx \\[6pt]
\frac{du}{2x} &= \frac{2x \ dx}{2x} \\[6pt]
dx &= \frac{du}{2x} \tag{3}
\end{align}
$$

We can now use $(3)$ to complete the substitution in $(1)$ and rewrite the integral as follows:

$$
\begin{align}
\int 4x (u)^3 \frac{du}{2x} &= 2\int u^3 \ du \\[6pt]
                             &= \frac{u^4}{2}+c \tag{4}
\end{align}
$$

Finally, substituting $(2)$ into $(4)$ gives the family of antiderivatives in the original variable:

$$
\begin{align}
\frac{(x^2+5)^4}{2}+c \tag{5}
\end{align}
$$
## Exercise 2

We now consider what to do when, after substituting for the differential, we still have a factor to express in terms of the new variable:

$$
\begin{align}
\int 2x\sqrt{4x-5} \ dx \tag{6}
\end{align}
$$

We should always begin by checking where the integrand is defined. In $(6),$ this requires $4x-5\geq 0.$ We therefore evaluate the integral for $x\geq 5/4$ using the following substitution:

$$
\begin{align}
u &= 4x-5 \\[6pt]
du &= 4 \ dx \\[6pt]
dx &= \frac{du}{4} \\[6pt]
2x &= \frac{u+5}{2} \tag{7}
\end{align}
$$

Substituting the expressions from $(7)$ into $(6)$ gives:

$$
\begin{align}
\int 2x\sqrt{4x-5} \ dx
&= \frac{1}{8}\int (u+5)u^{1/2} \ du \\[6pt]
&= \frac{1}{8}\int \left(u^{3/2}+5u^{1/2}\right) \ du \\[6pt]
&= \frac{u^{5/2}}{20}+\frac{5u^{3/2}}{12}+c \tag{8}
\end{align}
$$

Factoring out $u^{3/2}$ in $(8)$ and returning to the variable $x,$ we obtain:

$$
\begin{align}
\int 2x\sqrt{4x-5} \ dx
&= (4x-5)^{3/2}\left(\frac{4x-5}{20}+\frac{5}{12}\right)+c \\[6pt]
&= \frac{(6x+5)(4x-5)^{3/2}}{30}+c \tag{9}
\end{align}
$$

## Exercise 3

We now evaluate an integral with a square root in the denominator.
$$
\begin{align}
\int \frac{x^3}{\sqrt{1-x^4}} \ dx \tag{10}
\end{align}
$$

In $(10),$ the square root must be real and nonzero, so the radicand must satisfy $1-x^4\gt 0,$ or equivalently $x^4\lt 1.$ The integrand is therefore defined for $-1\lt x\lt 1.$ As in the previous exercise, we set $u$ equal to the radicand and make the following substitution:

$$
\begin{align}
u &= 1-x^4 \\[6pt]
du &= -4x^3 \ dx \\[6pt]
x^3 \ dx &= -\frac{1}{4} \ du \\[6pt]
dx &= -\frac{du}{4x^3} \qquad (x\neq 0) \tag{11}
\end{align}
$$

By $(11),$ the denominator becomes $\sqrt{u}.$ Writing its reciprocal as a power allows us to integrate and return to the original variable:

$$
\begin{align}
\int \frac{x^3}{\sqrt{1-x^4}} \ dx
&= -\frac{1}{4}\int u^{-1/2} \ du \\[6pt]
&= -\frac{1}{2}\sqrt{u}+c \\[6pt]
&= -\frac{1}{2}\sqrt{1-x^4}+c \tag{12}
\end{align}
$$

## Exercise 4

We evaluate the following integral:

$$
\begin{align}
\int 2x^3\sin(x^4) \ dx \tag{13}
\end{align}
$$

In $(13)$ we make the following substitution:

$$
\begin{align}
u &= x^4 \\[6pt]
du &= 4x^3 \ dx \\[6pt]
2x^3 \ dx &= \frac{du}{2} \\[6pt]
dx &= \frac{du}{4x^3} \qquad (x\neq 0) \tag{14}
\end{align}
$$

By $(14),$ it remains to integrate the [sine](../sine-function/) of $u.$ Since one of its antiderivatives is $-\cos u,$ we obtain:

$$
\begin{align}
\int 2x^3\sin(x^4) \ dx
&= \frac{1}{2}\int \sin u \ du \\[6pt]
&= -\frac{1}{2}\cos u+c \\[6pt]
&= -\frac{1}{2}\cos(x^4)+c \tag{15}
\end{align}
$$

## Exercise 5

As in the previous exercise, the argument of the trigonometric function suggests the substitution. Here the argument is a square root:

$$
\begin{align}
\int \frac{\cos(\sqrt{x})}{\sqrt{x}} \ dx \tag{16}
\end{align}
$$

As in the other exercises, we first check where the integrand is defined, which in this case requires $x\gt 0.$ In $(16)$ we therefore set:

$$
\begin{align}
u &= \sqrt{x} \\[6pt]
du &= \frac{dx}{2\sqrt{x}} \\[6pt]
dx &= 2\sqrt{x} \ du \\[6pt]
\frac{dx}{\sqrt{x}} &= 2 \ du \tag{17}
\end{align}
$$

Using $(17),$ we can integrate the [cosine](../cosine-function/) and return to the original variable:

$$
\begin{align}
\int \frac{\cos(\sqrt{x})}{\sqrt{x}} \ dx
&= 2\int \cos u \ du \\[6pt]
&= 2\sin u+c \\[12pt]
&= 2\sin(\sqrt{x})+c \tag{18}
\end{align}
$$

## Exercise 6

We now evaluate an integral involving a power of the logarithm:

$$
\begin{align}
\int \frac{dx}{x(\ln x)^m} \tag{19}
\end{align}
$$

For $x\gt 1,$ the base of the power is positive, so $(19)$ is defined for every $m.$ We choose the [logarithm](../logarithmic-function/) as the new variable because the factor $1/x$ is its derivative:

$$
\begin{align}
u &= \ln x \\[6pt]
du &= \frac{dx}{x} \\[6pt]
dx &= x \ du \tag{20}
\end{align}
$$

When we substitute for $dx$ in $(19),$ the factor $x$ cancels. If $m\neq 1,$ the exponent $-m$ differs from $-1,$ so we can use the power rule for integration:

$$
\begin{align}
\int \frac{dx}{x(\ln x)^m}
&= \int \frac{x}{xu^m} \ du \\[6pt]
&= \int u^{-m} \ du \\[6pt]
&= \frac{u^{1-m}}{1-m}+c \\[6pt]
&= \frac{(\ln x)^{1-m}}{1-m}+c \tag{21}
\end{align}
$$

If $m=1,$ then $(20)$ gives the integral of the reciprocal of $u$:

$$
\begin{align}
\int \frac{dx}{x\ln x}
&= \int \frac{du}{u} \\[6pt]
&= \ln\lvert\ln x\rvert+c \tag{22}
\end{align}
$$
## Exercise 7

We now see how to choose a substitution by comparing the numerator and denominator of an expression involving [exponential functions](../exponential-function/):

$$
\begin{align}
\int \frac{e^x+e^{-x}}{e^x-e^{-x}} \ dx \tag{23}
\end{align}
$$

With practice, we can recognize that the derivative of the denominator in $(23)$ is the numerator, which suggests the following substitution:

$$
\begin{align}
u &= e^x-e^{-x} \\[6pt]
du &= \left(e^x+e^{-x}\right) \ dx \\[6pt]
dx &= \frac{du}{e^x+e^{-x}} \tag{24}
\end{align}
$$

When we replace the denominator in $(23)$ with $u$ and substitute the expression for $dx$ from $(24),$ the numerator $e^x+e^{-x}$ cancels with the same factor in the denominator of the expression for $dx$:

$$
\begin{align}
\int \frac{e^x+e^{-x}}{e^x-e^{-x}} \ dx
&= \int \frac{e^x+e^{-x}}{u}\cdot\frac{du}{e^x+e^{-x}} \\[6pt]
&= \int \frac{1}{u} \ du \\[6pt]
&= \ln\lvert u\rvert+c \\[12pt]
&= \ln\lvert e^x-e^{-x}\rvert+c \tag{25}
\end{align}
$$

We should always check where the original function is defined. Here the denominator in $(23)$ vanishes only at $x=0,$ so $(25)$ holds on each of the intervals $(-\infty,0)$ and $(0,+\infty).$

## Exercise 8

In the previous exercise, we chose the substitution by recognizing that the numerator was the derivative of the denominator. We now apply the same idea to an integral whose integrand is a product of trigonometric functions:

$$
\begin{align}
\int \sec^2 x\tan^5 x \ dx \tag{26}
\end{align}
$$

In $(26),$ the factor $\sec^2 x$ is the derivative of $\tan x.$ We therefore choose the [tangent](../tangent-function/) as the new variable and solve for $dx$ by dividing both sides of the equation for $du$ by $\sec^2 x$:

$$
\begin{align}
u &= \tan x \\[6pt]
du &= \sec^2 x \ dx \\[6pt]
dx &= \frac{du}{\sec^2 x} \tag{27}
\end{align}
$$

Substituting the expressions from $(27)$ into $(26)$ cancels the factor $\sec^2 x$ with the one in the denominator, leaving the fifth power of $u$ to integrate:

$$
\begin{align}
\int \sec^2 x\tan^5 x \ dx
&= \int (\sec^2 x)u^5 \frac{du}{\sec^2 x} \\[6pt]
&= \int u^5 \ du \\[6pt]
&= \frac{u^6}{6}+c \\[6pt]
&= \frac{\tan^6 x}{6}+c \tag{28}
\end{align}
$$

## Exercise 9

We now evaluate the following integral:

$$
\begin{align}
\int \frac{1}{x+x\ln x} \ dx\tag{29}
\end{align}
$$

Factoring $x$ out of the denominator allows us to rewrite $(29)$ as:

$$\int \frac{1}{x(1+\ln x)} \ dx \tag{30}$$


In $(30),$ the factor $1/x$ is the derivative of $1+\ln x,$ so we choose the latter expression as the new variable and solve for $dx$:

$$
\begin{align}
u &= 1+\ln x \\[6pt]
du &= \frac{dx}{x} \\[6pt]
dx &= x \ du \tag{31}
\end{align}
$$

When we substitute the expressions from $(31)$ into $(30),$ the factor $x$ cancels, leaving the integral of the reciprocal of $u$:

$$
\begin{align}
\int \frac{1}{x(1+\ln x)} \ dx
&= \int \frac{x}{xu} \ du \\[6pt]
&= \int \frac{1}{u} \ du \\[6pt]
&= \ln\lvert u\rvert+c \\[12pt]
&= \ln\lvert 1+\ln x\rvert+c \tag{32}
\end{align}
$$

## Exercise 10

We now evaluate an integral in which the logarithm is the argument of the tangent:

$$
\begin{align}
\int \frac{1}{x}\tan(\ln x) \ dx \tag{33}
\end{align}
$$

Since $1/x$ in $(33)$ is the derivative of $\ln x,$ we choose the logarithm as the new variable and solve for $dx$:

$$
\begin{align}
u &= \ln x \\[6pt]
du &= \frac{dx}{x} \\[6pt]
dx &= x \ du \tag{34}
\end{align}
$$

Substituting the expressions from $(34)$ into $(33)$ leaves the tangent to integrate. When we write it as the ratio of sine to cosine, the numerator is the negative of the derivative of the denominator, which accounts for the minus sign in front of the logarithm.

$$
\begin{align}
\int \frac{1}{x}\tan(\ln x) \ dx
&= \int \frac{1}{x}\tan u \cdot x \ du \\[6pt]
&= \int \frac{\sin u}{\cos u} \ du \\[6pt]
&= -\ln\lvert\cos u\rvert+c \\[12pt]
&= -\ln\lvert\cos(\ln x)\rvert+c \tag{35}
\end{align}
$$

## Exercise 11

We now evaluate the following integral:

$$
\begin{align}
\int \frac{dx}{x^3+x} \tag{36}
\end{align}
$$

Since $x\neq 0,$ we can rewrite $(36)$ by dividing the numerator and denominator by $x^3$:

$$
\begin{align}
\int \frac{dx}{x^3+x}
&= \int \frac{1/x^3}{(x^3+x)/x^3} \ dx \\[6pt]
&= \int \frac{1/x^3}{1+1/x^2} \ dx \tag{37}
\end{align}
$$

Equation $(37)$ suggests the following substitution, from which we can solve for $dx$:

$$
\begin{align}
u &= \frac{1}{x} \\[6pt]
du &= -\frac{1}{x^2} \ dx \\[6pt]
dx &= -x^2 \ du = -\frac{du}{u^2} \tag{38}
\end{align}
$$

By $(38),$ the numerator becomes $u^3$ and the differential contributes a factor of $-1/u^2.$ After cancellation, the derivative of the denominator is twice $u,$ which accounts for the factor $1/2$ in front of the logarithm:

$$
\begin{align}
\int \frac{dx}{x^3+x}
&= -\int \frac{u^3}{1+u^2}\frac{du}{u^2} \\[6pt]
&= -\frac{1}{2}\int \frac{2u}{1+u^2} \ du \\[6pt]
&= -\frac{1}{2}\ln(1+u^2)+c \\[6pt]
&= -\frac{1}{2}\ln\left(1+\frac{1}{x^2}\right)+c \tag{39}
\end{align}
$$

## Exercise 12

Consider the following integral:

$$
\begin{align}
\int \frac{dx}{1+\cot x} \tag{40}
\end{align}
$$

In $(40),$ we write the [cotangent](../cotangent-function/) as the ratio of cosine to sine and obtain:

$$
\begin{align}
\int \frac{dx}{1+\frac{\cos x}{\sin x}}
&= \int \frac{\sin x}{\sin x+\cos x} \ dx \tag{41}
\end{align}
$$

In $(41),$ the derivative of the denominator is $\cos x-\sin x.$ Subtracting this derivative from the denominator gives $2\sin x,$ which is twice the numerator. We can therefore decompose the integrand as follows:

$$
\begin{align}
\frac{\sin x}{\sin x+\cos x}
&= \frac{(\sin x+\cos x)-(\cos x-\sin x)}{2(\sin x+\cos x)} \\[6pt]
&= \frac{1}{2}-\frac{1}{2}\frac{\cos x-\sin x}{\sin x+\cos x} \tag{42}
\end{align}
$$

To integrate the second term in $(42),$ we choose the denominator as the new variable. Wherever $\cos x-\sin x\neq 0,$ we can also solve for $dx$:

$$
\begin{align}
u &= \sin x+\cos x \\[12pt]
du &= (\cos x-\sin x) \ dx \\[6pt]
dx &= \frac{du}{\cos x-\sin x} \tag{43}
\end{align}
$$

The first term in $(42)$ is constant. In the second term, the numerator multiplied by $dx$ equals $du$ by $(43).$ We thus obtain:

$$
\begin{align}
\int \frac{dx}{1+\cot x}
&= \frac{x}{2}-\frac{1}{2}\int \frac{du}{u} \\[6pt]
&= \frac{x}{2}-\frac{1}{2}\ln\lvert\sin x+\cos x\rvert+c \tag{44}
\end{align}
$$

Differentiating $(44)$ gives $(42)$ on every interval in the original domain, where $\sin x\neq 0$ and $\sin x+\cos x\neq 0.$

## Exercise 13

We now evaluate the following integral:

$$
\begin{align}
\int \frac{\sin x\cos x}{1+\sin^2 x} \ dx \tag{45}
\end{align}
$$

The derivative of $\sin^2 x$ is $2\sin x\cos x,$ which is twice the numerator in $(45).$ We therefore choose the denominator as the new variable:

$$
\begin{align}
u &= 1+\sin^2 x \\[6pt]
du &= 2\sin x\cos x \ dx \\[6pt]
dx &= \frac{du}{2\sin x\cos x} \qquad (\sin x\cos x\neq 0) \tag{46}
\end{align}
$$

Substituting the expressions from $(46)$ into $(45)$ gives:

$$
\begin{align}
\int \frac{\sin x\cos x}{1+\sin^2 x} \ dx
&= \int \frac{\sin x\cos x}{u}\cdot\frac{du}{2\sin x\cos x} \\[6pt]
&= \frac{1}{2}\int \frac{du}{u} \\[6pt]
&= \frac{1}{2}\ln u+c \\[6pt]
&= \frac{1}{2}\ln(1+\sin^2 x)+c \tag{47}
\end{align}
$$

In $(47)$ we can omit the absolute value because $1+\sin^2 x\geq 1.$ Differentiating the result gives the integrand even at the points where $\sin x\cos x=0,$ so the antiderivative is valid throughout $\mathbb{R}.$

## Exercise 14

Consider the following integral for $-1\lt x\lt 1,$ where the square root in the denominator is strictly positive:

$$
\begin{align}
\int \frac{\sin^{-1}x}{\sqrt{1-x^2}} \ dx \tag{48}
\end{align}
$$

In $(48),$ the notation $\sin^{-1}x$ in the numerator denotes the [arcsine](../arcsine-function/), the inverse of the sine function restricted to the interval $[-\pi/2,\pi/2].$ Using the notation $\arcsin x,$ we can rewrite the integral as:

$$
\begin{align}
\int \frac{\arcsin x}{\sqrt{1-x^2}} \ dx \tag{49}
\end{align}
$$

In $(49),$ the reciprocal of the square root is precisely the derivative of the arcsine in the numerator, so we choose the arcsine as the new variable and solve for $dx$:

$$
\begin{align}
u &= \arcsin x \\[6pt]
du &= \frac{dx}{\sqrt{1-x^2}} \\[6pt]
dx &= \sqrt{1-x^2} \ du \tag{50}
\end{align}
$$

When we substitute the expressions from $(50)$ into $(49),$ the square root cancels, leaving $u$ to integrate:

$$
\begin{align}
\int \frac{\arcsin x}{\sqrt{1-x^2}} \ dx
&= \int \frac{u}{\sqrt{1-x^2}}\sqrt{1-x^2} \ du \\[6pt]
&= \int u \ du \\[6pt]
&= \frac{u^2}{2}+c \\[6pt]
&= \frac{(\arcsin x)^2}{2}+c \tag{51}
\end{align}
$$

## Exercise 15

The previous exercises dealt with [indefinite integrals](../indefinite-integrals/). We now apply substitution to a [definite integral](../definite-integrals/), which requires us to express the limits of integration in terms of the new variable as well.

$$
\begin{align}
\int_1^2 x^2(x^3+1)^{10} \ dx \tag{52}
\end{align}
$$

In $(52),$ we choose the binomial raised to the tenth power as the new variable because its derivative is three times the factor $x^2.$ We then solve for $dx$:

$$
\begin{align}
u &= x^3+1 \\[6pt]
du &= 3x^2 \ dx \\[6pt]
dx &= \frac{du}{3x^2} \tag{53}
\end{align}
$$

By $(53),$ the product $x^2 \ dx$ becomes $du/3.$ Applying the same substitution to the two limits of integration in $(52)$ gives:

$$
\begin{align}
x=1 &\quad\Longrightarrow\quad u=1^3+1=2 \\[6pt]
x=2 &\quad\Longrightarrow\quad u=2^3+1=9 \tag{54}
\end{align}
$$

With the limits from $(54),$ we can evaluate the antiderivative directly in terms of $u$ to obtain:

$$
\begin{align}
\int_1^2 x^2(x^3+1)^{10} \ dx
&= \frac{1}{3}\int_2^9 u^{10} \ du \\[6pt]
&= \left[\frac{u^{11}}{33}\right]_2^9 \\[6pt]
&= \frac{9^{11}-2^{11}}{33} \tag{55}
\end{align}
$$

## Exercise 16

In the previous exercise, the substitution preserved the order of the limits of integration, but this need not always happen. We now see how the calculation changes when we choose a function that is decreasing on the interval of integration:

$$
\begin{align}
\int_1^{\sqrt{2}} x2^{-x^2} \ dx \tag{56}
\end{align}
$$

In $(56),$ the derivative of the exponent is $-2x,$ so the differential of the new variable contains the factor $x$ multiplying the exponential. This suggests the following substitution:

$$
\begin{align}
u &= -x^2 \\[6pt]
du &= -2x \ dx \\[6pt]
dx &= -\frac{du}{2x} \tag{57}
\end{align}
$$

By $(57),$ the product $x \ dx$ becomes $-du/2,$ and the limits in $(56)$ transform as follows:

$$
\begin{align}
x=1 &\quad\Longrightarrow\quad u=-1 \\[6pt]
x=\sqrt{2} &\quad\Longrightarrow\quad u=-2 \tag{58}
\end{align}
$$

The new initial limit is greater than the final one. Reversing the limits in $(58)$ changes the sign of the integral and cancels the minus sign introduced by the substitution:

$$
\begin{align}
\int_1^{\sqrt{2}} x2^{-x^2} \ dx
&= -\frac{1}{2}\int_{-1}^{-2} 2^u \ du \\[6pt]
  &= \frac{1}{2}\int_{-2}^{-1} 2^u \ du \\[6pt]
  &= \frac{1}{2\ln 2}\left[2^u\right]_{-2}^{-1} \\[6pt]
  &= \frac{1}{2\ln 2}\left(\frac{1}{2}-\frac{1}{4}\right) \\[6pt]
  &= \frac{1}{8\ln 2} \tag{59}
\end{align}
$$

## Exercise 17

Consider another definite integral:

$$
\begin{align}
\int_0^{\sqrt{3}} \frac{4x}{\sqrt{x^2+1}} \ dx \tag{60}
\end{align}
$$

By now we can use the same procedure to make the following substitutions in $(60)$:

$$
\begin{align}
u &= x^2+1 \\[6pt]
du &= 2x \ dx \\[6pt]
dx &= \frac{du}{2x} \tag{61}
\end{align}
$$

We now need the new limits of integration. Applying the substitution at $x=0,$ where the radicand equals $1,$ as well as at the upper limit gives:

$$
\begin{align}
x=0 &\quad\Longrightarrow\quad u=1 \\[6pt]
x=\sqrt{3} &\quad\Longrightarrow\quad u=(\sqrt{3})^2+1=4 \tag{62}
\end{align}
$$

Using the new limits from $(62),$ we can now rewrite the integral as:

$$
\begin{align}
\int_0^{\sqrt{3}} \frac{4x}{\sqrt{x^2+1}} \ dx
&= 2\int_1^4 u^{-1/2} \ du \\[6pt]
&= \left[4\sqrt{u}\right]_1^4 \\[6pt]
&= 4(2-1)=4 \tag{63}
\end{align}
$$

## Exercise 18

We now evaluate the following definite integral by substitution:

$$
\begin{align}
\int_{\pi/6}^{\pi/4} 2\sin(2x) \ dx \tag{64}
\end{align}
$$

In $(64),$ the factor $2$ is the derivative of the argument $2x.$ We therefore set:

$$
\begin{align}
u &= 2x \\[6pt]
du &= 2 \ dx \\[6pt]
dx &= \frac{du}{2} \tag{65}
\end{align}
$$

The substitution in $(65)$ doubles both limits and preserves their order:

$$
\begin{align}
x=\frac{\pi}{6} &\quad\Longrightarrow\quad u=\frac{\pi}{3} \\[6pt]
x=\frac{\pi}{4} &\quad\Longrightarrow\quad u=\frac{\pi}{2} \tag{66}
\end{align}
$$

When we substitute for $dx$ in $(64),$ the factor $2$ cancels, and with the limits from $(66)$ we obtain:

$$
\begin{align}
\int_{\pi/6}^{\pi/4} 2\sin(2x) \ dx
&= \int_{\pi/3}^{\pi/2} 2\sin u \frac{du}{2} \\[6pt]
&= \int_{\pi/3}^{\pi/2} \sin u \ du \\[6pt]
&= \left[-\cos u\right]_{\pi/3}^{\pi/2} \\[6pt]
&= -\cos\frac{\pi}{2}+\cos\frac{\pi}{3} \\[6pt]
&= \frac{1}{2} \tag{67}
\end{align}
$$

## Exercise 19

Consider a slightly more involved case:

$$
\begin{align}
\int_0^1 \frac{e^{\sqrt{x}}}{\sqrt{x}} \ dx \tag{68}
\end{align}
$$

The integral in $(68)$ is an [improper integral](../improper-integrals/) at $x=0$ because, as $x\to 0^+,$ the numerator tends to $1$ and the denominator tends to zero, so the integrand tends to $+\infty.$ To evaluate it, we first integrate over the shorter interval from $a$ to $1,$ with $0\lt a\lt 1,$ and then let $a$ approach zero from the right by taking the following limit:

$$
\begin{align}
\lim_{a\to 0^+}\int_a^1 \frac{e^{\sqrt{x}}}{\sqrt{x}} \ dx \tag{69}
\end{align}
$$

We therefore make the following substitution:

$$
\begin{align}
u &= \sqrt{x} \\[6pt]
du &= \frac{dx}{2\sqrt{x}} \\[6pt]
dx &= 2\sqrt{x} \ du = 2u \ du \tag{70}
\end{align}
$$

We now transform the limits in $(69)$ by applying the substitution from $(70)$ to obtain:

$$
\begin{align}
x=a &\quad\Longrightarrow\quad u=\sqrt{a} \\[6pt]
x=1 &\quad\Longrightarrow\quad u=1 \tag{71}
\end{align}
$$

This gives the following integral, whose limit is finite, so the improper integral in $(68)$ converges:

$$
\begin{align}
 \lim_{a\to 0^+} 2\int_{\sqrt{a}}^1 e^u \ du &= \lim_{a\to 0^+} 2\left(e-e^{\sqrt{a}}\right) \\[6pt]
  &= 2(e-1) \tag{72}
\end{align}
$$


## Exercise 20

We now apply the change of limits to the following integral:

$$
\begin{align}
\int_1^e \frac{\ln(\ln x)}{x} \ dx \tag{73}
\end{align}
$$

As $x$ approaches $1$ from the right, $\ln x$ approaches zero from the right and $\ln(\ln x)$ tends to $-\infty.$ To evaluate the improper integral, we choose a point $a$ with $1\lt a\lt e,$ integrate over $[a,e],$ and let $a$ approach $1$ from the right:

$$
\begin{align}
\lim_{a\to 1^+}\int_a^e \frac{\ln(\ln x)}{x} \ dx \tag{74}
\end{align}
$$

We choose the inner logarithm as the new variable because the factor $1/x$ in $(74)$ is the derivative of $\ln x.$ We find the differential and solve for $dx$:

$$
\begin{align}
u &= \ln x \\[6pt]
du &= \frac{dx}{x} \\[6pt]
dx &= x \ du = e^u \ du \tag{75}
\end{align}
$$

By $(75),$ the limits $a$ and $e$ become $\ln a$ and $1,$ respectively. We write $b=\ln a$ for the new lower limit, which approaches zero from the right. Substituting $x=e^u$ and $dx=e^u \ du$ gives:

$$
\begin{align}
\lim_{b\to 0^+}\int_b^1 \frac{\ln u}{e^u}e^u \ du = \lim_{b\to 0^+}\int_b^1 \ln u \ du \tag{76}
\end{align}
$$

To find the antiderivative in $(76),$ we [integrate by parts](../integration-by-parts/), differentiating $\ln u$ and integrating the factor $1.$ This gives $u\ln u-u,$ which we can evaluate at the new limits:

$$
\begin{align}
\lim_{a\to 1^+}\int_a^e \frac{\ln(\ln x)}{x} \ dx &= \lim_{b\to 0^+}\left[u\ln u-u\right]_b^1 \\[6pt]
  &= \lim_{b\to 0^+}\left(-1-b\ln b+b\right) \\[6pt]
  &= -1 \tag{77}
\end{align}
$$
