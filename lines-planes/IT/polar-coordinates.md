---
title: Polar Coordinates
source: https://algebrica.org/polar-coordinates/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - cartesian-coordinates
  - coordinate-transformation
  - polar-coordinates
---
## Definizione e sistema di riferimento polare

Quando vogliamo individuare un punto $Q$ del piano possiamo identificare la sua distanza a partire da un punto fisso $O$ detto polo e indicare la direzione e il verso in cui dobbiamo muoverci a partire da $O$ per raggiungere $Q.$ Fissiamo una semiretta di origine $O,$ detta asse polare, e, per $Q\neq O,$ tracciamo la semiretta di origine $O$ passante per $Q$ e misuriamo gli angoli a partire dall'asse polare, assumendo il verso antiorario come positivo.

![IMG. 1](../svg/polar-coordinates-1.svg)

La coordinata radiale di un punto $Q\neq O$ si definisce come la seguente distanza:

$$\rho=|OQ|$$

Quindi un punto può essere rappresentato come una coppia ordinata $(\rho,\theta)$ in cui la prima componente è detta coordinata radiale e la seconda coordinata angolare o anomalia. Vediamo per prima cosa come si può passare dalle coordinate cartesiane di un punto alle sue coordinate polari. A partire da un sistema di riferimento cartesiano ortogonale, scegliamo come polo l'origine $O$ e come asse polare il semiasse positivo delle $x.$ Ruotando l'asse polare di $\pi/2$ in senso antiorario otteniamo il semiasse positivo delle $y.$

![IMG. 2](../svg/polar-coordinates-4.svg)

Nella figura sopra, se $|OA|=3,$ il punto $A$ ha coordinate cartesiane $(3,0)$ e il punto $B$ ha coordinate cartesiane $(0,3).$ Se un punto $Q$ percorre l'arco tratteggiato da $A$ a $B,$ la sua coordinata radiale (ovvero la lunghezza $|OQ|$) rimane uguale a $3,$ mentre quella angolare cresce da $0$ a $\pi/2.$ Supponiamo ora di conoscere le coordinate cartesiane $x$ e $y$ di $Q.$ Sappiamo che la coordinata radiale $\rho$ è la distanza di $Q$ dall'origine, quindi per il teorema di Pitagora abbiamo $\rho^2=x^2+y^2$ e, poiché $\rho\geq 0,$ si ha:

$$ \tag{1}
\begin{align}
\rho &= \sqrt{x^2+y^2}
\end{align}
$$

Se $Q$ coincide con il polo, la $(1)$ dà $\rho=0$ e l'angolo $\theta$ è indeterminato mentre quando $Q\neq O,$ le coordinate $x$ e $y$ sono le proiezioni orientate del segmento $OQ$ sui due assi. Se dividiamo ciascuna di esse per la lunghezza $\rho$ otteniamo il coseno e il seno di $\theta$:

$$ \tag{2}
\begin{align}
\cos\theta &= \frac{x}{\rho} \\[6pt]
\sin\theta &= \frac{y}{\rho}
\end{align}
$$

Le $(2)$ individuano un unico angolo $\theta$ nell'intervallo $[0,2\pi).$ Se $x\neq 0,$ dividendo la seconda uguaglianza per la prima otteniamo:

$$ \tag{3}
\begin{align}
\tan\theta &= \frac{y}{x}
\end{align}
$$

Poiché la tangente ha periodo $\pi,$ la $(3)$ individua due semirette opposte. Per scegliere quella che contiene $Q$ teniamo conto dei segni delle coordinate cartesiane del punto. Ponendo $\beta=\arctan(y/x)$ per $x\neq 0,$ otteniamo per ogni $Q\neq O$ il valore di $\theta$ nell'intervallo $[0,2\pi)$ nei seguenti casi:

$$
\begin{align}
\theta &=
\begin{cases}
\beta & \text{se } x\gt 0,\ y\geq 0 \\[6pt]
\beta+2\pi & \text{se } x\gt 0,\ y\lt 0 \\[6pt]
\beta+\pi & \text{se } x\lt 0 \\[6pt]
\pi/2 & \text{se } x=0,\ y\gt 0 \\[6pt]
3\pi/2 & \text{se } x=0,\ y\lt 0
\end{cases}
\end{align}
$$

Supponiamo ora di conoscere le coordinate polari $(\rho,\theta)$ del punto $Q$ e di voler ricavare le coordinate cartesiane. Per farlo, basta moltiplicare entrambi i membri di ciascuna delle $(2)$ per $\rho$ e otteniamo così le formule del passaggio inverso:

$$ \tag{4}
\begin{align}
x &= \rho\cos\theta \\[6pt]
y &= \rho\sin\theta
\end{align}
$$

