---
title: The Chain Rule
source: https://algebrica.org/chain-rule/
license: CC BY-NC 4.0
tags:
  - chain-rule
  - composite-functions
  - derivatives
  - differentiation-rules
---
## Definition

The chain rule is a fundamental rule of differential calculus that gives the [derivative](../derivatives/) of a [composite function](../composite-functions/) in terms of the derivatives of its component functions. Consider a composite function of the form:

$$y = f(g(x)) \tag{1}$$

If $g$ is differentiable at $x$ and $f$ is differentiable at $g(x),$ then the composite function is differentiable at $x,$ and its derivative is given by:

$$
\begin{align}
D[f(g(x))] &= f'(g(x)) \cdot g'(x) \tag{2}
\end{align}
$$

Equation $(2)$ can also be expressed in Leibniz notation by introducing the variable $u = g(x)$ and rewriting $(2)$ as follows:

$$
\begin{align}
\frac{dy}{dx} &= \frac{dy}{du} \cdot \frac{du}{dx} \tag{3}
\end{align}
$$

To prove $(2),$ fix $x$ and let $z = g(x).$ For $h \neq 0,$ the [difference quotient](../difference-quotient/) of the composite function is:

$$
\frac{f(g(x+h))-f(g(x))}{h} \tag{4}
$$

Let $w=g(x+h).$ Since $z=g(x),$ the numerator in $(4)$ is $f(w)-f(z).$ When $w \neq z,$ we can multiply and divide by $w-z$ to write $(4)$ as the product of the difference quotients of $f$ and $g$:

$$
\frac{f(w)-f(z)}{h}
= \frac{f(w)-f(z)}{w-z} \cdot \frac{w-z}{h}
$$

Even when $h \neq 0,$ we may have $w=z,$ in which case the denominator $w-z$ vanishes. We therefore define a function $\varphi$ that equals the difference quotient of $f$ for $w \neq z$ and takes the value $f'(z)$ at $w=z,$ since this is the limit of the quotient as $w \to z:$

$$
\begin{align}
\varphi(w) &=
\begin{cases}
\dfrac{f(w)-f(z)}{w-z} & w \neq z \\[6pt]
f'(z) & w = z
\end{cases} \tag{5}
\end{align}
$$

The auxiliary function defined in this way is [continuous](../continuous-functions/) at $z,$ so:

$$\lim_{w \to z} \varphi(w) = f'(z) = \varphi(z) \tag{6}$$

For $w \neq z,$ multiplying both sides of the first equality in $(5)$ by $w-z$ gives:

$$
\begin{align}
f(w)-f(z) &= \varphi(w)(w-z) \tag{7}
\end{align}
$$

Equation $(7)$ also holds when $w=z,$ since both sides vanish. We can therefore set $w=g(x+h)$ in $(7)$ and divide by $h \neq 0$ to obtain:

$$\frac{f(g(x+h)) - f(g(x))}{h} = \varphi(g(x+h)) \cdot \frac{g(x+h) - g(x)}{h} \tag{8}$$

To find the [limit](../limits/) of the product in $(8),$ observe that $g$ is continuous at $x$ because it is differentiable there, so $g(x+h) \to z$ as $h \to 0$ and, by $(6),$ the first factor tends to $f'(z).$ The second factor tends to $g'(x)$ because it is the difference quotient of $g$ at $x.$ Thus we obtain:

$$
\begin{align}
D[f(g(x))] &= \lim_{h \to 0} \left(\varphi(g(x+h)) \cdot \frac{g(x+h)-g(x)}{h}\right) \notag\\[6pt]
&= f'(z) \cdot g'(x) \notag\\[6pt]
&= f'(g(x)) \cdot g'(x) \tag{9}
\end{align}
$$

Substituting $z=g(x)$ in the last equality of $(9)$ completes the proof of $(2).$

- - -

As an example, we apply $(2)$ to find the derivative of the following composite function:

$$y = \sin(3x^2 + 2x)$$

The argument of the [sine function](../sine-function/) is the inner function $g(x)=3x^2+2x,$ whose derivative is $g'(x)=6x+2,$ while the outer function $f(t)=\sin(t)$ has derivative $f'(t)=\cos(t).$ This gives:

$$
\begin{align}
y' &= f'(g(x)) \cdot g'(x) \\[6pt]
   &= (6x+2)\cos(3x^2+2x)
\end{align}
$$

- - -

We now apply the chain rule in Leibniz notation $(3)$ to the following function:

$$y = \ln(x^2+1)$$

Writing $u=x^2+1$ for the argument of the [logarithm](../logarithmic-function/) gives $y=\ln(u),$ and the derivatives in $(3)$ become:

$$
\begin{align}
\frac{dy}{du} &= \frac{1}{u} \\[6pt]
\frac{du}{dx} &= 2x
\end{align}
$$

Multiplying the two derivatives and substituting the expression for $u$ in terms of $x$ gives:

$$
\begin{align}
\frac{dy}{dx} &= \frac{dy}{du}\cdot\frac{du}{dx} \\[6pt]
&= \frac{1}{u}\cdot 2x \\[6pt]
&= \frac{2x}{x^2+1}
\end{align}
$$
## Special cases

