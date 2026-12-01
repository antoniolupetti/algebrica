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
## Introduzione

La sostituzione trigonometrica consente di calcolare integrali in cui compare la radice quadrata di un'espressione di secondo grado, introducendo una variabile $\theta$ e scegliendo la sostituzione $x = \phi(\theta)$ in modo che un'identità trigonometrica trasformi il radicando in un quadrato. Per $a \gt 0,$ le tre forme canoniche del radicale coinvolte sono le seguenti:

$$
\begin{align}
\sqrt{a^2 - x^2} &\qquad x \in [-a, a] \tag{1}\\[6pt]
\sqrt{x^2 + a^2} &\qquad x \in \mathbb{R} \tag{2}\\[6pt]
\sqrt{x^2 - a^2} &\qquad x \in (-\infty, -a] \cup [a, +\infty) \tag{3}
\end{align}
$$

Per scegliere quale sostituzione effettuare, raccogliamo $a^2$ nel radicando, in modo che nella $(1)$ otteniamo il fattore $1-(x/a)^2,$ che suggerisce di porre $x/a=\sin\theta.$ Lo stesso principio si può seguire sfruttando le identità pitagoriche in modo da sostituire la tangente nella $(2)$ e la secante nella $(3):$

$$
\begin{align}
x = a\sin\theta &\qquad 1 - \sin^2\theta = \cos^2\theta \\[6pt]
x = a\tan\theta &\qquad 1 + \tan^2\theta = \sec^2\theta \\[6pt]
x = a\sec\theta &\qquad \sec^2\theta - 1 = \tan^2\theta
\end{align}
$$

Su ciascun intervallo di integrazione, poi, si sceglie un intervallo per $\theta$ in cui la sostituzione sia invertibile e si possa determinare il segno della funzione che compare al quadrato. Per esempio, nella $(1)$ si prende $\theta \in [-\pi/2,\pi/2],$ dove $\cos\theta \geq 0,$ così il radicale si riduce ad $a\cos\theta.$

Tenete conto che nella pratica, l'espressione sotto radice raramente si presenta già in una delle forme canoniche indicate sopra. Un tipico passaggio preliminare consiste nel riscrivere un'espressione quadratica $ax^2 + bx + c$ in una forma riconducibile a uno dei casi standard, mediante il completamento del quadrato. Per esempio, per completare il quadrato di $x^2 + 4x + 5,$ scriviamo:

$$
\begin{align}
x^2 + 4x + 5 &= (x^2 + 4x + 4) + 1 \\[6pt]
             &= (x + 2)^2 + 1
\end{align}
$$

Ponendo $u = x + 2,$ il radicale assume la forma $(2)$ con $a = 1:$

$$
\begin{align}
\sqrt{x^2 + 4x + 5} &= \sqrt{(x + 2)^2 + 1} \\[6pt]
                    &= \sqrt{u^2 + 1}
\end{align}
$$

In questa variabile si può quindi applicare la sostituzione $u = \tan\theta.$ Le sostituzioni scelte per le forme $(1),$ $(2)$ e $(3)$ hanno anche un significato geometrico. Se indichiamo con $y$ il valore del radicale, elevando al quadrato otteniamo le equazioni di tre coniche, in particolare di una circonferenza e di due iperboli:

$$
\begin{align}
x^2 + y^2 &= a^2 \tag{4}\\[6pt]
y^2 - x^2 &= a^2 \tag{5}\\[6pt]
x^2 - y^2 &= a^2 \tag{6}
\end{align}
$$

Poiché $y$ è una radice quadrata, di ciascuna conica si considera soltanto la parte con $y \geq 0.$

- - -

Nel primo quadrante le equazioni delle coniche $(4)$–$(6)$ si possono leggere anche come relazioni tra i lati di un triangolo rettangolo. Quando $0 \lt x \lt a,$ la $(4)$ assegna ai cateti le lunghezze $x$ e $y$ e all'ipotenusa la lunghezza $a.$

![Fig. 1](../svg/trigonometric-substitution-for-integrals-1.svg)

Prendendo come $\theta$ l'angolo opposto al cateto $x,$ dalla figura si ottengono i rapporti:

$$
\begin{align}
\sin\theta &= \frac{x}{a} \\[6pt]
\cos\theta &= \frac{y}{a} = \frac{\sqrt{a^2-x^2}}{a}
\end{align}
$$

Per l'iperbole $(5)$ si ha $x^2+a^2=y^2.$ Con $x \gt 0,$ l'ipotenusa è $y$ e, scegliendo $\theta$ opposto al cateto $x,$ si ottiene $\tan\theta=x/a.$ Per la $(6)$ si ha invece $a^2+y^2=x^2.$ Con $x \gt a,$ l'ipotenusa è $x$ e, scegliendo $\theta$ adiacente al cateto $a,$ si ottiene $\sec\theta=x/a.$

## La forma $\sqrt{a^2 - x^2}$

Vediamo nel dettaglio la $(1)$ in cui il radicale è l'ordinata della semicirconferenza superiore di equazione $(4).$ Per esprimere entrambe le coordinate in funzione di $\theta,$ poniamo:

$$
x = a\sin\theta \qquad -\frac{\pi}{2} \leq \theta \leq \frac{\pi}{2} \tag{7}
$$

Con la sostituzione $(7)$ compare sotto radice il fattore $1-\sin^2\theta=\cos^2\theta.$ Nell'intervallo scelto il coseno è non negativo, quindi otteniamo:

$$
\begin{align}
\sqrt{a^2-x^2} &= \sqrt{a^2(1-\sin^2\theta)} \\[6pt]
               &= a|\cos\theta| \\[6pt]
               &= a\cos\theta \tag{8}
\end{align}
$$

Per integrare il radicale della $(8),$ ricaviamo $dx=a\cos\theta \ d\theta$ dalla $(7).$ Il prodotto del radicale per il differenziale dà così $a^2\cos^2\theta \ d\theta.$ La formula di duplicazione del coseno permette di integrare termine a termine:

$$
\begin{align}
\int \sqrt{a^2-x^2} \ dx
    &= a^2\int \cos^2\theta \ d\theta \\[6pt]
    &= \frac{a^2}{2}\int (1+\cos 2\theta) \ d\theta \\[6pt]
    &= \frac{a^2}{2}\theta+\frac{a^2}{4}\sin 2\theta+c \tag{9}
\end{align}
$$

Per esprimere la $(9)$ in funzione di $x,$ ricaviamo l'angolo dalla $(7)$ e usiamo la $(8)$ nella formula di duplicazione del seno:

$$
\begin{align}
\theta &= \arcsin\left(\frac{x}{a}\right) \\[6pt]
\sin 2\theta &= 2\sin\theta\cos\theta
              = \frac{2x\sqrt{a^2-x^2}}{a^2}
\end{align}
$$

Quindi risolvendo l'integrale si ottiene:

$$
\int \sqrt{a^2-x^2} \ dx
= \frac{x}{2}\sqrt{a^2-x^2}+\frac{a^2}{2}\arcsin\left(\frac{x}{a}\right)+c
$$

## La forma $\sqrt{x^2 + a^2}$

Per la forma $(2),$ il triangolo associato all'iperbole $(5)$ suggerisce la sostituzione $\tan\theta=x/a.$ Per estenderla a ogni $x\in\mathbb{R},$ scegliamo l'intervallo in cui la tangente cresce da $-\infty$ a $+\infty:$

$$
x=a\tan\theta \qquad -\frac{\pi}{2}\lt\theta\lt\frac{\pi}{2} \tag{10}
$$

Applicando l'identità $1+\tan^2\theta=\sec^2\theta$ al radicale, otteniamo:

$$
\begin{align}
\sqrt{x^2+a^2} &= a\sqrt{1+\tan^2\theta} \\[6pt]
               &= a|\sec\theta| \\[6pt]
               &= a\sec\theta \tag{11}
\end{align}
$$

Differenziando la $(10)$ otteniamo $dx=a\sec^2\theta \ d\theta$ e per tornare a $x$ dopo l'integrazione, la $(10)$ dà $\theta=\arctan(x/a)$ e la $(11)$ esprime la secante come $\sec\theta=\sqrt{x^2+a^2}/a.$ Calcoliamo, per esempio, il seguente integrale:

$$\int \frac{dx}{\sqrt{x^2+a^2}}$$

Usando il differenziale ricavato dalla $(10)$ e sostituendo al denominatore l'espressione $(11),$ otteniamo:

$$
\begin{align}
\int \frac{dx}{\sqrt{x^2+a^2}}
    &= \int \frac{a\sec^2\theta}{a\sec\theta} \ d\theta \\[6pt]
    &= \int \sec\theta \ d\theta \tag{12}
\end{align}
$$

Per integrare la secante, osserviamo che la derivata di $\sec\theta+\tan\theta$ è:

$$\sec\theta\tan\theta+\sec^2\theta$$

Possiamo quindi scrivere la $(12)$ come:

$$
\begin{align}
\int \sec\theta \ d\theta
    &= \int \frac{\sec\theta\tan\theta+\sec^2\theta}{\sec\theta+\tan\theta} \ d\theta \\[6pt]
    &= \ln|\sec\theta+\tan\theta|+c \tag{13}
\end{align}
$$

Dalla $(10)$ e dalla $(11)$ segue che:

$$\sec\theta+\tan\theta=\frac{\sqrt{x^2+a^2}+x}{a}$$

Poiché $a\gt 0,$ si ha $\sqrt{x^2+a^2}\gt |x|$ per ogni $x\in\mathbb{R}.$ La somma $x+\sqrt{x^2+a^2}$ è quindi positiva e nella $(13)$ possiamo scrivere:

$$
\begin{align}
\ln|\sec\theta+\tan\theta|
    &= \ln\left(\frac{x+\sqrt{x^2+a^2}}{a}\right) \\[6pt]
    &= \ln\left(x+\sqrt{x^2+a^2}\right)-\ln a
\end{align}
$$

Assorbendo $-\ln a$ nella costante di integrazione, otteniamo:

$$
\int \frac{dx}{\sqrt{x^2+a^2}}=\ln\left(x+\sqrt{x^2+a^2}\right)+c
$$

## La forma $\sqrt{x^2 - a^2}$

Per la forma $(3),$ il triangolo associato all'iperbole $(6)$ suggerisce di porre $x=a\sec\theta.$ Differenziando questa relazione e applicando al radicale l'identità $\sec^2\theta-1=\tan^2\theta,$ otteniamo:

$$
\begin{align}
dx &= a\sec\theta\tan\theta \ d\theta \tag{14}\\[6pt]
\sqrt{x^2-a^2} &= a\sqrt{\sec^2\theta-1}
                 = a|\tan\theta| \tag{15}
\end{align}
$$

Per $x\geq a$ scegliamo $0\leq\theta\lt\pi/2,$ così nella $(15)$ si ha $|\tan\theta|=\tan\theta.$ Per $x\leq -a$ scegliamo $\pi/2\lt\theta\leq\pi,$ dove $|\tan\theta|=-\tan\theta.$ Calcoliamo, per esempio, il seguente integrale:

$$\int \frac{dx}{\sqrt{x^2-a^2}}$$

Calcoliamo la primitiva sul ramo positivo, dove il denominatore è diverso da zero per $x\gt a.$ In questo intervallo $\tan\theta\gt 0,$ quindi il fattore $a\tan\theta$ si semplifica nel rapporto tra la $(14)$ e la $(15)$ e ritroviamo così l'integrale della secante già calcolato nella $(13):$

$$
\begin{align}
\int \frac{dx}{\sqrt{x^2-a^2}}
    &= \int \frac{a\sec\theta\tan\theta}{a\tan\theta} \ d\theta \\[6pt]
    &= \int \sec\theta \ d\theta \\[6pt]
    &= \ln(\sec\theta+\tan\theta)+c
\end{align}
$$

Sul ramo scelto la secante e la tangente sono entrambe positive e la loro somma è $(x+\sqrt{x^2-a^2})/a.$ Tornando a $x$ e assorbendo $-\ln a$ nella costante di integrazione, otteniamo:

$$
\int \frac{dx}{\sqrt{x^2-a^2}}
= \ln\left(x+\sqrt{x^2-a^2}\right)+c \qquad (x\gt a)
$$