Vale la pena notare che se identifichiamo il piano cartesiano con il piano complesso, le $(4)$ permettono di scrivere il numero complesso $z=x+iy$ nella sua forma trigonometrica ed esponenziale.

- - -

Vediamo ora perché uno stesso punto del piano può essere rappresentato da più coppie di coordinate polari e come possiamo sceglierne una sola per ciascun punto. Iniziamo col mostrare che se alla coordinata angolare di $Q$ aggiungiamo un numero intero di giri, la semiretta $OQ$ rimane invariata. Se indichiamo con $\sim$ la relazione tra due coppie di coordinate polari che individuano lo stesso punto, per ogni $k\in\mathbb{Z}$ abbiamo:

$$ \tag{5}
\begin{align}
(\rho,\theta) &\sim (\rho,\theta+2k\pi)
\end{align}
$$

Per eliminare l'ambiguità espressa dalla $(5)$ possiamo scegliere le coordinate che soddisfano le condizioni:

$$ \tag{6}
\begin{align}
\rho &\gt 0 \\[6pt]
0 &\leq\theta\lt 2\pi
\end{align}
$$

Con le condizioni della $(6),$ a ogni punto del piano diverso dal polo corrisponde una sola coppia di coordinate polari $(\rho,\theta)$ e, viceversa, ogni coppia che soddisfa tali condizioni individua un solo punto del piano. Infatti, ogni punto diverso dal polo determina una sola semiretta di origine $O$ e una sola distanza da $O.$ Viceversa, su ciascuna semiretta esiste un solo punto alla distanza assegnata.

- - -

Facciamo un esempio e andiamo a determinare le coordinate polari del punto $Q(-3,\sqrt{3}).$ Applicando la $(1)$ e la $(3)$ otteniamo:

$$ \tag{7}
\begin{align}
\rho &= \sqrt{(-3)^2+(\sqrt{3})^2}=2\sqrt{3} \\[6pt]
\tan\theta &= -\frac{\sqrt{3}}{3}
\end{align}
$$

Dalla seconda delle $(7)$ ricaviamo:

$$\beta=\arctan(-\sqrt{3}/3)=-\pi/6$$

Poiché $x\lt 0$ e $y\gt 0,$ il punto si trova nel secondo quadrante e quindi aggiungendo $\pi$ a $\beta$ otteniamo $\theta=5\pi/6.$ Le coordinate polari di $Q$ sono quindi:

$$Q = (2\sqrt{3},5\pi/6)$$

Determiniamo ora le coordinate cartesiane del punto di coordinate polari $(\sqrt{6},7\pi/4).$ Poiché $7\pi/4=2\pi-\pi/4,$ il coseno e il seno dell'angolo hanno lo stesso valore assoluto. Nel quarto quadrante il coseno è positivo e il seno è negativo, quindi sostituendo questi valori nelle $(4)$ otteniamo:

$$ \tag{8}
\begin{align}
x &= \sqrt{6}\cos\frac{7\pi}{4}=\sqrt{6}\frac{\sqrt{2}}{2}=\sqrt{3} \\[6pt]
y &= \sqrt{6}\sin\frac{7\pi}{4}=-\sqrt{6}\frac{\sqrt{2}}{2}=-\sqrt{3}
\end{align}
$$

In questo modo nella $(8)$ abbiamo individuato le coordinate cartesiane del punto $Q,$ che sono pari a:

$$Q = (\sqrt{3},-\sqrt{3})$$

## Distanza tra due punti in coordinate polari

Vediamo adesso come determinare la distanza tra due punti espressi in coordinate polari:

$$
\begin{align}
P_1 &=(\rho_1,\theta_1) \\[6pt]
P_2 &=(\rho_2,\theta_2)
\end{align}
$$

Supponiamo come primo caso che $O,$ $P_1$ e $P_2$ non siano allineati, quindi nel triangolo $OP_1P_2$ conosciamo le lunghezze $\rho_1$ e $\rho_2$ dei lati che hanno un estremo nel polo.

![IMG. 3](../svg/polar-coordinates-5.svg)

L'arco in grigio indica l'angolo di ampiezza $\theta_2-\theta_1$ compreso tra i due raggi. Il lato opposto a questo angolo è il segmento $P_1P_2,$ la cui lunghezza $d$ è la distanza che stiamo cercando. Ricordando che l'angolo interno in $O$ ha lo stesso coseno della differenza $\theta_2-\theta_1$ (il coseno è infatti una funzione pari e periodica di periodo $2\pi$), applicando il teorema del coseno al lato opposto a questo angolo otteniamo:

$$ \tag{10}
\begin{align}
d(P_1,P_2) &= \sqrt{\rho_1^2+\rho_2^2-2\rho_1\rho_2\cos(\theta_2-\theta_1)}
\end{align}
$$

Calcoliamo, ad esempio, la distanza tra due punti $P_1$ e $P_2$ di coordinate polari:

$$ \tag{11}
\begin{align}
P_1 &= \left(8,\frac{\pi}{12}\right) \\[6pt]
P_2 &= \left(5,\frac{5\pi}{12}\right)
\end{align}
$$

Dalle $(11)$ ricaviamo che l'angolo compreso tra le semirette $OP_1$ e $OP_2$ misura $5\pi/12-\pi/12=\pi/3$ e poiché $\cos(\pi/3)=1/2,$ applicando la $(10)$ otteniamo:

$$
\begin{align}
d(P_1,P_2) &= \sqrt{8^2+5^2-2\cdot 8\cdot 5\cos\frac{\pi}{3}} \\[6pt]
&= \sqrt{64+25-40} \\[6pt]
&= \sqrt{49}=7
\end{align}
$$

Quindi la distanza tra $P_1$ e $P_2$ è pari a $7.$

## Equazioni polari e luoghi geometrici

Finora abbiamo utilizzato le coordinate polari per individuare un punto del piano, ma vediamo ora come possiamo utilizzarle per descrivere un luogo geometrico, ossia l'insieme dei punti del piano le cui coordinate polari soddisfano una determinata equazione. Cominciamo dai casi più semplici, in cui una delle due coordinate rimane costante mentre l'altra varia. Partiamo col fissare $\rho=R,$ con $R\gt 0,$ e a far variare $\theta$ da $0$ a $2\pi,$ ottenendo in questo modo tutti i punti che distano $R$ dal polo, ossia la circonferenza di centro $O$ e raggio $R.$ Se invece fissiamo $\theta=\theta_0$ e facciamo variare $\rho$ tra $0$ e $+\infty,$ otteniamo la semiretta di origine $O$ che forma con l'asse polare l'angolo $\theta_0.$ Tracciando le circonferenze di centro $O$ a intervalli regolari di raggio e le semirette di origine $O$ a intervalli regolari di angolo otteniamo una griglia polare fatta in questo modo:

![IMG. 4](../svg/polar-coordinates-3.svg)

Nella figura i raggi di due circonferenze consecutive differiscono di un'unità e due semirette consecutive formano un angolo di $\pi/4.$ Il punto $Q$ si trova sulla terza circonferenza a partire dal polo e sulla prima semiretta che incontriamo ruotando l'asse polare in senso antiorario, quindi le sue coordinate polari sono $(3,\pi/4).$ Più in generale, un'equazione polare descrive il luogo dei punti che ammettono almeno una coppia di coordinate polari che soddisfa l'equazione ed è data da:

$$F(\rho,\theta)=0$$

Quando possiamo scrivere l'equazione nella forma $\rho=f(\theta),$ per ogni angolo del dominio di $f$ per cui $f(\theta)\geq 0,$ il valore di $f(\theta)$ indica a quale distanza dal polo si trova il punto della curva sulla semiretta corrispondente. Ad esempio, poiché $x=\rho\cos\theta,$ l'equazione polare $\rho\cos\theta=3$ descrive la retta di equazione cartesiana $x=3.$

Vediamo ora come riconoscere il luogo geometrico descritto dall'equazione polare $\rho=2R\cos\theta,$ con $R\gt 0.$ Per mostrare che si tratta di una circonferenza e determinarne il centro e il raggio, riscriviamo l'equazione in coordinate cartesiane come visto nella $(4)$ e otteniamo:

$$ \tag{12}
\begin{align}
\rho^2 &= 2R\rho\cos\theta \\[6pt]
x^2+y^2 &= 2Rx \\[6pt]
(x-R)^2+y^2 &= R^2
\end{align}
$$

Nella $(12)$ abbiamo quindi trovato la circonferenza di centro $(R,0)$ e raggio $R.$

## Summary

[class="entry-summary"]
- **Coordinata radiale** $\displaystyle \rho=\sqrt{x^2+y^2}$
- **Coordinata angolare** $\displaystyle \cos\theta=\frac{x}{\rho},\quad \sin\theta=\frac{y}{\rho}$ per $\rho\gt 0$
- **Coordinate cartesiane** $x=\rho\cos\theta,\quad y=\rho\sin\theta$
- **Distanza tra due punti** $\displaystyle d(P_1,P_2)=\sqrt{\rho_1^2+\rho_2^2-2\rho_1\rho_2\cos(\theta_2-\theta_1)}$
[/class]