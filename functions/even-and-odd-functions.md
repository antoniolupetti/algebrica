---
title: Even and Odd Functions
source: https://algebrica.org/even-and-odd-functions/
license: CC BY-NC 4.0
tags:
  - even-function
  - function-parity
  - function-symmetry
  - odd-function
---

## Even functions

The parity of a [function](../functions/) can be read from the symmetry of its graph about the $y$-axis or the origin of the coordinate plane. In the first case, when the graph is symmetric about the vertical axis, the function is even, while a function whose graph is symmetric about the origin is odd. A function may also have neither symmetry or both, as the zero function does. Let $f: D \to \mathbb{R}$ be defined on a [domain](../determining-the-domain-of-a-function/) symmetric about the origin, meaning that $-x\in D$ for every $x\in D.$ The function is even if the following identity holds:

$$
f(-x) = f(x) \quad \forall \ x \in D \tag{1}
$$

For example, the function $f(x) = x^2$ satisfies $(1)$ because $(-x)^2 = x^2,$ as the symmetry of the [parabola](../parabola/) in the figure shows:

![IMG. 1](svg/even-and-odd-functions-1.svg)

In general, the parity of a [power function](../power-function/) $f(x) = x^n,$ with $n \in \mathbb{N},$ depends on its exponent. The function is even when $n$ is even and odd when $n$ is odd. The [cosine function](../cosine-function/) is another example of an even function:

![IMG. 2](svg/even-and-odd-functions-2.svg)

As we know, cosine is periodic with period $2\pi$ and its graph is symmetric about the vertical axis. Its parity is expressed by the identity $\cos(-x)=\cos x,$ which holds for every real $x.$ In particular, at $x=\pi$ we have:

$$\cos(\pi) = \cos(-\pi) = -1 \tag{2}$$

The [absolute value function](../absolute-value-function/) is another example of an even function, since for every $x$ we have $|-x| = |x|:$

![IMG. 1](../numbers/svg/absolute-value-1.svg)


The symmetry in these examples has several uses, one of which is that we can evaluate the integral of an even function by integrating over half the interval. More precisely, if $f$ is integrable and even on $[-a,a],$ with $a \gt 0,$ then $(1)$ implies that the integrals over $[-a,0]$ and $[0,a]$ are equal, and adding them gives the following identity:

$$
\int_{-a}^{a} f(x) \ dx = 2\int_0^a f(x) \ dx \tag{3}
$$

![IMG. 3](../integrals/svg/definite-integrals-5.svg)

## Odd functions

To examine odd functions, consider a function $f: D \to \mathbb{R}$ whose domain $D$ is symmetric about the origin. The function $f$ is odd if the following identity holds for every $x\in D:$

$$
f(-x) = -f(x) \tag{4}
$$

Returning to the power function $x^n,$ this time with an odd exponent, we can plot the function $f(x) = x^3.$

![IMG. 4](svg/even-and-odd-functions-3.svg)

As the figure shows, the graph is symmetric about the origin. More generally, every power $x^{2n+1}$ with $n$ a nonnegative [integer](../integers/) is odd. Just as cosine provides an example of an even function, the [sine function](../sine-function/) provides an example of an odd function:

![IMG. 5](svg/even-and-odd-functions-4.svg)

Sine is periodic with period $2\pi$ and satisfies $\sin(-x)=-\sin x$ for every real $x.$ For example, at $x=\pi/2$ we have:

$$
\sin\left(-\frac{\pi}{2}\right) = -\sin\left(\frac{\pi}{2}\right) = -1 \tag{5}
$$

As in the even case, symmetry is useful here: in particular, if $f$ is odd and integrable on $[-a,a],$ then $(4)$ shows that the [definite integrals](../definite-integrals/) over $[-a,0]$ and $[0,a]$ are negatives of each other, so their sum is always zero:

$$
\int_{-a}^{a} f(x) \ dx = 0 \tag{6}
$$

Thus, however complicated the integrand may be, $(6)$ gives the integral immediately without any calculation.

![IMG. 6](../integrals/svg/definite-integrals-6.svg)


