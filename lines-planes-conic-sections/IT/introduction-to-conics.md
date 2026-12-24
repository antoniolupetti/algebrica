---
title: Introduction to Conics
source: https://algebrica.org/introduction-to-conics/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - circle
  - conic-sections
  - eccentricity
  - ellipse
  - hyperbola
  - parabola
---
## Definizione

Una conica è un luogo geometrico che si ottiene intersecando un doppio cono circolare retto con un piano che non passa per il vertice e a seconda dell'inclinazione del piano possiamo ottenere una circonferenza, un'ellisse, una parabola o un'iperbole. Per vedere in pratica come si definiscono queste curve, immaginiamo di tagliare il cono con un piano perpendicolare al suo asse. In questo caso tutti i punti della sezione si trovano alla stessa distanza dal punto in cui l'asse incontra il piano e la sezione è quindi una circonferenza:

![IMG. 1](../svg/circle-1.svg)

Se invece incliniamo il piano attorno a un diametro della circonferenza, raggiungiamo una posizione in cui il piano è parallelo a una sola generatrice del cono, ossia a una delle rette che passano per il vertice e giacciono sulla superficie conica. In questa posizione la sezione è una parabola:

![IMG. 2](../svg/parabola-1.svg)

Se aumentiamo ancora l'inclinazione senza far passare il piano per il vertice, il piano incontra entrambe le falde del cono e la sezione è un'iperbole:

![IMG. 3](../svg/introduction-to-conics-5.svg)

Torniamo ora al caso in cui la sezione è una circonferenza e incliniamo il piano attorno allo stesso diametro, fermandoci prima che il piano diventi parallelo a una generatrice. In questo caso otteniamo un'ellisse:

![IMG. 4](../svg/introduction-to-conics-6.svg)

In un sistema di coordinate cartesiane ortogonali, ciascuna di queste curve si può descrivere mediante un'equazione di secondo grado. L'equazione generale di una conica ha la seguente forma, in cui i coefficienti $a_{ij}$ sono reali e almeno uno fra $a_{11},$ $a_{12}$ e $a_{22}$ è diverso da zero.

$$
\begin{align}
f(x,y) &= a_{11}x^2 + 2a_{12}xy + a_{22}y^2 + 2a_{13}x + 2a_{23}y + a_{33} = 0 \tag{1}
\end{align}
$$

La scelta degli assi può semplificare la $(1).$ Per una circonferenza, un'ellisse o un'iperbole si pone l'origine nel centro e si scelgono come assi coordinati due assi di simmetria perpendicolari fra loro mentre per la parabola si pone l'origine nel vertice e si fa coincidere l'asse $y$ con l'asse di simmetria. Con queste scelte si ottengono le seguenti equazioni canoniche:

[class="table-1"]

| Conica        | Equazione canonica                               |
| ------------- | ------------------------------------------------ |
| Circonferenza | $x^2+y^2=r^2$                                    |
| Ellisse       | $\displaystyle\frac{x^2}{a^2}+\frac{y^2}{b^2}=1$ |
| Parabola      | $x^2=4py$                                        |
| Iperbole      | $\displaystyle\frac{x^2}{a^2}-\frac{y^2}{b^2}=1$ |

[/class]

In partciloare, $r$ indica il raggio della circonferenza, $p$ la distanza del vertice della parabola dal fuoco. $a$ e $b$ sono le lunghezze dei semiassi maggiore e minore dell'ellisse, mentre nell'iperbole sono le lunghezze dei semiassi trasverso e coniugato.

In geometria analitica la definizione di conica si estende a tutte le equazioni della forma $(1).$ Una conica è degenere quando il polinomio $f(x,y)$ si può scomporre nel prodotto di due polinomi di primo grado, eventualmente a coefficienti complessi. Analizziamo i seguenti casi:

$$\tag{2}
\begin{align}
x^2-y^2 &= 0 \\[6pt]
x^2 &= 0 \\[6pt]
x^2+y^2 &= 0 
\end{align}
$$

Possiamo scomporre la prima equazione della $(2)$ come:

$$(x-y)(x+y)=0$$

In questo modo si ottengono le rette $y=x$ e $y=-x.$ La seconda equazione rappresenta invece la retta $x=0$ (con molteplicità doppia). Nella terza, la somma dei quadrati di due numeri reali si annulla solo quando entrambi sono nulli e quindi ci riduciamo all'origine.

- - -

Un modo per riconoscere una conica a partire dalla $(1)$ consiste nel calcolare il discriminante della parte quadratica dato dalla seguente espressione:

$$
\begin{align}
\Delta &= (2a_{12})^2-4a_{11}a_{22} = 4(a_{12}^2-a_{11}a_{22}) \tag{3}
\end{align}
$$

