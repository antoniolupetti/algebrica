---
title: Heron's Formula
source: https://algebrica.org/herons-formula/
license: CC BY-NC 4.0
tags:
  - herons-formula
  - triangle
  - triangle-area
  - trigonometry
---

## Enunciato e dimostrazione

La formula di Erone consente di calcolare l'area di un triangolo conoscendo le lunghezze dei suoi lati, senza la necessità di conoscerne l'altezza. Sappiamo che l'area di un triangolo è data dalla seguente formula:

$$A = \frac{\text{base} \cdot \text{altezza}}{2} \tag{1}$$

Vediamo come la $(1)$ ammette una formulazione alternativa, considerando un triangolo con lati di lunghezze $a,$ $b$ e $c$ che soddisfano le seguenti disuguaglianze triangolari:

$$ \tag{2}
\begin{align}
a &\lt b+c \\[6pt]
b &\lt a+c \\[6pt]
c &\lt a+b
\end{align}
$$

Per prima cosa definiamo il semiperimetro $s$ del triangolo:

$$
s = \frac{a+b+c}{2} \tag{3}
$$

La formula di Erone esprime l'area $A$ del triangolo in funzione della $(3),$ nel seguente modo:

$$
A = \sqrt{s(s-a)(s-b)(s-c)} \tag{4}
$$

![IMG. 1](../svg/herons-formula-1.svg)


Se una delle disuguaglianze della $(2)$ diventa un'uguaglianza, per esempio $a=b+c,$ dalla $(3)$ segue che $s=a.$ Il fattore $s-a$ della $(4)$ si annulla: i vertici sono allineati e l'area è zero. Se un lato supera la somma degli altri due, le tre lunghezze non possono formare un triangolo.

Per fare un esempio, calcoliamo l'area del triangolo con i lati $a=13,$ $b=14$ e $c=15$ applicando la $(4).$ Per prima cosa verifichiamo che i lati soddisfino le disuguaglianze della $(2):$

$$
\begin{align}
13 &\lt 14+15=29 \\[6pt]
14 &\lt 13+15=28 \\[6pt]
15 &\lt 13+14=27
\end{align}
$$

A questo punto calcoliamo il semiperimetro e le differenze richieste dalla $(4)$:

$$ \tag{5}
\begin{align}
s &= \frac{13+14+15}{2}=21 \\[6pt]
s-a &= 21-13=8 \\[6pt]
s-b &= 21-14=7 \\[6pt]
s-c &= 21-15=6
\end{align}
$$

Sostituendo i valori della $(5)$ nella $(4)$, otteniamo che l'area del triangolo è data dalla seguente identità:

$$ \tag{6}
\begin{align}
A &= \sqrt{21\cdot8\cdot7\cdot6} \\[6pt]
&= \sqrt{7056}\\[12pt]
&= 84
\end{align}
$$
- - - 

Dimostriamo ora la formula di Erone, rappresentata nella $(4),$ usando la legge del coseno per eliminare l'angolo dall'espressione dell'area. Consideriamo il triangolo in figura, dove $\gamma$ è l'angolo compreso tra i lati $a=BC$ e $b=CA,$ opposto al lato $c=AB.$ L'altezza relativa a $b$ è $h=a\sin(\gamma).$ Dalla $(1)$ e dalla legge del coseno ricaviamo:

$$ \tag{7}
\begin{align}
A &= \frac{1}{2}ab\sin(\gamma) \\[6pt]
\cos(\gamma) &= \frac{a^2+b^2-c^2}{2ab}
\end{align}
$$

Per eliminare l'angolo $\gamma$ dalla $(7),$ riscriviamo la prima relazione della $(7)$ nella forma:

$$4A=2ab\sin(\gamma) \tag{8}$$

Eleviamo al quadrato i due membri della $(8)$ e sostituiamo $\sin^2(\gamma)$ con $1-\cos^2(\gamma)$ in modo da ottenere:

$$ \tag{9}
\begin{align}
16A^2 &= (2ab)^2\sin^2(\gamma) \\[6pt]
&= (2ab)^2-(2ab\cos(\gamma))^2 \\[6pt]
&= (2ab)^2-(a^2+b^2-c^2)^2 \\[6pt]
&= \bigl(c^2-(a-b)^2\bigr)\bigl((a+b)^2-c^2\bigr)
\end{align}
$$

Scomponendo le differenze di quadrati nella $(9),$ otteniamo quattro fattori, di cui uno è il perimetro del triangolo:

$$a+b+c=2s \tag{10}$$

Gli altri tre fattori si ottengono sottraendo da $2s$ rispettivamente $2a,$ $2b$ e $2c$:

$$ \tag{11}
\begin{align}
c-a+b &= (a+b+c)-2a = 2(s-a) \\[6pt]
c+a-b &= (a+b+c)-2b = 2(s-b) \\[6pt]
a+b-c &= (a+b+c)-2c = 2(s-c)
\end{align}
$$