We now consider some special cases in which the calculation simplifies: when $g$ is differentiable at $x,$ equation $(2)$ gives the following formulas for the outer functions $t^a,$ $e^t$ and $\ln(t)$:

$$
\begin{align}
D\left[(g(x))^a\right] &= a(g(x))^{a-1}g'(x) \tag{10}\\[12pt]
D\left[e^{g(x)}\right] &= e^{g(x)}g'(x) \tag{11}\\[6pt]
D\left[\ln(g(x))\right] &= \frac{g'(x)}{g(x)} \tag{12}
\end{align}
$$

In $(10),$ the exponent $a$ is constant and the [power function](../power-function/) $t \mapsto t^a$ must be differentiable at $t=g(x).$ Equation $(12)$ requires $g(x)\gt 0.$

Consider, for example, the following function:

$$y=(x^3+2)^{50}$$

To differentiate it without expanding the power, we apply $(10)$ with $g(x)=x^3+2$ and $a=50$:

$$
\begin{align}
D\left[(x^3+2)^{50}\right] &= 50(x^3+2)^{49}\cdot 3x^2 \notag\\[6pt]
&= 150x^2(x^3+2)^{49} \tag{13}
\end{align}
$$

The square root is also a power, with exponent $a=1/2,$ and since $x^2+1\gt 0$ for every real $x,$ we can apply $(10)$ throughout $\mathbb{R}$ to obtain:

$$
\begin{align}
D\left[\sqrt{x^2+1}\right] &= \frac{1}{2}(x^2+1)^{-1/2}\cdot 2x \notag\\[6pt]
&= \frac{x}{\sqrt{x^2+1}} \tag{14}
\end{align}
$$

We now apply $(11)$ to the following function:

$$y=e^{x^3+2}$$

The exponent is the inner function $g(x)=x^3+2,$ whose derivative is $g'(x)=3x^2.$ The outer [exponential function](../exponential-function/) $e^t$ is its own derivative, so $(11)$ gives:

$$
\begin{align}
y' &= e^{g(x)}g'(x) \notag\\[6pt]
   &= 3x^2 e^{x^3+2} \tag{15}
\end{align}
$$

Finally, consider the following function:

$$y=\ln(x^3+2)$$

The logarithm is defined for $x^3+2\gt 0,$ that is, for $x\gt -\sqrt[3]{2}.$ Applying $(12)$ on this interval gives:

$$
\begin{align}
y' &= \frac{g'(x)}{g(x)} \notag\\[6pt]
   &= \frac{3x^2}{x^3+2} \tag{16}
\end{align}
$$

- - -

Equation $(2)$ also applies when the inner function is itself a composite function. To see how this works, consider a function of the form:

$$y=f(g(h(x))) \tag{17}$$

We differentiate $y$ by applying $(2)$ first to the outer function $f$ and then to the composition $g(h(x)),$ which gives:

$$
\begin{align}
y' &= f'(g(h(x))) \cdot D[g(h(x))] \notag\\[6pt]
   &= f'(g(h(x))) \cdot g'(h(x)) \cdot h'(x) \tag{18}
\end{align}
$$

In $(18),$ each derivative is evaluated at the argument of the corresponding function. Repeating this procedure for a composition of $n$ functions, each differentiable at its respective argument, gives:

$$
\begin{align}
D[f_1(f_2(\cdots f_n(x)\cdots))]
&= f_1'(f_2(\cdots f_n(x)\cdots)) \notag\\[6pt]
&\quad {}\cdot f_2'(f_3(\cdots f_n(x)\cdots)) \cdots f_n'(x) \tag{19}
\end{align}
$$

For example, in $y=\sin(e^{3x}),$ the argument of the sine is $e^{3x}$ and the exponent is $3x.$ Setting $f(s)=\sin(s),$ $g(t)=e^t$ and $h(x)=3x$ in $(18)$ gives:

$$
\begin{align}
y' &= \cos(e^{3x}) \cdot e^{3x} \cdot 3 \notag\\[6pt]
   &= 3e^{3x}\cos(e^{3x}) \tag{20}
\end{align}
$$

- - -

Finally, we use the [product rule](../differentiation-rules/) and the chain rule together to differentiate a function of the form:

$$y=x^2 e^{\sin(x)}$$

We first apply the product rule to the two factors $x^2$ and $e^{\sin(x)}.$ We then use the chain rule to find the derivative of $e^{\sin(x)}$ that appears in $(21)$:

$$
\begin{align}
y' &= 2x e^{\sin(x)} + x^2 D\left[e^{\sin(x)}\right] \tag{21}
\end{align}
$$

To find the derivative of the second factor, we use $(11)$ with $g(x)=\sin(x),$ and since $g'(x)=\cos(x),$ we obtain:

$$
\begin{align}
D\left[e^{\sin(x)}\right] &= e^{\sin(x)}\cos(x) \tag{22}
\end{align}
$$

Substituting $(22)$ into $(21)$ and factoring out $xe^{\sin(x)}$ gives:

$$
\begin{align}
y' &= 2xe^{\sin(x)} + x^2 e^{\sin(x)}\cos(x) \notag\\[6pt]
   &= xe^{\sin(x)}(2+x\cos(x)) \tag{23}
\end{align}
$$