Supponiamo che la conica sia non degenere e abbia punti reali. Se $\Delta\lt 0,$ la conica è un'ellisse, che si riduce a una circonferenza quando $a_{11}=a_{22}$ e $a_{12}=0.$ Se $\Delta=0,$ la conica è una parabola, mentre se $\Delta\gt 0,$ è un'iperbole.

Confrontiamo ora tre equazioni che hanno lo stesso discriminante:

$$
\begin{align}
x^2+y^2 &= 1 \\[6pt]
x^2+y^2 &= 0 \\[6pt]
x^2+y^2 &= -1 \tag{4}
\end{align}
$$

In tutti e tre i casi $\Delta=-4,$ ma i luoghi reali sono rispettivamente una circonferenza, un punto e l'insieme vuoto. Il segno del discriminante, da solo, non è quindi sufficiente a identificare la conica.

## Fuoco, direttrice ed eccentricità

L'ellisse, la parabola e l'iperbole hanno in comune una proprietà che riguarda il rapporto fra due distanze. Fissiamo nel piano un punto $F,$ detto fuoco, e una retta $d,$ detta direttrice, che non passa per $F.$ Dato un numero $e\gt0,$ cerchiamo i punti $P$ per i quali la distanza dal fuoco è pari a $e$ volte la distanza dalla direttrice. La figura mostra come si misurano le due distanze nel caso di un'ellisse. Da un punto $P$ dell'ellisse tracciamo la perpendicolare alla direttrice $d$ e indichiamo con $H$ il piede di questa perpendicolare su $d$:

![IMG. 5](../svg/introduction-to-conics-4.svg)

Le lunghezze dei segmenti $PF$ e $PH$ sono rispettivamente la distanza di $P$ dal fuoco e quella di $P$ dalla direttrice. Per tutte e tre le coniche la condizione sulle distanze si scrive nella seguente forma:

$$
\begin{align}
\overline{PF} &= e\overline{PH} \tag{5}
\end{align}
$$

Nessun punto $P$ che soddisfa la $(5)$ può appartenere alla direttrice, perché in tal caso si avrebbe $\overline{PH}=0$ e quindi $P=F,$ mentre $F$ non appartiene a $d.$ Possiamo dunque dividere entrambi i membri della $(5)$ per $\overline{PH}.$ Il rapporto costante così ottenuto si chiama eccentricità della conica:

$$
\begin{align}
e &= \frac{\overline{PF}}{\overline{PH}} \tag{6}
\end{align}
$$

Per vedere come il valore di $e$ determina il tipo di conica, scegliamo direttrice l'asse $y$ e poniamo $F=(h,0),$ con $h\gt 0.$ Per $P=(x,y)$ abbiamo $H=(0,y),$ quindi $\overline{PH}=\lvert x\rvert.$ Sostituiamo le due distanze nella $(5)$ ed eleviamo entrambi i membri al quadrato. Il passaggio è reversibile perché entrambi i membri sono non negativi.

$$
\begin{align}
\sqrt{(x-h)^2+y^2} &= e\lvert x\rvert \\[6pt]
(x-h)^2+y^2 &= e^2x^2 \\[6pt]
(1-e^2)x^2+y^2-2hx+h^2 &= 0 \tag{7}
\end{align}
$$

Quando $e=1,$ il termine in $x^2$ scompare e rimane $y^2=2h(x-h/2).$ Si tratta di una parabola il cui vertice $(h/2,0)$ si trova a metà strada fra il fuoco e la direttrice. Se invece $e\neq 1,$ completiamo il quadrato in $x$ nell'ultima equazione della $(7)$ e otteniamo:

$$
\begin{align}
(1-e^2)\left(x-\frac{h}{1-e^2}\right)^2+y^2 &= \frac{h^2e^2}{1-e^2} \tag{8}
\end{align}
$$

Se $0\lt e\lt 1,$ dividendo entrambi i membri della $(8)$ per il secondo membro otteniamo una somma di due quadrati uguale a $1.$ La curva è quindi un'ellisse. Se $e\gt 1,$ il secondo membro è negativo e la stessa divisione dà una differenza di due quadrati uguale a $1.$ In questo caso la curva è un'iperbole. Alla circonferenza invece si assegna eccentricità $e=0$ perché è un'ellisse con i fuochi coincidenti. Se ponessimo direttamente $e=0$ nella $(5)$ mantenendo la direttrice a distanza finita dal fuoco, otterremmo $\overline{PF}=0$ e quindi il solo punto $F.$

[class="table-1"]

| Eccentricità  | Conica        |
| ------------- | ------------- |
| $e=0$         | Circonferenza |
| $0\lt e\lt 1$ | Ellisse       |
| $e=1$         | Parabola      |
| $e\gt 1$      | Iperbole      |

[/class]
