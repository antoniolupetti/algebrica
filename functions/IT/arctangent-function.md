---
title: Arctangent Function
source: https://algebrica.org/arctangent-function/
license: CC BY-NC 4.0
tags:
  - arctangent
  - derivatives
  - inverse-trigonometric-functions
  - trigonometry
---
 
## Definizione e proprietà

L'arcotangente è l'inversa della tangente ristretta all'intervallo principale $\left(-\pi/2,\pi/2\right)$ e a ogni numero reale $x$ associa l'unico angolo di questo intervallo la cui tangente è $x.$ Possiamo definire formalmente la funzione nel seguente modo:  

$$
\begin{align}
\arctan &: \mathbb{R} \to \left(-\frac{\pi}{2}, \frac{\pi}{2}\right) \tag{1}
\end{align}
$$

Il grafico della $(1)$ è il simmetrico del ramo principale della tangente rispetto alla retta $y=x.$ 

![Grafico della funzione arcotangente](../svg/arctangent-function-1.svg)


Dalla definizione di arcotangente e dall'intervallo indicato nella $(1)$ si ricavano le seguenti proprietà.

+ Dominio: $\mathbb{R}.$
+ Immagine: $(-\pi/2,\pi/2).$
+ Periodicità: la funzione non è periodica.
+ La funzione è dispari e quindi si ha che $\arctan(-x)=-\arctan(x).$
+ La funzione è strettamente monotona crescente su tutto il dominio.
+ Unico zero: $x=0.$
+ La funzione non ha massimo o minimo.

Per $x$ reale, l'arcotangente si può esprimere mediante il logaritmo complesso. Per ottenere la formula, poniamo $w=\arctan(x)$ e dalla formula di Eulero per il seno e il coseno ricaviamo le seguenti uguaglianze:

$$
\begin{align}
x &= \tan(w)=-i\frac{e^{2iw}-1}{e^{2iw}+1} \\[6pt]
(1-ix)e^{2iw} &= 1+ix \\[6pt]
e^{2iw} &= \frac{1+ix}{1-ix} \tag{2}
\end{align}
$$

Per la $(1),$ si ha $-\pi\lt 2w\lt\pi,$ quindi $2w$ è l'argomento principale di $e^{2iw}.$ Poiché il modulo di $e^{2iw}$ è pari a $1,$ il logaritmo principale vale $\mathrm{Log}(e^{2iw})=2iw.$ Applicando $\mathrm{Log}$ ai due membri della $(2)$ e dividendo per $2i$ otteniamo la seguente espressione:

$$
\begin{align}
\arctan(x) &= -\frac{i}{2}\mathrm{Log}\left(\frac{1+ix}{1-ix}\right) \tag{3}
\end{align}
$$

## Limiti e asintoti orizzontali

Poiché l'arcotangente è crescente, i suoi limiti all'infinito coincidono con gli estremi dell'intervallo indicato nella $(1):$

$$\tag{4}
\begin{align}
\lim_{x\to+\infty}\arctan(x) &= \frac{\pi}{2} \\[6pt]
\lim_{x\to-\infty}\arctan(x) &= -\frac{\pi}{2}
\end{align}
$$

Per la $(4),$ le rette $y=\pi/2$ e $y=-\pi/2$ sono quindi asintoti orizzontali del grafico e corrispondono, per simmetria rispetto alla retta $y=x,$ agli asintoti verticali del ramo principale della tangente.

Per l'arcotangente vale il seguente limite notevole:

$$
\begin{align}
\lim_{x\to 0}\frac{\arctan(x)}{x} &= 1 \tag{5}
\end{align}
$$

Questo limite si ricava dal limite notevole:

$$ \tag{6}
\begin{align}
\lim_{t\to 0}\frac{\tan(t)}{t} &= 1
\end{align}
$$

Nella $(6),$ se si pone $t=\arctan(x),$ si ha che $x=\tan(t)$ e per continuità $t\to 0$ quando $x\to 0.$ Quindi, con pochi e semplici passaggi otteniamo il valore del limite della $(5)$:

$$
\begin{align}
\lim_{x\to 0}\frac{\arctan(x)}{x}
&= \lim_{t\to 0}\frac{t}{\tan(t)} \\[6pt]
&= \frac{1}{\displaystyle\lim_{t\to 0}\frac{\tan(t)}{t}} = 1
\end{align}
$$

## Derivata, monotonia e convessità

