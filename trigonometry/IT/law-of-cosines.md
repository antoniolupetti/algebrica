---
title: The Law of Cosines
source: https://algebrica.org/law-of-cosines/
license: CC BY-NC 4.0
tags:
  - law-of-cosines
  - triangle
  - trigonometry
---

## Definizione

Il teorema del coseno consente di risolvere i triangoli quando sono note alcune combinazioni di lati e angoli. Consideriamo un triangolo non degenere $ABC$ con lati $a = BC,$ $b = CA$ e $c = AB,$ e indichiamo con $\alpha,$ $\beta$ e $\gamma$ gli angoli nei vertici $A,$ $B$ e $C,$ come in figura:

![IMG. 1](../svg/law-of-cosines-3.svg)

Le coppie lato-angolo opposto sono quindi $(a, \alpha),$ $(b, \beta)$ e $(c, \gamma).$ Il teorema afferma che valgono le seguenti uguaglianze che consentono di calcolare un lato quando sono noti gli altri due e l'angolo compreso:

$$ \tag{1}
\begin{align}
a^2 &= b^2 + c^2 - 2bc\cos(\alpha) \\[6pt]
b^2 &= a^2 + c^2 - 2ac\cos(\beta) \\[6pt]
c^2 &= a^2 + b^2 - 2ab\cos(\gamma)
\end{align}
$$

Isolando il coseno in ciascuna uguaglianza si ottengono le seguenti formule che a partire dalla lunghezza dei lati forniscono i coseni degli angoli, le cui ampiezze si ricavano con l'arcocoseno:

$$ \tag{2}
\begin{align}
\cos(\alpha) &= \frac{b^2 + c^2 - a^2}{2bc} \\[6pt]
\cos(\beta) &= \frac{a^2 + c^2 - b^2}{2ac} \\[6pt]
\cos(\gamma) &= \frac{a^2 + b^2 - c^2}{2ab}
\end{align}
$$

Consideriamo ad esempio un triangolo con $a = b = 1$ e $c = \sqrt{3}.$ La formula per $\cos(\gamma)$ in $(2)$ permette di determinare l'angolo opposto al lato $c$ come segue:

$$
\begin{align}
\cos(\gamma) &= \frac{1^2 + 1^2 - (\sqrt{3})^2}{2 \cdot 1 \cdot 1} = -\frac{1}{2} \\[6pt]
\gamma &= \arccos\left(-\frac{1}{2}\right) = 120^\circ
\end{align}
$$

Il teorema di Pitagora è un caso particolare del teorema del coseno. Quando $\gamma = 90^\circ,$ infatti, il coseno è nullo e la terza uguaglianza della $(1),$ relativa al lato $c,$ si riduce alla relazione seguente, in cui $c$ è l'ipotenusa e $a,$ $b$ sono i cateti:

$$
c^2 = a^2 + b^2 \tag{3}
$$

Per derivare le formule in $(1),$ dimostriamo come esempio la prima uguaglianza, scegliendo un sistema di coordinate cartesiane con $A$ nell'origine e il lato $AC$ sul semiasse positivo delle ascisse. Poiché $AB = c$ e l'angolo in $A$ è $\alpha,$ i vertici hanno le seguenti coordinate:

$$ \tag{4}
\begin{align}
A &= (0, 0) \\[6pt]
B &= (c\cos(\alpha), c\sin(\alpha)) \\[6pt]
C &= (b, 0)
\end{align}
$$

Applicando la formula della distanza alle coordinate di $B$ e $C$ in $(4)$ e sviluppando i quadrati si ottiene:

$$ \tag{5}
\begin{align}
a^2 &= (b - c\cos(\alpha))^2 + (c\sin(\alpha))^2 \\[6pt]
&= b^2 - 2bc\cos(\alpha) + c^2\cos^2(\alpha) + c^2\sin^2(\alpha) \\[6pt]
&= b^2 - 2bc\cos(\alpha) + c^2(\cos^2(\alpha) + \sin^2(\alpha)) \\[6pt]
&= b^2 + c^2 - 2bc\cos(\alpha)
\end{align}
$$

L'ultimo passaggio usa l'identità $\cos^2(\alpha)+\sin^2(\alpha)=1.$ Ponendo nell'origine il vertice $B$ oppure $C,$ si ricavano le altre due uguaglianze in $(1).$

- - -

Facciamo ora alcuni esempi, iniziando dal calcolo del lato $c$ di un triangolo con $a = 8,$ $b = 6$ e angolo compreso $\gamma = 60^\circ.$ Per farlo applichiamo la terza uguaglianza della $(1),$ ottenendo:

$$ \tag{6}
\begin{align}
c^2 &= 8^2 + 6^2 - 2(8)(6)\cos(60^\circ) \\[6pt]
&= 64 + 36 - 96 \cdot \frac{1}{2} \\[6pt]
&= 52
\end{align}
$$

Quindi calcoliamo $c$ e otteniamo:

$$c = \sqrt{52} = 2\sqrt{13} \approx 7.21$$

Vediamo ora un altro esempio con i tre lati noti in modo da poter determinare un angolo. Consideriamo $a = 5,$ $b = 7$ e $c = 9$ e calcoliamo l'angolo $\gamma$ opposto al lato $c$ usando la terza formula in $(2)$ e applicando l'arcocoseno:

$$ \tag{7}
\begin{align}
\cos(\gamma) &= \frac{5^2 + 7^2 - 9^2}{2(5)(7)} \\[6pt]
&= -\frac{7}{70} = -0.1 \\[6pt]
\gamma &= \arccos(-0.1) \approx 95.7^\circ
\end{align}
$$

- - -

Dal teorema del coseno si ricava anche la formula di Erone, che permette di calcolare l'area $K$ di un triangolo a partire dalle lunghezze dei tre lati. Per prima cosa indichiamo con $s$ il semiperimetro del triangolo:

$$ \tag{8}
s = \frac{a+b+c}{2}
$$

L'area è data da:

$$K = \sqrt{s(s-a)(s-b)(s-c)} \tag{9}$$

## Interpretazione vettoriale

Il teorema del coseno si può esprimere anche in forma vettoriale, mediante il prodotto scalare. Consideriamo un triangolo $ABC$ e poniamo $\vec{u} = \overrightarrow{CB}$ e $\vec{v} = \overrightarrow{CA},$ che hanno norme $a$ e $b$ e formano un angolo $\gamma$ come in figura:

![IMG. 2](../svg/law-of-cosines-2.svg)

Per ritrovare il teorema del coseno dobbiamo esprimere $c^2$ in funzione di $a,$ $b$ e $\gamma.$ Il lato $AB,$ di lunghezza $c,$ unisce gli estremi di $\vec{u}$ e $\vec{v}$ ed è descritto dal vettore $\vec{v}-\vec{u} = \overrightarrow{BA}.$ Il quadrato della sua norma coincide con il prodotto scalare del vettore con se stesso e sviluppando questo prodotto e applicando la definizione geometrica del prodotto scalare, otteniamo a terza formula della $(1)$:

$$ \tag{10}
\begin{align}
c^2 &= \|\vec{v}-\vec{u}\|^2 \\[6pt]
&= (\vec{v}-\vec{u})\cdot(\vec{v}-\vec{u}) \\[6pt]
&= a^2+b^2-2\vec{u}\cdot\vec{v} \\[6pt]
&= a^2+b^2-2ab\cos(\gamma)
\end{align}
$$

Quando $\vec{u}$ e $\vec{v}$ sono vettori ortogonali, il loro prodotto scalare è nullo e la $(10)$ si riduce al teorema di Pitagora della $(3).$
