---
title: Gaussian Integral
source: https://algebrica.org/gaussian-integral/
license: CC BY-NC 4.0
tags:
  - gaussian-function
  - gaussian-integral
  - improper-integrals
  - polar-coordinates
---

## Definizione e convergenza

L'integrale di Gauss è l'integrale improprio della funzione $e^{-x^2}$ e il suo valore è dato dalla seguente formula:

$$
\begin{align}
I=\int_{-\infty}^{+\infty}e^{-x^2} \ dx=\sqrt{\pi} \tag{1}
\end{align}
$$

Per $x=0$ l'integranda vale $e^0=1$ e questo è il suo valore massimo, poiché per ogni $x\neq 0$ l'esponente $-x^2$ è negativo. Quando $|x|\to+\infty$ il valore $e^{-x^2}$ tende a zero, ma poiché l'intervallo di integrazione è illimitato, questo non basta a garantire che l'area sotto la curva della $(1)$ sia finita:

![IMG. 1](../svg/gaussian-integral-1.svg)

Per questo motivo, prima di calcolare il valore dell'integrale, verifichiamo che converga. Intanto, notiamo che la funzione integranda è pari e quindi basta studiare il suo comportamento nel semiasse positivo. Nell'intervallo $[0,1]$ la funzione è continua e quindi integrabile e per $x\geq 1$ vale $x^2\geq x,$ da cui otteniamo la seguente disuguaglianza:

$$0\lt e^{-x^2}\leq e^{-x}$$

Per il criterio del confronto per gli integrali impropri, possiamo quindi scrivere:

$$
\begin{align}
\int_1^{+\infty}e^{-x^2} \ dx
&\leq \int_1^{+\infty}e^{-x} \ dx=e^{-1} \tag{2}
\end{align}
$$

La $(2)$ assicura la convergenza sul semiasse positivo e, per simmetria, anche su quello negativo. Per calcolare $I,$ scriviamo $I^2$ come prodotto di due copie dello stesso integrale, una nella variabile $x$ e l'altra nella variabile $y.$ Otteniamo così un integrale doppio in coordinate cartesiane:

$$
\begin{align}
I^2
&=\left(\int_{-\infty}^{+\infty}e^{-x^2} \ dx\right)
  \left(\int_{-\infty}^{+\infty}e^{-y^2} \ dy\right) \\[6pt]
&=\iint_{\mathbb{R}^2}e^{-(x^2+y^2)} \ dx \ dy \tag{3}
\end{align}
$$

Nella $(3)$ introduciamo le coordinate polari ponendo:

$$
\begin{align}
x &= r\cos\theta \notag \\[6pt]
y &= r\sin\theta \tag{4}
\end{align}
$$

Per la $(4)$ l'esponente si riduce a $-r^2.$ Per capire come cambia il prodotto $dx \ dy,$ consideriamo un piccolo settore di corona circolare. L'area del settore è approssimativamente il prodotto dello spessore per la lunghezza dell'arco interno. Alla distanza $r$ dall'origine, a un angolo $d\theta$ corrisponde un arco di lunghezza $r \ d\theta.$ In forma differenziale, per uno spessore $dr$ si ha:

$$dA=r \ dr \ d\theta \tag{5}$$

Per integrare su tutto il piano facciamo variare il raggio $r$ da $0$ a $+\infty$ e l'angolo $\theta$ da $0$ a $2\pi.$ Usando la $(4)$ e la $(5),$ la $(3)$ diventa:

$$
\begin{align}
I^2=\int_0^{2\pi}\left(\int_0^{+\infty}e^{-r^2}r \ dr\right) \ d\theta \tag{6}
\end{align}
$$

Possiamo calcolare l'integrale interno della $(6)$ per sostituzione, con $u=r^2$ e $du=2r \ dr$ e con gli estremi che restano invariati, per cui si ha:

$$
\begin{align}
\int_0^{+\infty}e^{-r^2}r \ dr
&=\frac{1}{2}\int_0^{+\infty}e^{-u} \ du
=\frac{1}{2} \tag{7}
\end{align}
$$

