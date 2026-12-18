---
title: The Ellipse
source: https://algebrica.org/ellipse/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - conic-sections
  - ellipse
---
## Definizione

Una conica è una curva algebrica di secondo grado nel piano, definita come l'insieme dei punti $(x,y)\in\mathbb{R}^2$ che soddisfano un'equazione generale di secondo grado nelle variabili $x$ e $y$ data dalla seguente espressione:

$$f(x,y) = a_{11}x^2 + 2a_{12}xy + a_{22}y^2 + 2a_{13}x + 2a_{23}y + a_{33} = 0 \tag{1}$$

Tra le coniche descritte dalla $(1),$ l'ellisse si ottiene quando il piano secante interseca una sola falda del cono lungo una curva chiusa. 

![IMG. 1](../svg/ellipse-1.svg)


Se scegliamo come origine il centro dell'ellisse e come assi $x$ e $y$ rispettivamente l'asse maggiore e l'asse minore, nella $(1)$ si annullano il termine misto e i termini di primo grado. Dividendo entrambi i membri per $-a_{33}$ e portando il termine costante al secondo membro, otteniamo l'equazione canonica dell'ellisse:

$$\frac{x^2}{a^2}+\frac{y^2}{b^2}=1 \tag{2}$$

Dati due punti fissi $F_1$ e $F_2$ nel piano, un'ellisse è l'insieme di tutti i punti $P$ tali che la somma delle distanze di $P$ da ciascun fuoco è costante, per cui vale la seguente relazione:

$$\overline{PF_1} + \overline{PF_2} = k \tag{3}$$

![IMG. 2](../svg/ellipse-2.svg)

Se poniamo $F_1=(-c,0)$ e $F_2=(c,0),$ con $c\geq 0,$ il centro dell'ellisse è il punto medio del segmento $F_1F_2$ e coincide con l'origine, mentre la distanza focale è pari a $2c.$ Per la disuguaglianza triangolare, la somma delle distanze nella $(3)$ è almeno $2c,$ con uguaglianza se e solo se $P$ appartiene al segmento $F_1F_2.$ La $(3)$ definisce quindi un'ellisse non degenere se e solo se $k>2c.$ In questo sistema di riferimento, i parametri $a$ e $b$ dell'equazione canonica $(2)$ sono rispettivamente le lunghezze del semiasse maggiore e del semiasse minore, con $a\geq b>0.$

![IMG. 3](../svg/ellipse-4.svg)

In questo sistema di riferimento, dividendo la $(1)$ per $-a_{33}$ e confrontando i coefficienti con quelli della $(2),$ ricaviamo:

$$
\begin{align}
a^2 &= -\frac{a_{33}}{a_{11}} \\[6pt]
b^2 &= -\frac{a_{33}}{a_{22}} \tag{4}
\end{align}
$$

Per riconoscere un'ellisse direttamente dai coefficienti della $(1),$ senza ridurre l'equazione alla forma canonica $(2),$ possiamo considerare la matrice completa dei coefficienti $A$ e il suo blocco quadratico principale $A_0$:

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
\end{pmatrix} \tag{5}
\end{align}
$$

La $(1)$ definisce un'ellisse reale non degenere se e solo se le matrici in $(5)$ soddisfano le seguenti condizioni:

$$
\begin{align}
\det A &\neq 0 \\[6pt]
\det A_0 &\gt 0 \\[6pt]
\det A\cdot\mathrm{tr}(A_0) &\lt 0 \tag{6}
\end{align}
$$

Nella $(6),$ $\mathrm{tr}(A_0)$ indica la traccia di $A_0,$ ossia la somma $a_{11}+a_{22}$ degli elementi della diagonale principale.

## Derivazione dell'equazione canonica

Vediamo come si ricava l'equazione canonica $(2)$ dell'ellisse a partire dalla definizione focale data dalla $(3).$ Per determinare la costante $k,$ scegliamo il vertice $P=(a,0)$ all'estremo destro dell'asse maggiore e sommiamo le sue distanze dai fuochi $F_1=(-c,0)$ e $F_2=(c,0)$:

$$
\begin{align}
k &= \overline{PF_1}+\overline{PF_2} \\[6pt]
  &= (a+c)+(a-c)=2a \tag{7}