Per ogni $x\in\mathbb{R}$ la derivata dell'arcotangente è data da:

$$
\begin{align}
\frac{d}{dx}\arctan(x) &= \frac{1}{1+x^2} \tag{7}
\end{align}
$$

La derivata è positiva su $\mathbb{R},$ quindi l'arcotangente è strettamente crescente e non ha punti stazionari né estremi locali. Poiché la derivata vale al più $1,$ per il teorema di Lagrange, per ogni $a,b\in\mathbb{R}$ vale la seguente disuguaglianza che mostra che la funzione è lipschitziana:

$$ \tag{8}
\begin{align}
|\arctan(b)-\arctan(a)| &\leq |b-a|
\end{align}
$$

Da questo segue che l'arcotangente è uniformemente continua su tutto $\mathbb{R}.$ Per studiare la convessità, deriviamo la $(7)$ e otteniamo:

$$
\begin{align}
\frac{d^2}{dx^2}\arctan(x) &= -\frac{2x}{(1+x^2)^2} \tag{9}
\end{align}
$$

Poiché il denominatore della $(9)$ è positivo, la derivata seconda ha il segno di $-x$ e quindi l'arcotangente è convessa per $x\lt 0$ e concava per $x\gt 0,$ con un flesso nell'origine.

## Integrali

Vediamo adesso come si comporta l'arcotangente nell'integrazione e, partendo dalla $(7)$, otteniamo il seguente integrale:

$$
\begin{align}
\arctan(x) &= \int_0^x\frac{dt}{1+t^2} \tag{10}
\end{align}
$$

Dalla $(10)$ e dai limiti nella $(4)$ si ricava l'integrale improprio su tutta la retta che è dato da:

$$ \tag{11}
\begin{align}
\int_{-\infty}^{+\infty}\frac{dx}{1+x^2}
&= \frac{\pi}{2}-\left(-\frac{\pi}{2}\right)=\pi
\end{align}
$$

Per determinare invece una primitiva dell'arcotangente integriamo per parti, derivando $\arctan(x)$ e poi per sostituzione sostituzion con e $u=1+x^2$ e $du=2x \ dx,$ ottenendo:

$$
\begin{align}
\int\arctan(x) \ dx
&= x\arctan(x)-\int\frac{x}{1+x^2} \ dx \\[6pt]
&= x\arctan(x)-\frac{1}{2}\ln(1+x^2)+C \tag{12}
\end{align}
$$

Poiché la funzione arcotangente è dispari, l'integrale definito dell'arcotangente su un intervallo limitato simmetrico rispetto all'origine è nullo.

## Serie di Maclaurin

Ricaviamo ora la serie di Maclaurin dell'arcotangente, sviluppando l'integrando della $(10)$ in una serie geometrica che per $|t|\lt 1$ ha ragione $-t^2$ e vale:

$$
\begin{align}
\frac{1}{1+t^2} &= \sum_{n=0}^{\infty}(-1)^n t^{2n} \tag{13}
\end{align}
$$

Fissato $x$ con $|x|\lt 1,$ sul segmento tra $0$ e $x$ vale $|t|\leq |x|\lt 1.$ La serie geometrica nella $(13)$ converge quindi uniformemente su questo segmento e si può integrare termine a termine rispetto a $t.$ Dalla $(10)$ otteniamo:

$$
\begin{align}
\arctan(x) &= \sum_{n=0}^{\infty}(-1)^n\frac{x^{2n+1}}{2n+1} \tag{14} \\[6pt]
&= x-\frac{x^3}{3}+\frac{x^5}{5}-\frac{x^7}{7}+\cdots
\end{align}
$$

Quando nella $(14)$ si ha che $x=1$ la serie converge per il criterio di Leibniz, e ha intervallo di convergenza $[-1,1],$ mentre per determinarne la somma, osserviamo che per $0\leq x\lt 1$ la stessa serie ha somma $\arctan(x).$ Il teorema di Abel permette di passare al limite da sinistra e, per la continuità dell'arcotangente, si ottiene:

$$
\begin{align}
\sum_{n=0}^{\infty}\frac{(-1)^n}{2n+1}
&= 1-\frac{1}{3}+\frac{1}{5}-\frac{1}{7}+\cdots \\[6pt]
&= \lim_{x\to 1^-}\arctan(x)=\arctan(1)=\frac{\pi}{4} \tag{15}
\end{align}
$$