A questo punto, sostituendo la $(7)$ nella $(6)$ si ottiene:

$$
\begin{align}
I^2 &= \int_0^{2\pi}\frac{1}{2} \ d\theta = \pi \tag{8}
\end{align}
$$

Poiché l'integranda $e^{-x^2}$ è strettamente positiva per ogni $x,$ anche il suo integrale $I$ è positivo e dalla $(8)$ segue quindi $I=\sqrt{\pi},$ come affermato nella $(1).$

## Scala, simmetria e traslazione

A partire dalla $(1)$ possiamo calcolare come varia l'area sotto la funzione gaussiana quando cambiamo la scala orizzontale. Consideriamo la funzione esponenziale:

$$e^{-ax^2} \tag{9}$$

Quando nella $(9)$ il coefficiente $a\gt 0,$ il grafico della funzione si restringe se $a\gt 1$ e si allarga se $0\lt a\lt 1.$ Per applicare la $(1)$ vogliamo riscrivere l'integranda nella forma $e^{-t^2}$ e poiché $ax^2=(\sqrt{a}x)^2,$ possiamo porre per sostituzione che $t=\sqrt{a}x$ e $dx=dt/\sqrt{a}.$ Per vedere come la sostituzione influisce sugli estremi di integrazione, possiamo notare che $\sqrt{a}\gt 0,$ e quindi gli estremi restano invariati. Otteniamo quindi:

$$
\begin{align}
\int_{-\infty}^{+\infty}e^{-ax^2} \ dx
&=\frac{1}{\sqrt{a}}\int_{-\infty}^{+\infty}e^{-t^2} \ dt \\[6pt]
&=\sqrt{\frac{\pi}{a}} \tag{10}
\end{align}
$$

La $(10)$ dà l'area sotto la curva della funzione per $a\gt 0.$ Se $a\leq 0,$ si ha $e^{-ax^2}\geq 1$ su tutta la retta e l'integrale diverge.

Per $a\gt 0,$ la funzione nella $(9)$ è pari e quindi il suo grafico è simmetrico rispetto all'asse delle ordinate e l'area sotto la curva a destra dell'origine è uguale a quella a sinistra. Sul semiasse positivo si ottiene perciò la metà del valore calcolato nella $(10):$

$$
\begin{align}
\int_0^{+\infty}e^{-ax^2} \ dx
=\frac{1}{2}\sqrt{\frac{\pi}{a}} \tag{11}
\end{align}
$$

Vediamo infine il caso della traslazione orizzontale che sposta il centro della gaussiana da $0$ a $b\in\mathbb{R}$ come ad esempio nell'immagine:

![Traslazione orizzontale della gaussiana](../svg/gaussian-integral-2.svg)

Per calcolare l'area sotto la curva traslata poniamo sempre per sostituzione $u=x-b$ e $du=dx$ mentre gli estremi restano invariati. In questo modo ritroviamo l'integrale della $(10):$

$$
\begin{align}
\int_{-\infty}^{+\infty}e^{-a(x-b)^2} \ dx
&=\int_{-\infty}^{+\infty}e^{-au^2} \ du \\[6pt]
&=\sqrt{\frac{\pi}{a}} \tag{12}
\end{align}
$$

Poiché la curva è simmetrica rispetto alla retta $x=b,$ l'area da ciascun lato di $b$ è la metà del valore dato dalla $(12):$

$$
\begin{align}
\int_{-\infty}^{b}e^{-a(x-b)^2} \ dx
&=\int_b^{+\infty}e^{-a(x-b)^2} \ dx \\[6pt]
&=\frac{1}{2}\sqrt{\frac{\pi}{a}} \tag{13}
\end{align}
$$

## Momenti della gaussiana

Vediamo adesso come si calcolano i cosiddetti momenti della gaussiana centrata nell'origine, ovvero gli integrali nella seguente forma, con $a\gt 0$ e $n$ intero non negativo:

$$
\begin{align}
\int_{-\infty}^{+\infty} x^n e^{-ax^2} \ dx \tag{14}
\end{align}
$$