\end{align}
$$

In base alla $(7),$ per un punto generico $P=(x,y)$ dell'ellisse la $(3)$ assume la seguente forma:

$$\sqrt{(x+c)^2+y^2} + \sqrt{(x-c)^2+y^2} = 2a \tag{8}$$

Svolgendo i calcoli si ottiene:

$$
\begin{align}
\sqrt{(x+c)^2+y^2} &= 2a - \sqrt{(x-c)^2+y^2} \\[6pt]
(x+c)^2+y^2 &= 4a^2 - 4a\sqrt{(x-c)^2+y^2} + (x-c)^2+y^2 \\[6pt]
4cx &= 4a^2 - 4a\sqrt{(x-c)^2+y^2} \\[6pt]
a\sqrt{(x-c)^2+y^2} &= a^2 - cx
\end{align}
$$

A questo punto elevando al quadrato e raccogliendo i termini in $x^,$ otteniamo:

$$
\begin{align}
a^2\left((x-c)^2+y^2\right) &= a^4 - 2a^2cx + c^2x^2 \\[6pt]
a^2x^2 - 2a^2cx + a^2c^2 + a^2y^2 &= a^4 - 2a^2cx + c^2x^2 \\[6pt]
x^2(a^2-c^2) + a^2y^2 &= a^2(a^2-c^2) \tag{9}
\end{align}
$$

Ponendo $x=0$ nella $(9),$ otteniamo $y^2=a^2-c^2$ e poiché l'ellisse interseca l'asse $y$ nei vertici $(0,\pm b),$ si ha che $b^2=a^2-c^2.$ Sostituendo questo risultato nella $(9)$ e dividendo entrambi i membri per $a^2b^2,$ ritroviamo la forma canonica della $(2)$:

$$
\begin{align}
b^2x^2+a^2y^2 &= a^2b^2 \\[6pt]
\frac{x^2}{a^2}+\frac{y^2}{b^2} &= 1 \tag{10}
\end{align}
$$

Se invece $P=(x,y)$ soddisfa la $(10),$ sostituendo $y^2=b^2(1-x^2/a^2)$ nella $(8)$ otteniamo:

$$
\begin{align}
\overline{PF_1} &= \sqrt{\left(a+\frac{cx}{a}\right)^2}=a+\frac{cx}{a} \\[6pt]
\overline{PF_2} &= \sqrt{\left(a-\frac{cx}{a}\right)^2}=a-\frac{cx}{a}
\end{align}
$$

Poiché $|x|\leq a$ e $c\lt a,$ si ha:

$$a\pm \frac{cx}{a}\geq a-c\gt 0$$

Quindi la somma delle distanze è $2a,$ come richiesto dalla $(8).$ Infine se i fuochi dell'ellisse si trovano sull'asse $y,$ scambiando $x$ e $y$ nella $(2)$ otteniamo:

$$\frac{x^2}{b^2}+\frac{y^2}{a^2}=1$$

Vediamo ora come determinare l'equazione canonica di un'ellisse conoscendo le coordinate dei vertici principali e dei fuochi. Consideriamo, ad esempio, i vertici principali $(\pm 10,0)$ e i fuochi $(\pm 6,0).$ Il punto medio dei vertici è l'origine, quindi il semiasse maggiore misura $a=10$ e la semidistanza focale è $c=6.$ Ricaviamo così:

$$b^2=a^2-c^2=100-36=64$$

Poiché l'asse maggiore coincide con l'asse $x,$ la $(2)$ diventa:

$$
\begin{align}
\frac{x^2}{100}+\frac{y^2}{64} &= 1 \tag{11}
\end{align}
$$

Se invece i vertici principali sono $(2,-1)$ e $(2,9)$ e i fuochi sono $(2,1)$ e $(2,7),$ l'asse maggiore si trova sulla retta $x=2,$ quindi per ricavare le lunghezze dei semiassi, determiniamo prima il centro $C$ :

$$
\begin{align}
C &= \left(2,\frac{-1+9}{2}\right)=(2,4) \\[6pt]
a &= 9-4=5 \\[6pt]
c &= 7-4=3 \\[6pt]
b &= \sqrt{25-9}=4 \tag{12}
\end{align}
$$