Per $x\lt -a$ la somma $x+\sqrt{x^2-a^2}$ è negativa, poiché $\sqrt{x^2-a^2}\lt |x|.$ Con il valore assoluto la formula vale su entrambi i rami:

$$
\int \frac{dx}{\sqrt{x^2-a^2}}
= \ln\left|x+\sqrt{x^2-a^2}\right|+c \qquad (|x|\gt a)
$$

La costante $c$ può essere scelta indipendentemente su ciascuno dei due intervalli.

## Completamento del quadrato sotto radice

Negli esempi precedenti, il radicale era già scritto in una delle tre forme canoniche ma nella pratica, l'espressione quadratica sotto radice è spesso un trinomio generico e la sostituzione si riconosce solo dopo aver completato il quadrato. Calcoliamo ad esempio il seguente integrale:

$$
\int \frac{dx}{\sqrt{x^2+4x+5}} \tag{16}
$$

Il radicale al denominatore della $(16)$ non si presenta ancora in una delle forme $(1)$–$(3).$ Completiamo quindi il quadrato del radicando, osservando che il termine $4x$ è il doppio prodotto di $x$ e $2.$ Il quadrato di $x+2$ contiene dunque i termini $x^2$ e $4x,$ ma ha termine costante $4.$ Quindi si ha che $5=4+1$ e raccogliendo i primi tre termini nel quadrato otteniamo:

$$
\begin{align}
x^2+4x+5 &= (x^2+4x+4)+1 \\[6pt]
         &= (x+2)^2+1
\end{align}
$$

A questo punto ponendo $u=x+2,$ il radicale assume la forma $(2)$ con $a=1.$ Poiché $du=dx,$ possiamo usare la primitiva già ricavata con la sostituzione $(10)$ e infine tornare a $x:$

$$
\begin{align}
\int \frac{dx}{\sqrt{x^2+4x+5}}
    &= \int \frac{du}{\sqrt{u^2+1}} \\[6pt]
    &= \ln\left(u+\sqrt{u^2+1}\right)+c \\[6pt]
    &= \ln\left(x+2+\sqrt{x^2+4x+5}\right)+c
\end{align}
$$

## Cambio degli estremi in un integrale definito

Quando in un integrale definito compare una delle forme $(1),$ $(2)$ o $(3),$ è importante ricordare che la sostituzione trigonometrica richiede di trasformare anche gli estremi di integrazione. Per ciascun estremo in $x$ ricaviamo il corrispondente valore di $\theta$ sul ramo scelto. Calcoliamo, per esempio, il seguente integrale:

$$
\int_{1}^{\sqrt{3}} \frac{dx}{\sqrt{4-x^2}}
$$

Il radicale ha la forma $(1)$ con $a=2,$ quindi poniamo $x=2\sin\theta$ come nella $(7).$ Nell'intervallo $[-\pi/2,\pi/2]$ la relazione inversa è $\theta=\arcsin(x/2),$ da cui ricaviamo i nuovi estremi:

$$
\begin{align}
x=1 &\quad\Longrightarrow\quad \theta=\arcsin(1/2)=\frac{\pi}{6} \\[6pt]
x=\sqrt{3} &\quad\Longrightarrow\quad \theta=\arcsin(\sqrt{3}/2)=\frac{\pi}{3}
\end{align}
$$

Poiché $dx=2\cos\theta \ d\theta$ e la $(8)$ dà $\sqrt{4-x^2}=2\cos\theta,$ il fattore $2\cos\theta$ si semplifica su tutto l'intervallo di integrazione e possiamo così valutare la primitiva direttamente nei nuovi estremi, ottenendo:

$$
\begin{align}
\int_{1}^{\sqrt{3}} \frac{dx}{\sqrt{4-x^2}}
    &= \int_{\pi/6}^{\pi/3} \frac{2\cos\theta}{2\cos\theta} \ d\theta \\[6pt]
    &= \int_{\pi/6}^{\pi/3} 1 \ d\theta \\[6pt]
    &= \frac{\pi}{3}-\frac{\pi}{6}=\frac{\pi}{6}
\end{align}
$$