Questi integrali convergono assolutamente perché, per $|x|\to+\infty,$ il fattore esponenziale decresce più rapidamente di qualsiasi potenza inversa di $|x|.$ Quando $n$ è dispari, anche l'integranda è dispari e l'integrale su tutta la retta è nullo. Quando invece $n$ è pari, riprendiamo la $(10)$ e poniamo:

$$
\begin{align}
J(a) &= \int_{-\infty}^{+\infty} e^{-ax^2} \ dx
      = \sqrt{\frac{\pi}{a}} \tag{15}
\end{align}
$$

Derivando l'integranda rispetto ad $a$ compare il fattore $-x^2.$ Fissato $a_0\gt 0,$ per $a\geq a_0/2$ il valore assoluto della derivata soddisfa la seguente disuguaglianza:

$$x^2e^{-ax^2}\leq x^2e^{-a_0x^2/2} \tag{16}$$

Il termine maggiorante della $(16)$ è integrabile ed è anche indipendente da $a,$ quindi possiamo derivare sotto il segno di integrale in $a_0$ ottenendo così il momento del secondo ordine:

$$
\begin{align}
\int_{-\infty}^{+\infty}x^2e^{-ax^2} \ dx
&=-J'(a)=\frac{\sqrt{\pi}}{2a^{3/2}} \tag{17}
\end{align}
$$

In generale, per ricavare il momento di ordine $2m,$ con $m\geq 1,$ deriviamo $m$ volte la $(10)$ e otteniamo la seguente uguaglianza, in cui il doppio fattoriale $(2m-1)!!$ indica il prodotto degli interi dispari da $1$ a $2m-1.$

$$
\begin{align}
\int_{-\infty}^{+\infty}x^{2m}e^{-ax^2} \ dx
&=(-1)^m J^{(m)}(a) \\[6pt]
&=\frac{(2m-1)!!}{(2a)^m}\sqrt{\frac{\pi}{a}} \tag{18}
\end{align}
$$

## Esponente quadratico

La $(12)$ permette di trattare anche un esponente scritto nella seguente forma quadratica, dove $a\gt 0$ e $p,q\in\mathbb{R}$:

$$-ax^2+px+q \tag{19}$$

La $(19)$ determina quindi integrali di questo tipo:

$$
\begin{align}
\int_{-\infty}^{+\infty} e^{-ax^2+px+q} \ dx \tag{20}
\end{align}
$$

Per applicare la $(12)$ all'integrale $(20),$ dobbiamo ricondurre l'esponente alla forma $-a(x-b)^2$ più una costante e a questo scopo ricorriamo al metodo del completamento del quadrato nella $(19):$

$$
\begin{align}
-ax^2+px+q
&=-a\left(x-\frac{p}{2a}\right)^2+q+\frac{p^2}{4a} \tag{21}
\end{align}
$$

Il termine $q+p^2/(4a)$ nella $(21)$ è indipendente da $x,$ perciò il suo esponenziale si può raccogliere fuori dall'integrale, mentre per quello che rimane possiamo applicare la $(12)$ con centro $b=p/(2a),$ ottenendo:

$$
\begin{align}
\int_{-\infty}^{+\infty}e^{-ax^2+px+q} \ dx
&=e^{q+p^2/(4a)}\sqrt{\frac{\pi}{a}} \tag{22}
\end{align}
$$

Consideriamo la $(22)$ nel caso $a=2,$ $p=4$ e $q=0.$ Per la $(21)$ l'esponente si riscrive come $-2(x-1)^2+2,$ quindi possiamo raccogliere il fattore $e^2$ e applicare la $(12)$ alla gaussiana centrata in $x=1$ ottenendo:

$$
\begin{align}
\int_{-\infty}^{+\infty}e^{-2x^2+4x} \ dx
&=e^2\int_{-\infty}^{+\infty}e^{-2(x-1)^2} \ dx \\[6pt]
&=e^2\sqrt{\frac{\pi}{2}} \tag{23}
\end{align}
$$
