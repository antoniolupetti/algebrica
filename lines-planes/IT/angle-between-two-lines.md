---
title: Angle Between Two Lines
source: https://algebrica.org/angle-between-two-lines/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - angle-between-lines
  - determinants
  - dot-product
  - gram-matrix
  - slope
  - trigonometry
  - vectors
---
## Calcolo mediante i coefficienti angolari

Come abbiamo visto, due rette distinte nel piano possono essere parallele o incidenti. Quando le rette sono incidenti, formano due coppie di angoli opposti al vertice. Indichiamo con $\theta$ l'ampiezza del minore di questi angoli, pari a $\pi/2$ se le rette sono perpendicolari. Misuriamo le inclinazioni $\theta_1$ e $\theta_2$ in senso antiorario a partire dal verso positivo dell'asse $x,$ con $0\le\theta_1\le\theta_2\lt\pi,$ e indichiamo con $\varphi=\theta_2-\theta_1$ la loro differenza. Nella prima figura $\varphi$ è acuto e coincide quindi con l'angolo tra le rette, ossia $\theta=\varphi.$

![IMG. 1](../svg/lines-2.svg)


Supponiamo che nessuna delle due rette sia verticale e indichiamo i rispettivi coefficienti angolari nel seguente modo:

$$ \tag{1}
\begin{align}
m_1 &= \tan\theta_1 \\[6pt]
m_2 &= \tan\theta_2
\end{align}
$$

Per esprimere $\tan\varphi$ in funzione dei coefficienti angolari, usiamo la formula della tangente della differenza di due angoli:

$$\tan(\alpha-\beta)=\frac{\tan\alpha-\tan\beta}{1+\tan\alpha\tan\beta} \tag{2}$$

Se anche $\varphi\ne\pi/2,$ possiamo applicare la $(2)$ ponendo $\alpha=\theta_2$ e $\beta=\theta_1$ e così otteniamo:

$$ \tag{3}
\begin{align}
\tan\varphi &= \tan(\theta_2-\theta_1) \\[6pt]
 &= \frac{\tan\theta_2-\tan\theta_1}{1+\tan\theta_1\tan\theta_2}
\end{align}
$$

Nel caso della prima figura la $(3)$ dà direttamente $\tan\theta.$ Nella seconda figura, invece, la differenza $\varphi=\theta_2-\theta_1$ è ottusa. L'angolo tra le rette è quindi quello adiacente a $\varphi,$ indicato in figura con $\theta.$

![IMG. 2](../svg/angle-between-two-lines-2.svg)

Poiché i due angoli sono supplementari, $\theta=\pi-\varphi$ e $\tan\theta=-\tan\varphi.$ In questo caso $\tan\varphi$ è negativa, per cui in entrambe le configurazioni vale $\tan\theta=|\tan\varphi|.$ Sostituendo nella $(3)$ i valori dati dalla $(1)$ otteniamo:

$$\tan\theta=\left|\frac{m_2-m_1}{1+m_1m_2}\right| \tag{4}$$

Se $m_1=m_2,$ le rette sono parallele e la $(4)$ dà $\theta=0.$ Il denominatore si annulla per $m_1m_2=-1,$ ossia quando le rette sono perpendicolari. Se una retta è verticale, usiamo le inclinazioni $\pi/2$ e $\alpha$ delle due rette e otteniamo $\theta=|\pi/2-\alpha|.$ Per fare un esempio, applichiamo la $(4)$ alle rette:

$$ \tag{5}
\begin{align}
2x-y-4 &= 0 \\[6pt]
3x+4y-12 &= 0
\end{align}
$$

Isolando $y$ ricaviamo $m_1=2$ e $m_2=-3/4,$ quindi:

$$ \tag{6}
\begin{align}
\tan\theta &= \left|\frac{-3/4-2}{1+2(-3/4)}\right|=\frac{11}{2}
\end{align}
$$

Per ricavare l'angolo dalla $(6)$ usiamo l'arcotangente e si ha che $\theta=\arctan(11/2)\approx 1.391$ radianti, cioè circa $79.70^\circ.$

