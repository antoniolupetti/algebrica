---
title: Sine and Cosine
source: https://algebrica.org/sine-and-cosine/
license: CC BY-NC 4.0
tags:
  - cosine
  - sine
  - trigonometric-functions
  - trigonometry
  - unit-circle
---

## Definizione e costruzione

Consideriamo un angolo orientato $\theta$ con vertice nell'origine $O$ e lato iniziale sul semiasse positivo delle ascisse. Il lato finale incontra nel punto $P$ la circonferenza unitaria di equazione:

$$x^2+y^2=1 \tag{1}$$

Il seno di $\theta$ è l'ordinata di $P.$ Nel primo quadrante, come in figura, questa coordinata è la lunghezza del segmento $\overline{OQ},$ dove $Q$ è la proiezione di $P$ sull'asse verticale. Poiché il raggio $\overline{OP}$ ha lunghezza unitaria, si ha:

$$
\sin(\theta) = \frac{\overline{OQ}}{\overline{OP}} = \frac{\overline{OQ}}{1} = y_P \tag{2}
$$

![IMG. 1](../svg/sine-and-cosine-1.svg)

Analogamente, il coseno di $\theta$ è l'ascissa di $P.$ Nel primo quadrante coincide con la lunghezza del segmento $\overline{OR},$ dove $R$ è la proiezione di $P$ sull'asse orizzontale. Si ha quindi:

$$
\cos(\theta) = \frac{\overline{OR}}{\overline{OP}} = \frac{\overline{OR}}{1} = x_P \tag{3}
$$

![IMG. 2](../svg/sine-and-cosine-2.svg)

Le relazioni $(2)$ e $(3)$ identificano il seno e il coseno di $\theta$ con l'ordinata e l'ascissa di $P$ ma resta da precisare quale valore di $\theta$ corrisponda a ciascun punto della semicirconferenza superiore. Se misuriamo l'angolo in radianti, questo valore coincide con la lunghezza dell'arco che va da $(1,0)$ a $P$ lungo la semicirconferenza. Poiché non abbiamo ancora definito la lunghezza di un arco, possiamo ricavare la stessa misura attraverso l'area del settore corrispondente, che possiamo calcolare con un integrale definito. Quando $P$ raggiunge $(-1,0),$ otteniamo un angolo piatto e il settore coincide con il semicerchio superiore. Se ricaviamo $y$ dalla $(1)$ otteniamo:

$$y=\sqrt{1-x^2} \tag{4}$$

Quindi l'integrale della $(4)$ da $-1$ a $1$ è proprio l'area del semicerchio superiore. A questo punto definiamo $\pi$ come il doppio di quest'area:

$$
\pi := 2\int_{-1}^{1}\sqrt{1-x^2} \ dx \tag{5}
$$

Quando il raggio, spostandosi sulla circonferenza, si ferma in un punto $P$ qualsiasi appartenente alla circonferenza superiore, di coordinate $P=(x,\sqrt{1-x^2})$, possiamo individuare l'area $A(x)$ del settore descritto a partire da $(1,0).$ Fissato $P,$ la sua ascissa $x$ è l'estremo inferiore dell'integrale. Se indichiamo con $t$ l'ascissa che varia da $x$ a $1$ otteniamo che a ogni $t$ corrisponde per la $(4)$ l'altezza $\sqrt{1-t^2}$ della semicirconferenza. Integrando questa altezza da $x$ a $1$ otteniamo l'area compresa tra la semicirconferenza e l'asse orizzontale su questo intervallo. Per passare da quest'area a quella del settore, aggiungiamo l'area, presa con il segno di $x,$ del triangolo di vertici $O,$ $P$ e $(x,0)$ e otteniamo:

$$
A(x) = \int_x^1 \sqrt{1-t^2} \ dt + \frac{x\sqrt{1-x^2}}{2} \tag{6}
$$

![IMG. 3](../svg/sine-and-cosine-5.svg)

Per capire come varia $A(x)$ al crescere di $x,$ deriviamo la $(6)$ nell'intervallo $-1 \lt x \lt 1,$ ottenendo: 

$$
\begin{align}
A'(x) &= -\sqrt{1-x^2} + \frac{1-2x^2}{2\sqrt{1-x^2}} \notag \\[6pt]
      &= -\frac{1}{2\sqrt{1-x^2}} \tag{7}
