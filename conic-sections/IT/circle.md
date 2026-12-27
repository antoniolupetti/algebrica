---
title: Circle
source: https://algebrica.org/circle/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - arc
  - chord
  - circle
  - circumference
  - conic-sections
  - radius
  - tangent-line
---
## Definizione

Una conica è una curva algebrica di secondo grado nel piano, definita come l'insieme dei punti $(x,y)\in\mathbb{R}^2$ che soddisfano un'equazione di secondo grado nelle variabili $x$ e $y$ della forma seguente:

$$f(x,y) = a_{11}x^2 + 2a_{12}xy + a_{22}y^2 + 2a_{13}x + 2a_{23}y + a_{33} = 0 \tag{1}$$

I coefficienti $a_{ij}$ sono reali e almeno uno tra $a_{11},$ $a_{12}$ e $a_{22}$ è diverso da zero. Tra le coniche descritte dalla $(1),$ quando si interseca un cono circolare retto con un piano perpendicolare al suo asse e non passante per il vertice si ottiene una circonferenza e il punto in cui l'asse incontra il piano è il centro della circonferenza.

![IMG. 1](../svg/circle-1.svg)

Se scegliamo come origine il centro della circonferenza e fissiamo due assi cartesiani ortogonali, nella $(1)$ si annullano il termine misto e i termini di primo grado, mentre i coefficienti di $x^2$ e $y^2$ sono uguali. Dividendo entrambi i membri per il coefficiente comune $a_{11}=a_{22}\neq 0$ e ponendo $r^2=-a_{33}/a_{11},$ otteniamo l'equazione canonica della circonferenza con centro nell'origine che è data dalla seguente espressione:

$$x^2+y^2=r^2 \tag{2}$$

Quindi, se fissiamo nel piano un centro $C$ e un raggio $r\gt 0$ la circonferenza $\Gamma$ può essere descritta come l'insieme dei punti $P$ del piano che soddisfano la condizione:

$$d(P,C)=r \tag{3}$$

![IMG. 2](../svg/circle-2.svg)


Se il centro è $C=(x_0,y_0)$ e $P=(x,y),$ per la formula della distanza tra due punti nel piano la $(3)$ diventa:

$$\sqrt{(x-x_0)^2+(y-y_0)^2}=r$$

Poiché entrambi i membri sono non negativi, elevando al quadrato otteniamo l'equazione canonica della circonferenza di centro $C$ e raggio $r:$ 

$$(x-x_0)^2+(y-y_0)^2=r^2 \tag{4}$$

Sviluppando i quadrati della $(4)$ e portando tutti i termini al primo membro, otteniamo poi la seguente equazione:

$$x^2+y^2-2x_0x-2y_0y+x_0^2+y_0^2-r^2=0 \tag{5}$$

Per scrivere la $(5)$ nella forma generale dell'equazione della circonferenza, poniamo:

$$
\begin{align}
a &= -2x_0 \\[6pt]
b &= -2y_0 \\[6pt]
c &= x_0^2+y_0^2-r^2
\end{align}
$$

Con queste sostituzioni la $(5)$ diventa:

$$x^2+y^2+ax+by+c=0 \tag{6}$$

Per riconoscere una circonferenza direttamente dai coefficienti della $(1),$ consideriamo la matrice completa $A$ e il suo blocco quadratico principale $A_0$:

$$
\begin{align}
A &= \begin{pmatrix}
a_{11} & a_{12} & a_{13} \\[6pt]
a_{12} & a_{22} & a_{23} \\[6pt]
a_{13} & a_{23} & a_{33}
\end{pmatrix}
\qquad
A_0 = \begin{pmatrix}
a_{11} & a_{12} \\[6pt]
a_{12} & a_{22}
\end{pmatrix} \tag{7}
\end{align}
$$

Dal confronto con la $(6)$ segue che la parte quadratica della $(1)$ deve avere la forma:

$$\lambda(x^2+y^2)\tag{8}$$