Poiché il centro è $C=(2,4),$ nella forma canonica con asse maggiore verticale sostituiamo $x$ con $x-2$ e $y$ con $y-4$ ottenendo:

$$
\begin{align}
\frac{(x-2)^2}{16}+\frac{(y-4)^2}{25} &= 1 \tag{13}
\end{align}
$$

## Ellisse con centro in un punto qualsiasi

Vediamo ora come si determina l'equazione di un'ellisse quando il suo centro è traslato dall'origine ad un generico punto $C=(h,k).$

![IMG. 4](../svg/ellipse-5.svg)

Come prima osservazione, notiamo che le lunghezze dei semiassi e l'eccentricità sono rimaste invariate, mentre per esprimere le coordinate di un punto rispetto al nuovo centro, nella $(2)$ facciamo la seguente sostituzione:

$$
\begin{align}
x &\mapsto x-h \\[6pt]
y &\mapsto y-k
\end{align}
$$

Se l'asse maggiore è parallelo all'asse $x,$ otteniamo:

$$
\begin{align}
\frac{(x-h)^2}{a^2}+\frac{(y-k)^2}{b^2} &= 1 \tag{14}
\end{align}
$$

Dalla $(14)$ ricaviamo le coordinate dei vertici principali $A_1,A_2,$ dei vertici secondari $B_1,B_2$ e dei fuochi $F_1,F_2,$ con $c=\sqrt{a^2-b^2}$:

$$
\begin{align}
A_1 &= (h-a,k) & A_2 &= (h+a,k) \\[6pt]
B_1 &= (h,k-b) & B_2 &= (h,k+b) \\[6pt]
F_1 &= (h-c,k) & F_2 &= (h+c,k) \tag{15}
\end{align}
$$

Se l'asse maggiore è parallelo all'asse $y,$ scambiamo i denominatori nella $(14)$ e otteniamo l'equazione canonica dell'ellisse traslata:

$$
\begin{align}
\frac{(x-h)^2}{b^2}+\frac{(y-k)^2}{a^2} &= 1 \tag{16}
\end{align}
$$

## Riduzione alla forma canonica

Se la $(1)$ rappresenta un'ellisse e manca il termine misto $xy,$ possiamo ricavare il centro e i semiassi completando il quadrato in ciascuna variabile. Vediamo come applicare questo procedimento alla seguente equazione:

$$
\begin{align}
4x^2+9y^2-16x+18y-11 &= 0 \tag{17}
\end{align}
$$

Raggruppando i termini in $x$ e in $y$ e raccogliendo i coefficienti dei termini quadratici, la $(17)$ diventa:

$$
\begin{align}
4(x^2-4x)+9(y^2+2y) &= 11 \tag{18}
\end{align}
$$

Per completare i quadrati nella $(18)$ svolgiamo i seguenti calcoli:

$$
\begin{align}
4(x^2-4x+4)+9(y^2+2y+1) &= 11+16+9 \\[6pt]
4(x-2)^2+9(y+1)^2 &= 36 \\[6pt]
\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4} &= 1 \tag{19}
\end{align}
$$

Dal confronto tra la $(19)$ e la $(14)$ ricaviamo il centro e i semiassi dell'ellisse. Poiché l'asse maggiore è parallelo all'asse $x,$ usiamo la $(15)$ per determinare le coordinate dei vertici e dei fuochi:

$$
\begin{align}
a &= 3 & b &= 2 \\[6pt]
C &= (2,-1) & c &= \sqrt{9-4}=\sqrt{5} \\[6pt]
A_1 &= (-1,-1) & A_2 &= (5,-1) \\[6pt]
B_1 &= (2,-3) & B_2 &= (2,1) \\[6pt]
F_1 &= (2-\sqrt{5},-1) & F_2 &= (2+\sqrt{5},-1) \tag{20}
\end{align}
$$

## Eccentricità

Oltre ai fuochi, una caratteristica dell'ellisse è data dalla sua eccentricità, ovvero il rapporto tra la distanza focale e la lunghezza dell'asse maggiore. Per ogni ellisse non degenere, il suo valore $e$ soddisfa la seguente disuguaglianza:

$$0 \leq e < 1 \tag{21}$$

Il suo valore è dato dalla seguente espressione:

$$e = \frac{c}{a} = \frac{\sqrt{a^2 - b^2}}{a} \tag{22}$$

![IMG. 5](../svg/ellipse-3.svg)

Quanto più $e$ è vicino a $0,$ tanto più l'ellisse è simile a una circonferenza. Quando $e$ si avvicina a $1,$ l'ellisse diventa più allungata.

## Area e perimetro

Vediamo ora come calcolare l'area e il perimetro dell'ellisse. Per quanto riguarda l'area, partiamo da un cerchio di raggio $a$ e moltiplichiamo le ordinate dei suoi punti per $b/a.$ Otteniamo così la regione delimitata dall'ellisse $(2).$ Le ascisse restano invariate, quindi anche l'area viene moltiplicata per $b/a.$ Possiamo perciò scrivere:

$$
\begin{align}
A &= \pi a^2\frac{b}{a}=\pi ab \tag{23}
\end{align}
$$

Per il calcolo del perimetro $L$ consideriamo che questo è quattro volte la lunghezza dell'arco che si trova nel primo quadrante. Quindi in funzione dell'eccentricità espressa nella $(22),$ il perimetro si esprime mediante un integrale ellittico completo di seconda specie $E(e)$:

$$
\begin{align}
L &= 4a\int_0^{\pi/2}\sqrt{1-e^2\sin^2\theta}\ d\theta \\[6pt]
  &= 4aE(e) \tag{24}
\end{align}
$$

Poiché in generale la $(24)$ non si esprime mediante funzioni elementari, per ellissi di eccentricità moderata possiamo usare l'approssimazione di Ramanujan:

$$
\begin{align}
L &\approx \pi\left[3(a+b)-\sqrt{(3a+b)(a+3b)}\right] \tag{25}
\end{align}
$$

Quando invece $a=b$ la $(25)$ restituisce il valore esatto $2\pi a.$

## Equazioni parametriche e polari

Oltre alla rappresentazione della $(2),$ l'ellisse ammette una rappresentazione parametrica e una in coordinate polari. Per ricavare le equazioni parametriche dell'ellisse $(2),$ consideriamo una circonferenza di centro $O=(0,0)$ e raggio $a$ sulla quale scegliamo il seguente punto:

$$Q=(a\cos t,a\sin t) \tag{26}$$

Come nel calcolo dell'area nella $(23),$ lasciamo invariata l'ascissa di $Q$ e moltiplichiamo la sua ordinata per $b/a$ in modo da ottenere le coordinate $x$ e $y$ del corrispondente punto $P$:

$$
\begin{align}
x &= a\cos t \\[6pt]
y &= b\sin t \tag{27}
\end{align}
$$

Al variare di $t$ in $[0,2\pi),$ il punto $P=(x,y)$ descrive l'intera ellisse. Il parametro $t$ è detto anomalia eccentrica e misura l'angolo che il raggio $OQ$ forma con il semiasse positivo delle ascisse e in generale differisce dall'angolo $\gamma$ che invece è l'angolo polare di $P$ rispetto al centro:

![IMG. 6](../svg/ellipse-6.svg)

Per esprimere l'equazione dell'ellisse in coordinate polari, prendiamo come polo il fuoco $F_2=(c,0).$ Indichiamo con $r$ la distanza di $P$ da $F_2$ e con $\theta$ l'angolo che la semiretta $F_2P$ forma con il verso positivo dell'asse $x.$ L'ascissa di $P$ è quindi $x=c+r\cos\theta.$ Dalla $(7)$ ricaviamo la distanza di $P$ dall'altro fuoco, $\overline{F_1P}=2a-r.$ Calcolando la differenza dei quadrati delle distanze dai due fuochi otteniamo:

$$
\begin{align}
(2a-r)^2-r^2 &= (x+c)^2-(x-c)^2 \\[6pt]
4a^2-4ar &= 4c(c+r\cos\theta) \\[6pt]
r(a+c\cos\theta) &= a^2-c^2=b^2 \tag{28}
\end{align}
$$

Poniamo $\ell=b^2/a.$ Dividendo la $(28)$ per $a$ e ricordando che $e=c/a,$ otteniamo l'equazione polare dell'ellisse:

$$
\begin{align}
r(\theta) &= \frac{\ell}{1+e\cos\theta} \tag{29}
\end{align}
$$

Per $\theta=\pi/2$ il segmento $F_2P$ è perpendicolare all'asse maggiore e, per simmetria, costituisce metà della corda passante per i punti $F_2$ e $P.$ La sua lunghezza, detta semilato retto, si ricava dalla $(29)$:

$$
\begin{align}
r\left(\frac{\pi}{2}\right) &= \ell = \frac{b^2}{a} \tag{30}
\end{align}
$$

## Ellisse e rette

Vediamo ora come si studiano le intersezioni di una retta con l'ellisse, e per farlo torniamo all'equazione cartesiana $(2).$ Prendiamo una retta non verticale di equazione:

$$y=mx+q \tag{31}$$

Nella $(2)$ sostituiamo $y$ con $mx+q$ come nella $(31)$ e moltiplichiamo per $a^2b^2.$ Le ascisse dei punti di intersezione sono le soluzioni reali della seguente equazione:

$$
\begin{align}
(a^2m^2+b^2)x^2+2a^2mqx+a^2(q^2-b^2) &= 0 \tag{32}
\end{align}
$$

Il discriminante $\Delta$ della $(32)$ è:

$$\Delta=4a^2b^2(a^2m^2+b^2-q^2) \tag{33}$$ 
A seconda del suo segno abbiamo i seguenti casi casi:

+ Quando $\Delta\gt 0,$ la retta è secante e quindi incontra l'ellisse in due punti distinti.
+ Se $\Delta=0,$ la retta invece è tangente all'ellisse in un unico punto.
+ Infine, quando $\Delta\lt 0,$ la retta non incontra mai l'ellisse.

Per una retta verticale $x=h,$ dalla $(2)$ ricaviamo $y^2=b^2(1-h^2/a^2).$ La retta è quindi secante per $|h|\lt a,$ tangente per $|h|=a$ ed esterna per $|h|\gt a.$

Per determinare la tangente in un punto $P_0=(x_0,y_0)$ dell'ellisse con $y_0\neq 0,$ imponiamo che $x_0$ sia la radice doppia della $(32).$ Poiché $mx_0+q=y_0,$ otteniamo:

$$
\begin{align}
(a^2m^2+b^2)x_0+a^2mq &= 0 \\[6pt]
b^2x_0+a^2my_0 &= 0 \\[6pt]
m &= -\frac{b^2x_0}{a^2y_0} \tag{34}
\end{align}
$$

Sostituendo la $(34)$ in $y-y_0=m(x-x_0)$ e tenendo conto che $P_0$ soddisfa la $(2),$ ricaviamo l'equazione della tangente che è pari a:

$$
\begin{align}
\frac{xx_0}{a^2}+\frac{yy_0}{b^2}
&= \frac{x_0^2}{a^2}+\frac{y_0^2}{b^2} = 1 \tag{35}
\end{align}
$$

La $(35)$ vale anche per $y_0=0.$ In questo caso $x_0=\pm a$ e la $(35)$ si riduce a $x=x_0,$ l'equazione della tangente verticale nel vertice considerato.
## Summary

[class="entry-summary"]
- **Definition** An _ellipse_ is the set of points in the plane for which the sum of the distances from two fixed points is constant. These two points are called the _foci_ (plural of _focus_).
- **Equation** $\displaystyle \frac{x^2}{a^2}+\frac{y^2}{b^2}=1$ (standard form)
- **Center** $(0,0)$
- **Foci** $(\pm c,0)$ where $c=\sqrt{a^2-b^2}$ if $a\gt b.$
- **Foci** $(0,\pm c)$ where $c=\sqrt{b^2-a^2}$ if $a\lt b.$
- **x-intercepts** $(a,0)$ and $(-a,0)$
- **y-intercepts** $(0,b)$ and $(0,-b)$
- **Focal property** For any point $P$ on the ellipse, the sum of its distances from the foci is $2a$ if $a\gt b$ or $2b$ if $b\gt a.$
- **Special case** If $a=b,$ the ellipse is a circle.
[/class]