\end{align}
$$

La $(7)$ mostra che $A'(x)\lt 0$ per $-1\lt x\lt 1$ e poiché $A$ è continua anche agli estremi, decresce strettamente su tutto $[-1,1],$ quindi da $A(-1)=\pi/2$ a $A(1)=0.$ Questo intervallo di ascisse descrive l'intera semicirconferenza superiore, mentre per gli angoli tra $\pi$ e $2\pi$ si passa alla semicirconferenza inferiore per riflessione rispetto all'asse orizzontale.

Nel cerchio unitario la misura in radianti di un angolo al centro è il doppio dell'area del settore corrispondente. Fissato $\theta\in[0,\pi],$ cerchiamo sulla semicirconferenza superiore il punto $P$ che delimita un settore di area $\theta/2.$ Per il teorema dei valori intermedi, $A$ assume certamente questo valore e, per la stretta monotonia stabilita con la $(7),$ lo assume in un'unica ascissa $x$ che rappresenta il coseno di $\theta:$

$$
\cos\theta := A^{-1}\left(\frac{\theta}{2}\right) \tag{8}
$$

Analogamente, il seno di $\theta$ è l'ordinata di $P$ e poiché sulla semicirconferenza superiore l'ordinata è non negativa, dall'equazione $(1)$ ricaviamo:

$$
\sin\theta = \sqrt{1-\cos^2\theta} \tag{9}
$$

Dalla $(9)$ otteniamo l'identità trigonometrica fondamentale che ricordiamo esprime il teorema di Pitagora sulla circonferenza unitaria e che si esprime come:

$$\sin^2\theta + \cos^2\theta = 1 \tag{10}$$

Aggiungere un multiplo intero di un giro completo riporta $P$ nella stessa posizione sulla circonferenza unitaria, quindi le sue coordinate si ripetono con periodo $2\pi$:

$$
\begin{aligned}
\sin(\theta+2\pi k) &= \sin\theta \quad k\in\mathbb{Z} \\[6pt]
\cos(\theta+2\pi k) &= \cos\theta \quad k\in\mathbb{Z}
\end{aligned} \tag{11}
$$

In generale, per calcolare il seno e il coseno di un angolo qualsiasi $\theta,$ basta dunque considerare l'unico $\theta'\in[0,2\pi)$ che differisce da $\theta$ per un multiplo intero di $2\pi.$ Se $0\leq\theta'\leq\pi,$ si applicano le definizioni $(8)$ e $(9)$ mentre se $\pi\lt\theta'\lt 2\pi,$ il punto associato a $\theta'$ è il simmetrico, rispetto all'asse orizzontale, del punto associato a $2\pi-\theta'.$ Questa riflessione conserva l'ascissa e cambia il segno dell'ordinata, perciò si ha:

$$
\begin{aligned}
\sin\theta' &= -\sin(2\pi - \theta') \\[6pt]
\cos\theta' &= \cos(2\pi - \theta')
\end{aligned} \tag{12}
$$

## Identità trigonometriche

Esistono delle relazioni essenziali che legano il seno e il coseno di un angolo che sono alla base di molte trasformazioni trigonometriche che si incontrano nei problemi. Tra le più frequenti ci sono le formule di duplicazione e di addizione:

$$
\begin{aligned}
&\sin(2x) = 2\sin(x)\cos(x) \\[6pt]
&\cos(2x) = \cos^{2}(x) - \sin^{2}(x) \\[6pt]
&\cos(2x) = 1 - 2\sin^{2}(x) \\[6pt]
&\cos(2x) = 2\cos^{2}(x) - 1 \\[6pt]
&\sin(x+y) = \sin(x)\cos(y) + \cos(x)\sin(y) \\[6pt]
&\cos(x+y) = \cos(x)\cos(y) - \sin(x)\sin(y)
\end{aligned} \tag{13}
$$

Scrivendo $3x=2x+x,$ possiamo combinare le formule di addizione e di duplicazione per ricavare quelle dell'angolo triplo. Ad esempio, per esprimere $\cos(3x)$ in termini del solo $\cos(x),$ usiamo la quarta identità della $(13),$ e sostituiamo $\sin^2(x)$ con $1-\cos^2(x)$ mediante l'identità pitagorica, ottenendo:

$$
\begin{align}
\cos(3x) &= \cos(2x)\cos(x)-\sin(2x)\sin(x) \notag \\[6pt]
         &= (2\cos^2(x)-1)\cos(x)-2\sin^2(x)\cos(x) \notag \\[6pt]
         &= \cos(x)\bigl[2\cos^2(x)-1-2(1-\cos^2(x))\bigr] \notag \\[6pt]
         &= 4\cos^3(x)-3\cos(x) \tag{14}
\end{align}
$$

Lo stesso processo si può seguire con il seno, scegliendo la terza identità della $(13),$ ottenendo:

$$
\begin{align}
\sin(3x) &= \sin(2x)\cos(x)+\cos(2x)\sin(x) \notag \\[6pt]
         &= 2\sin(x)\cos^2(x)+(1-2\sin^2(x))\sin(x) \notag \\[6pt]
         &= \sin(x)\bigl[2(1-\sin^2(x))+1-2\sin^2(x)\bigr] \notag \\[6pt]
         &= 3\sin(x)-4\sin^3(x) \tag{15}
\end{align}
$$

## Valori notevoli

Le tabelle seguenti raccolgono i valori del seno per gli angoli che si incontrano più frequentemente, espressi in radianti:

$$
\begin{align}
x &= -\pi/2  &\quad& \sin(-\pi/2) = -1 \\[6pt]
x &= -\pi/3  &\quad& \sin(-\pi/3) = -\sqrt{3}/2 \\[6pt]
x &= -\pi/4  &\quad& \sin(-\pi/4) = -\sqrt{2}/2 \\[6pt]
x &= -\pi/6  &\quad& \sin(-\pi/6) = -1/2 \\[6pt]
x &= 0       &\quad& \sin(0) = 0 \\[6pt]
x &= \pi/6   &\quad& \sin(\pi/6) = 1/2 \\[6pt]
x &= \pi/4   &\quad& \sin(\pi/4) = \sqrt{2}/2 \\[6pt]
x &= \pi/3   &\quad& \sin(\pi/3) = \sqrt{3}/2 \\[6pt]
x &= \pi/2   &\quad& \sin(\pi/2) = 1
\end{align}
$$

Lo stesso vale per il coseno:

$$
\begin{align}
x &= -\pi/2  &\quad& \cos(-\pi/2) = 0 \\[6pt]
x &= -\pi/3  &\quad& \cos(-\pi/3) = 1/2 \\[6pt]
x &= -\pi/4  &\quad& \cos(-\pi/4) = \sqrt{2}/2 \\[6pt]
x &= -\pi/6  &\quad& \cos(-\pi/6) = \sqrt{3}/2 \\[6pt]
x &= 0       &\quad& \cos(0) = 1 \\[6pt]
x &= \pi/6   &\quad& \cos(\pi/6) = \sqrt{3}/2 \\[6pt]
x &= \pi/4   &\quad& \cos(\pi/4) = \sqrt{2}/2 \\[6pt]
x &= \pi/3   &\quad& \cos(\pi/3) = 1/2 \\[6pt]
x &= \pi/2   &\quad& \cos(\pi/2) = 0
\end{align}
$$

## Funzioni seno e coseno

Finora abbiamo descritto il seno e il coseno di un angolo attraverso le coordinate del punto $P$ sulla circonferenza unitaria. Quindi possiamo definire il seno e il coseno come due funzioni. In particolare, per tracciare il grafico della funzione seno, riportiamo $x$ sull'asse orizzontale e l'ordinata di $P$ sull'asse verticale, ottenendo così la sinusoide di equazione $y=\sin(x),$ di ampiezza $1$ e periodo $2\pi.$

![IMG. 4](../svg/sine-and-cosine-3.svg)

Di seguito alcune proprietà della funzione:

+ Dominio: $x \in \mathbb{R}$
+ Immagine: $y \in \mathbb{R} : -1 \leq y \leq 1$
+ Periodicità: periodica in $x$ con periodo $2 \pi$
+ Parità: dispari, $\sin(-x) = -\sin(x)$