## Calcolo mediante le equazioni implicite

Se le rette sono date in forma implicita, possiamo calcolare l'angolo tra esse direttamente a partire dai coefficienti delle due equazioni. Indichiamo con $r$ e $s$ le rette di equazioni:

$$
\begin{align}
r&: ax+by+c=0 \\[6pt]
s&: a'x+b'y+c'=0
\end{align}
$$

Affinché le due equazioni rappresentino rette, occorre che $(a,b)\ne(0,0)$ e $(a',b')\ne(0,0).$ Supponiamo dapprima che $b\ne 0$ e $b'\ne 0.$ In questo caso i coefficienti angolari sono:

$$
\begin{align}
m_1 &= -\frac{a}{b} \\[6pt]
m_2 &= -\frac{a'}{b'}
\end{align}
$$

Se le rette non sono perpendicolari, sostituendo questi valori nella $(4)$ e moltiplicando il numeratore e il denominatore per $bb'$ otteniamo:

$$ \tag{7}
\begin{align}
\tan\theta
&=\left|\frac{-a'/b'+a/b}{1+aa'/(bb')}\right| \\[6pt]
&=\left|\frac{ab'-a'b}{aa'+bb'}\right|
\end{align}
$$

I termini noti $c$ e $c'$ non compaiono nella $(7)$ perché ricordiamo che variando il termine noto di un'equazione, cambia la posizione della retta ma la sua direzione rimane invariata. La $(7)$ vale anche se una delle rette è verticale e per mostrarlo, supponiamo che $b=0$ e $b'\ne 0.$ Quando $a'\ne 0,$ la retta $s$ ha coefficiente angolare $m_2\ne 0$ e, indicando con $\alpha$ la sua inclinazione possiamo ricavare la tangente che è pari a:

$$ \tag{8}
\begin{align}
\tan\theta&=\left|\tan\left(\frac{\pi}{2}-\alpha\right)\right| \\[6pt]
&=\frac{1}{|m_2|}=\left|\frac{b'}{a'}\right|
\end{align}
$$

Lo stesso risultato della $(8)$ si ottiene ponendo $b=0$ nella $(7).$ Quando invece $a'=0,$ la retta $s$ è orizzontale e le due rette sono perpendicolari. Infine, se entrambe le rette sono verticali, $b=b'=0$ e la $(7)$ dà $\theta=0.$

## Calcolo mediante il prodotto scalare

Per includere il caso delle rette perpendicolari, escluso dalla $(7),$ ricorriamo al prodotto scalare. Scelti due punti distinti $P=(x_1,y_1)$ e $Q=(x_2,y_2)$ su $r,$ abbiamo:

$$
\begin{align}
ax_1+by_1+c &= 0 \\[6pt]
ax_2+by_2+c &= 0
\end{align}
$$

Sottraendo la prima uguaglianza dalla seconda si ottiene:

$$a(x_2-x_1)+b(y_2-y_1)=0$$

Come mostra la figura, per passare da $P$ a $Q$ lo spostamento orizzontale è $x_2-x_1$ e quello verticale è $y_2-y_1.$ Queste differenze sono le due componenti del vettore $\overrightarrow{PQ}.$

![IMG. 3](../svg/angle-between-two-lines-3.svg)

Nell'equazione di $r,$ i coefficienti di $x$ e di $y$ sono rispettivamente $a$ e $b.$ Prendiamoli come componenti del vettore $\vec{n}_1=(a,b).$ Per calcolare il prodotto scalare tra $\vec{n}_1$ e $\overrightarrow{PQ},$ moltiplichiamo $a$ per $x_2-x_1$ e $b$ per $y_2-y_1$ e sommando i due prodotti otteniamo il primo membro dell'uguaglianza precedente:

$$
\begin{align}
\vec{n}_1\cdot\overrightarrow{PQ}
&=(a,b)\cdot(x_2-x_1,y_2-y_1) \\[6pt]
&=a(x_2-x_1)+b(y_2-y_1)=0
\end{align}
$$