If, however, we want the geometric area $S$ given by $S_1 + S_2,$ we must integrate $|f(x)|,$ and since $|f|$ is even, $(3)$ gives:

$$
S = \int_{-a}^{a} |f(x)| \ dx = 2\int_0^a |f(x)| \ dx \tag{7}
$$

To see the distinction, recall that the integral measures signed area: the two regions in the figure have the same area, but one lies above the $x$-axis and the other below it, so their contributions cancel, as in $(6).$ Equation $(7)$ answers the question of how to calculate the total area of the two regions, and $(7)$ holds in this case because both contributions are positive.

## Properties

We now examine some properties of parity, starting with the only function that is both even and odd, namely the zero function:

$$f(x) = 0\tag{8}$$ 
This is straightforward to prove: if $f$ is both even and odd, definitions $(1)$ and $(4)$ imply that the following holds for every $x:$

$$f(x) = f(-x) = -f(x) \tag{9}$$

Adding $f(x)$ to both sides of $f(x) = -f(x)$ gives $2f(x) = 0,$ which yields $(8).$ We now apply the definitions to the sum of two functions $f$ and $g.$ If both are even, then by $(1)$ each term retains its value when we replace $x$ with $-x,$ so the following equality holds:

$$
\begin{align}
(f+g)(-x) &= f(-x)+g(-x) \\[6pt]
          &= f(x)+g(x) = (f+g)(x) \tag{10}
\end{align}
$$

If both functions are odd, each term changes sign by $(4)$ and we obtain:

$$
\begin{align}
(f+g)(-x) &= -f(x)-g(x) \\[6pt]
          &= -(f+g)(x) \tag{11}
\end{align}
$$

For the product of $f$ and a constant $c$ we have:

$$
(cf)(-x) = cf(-x) \tag{12}
$$

It follows from $(12)$ that $cf$ has the same parity as $f.$ For the product of two even functions, both factors retain their values, so the product is even as well. The same holds for two odd functions because the two changes of sign cancel, giving:

$$
\begin{align}
(fg)(-x) &= (-f(x))(-g(x)) \\[6pt]
         &= f(x)g(x) = (fg)(x) \tag{13}
\end{align}
$$

Now suppose that $f$ is differentiable on an open interval symmetric about the origin. By the [chain rule](../chain-rule/), the [derivative](../derivatives/) of $f(-x)$ is $-f'(-x),$ because the derivative of $-x$ is $-1.$ Thus, if $f$ is even, differentiating both sides of $(1)$ gives:

$$
-f'(-x) = f'(x) \tag{14}
$$

It follows from $(14)$ that $f'(-x)=-f'(x),$ so $f'$ is odd. If $f$ is odd, differentiating $(4)$ gives:

$$
-f'(-x) = -f'(x) \tag{15}
$$

The two minus signs in $(15)$ cancel, so $f'$ is even. Equations $(14)$ and $(15)$ therefore show that differentiation reverses parity.

Consider the [composite function](../composite-functions/) $h(x)=f(g(x)).$ If $g$ is even, $(1)$ gives $g(-x)=g(x),$ so the composite is even for any outer function $f:$

$$
h(-x)=f(g(-x))=f(g(x))=h(x) \tag{16}
$$

If $g$ is odd, $(4)$ gives:

$$
h(-x)=f(-g(x)) \tag{17}
$$

It follows from $(17)$ that if the outer function $f$ is even, $h$ is even as well, while if $f$ is odd, $h$ is also odd.

## Examples

We begin the examples by determining the parity of the following function:

$$
f(x)=\ln\left(\frac{1+x}{1-x}\right) \tag{18}
$$

First recall that the [logarithm](../logarithmic-function/) is defined when its argument is positive. We therefore determine the sign of the fraction to solve the following [inequality](../inequalities/):

$$
\frac{1+x}{1-x}\gt 0
$$

Solving gives the domain $(-1,1),$ which is symmetric about the origin. Replacing $x$ with $-x$ in $(18)$ turns the argument of the logarithm into its reciprocal, so the function is odd:

$$
\begin{align}
f(-x) &= \ln\left(\frac{1-x}{1+x}\right) \\[6pt]
      &= -\ln\left(\frac{1+x}{1-x}\right) = -f(x)
\end{align}
$$

Next, consider a sum of functions of the following form:

$$
f(x)=\cos(2x)+\cos(3x) \tag{19}
$$

Changing the sign of $x$ changes the sign of both arguments, but each cosine retains its value. Both terms are therefore even, and by $(10)$ their sum is even as well. Now consider the sum:

$$
f(x)=\arctan x+\frac{x}{1+x^2} \tag{20}
$$

The [arctangent function](../arctangent-function/) is odd, and the second term changes sign when we go from $x$ to $-x,$ because only its numerator changes sign. We can therefore apply $(11)$ and conclude that the function in $(20)$ is odd. To see what changes when we pass from a sum to a product, consider the product of two odd functions:

$$
f(x)=\sin x\sin(2x) \tag{21}
$$

At $-x$ the two factors are $-\sin x$ and $-\sin(2x),$ respectively, so the minus signs cancel as in $(13)$ and the product in $(21)$ is even. We now consider the [Gaussian function](../gaussian-function/) and check the parity of its derivative:

$$
f(x)=e^{-x^2} \tag{22}
$$

First, since $(-x)^2=x^2,$ the function in $(22)$ is even. Computing its derivative by the chain rule gives:

$$
f'(x)=-2xe^{-x^2}
$$

When we replace $x$ with $-x,$ only the factor $-2x$ changes sign, so the derivative is odd, in agreement with $(14).$ Finally, we apply $(17)$ to the following composite function:

$$
h(x)=\cos(\arctan x) \tag{23}
$$

Returning to the arctangent in $(20),$ we see that the inner function is odd, so at $-x$ the argument of the cosine becomes $-\arctan x.$ Since cosine is even, we again obtain $\cos(\arctan x),$ which shows that the function in $(23)$ is even.

## Decomposition into even and odd parts

As we saw at the outset, a function is in general neither even nor odd. However, every function defined on a domain symmetric about the origin can be written as the sum of an even function and an odd function. Consider such a function $f$ and define the following decomposition:

$$ \tag{24}
\begin{align}
f_{\mathrm{e}}(x) &= \frac{f(x) + f(-x)}{2} \\[6pt]
f_{\mathrm{o}}(x) &= \frac{f(x) - f(-x)}{2}
\end{align}
$$

In $(24),$ replacing $x$ with $-x$ interchanges $f(x)$ and $f(-x)$ but leaves their sum unchanged, so $f_{\mathrm{e}}$ is even, while their difference changes sign, so $f_{\mathrm{o}}$ is odd. Adding the two parts cancels the terms involving $f(-x)$ and gives:

$$
f_{\mathrm{e}}(x)+f_{\mathrm{o}}(x)=f(x) \tag{25}
$$

To verify that the decomposition in $(25)$ is unique, suppose we write $f=g+h,$ with $g$ even and $h$ odd. When we go from $x$ to $-x,$ only $h$ changes sign, so the following two identities hold:

$$
\begin{align}
f(x) &= g(x)+h(x) \\[6pt]
f(-x) &= g(x)-h(x) \tag{26}
\end{align}
$$

Adding the two equations in $(26)$ gives $2g(x),$ while subtracting the second from the first gives $2h(x).$ Dividing by two and comparing with $(24)$ gives $g=f_{\mathrm{e}}$ and $h=f_{\mathrm{o}}.$

A classic example is the [exponential function](../exponential-function/) $f(x)=e^x.$ Since $f(-x)=e^{-x},$ we can apply $(24)$ to write $(25)$ in the form:

$$
e^x = \frac{e^x+e^{-x}}{2} + \frac{e^x-e^{-x}}{2} \tag{27}
$$

By definition, the first term is the [hyperbolic cosine](../hyperbolic-cosine-function/) and the second is the [hyperbolic sine](../hyperbolic-sine-function/), so we can rewrite $(27)$ as:

$$
e^x = \cosh x + \sinh x \tag{28}
$$

This gives a form consistent with $(25).$