Con lo stesso ragionamento possiamo definire la funzione coseno $f(x) = \cos(x)$ che associa a ogni angolo $x,$ espresso in radianti, il corrispondente valore del coseno. Il suo grafico è un'onda periodica di periodo $2 \pi$ e ampiezza 1, che oscilla tra -1 e 1.

![IMG. 5](../svg/sine-and-cosine-4.svg)

Di seguito sono elencate le proprietà fondamentali della funzione coseno:

+ Dominio: $x \in \mathbb{R}$
+ Immagine: $y \in \mathbb{R} : -1 \leq y \leq 1$
+ Periodicità: periodica in $x$ con periodo $2\pi$
+ Parità: pari, $\cos(-x) = \cos(x)$

> Una trattazione dettagliata della funzione seno e della funzione coseno, compresi valori notevoli, limiti, derivate e integrali, è fornita nelle rispettive voci.

## Alcune considerazioni finali

Nel campo complesso, seno e coseno permettono di scrivere un numero complesso in forma trigonometrica a partire dalla sua forma algebrica che richiamiamo di seguito:

$$z=a+bi \tag{16}$$

Per $z\ne 0,$ indichiamo con $r=\sqrt{a^2+b^2}$ il modulo di $z$ e con $\theta$ un suo argomento, ossia un angolo orientato dal semiasse reale positivo alla semiretta uscente dall'origine e passante per $z.$ La parte reale e quella immaginaria sono rispettivamente $a=r\cos\theta$ e $b=r\sin\theta.$ Sostituendo nella $(16)$ otteniamo:

$$z=r(\cos\theta+i\sin\theta) \tag{17}$$

Per $z=0$ il modulo è nullo e l'argomento è indefinito.


- - -

Seno e coseno diventano essenziali negli integrali, in particolare nella tecnica nota come sostituzione trigonometrica, in cui si semplificano espressioni della forma seguente sostituendo la variabile $x$ con una funzione trigonometrica adatta:

$$
\begin{aligned}
\sqrt{a^2 - x^2} \\[6pt]
\sqrt{x^2 + a^2} \\[6pt]
\sqrt{x^2 - a^2}
\end{aligned} \tag{18}
$$

Consideriamo ad esempio il seguente integrale:

$$
I=\int \frac{1}{\sqrt{4-x^2}} \ dx \tag{19}
$$

L'integranda è definita per $-2\lt x\lt 2$ e per questi valori effettuiamo la seguente sostituzione, scegliendo $-\pi/2\lt\theta\lt\pi/2$ affinché $\cos\theta$ sia positivo:

$$
\begin{align}
x &= 2\sin\theta \notag \\[6pt]
dx &= 2\cos\theta \ d\theta \notag \\[6pt]
\sqrt{4-x^2} &= 2\sqrt{1-\sin^2\theta}=2\cos\theta \tag{20}
\end{align}
$$

Sostituendo nella $(19)$ il differenziale e il radicale ottenuti nella $(20),$ si ha:

$$
\begin{align}
I &= \int \frac{2\cos\theta}{2\cos\theta} \ d\theta \\[6pt]
  &= \theta+C
\end{align}
$$

Dalla sostituzione ricaviamo $\theta=\arcsin(x/2),$ perciò $I=\arcsin(x/2)+C.$

- - -

L'integrazione permette anche di descrivere l'ortogonalità di seno e coseno. Per interi positivi $n$ e $m,$ sull'intervallo $[-\pi,\pi]$ valgono le seguenti relazioni:

$$
\begin{aligned}
\int_{-\pi}^{\pi} \sin(nx)\cos(mx) \ dx &= 0 \\[6pt]
\int_{-\pi}^{\pi} \cos(nx)\cos(mx) \ dx &=
\begin{cases}
\pi & n = m \\
0 & n \ne m
\end{cases} \\[6pt]
\int_{-\pi}^{\pi} \sin(nx)\sin(mx) \ dx &=
\begin{cases}
\pi & n = m \\
0 & n \ne m
\end{cases}
\end{aligned} \tag{21}
$$

In pratica due funzioni sono ortogonali quando il loro prodotto scalare è nullo. Gli integrali della $(21)$ sono esempi del prodotto scalare tra funzioni reali continue su $[-\pi,\pi],$ definito da:

$$ \tag{22}
\langle f,g\rangle=\int_{-\pi}^{\pi} f(x)g(x) \ dx
$$