Usando la $(10)$ e le tre identità della $(11),$ riscriviamo ciascuna coppia di fattori in funzione del semiperimetro:

$$ \tag{12}
\begin{align}
c^2-(a-b)^2 &= (c-a+b)(c+a-b) \\[6pt]
&= 4(s-a)(s-b) \\[6pt]
(a+b)^2-c^2 &= (a+b-c)(a+b+c) \\[6pt]
&= 4s(s-c)
\end{align}
$$

Sostituendo nella $(9)$ le due espressioni ricavate nella $(12),$ otteniamo la $(4)$:

$$
\begin{align}
16A^2 &= 4(s-a)(s-b)\cdot 4s(s-c) \\[6pt]
      &= 16s(s-a)(s-b)(s-c) \\[6pt]
A^2   &= s(s-a)(s-b)(s-c) \\[6pt]
A     &= \sqrt{s(s-a)(s-b)(s-c)}
\end{align}
$$
- - -

La formula di Erone $(4)$ appena dimostrata è simmetrica rispetto ai lati del triangolo. Infatti, permutando $a,$ $b$ e $c,$ il semiperimetro resta invariato e i fattori $s-a,$ $s-b$ e $s-c$ cambiano soltanto ordine, lasciando invariato il prodotto sotto la radice della $(4)$. Inoltre, se tutte le lunghezze vengono moltiplicate per un numero $\lambda>0,$ otteniamo un triangolo simile a quello iniziale. Indicando con $s'$ e $A'$ il nuovo semiperimetro e la nuova area, dalla $(4)$ segue che:

$$ \tag{13}
\begin{align}
s' &= \lambda s \\[6pt]
A'^2 &= s'(s'-\lambda a)(s'-\lambda b)(s'-\lambda c) \\[6pt]
&= \lambda^4s(s-a)(s-b)(s-c) \\[6pt]
&= \lambda^4A^2 \\[6pt]
A' &= \lambda^2A
\end{align}
$$

Quindi la $(13)$ mostra che se raddoppiamo la lunghezza dei lati l'area si quadruplica.

- - -

Vediamo ora come la $(4)$ si semplifica quando abbiamo un triangolo isoscele con lati:

$$ \tag{14}
\begin{align}
a &= b = l \\[6pt]
c &= d \\[6pt]
0 &\lt d \lt 2l
\end{align}
$$

Il semiperimetro è:

$$s=l+\frac{d}{2} \tag{15}$$

Poiché $a=b=l,$ dalla $(15)$ segue che $s-a=s-b=\frac{d}{2}.$ La $(4)$ diventa:

$$ \tag{16}
\begin{align}
A &= \sqrt{\left(l+\frac{d}{2}\right)\frac{d^2}{4}\left(l-\frac{d}{2}\right)} \\[6pt]
&= \frac{d}{4}\sqrt{4l^2-d^2}
\end{align}
$$

Infine, nel caso di un triangolo equilatero anche la base è uguale a $l$ e ponendo $d=l$ nella $(16)$ ricaviamo la formula dell'area in funzione del solo lato che è data dalla seguente formula:

$$ \tag{17}
\begin{align}
A &= \frac{l}{4}\sqrt{4l^2-l^2} \\[6pt]
&= \frac{\sqrt{3}}{4}l^2
\end{align}
$$

## Altezza e raggio della circonferenza inscritta

Una volta calcolata l'area, possiamo ricavare altre misure del triangolo senza determinarne gli angoli. Dalla relazione $(1)$ segue che l'altezza relativa al lato $b$ è data da

$$h=\frac{2A}{b}$$

Se vogliamo invece determinare il raggio $r$ della circonferenza inscritta nel triangolo, procediamo congiungendo il suo centro con i vertici del triangolo. I tre triangoli così formati hanno basi $a,$ $b$ e $c$ e altezza comune $r,$ perché il centro dista $r$ da ciascun lato.

![IMG. 2](../svg/herons-formula-2.svg)

Sommando le loro aree si ha:

$$ \tag{18}
\begin{align}
A &= \frac{ar}{2}+\frac{br}{2}+\frac{cr}{2} \\[6pt]
&= \frac{a+b+c}{2}r=sr
\end{align}
$$

Dividendo la $(18)$ per $s$ e usando la $(4),$ otteniamo anche un'espressione di $r$ mediante i soli lati:

$$ \tag{19}
\begin{align}
r &= \frac{A}{s} \\[6pt]
&= \sqrt{\frac{(s-a)(s-b)(s-c)}{s}}
\end{align}
$$

Nel triangolo dell'esempio precedente avevamo $A=84$ e $s=21.$ L'altezza relativa al lato $b=14$ è quindi:

$$h=\frac{2\cdot84}{14}=12$$

Mentre dalla $(19)$ il raggio della circonferenza inscritta è

$$r=\frac{84}{21}=4$$