Poiché il prodotto scalare è nullo, $\vec{n}_1$ è perpendicolare a $\overrightarrow{PQ}$ e quindi alla retta $r$ passante per $P$ e $Q.$ Analogamente, $\vec{n}_2=(a',b')$ è perpendicolare a $s.$ Ruotando $r$ e $s$ di un quarto di giro nello stesso verso otteniamo le direzioni delle due normali senza modificare l'angolo $\theta$ tra le rette. Se però invertiamo il verso di uno dei due vettori normali, l'angolo tra i vettori diventa il suo supplementare. L'angolo $\alpha$ tra $\vec{n}_1$ e $\vec{n}_2$ può quindi essere $\theta$ oppure $\pi-\theta.$ Poiché i coseni di due angoli supplementari sono opposti e $\cos\theta\ge 0,$ basta prendere il valore assoluto di $\cos\alpha.$ Dalla definizione di prodotto scalare otteniamo:

$$ \tag{9}
\begin{align}
\cos\theta &= |\cos\alpha| \\[6pt]
&=\frac{|\vec{n}_1\cdot\vec{n}_2|}{\|\vec{n}_1\|\|\vec{n}_2\|} \\[6pt]
&=\frac{|aa'+bb'|}{\sqrt{a^2+b^2}\sqrt{a'^2+b'^2}}
\end{align}
$$

Dalla $(9)$ segue che le due rette sono perpendicolari se e solo se $aa'+bb'=0.$ Riprendiamo le rette della $(5)$ e calcoliamo i due vettori normali che sono $\vec{n}_1=(2,-1)$ e $\vec{n}_2=(3,4).$ Dalla $(9)$ ricaviamo:

$$
\begin{align}
\cos\theta&=\frac{|2\cdot 3-1\cdot 4|}{\sqrt{4+1}\sqrt{9+16}} \\[6pt]
&=\frac{2}{5\sqrt{5}}
\end{align}
$$

Naturalmente, otteniamo che l'angolo tra le due rette è quindi lo stesso ottenuto con il calcolo dei coefficienti angolari:

$$\theta=\arccos\left(2/(5\sqrt{5})\right)\approx 79.70^\circ$$

## Interpretazione matriciale

Vediamo ora un'interpretazione matriciale della $(7)$ considerando che il suo numeratore è il valore assoluto del determinante della matrice $A$ che abbiamo usato per studiare l'intersezione di due rette. Disponendo per righe i coefficienti di $x$ e di $y$ delle due equazioni otteniamo infatti:

$$
\begin{align}
A&=\begin{pmatrix}a&b\\[6pt]a'&b'\end{pmatrix} \\[6pt]
\det A&=ab'-a'b
\end{align}
$$

Se $\det A=0,$ le due righe sono proporzionali e le rette sono parallele o coincidenti. Il denominatore della $(7)$ è invece il valore assoluto del prodotto scalare delle righe di $A,$ che si annulla se e solo se le rette sono perpendicolari. Poiché le due righe della matrice $A$ sono i vettori normali $\vec{n}_1$ e $\vec{n}_2,$ possiamo calcolare il loro prodotto scalare e il quadrato delle rispettive norme moltiplicando $A$ per la sua trasposta. La matrice che otteniamo prende il nome di matrice di Gram ed è data da:

$$
\begin{align}
G&=AA^T \\[6pt]
&=\begin{pmatrix}
a^2+b^2 & aa'+bb' \\[6pt]
aa'+bb' & a'^2+b'^2
\end{pmatrix}
\end{align}
$$

Gli elementi diagonali $G_{11}$ e $G_{22}$ sono i quadrati delle norme dei vettori normali, mentre $G_{12}=G_{21}$ è il loro prodotto scalare. Possiamo quindi riscrivere la $(9)$ nella forma:

$$\cos\theta=\frac{|G_{12}|}{\sqrt{G_{11}G_{22}}}\tag{10}$$

Vediamo ora come ricavare la $(7)$ a partire dalla matrice di Gram ricordando che la tangente è data da $\tan\theta=\sin\theta/\cos\theta$ e poiché dalla $(10)$ abbiamo calcolato il coseno ora dobbiamo calcolare il seno. A questo scopo osserviamo che:

$$\det G=\det A\det A^T=(\det A)^2$$

Dalla $(10)$ e dall'identità fondamentale della trigonometria si ottiene la seguente ugualgianza:

$$
\begin{align}
\sin^2\theta&=1-\frac{G_{12}^2}{G_{11}G_{22}} \\[6pt]
&=\frac{G_{11}G_{22}-G_{12}^2}{G_{11}G_{22}} =\frac{(\det A)^2}{G_{11}G_{22}}
\end{align}
$$

Poiché $\theta$ è compreso tra $0$ e $\pi/2,$ prendiamo la radice quadrata non negativa e otteniamo:

$$\sin\theta=\frac{|\det A|}{\sqrt{G_{11}G_{22}}}$$

Se $G_{12}\ne 0,$ dividendo il seno per il coseno ritroviamo la $(7).$ Per le rette dell'esempio precedente abbiamo:

$$
\begin{align}
A&=\begin{pmatrix}2&-1\\[6pt]3&4\end{pmatrix} \quad \quad 
G=\begin{pmatrix}5&2\\[6pt]2&25\end{pmatrix}
\end{align}
$$

Nel rapporto tra seno e coseno si semplifica il denominatore comune $\sqrt{G_{11}G_{22}}.$ Sostituendo i valori dell'esempio otteniamo:

$$
\begin{align}
\tan\theta &= \frac{|\det A|}{|G_{12}|} \\[6pt]
&= \frac{|2\cdot 4-(-1)\cdot 3|}{|2\cdot 3+(-1)\cdot 4|} \\[6pt]
&= \frac{|8+3|}{|6-4|}=\frac{11}{2}
\end{align}
$$

Ritroviamo così il risultato della $(6).$

## Angolo tra due rette nello spazio

Il calcolo dell'angolo tra due rette nello spazio si complica un po' in quanto nello spazio due rette possono essere sghembe e cioè non appartenere a uno stesso piano. In questo caso per definirne l'angolo si fissa un punto $O$ e si tracciano per $O$ le due rette aventi rispettivamente le direzioni delle rette date. L'angolo tra le due rette così ottenute dipende soltanto dalle loro direzioni ed è quindi indipendente dalla scelta di $O.$ Quando le due direzioni coincidono, poniamo $\theta=0.$

A questo punto si indicano con $\vec{u}$ e $\vec{v}$ due vettori direttori delle rette, in modo da poter calcolare l'angolo direttamente tramite il loro prodotto scalare. Otteniamo quindi:

$$\cos\theta=\frac{|\vec{u}\cdot\vec{v}|}{\|\vec{u}\|\|\vec{v}\|}\tag{11}$$

Determiniamo, ad esempio, l'angolo tra le seguenti rette di equazioni parametriche:

$$
\begin{align}
r&:\ (x,y,z)=(t,t,0) \\[6pt]
s&:\ (x,y,z)=(h,0,1+h)
\end{align}
$$

Le due rette hanno vettori direttori:

$$ \tag{12}
\begin{align}
\vec{u} &= (1,1,0) \\[6pt]
\vec{v} &= (1,0,1)
\end{align}
$$

Poiché i vettori della $(12)$ non sono proporzionali, le due rette non sono parallele. Verifichiamo ora se hanno un punto in comune. Se così fosse, dal confronto delle coordinate $y$ e $z$ otterremmo rispettivamente $t=0$ e $h=-1.$ Per questi valori dei parametri le coordinate $x$ sono rispettivamente $0$ e $-1,$ quindi le rette non hanno punti in comune e sono sghembe. Applicando ora la $(11)$ otteniamo:

$$
\begin{align}
\cos\theta&=\frac{|1\cdot 1+1\cdot 0+0\cdot 1|}{\sqrt{2}\sqrt{2}} \\[6pt]
&=\frac{1}{2}
\end{align}
$$

L'angolo tra le due rette sghembe è quindi $\theta=\pi/3,$ cioè $60^\circ.$