Dalla $(8)$ segue che $a_{11}=a_{22}=\lambda\neq 0$ e $a_{12}=0.$ Dividendo la $(1)$ per $\lambda$ e completando i quadrati, otteniamo per confronto con la $(4)$ la seguente identità:

$$r^2=\frac{a_{13}^2+a_{23}^2-\lambda a_{33}}{\lambda^2}=-\frac{\det A}{\lambda^3}$$

Ricordiamo che la traccia di $A_0,$ indicata con $\mathrm{tr}(A_0),$ è la somma degli elementi della diagonale principale, e dalla $(7)$ ricaviamo:

$$\mathrm{tr}(A_0)=a_{11}+a_{22}=\lambda+\lambda=2\lambda$$

Poiché $\mathrm{tr}(A_0)$ e $\lambda^3$ hanno lo stesso segno, la condizione $r^2\gt 0$ equivale a:

$$\det A\cdot\mathrm{tr}(A_0)\lt 0$$

Indichiamo con $I$ la matrice identità di ordine due. La $(1)$ definisce una circonferenza reale non degenere se e solo se esiste un numero reale $\lambda\neq 0$ per cui valgono entrambe le condizioni:

$$
\begin{align}
A_0 &= \lambda I \\[6pt]
\det A\cdot\mathrm{tr}(A_0) &\lt 0 \tag{9}
\end{align}
$$

Per ricavare il centro e il raggio, completiamo i quadrati nella $(6)$ e confrontiamo il risultato con la forma canonica $(4)$:

$$
\begin{align}
x^2+ax+\frac{a^2}{4}+y^2+by+\frac{b^2}{4}
&= \frac{a^2+b^2}{4}-c \\[6pt]
\left(x+\frac{a}{2}\right)^2+\left(y+\frac{b}{2}\right)^2
&= \frac{a^2+b^2}{4}-c \tag{10}
\end{align}
$$

Il primo membro della $(10)$ è il quadrato della distanza di $P=(x,y)$ dal punto $C=(-a/2,-b/2).$ Indicando con $\rho$ il secondo membro possiamo distinguere i seguenti casi. Il primo caso si presenta quando $\rho\gt 0,$ in cui la $(6)$ descrive una circonferenza di centro $C$ e raggio dato dalla seguente espressione:

$$r=\sqrt{\rho}=\sqrt{\frac{a^2+b^2}{4}-c} \tag{11}$$


Il secondo caso si ha con $\rho=0,$ quando cioè la distanza dal centro è nulla, da cui si ottiene una circonferenza degenere che coincide col punto $C.$ Infine se $\rho\lt 0$ nessun punto del piano soddisfa la $(10),$ perché la somma dei quadrati al primo membro non può essere negativa.

- - - 

Per $r\gt 0,$ la $(4)$ descrive la circonferenza di centro $C$ e raggio $r.$ Se sostituiamo il segno di uguaglianza con $\leq,$ includiamo anche i punti interni e otteniamo il cerchio, detto anche disco chiuso:

$$(x-x_0)^2+(y-y_0)^2\leq r^2 \tag{12}$$

Sostituendo $\leq$ con $\lt$ nella $(12)$ otteniamo il disco aperto, che comprende i soli punti interni. La circonferenza è il bordo comune dei due dischi.

## Raggio, corda e diametro

A una circonferenza sono associati diversi elementi di base, tutti definiti mediante il suo centro e i suoi punti.

![IMG. 3](../svg/circle-3.svg)

Il primo, di cui abbiamo già parlato nella $(2)$ e nella $(3)$ è il raggio $r$ che corrisponde al segmento che congiunge il centro della circonferenza a un punto della circonferenza stessa. Un secondo elemento è dato dalla corda, che è invece un segmento i cui estremi appartengono entrambi alla circonferenza. Infine abbiamo il diametro che è invece la corda che passa per il centro ed è la corda più lunga possibile la cui lunghezza è $2r.$ La lunghezza della corda si può esprimere in funzione del raggio e dell'angolo che essa sottende al centro della circonferenza. Se indichiamo con $\theta$ la misura in radianti di questo angolo, con $0\lt\theta\leq\pi,$ la lunghezza $c$ della corda è data dalla seguente formula:

$$c = 2r\sin\left(\frac{\theta}{2}\right)\tag{13}$$

![IMG. 4](../svg/circle-4.svg)

Per ricavare la $(13),$ consideriamo prima il caso $0\lt\theta\lt\pi.$ Come si vede nella figura 4, la corda è la base del triangolo isoscele formato con i due raggi. Se tracciamo l'altezza dal centro alla corda, dividiamo a metà sia la corda sia l'angolo al centro $\theta.$ In ciascuno dei due triangoli rettangoli ottenuti il cateto opposto all'angolo $\theta/2$ misura $c/2$ e l'ipotenusa misura $r.$ Quindi per la definizione del seno abbiamo:

$$\sin\left(\frac{\theta}{2}\right)=\frac{c/2}{r}=\frac{c}{2r} \tag{14}$$

Se moltiplichiamo entrambi i membri della $(14)$ per $2r$ otteniamo la $(13).$ Per $\theta=\pi$ la corda è un diametro e la formula resta valida, perché $\sin(\pi/2)=1$ e quindi $c=2r.$

## Archi e settori circolari

Due punti distinti di una circonferenza la dividono in due archi. Il segmento che unisce i due punti è la corda comune a entrambi gli archi.

![IMG. 5](../svg/circle-5.svg)

Se $\theta$ indica l'angolo al centro corrispondente all'arco, misurato in radianti, e $r$ il raggio della circonferenza, la lunghezza dell'arco $\gamma$ è data dalla formula:

$$\gamma = r\theta \tag{15}$$

Un settore circolare è la porzione di cerchio racchiusa tra un arco e i due raggi che congiungono il centro agli estremi dell'arco stesso. L'area $A$ di un settore circolare è data dalla formula seguente:

$$A = \frac{1}{2}r^2\theta \tag{16}$$

![IMG. 6](../svg/circle-6.svg)

Possiamo ricavare la $(15)$ e la $(16)$ anche con gli integrali. Immaginiamo di far ruotare uno dei due raggi del settore attorno al centro della circonferenza. Al variare dell'angolo $\varphi$ da $0$ a $\theta,$ l'estremo del raggio descrive l'arco e il segmento copre l'intero settore. In coordinate polari, lungo l'arco la distanza $\rho$ dal centro è sempre uguale a $r.$ Per calcolare l'area del settore, invece, facciamo variare $\rho$ da $0$ a $r$ per ogni valore di $\varphi.$ In questo modo otteniamo:

$$
\begin{align}
\gamma &= \int_0^\theta r \ d\varphi = r\theta \\[6pt]
A &= \int_0^\theta \int_0^r \rho \ d\rho \ d\varphi = \frac{1}{2}r^2\theta
\end{align}
$$

## Lunghezza di una circonferenza

Vediamo ora come si calcola la lunghezza di una circonferenza. Facciamo compiere al raggio un giro completo. Il suo estremo percorre l'intera circonferenza e il raggio copre il cerchio descritto dalla $(12).$ Ponendo $\theta=2\pi$ nella $(15)$ e nella $(16),$ otteniamo rispettivamente la lunghezza $L$ della circonferenza e l'area $A$ del cerchio:

$$
\begin{align}
L &= 2\pi r \\[6pt]
A &= \pi r^2 \tag{17}
\end{align}
$$

Possiamo anche approssimare la lunghezza della circonferenza misurando una serie di segmenti. Dividiamo la circonferenza in $n$ archi uguali, con $n\geq 3,$ e sostituiamo ciascun arco con la corda che ne congiunge gli estremi. Otteniamo così un poligono regolare inscritto di $n$ lati in cui ogni lato sottende al centro un angolo di $2\pi/n$ radianti. 

![IMG. 7](../svg/circle-8.svg)

Dalla $(13)$ ricaviamo la lunghezza $c_n$ di un lato e quindi il perimetro $p_n$ del poligono che è dato da:

$$
\begin{align}
c_n &= 2r\sin\left(\frac{\pi}{n}\right) \\[6pt]
p_n &= nc_n = 2nr\sin\left(\frac{\pi}{n}\right) \\[6pt]
    &= 2\pi r\frac{\sin(\pi/n)}{\pi/n} \tag{18}
\end{align}
$$

Naturalmente, più aumentiamo il numero dei lati, più il perimetro si avvicina alla lunghezza effettiva della circonferenza. Per vederlo, poniamo $x=\pi/n$ nella $(18)$ e calcoliamo il seguente limite che ci riporta alla $(17)$:

$$\lim_{n\to\infty}p_n=2\pi r\lim_{x\to 0^+}\frac{\sin x}{x}=2\pi r \tag{19}$$

Poiché il diametro misura $d=2r,$ il rapporto $L/d$ è lo stesso per tutte le circonferenze ed è uguale a $\pi.$

## Circonferenze e rette

Riprendiamo il poligono della figura 7 e prolunghiamo uno dei suoi lati in entrambe le direzioni ottenendo una retta che incontra la circonferenza nei due estremi della corda. Vediamo cosa succede se spostiamo la retta parallelamente a se stessa, allontanandola dal centro.

![IMG. 8](../svg/circle-7.svg)

Indichiamo con $D$ la distanza del centro $C$ dalla retta. Finché $D\lt r,$ la retta è secante e, man mano che $D$ aumenta, la corda si accorcia. Quando $D=r,$ i due estremi coincidono e la retta è tangente alla circonferenza. Se $D\gt r,$ la retta è esterna e non ha più punti in comune con la circonferenza. Per trovare i punti di intersezione di una retta non verticale con la circonferenza, mettiamo a sistema la $(6)$ e l'equazione della retta, ottenendo:

$$
\begin{cases}
x^2+y^2+ax+by+c=0 \\[6pt]
y=mx+q
\end{cases} \tag{20}
$$

Sostituendo $y=mx+q$ nella prima equazione del sistema $(20)$ otteniamo:

$$(1+m^2)x^2+(2mq+a+bm)x+q^2+bq+c=0 \tag{21}$$

A ogni soluzione reale della $(21)$ corrisponde un punto di intersezione. Se il discriminante $\Delta$ è positivo, troviamo due soluzioni reali distinte e la retta è quindi secante. Quando $\Delta=0,$ le due soluzioni coincidono e la retta è tangente alla circonferenza. Se invece $\Delta\lt 0,$ la $(21)$ non ha soluzioni reali e la retta è esterna.

Se la retta è verticale, la sua equazione è $x=k.$ Sostituendo $k$ al posto di $x$ nella $(6)$ otteniamo un'equazione di secondo grado in $y,$ alla quale si applica lo stesso criterio.

## Riepilogo

[class="entry-summary"]
- **Definizione** Una _circonferenza_ è l'insieme dei punti del piano che si trovano a una distanza costante $r\gt 0$ da un punto fisso $C.$ Il punto $C$ è il _centro_ e la distanza $r$ è il _raggio_.
- **Equazione** $(x-x_0)^2+(y-y_0)^2=r^2$ (forma canonica)
- **Equazione** $x^2+y^2+ax+by+c=0$ (forma generale)
- **Centro** $\displaystyle C=(x_0,y_0)=\left(-\frac{a}{2},-\frac{b}{2}\right)$
- **Raggio** $\displaystyle r=\sqrt{\frac{a^2+b^2}{4}-c}$ con $a^2+b^2\gt 4c$
- **Diametro** $d=2r$
- **Lunghezza della circonferenza** $L=2\pi r=\pi d$
- **Area del cerchio** $A=\pi r^2$
- **Lunghezza dell'arco** $\gamma=r\theta$ dove $\theta$ è l'angolo al centro espresso in radianti
- **Area del settore** $\displaystyle A=\frac{1}{2}r^2\theta$ dove $\theta$ è l'angolo al centro espresso in radianti
- **Caso particolare** La circonferenza goniometrica ha centro $(0,0),$ raggio $1$ ed equazione $x^2+y^2=1.$
[/class]
