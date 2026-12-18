---
title: Hyperbola
source: https://algebrica.org/hyperbola/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - asymptote
  - conic-sections
  - eccentricity
  - focus
  - hyperbola
  - vertex
---
## Definizione

Una conica è una curva algebrica di secondo grado nel piano, definita come l'insieme dei punti $(x,y)\in\mathbb{R}^2$ che soddisfano un'equazione di secondo grado nelle variabili $x$ e $y$ della forma seguente:

$$f(x,y) = a_{11}x^2 + 2a_{12}xy + a_{22}y^2 + 2a_{13}x + 2a_{23}y + a_{33} = 0 \tag{1}$$

I coefficienti $a_{ij}$ sono reali e almeno uno tra $a_{11},$ $a_{12}$ e $a_{22}$ è diverso da zero. Tra le coniche descritte dalla $(1),$ l'iperbole si ottiene quando il piano secante interseca entrambe le falde del cono senza passare per il vertice. L'intersezione è formata da due curve illimitate e disgiunte, dette rami dell'iperbole.

![IMG.1](../svg/hyperbola-1.svg)

Se scegliamo come origine il centro dell'iperbole e come assi $x$ e $y$ rispettivamente l'asse trasverso e l'asse coniugato, nella $(1)$ si annullano il termine misto e i termini di primo grado. Portando il termine costante al secondo membro e dividendo entrambi i membri per $-a_{33},$ otteniamo l'equazione canonica dell'iperbole:

$$\frac{x^2}{a^2}-\frac{y^2}{b^2}=1 \tag{2}$$

Dati due punti fissi e distinti $F_1$ e $F_2$ nel piano, detti fuochi, un'iperbole è l'insieme dei punti $P$ per i quali il valore assoluto della differenza delle distanze dai fuochi è costante:

$$\left|\overline{PF_1}-\overline{PF_2}\right|=k \tag{3}$$

![IMG.2](../svg/hyperbola-2.svg)

Se poniamo $F_1=(-c,0)$ e $F_2=(c,0),$ con $c\gt 0,$ il centro dell'iperbole è il punto medio del segmento $F_1F_2$ e coincide con l'origine, mentre la distanza focale è pari a $2c.$ Per la disuguaglianza triangolare inversa, il primo membro della $(3)$ è al più $2c.$ Per $k=2c$ si ottengono le due semirette dell'asse $x$ date da $x\leq -c$ e $x\geq c,$ mentre per $k=0$ si ottiene l'asse $y.$ La $(3)$ definisce quindi un'iperbole non degenere, ovvero una curva formata da due rami distinti e non rettilinei, se e solo se vale:

$$0\lt k\lt 2c$$

L'asse trasverso passa per i fuochi e interseca l'iperbole nei vertici $A=(a,0)$ e $A'=(-a,0).$ L'asse coniugato è la perpendicolare all'asse trasverso passante per il centro e non interseca la curva. Su di esso si trovano i vertici secondari $B=(0,b)$ e $B'=(0,-b).$ I parametri $a$ e $b$ della $(2)$ sono rispettivamente le lunghezze del semiasse trasverso e del semiasse coniugato.

![IMG.3](../svg/hyperbola-3.svg)

In questo sistema di riferimento, dividendo la $(1)$ per $-a_{33}$ e confrontando i coefficienti con quelli della $(2),$ ricaviamo:

$$
\begin{align}
a^2 &= -\frac{a_{33}}{a_{11}} \\[6pt]
b^2 &= \frac{a_{33}}{a_{22}} \tag{4}
\end{align}
$$

Per riconoscere un'iperbole direttamente dai coefficienti della $(1),$ senza ridurre l'equazione alla forma canonica $(2),$ possiamo considerare la matrice completa dei coefficienti $A$ e il suo blocco quadratico principale $A_0$:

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

La $(1)$ definisce un'iperbole reale non degenere se e solo se le matrici in $(5)$ soddisfano le seguenti condizioni:

$$
\begin{align}
\det A &\neq 0 \\[6pt]
\det A_0 &\lt 0 \tag{6}
\end{align}
$$

Le rette $x=\pm a$ e $y=\pm b$ delimitano il rettangolo centrale di lati $2a$ e $2b.$ Le rette che contengono le sue diagonali sono gli asintoti dell'iperbole:

$$y=\pm\frac{b}{a}x \tag{7}$$

Se i fuochi sono sull'asse $y,$ i ruoli di $x$ e $y$ si scambiano. L'asse trasverso è verticale, i vertici principali sono $(0,\pm a),$ quelli secondari $(\pm b,0)$ e i fuochi $(0,\pm c).$ L'equazione canonica diventa:

$$\frac{y^2}{a^2}-\frac{x^2}{b^2}=1 \tag{8}$$

In questo caso gli asintoti hanno equazioni:

$$y = \pm\frac{a}{b}x \tag{9}$$

## Derivazione dell'equazione canonica

Vediamo come si ricava l'equazione canonica $(2)$ dell'iperbole iniziando a determinare la costante $k$ della $(3)$ e considerando il vertice $A=(a,0).$ Poiché $k\lt 2c,$ il vertice si trova tra i due fuochi e quindi $a\lt c.$ La differenza delle distanze di $A$ da $F_1$ e $F_2$ è data dalla seguente uguaglianza:

$$
\begin{align}
k &= \overline{AF_1}-\overline{AF_2} \\[6pt]
  &= (c+a)-(c-a)=2a \tag{10}
\end{align}
$$

Quindi, per un punto generico $P=(x,y)$ dell'iperbole, dalla $(3)$ e dalla $(10)$ otteniamo:

$$\left|\sqrt{(x+c)^2+y^2}-\sqrt{(x-c)^2+y^2}\right|=2a \tag{11}$$

Consideriamo dapprima un punto $P$ del ramo destro. Poiché $P$ è più vicino a $F_2$ che a $F_1,$ la differenza nella $(11)$ è positiva. Possiamo quindi eliminare il valore assoluto, isolare il primo radicale ed elevare entrambi i membri al quadrato:

$$
\begin{align}
\sqrt{(x+c)^2+y^2} &= 2a+\sqrt{(x-c)^2+y^2} \\[6pt]
(x+c)^2-(x-c)^2 &= 4a^2+4a\sqrt{(x-c)^2+y^2} \\[6pt]
4cx &= 4a^2+4a\sqrt{(x-c)^2+y^2} \\[6pt]
a\sqrt{(x-c)^2+y^2} &= cx-a^2 \tag{12}
\end{align}
$$

Elevando al quadrato la $(12)$ e raccogliendo i termini in $x^2,$ ricaviamo infine:

$$
\begin{align}
a^2\left((x-c)^2+y^2\right) &= c^2x^2-2a^2cx+a^4 \\[6pt]
a^2x^2+a^2c^2+a^2y^2 &= c^2x^2+a^4 \\[6pt]
(c^2-a^2)x^2-a^2y^2 &= a^2(c^2-a^2) \tag{13}
\end{align}
$$

Se sostituiamo $x$ con $-x$ nella $(11),$ i due radicali si scambiano e il valore assoluto della loro differenza rimane invariato. Anche la $(13)$ resta invariata, perché $x$ vi compare solo al quadrato. La $(13)$ vale quindi anche sul ramo sinistro. Poiché $c\gt a,$ possiamo dividere la $(13)$ per $a^2(c^2-a^2)$ e ottenere:

$$\frac{x^2}{a^2}-\frac{y^2}{c^2-a^2}=1 \tag{14}$$

Confrontando la $(14)$ con la $(2),$ ricaviamo la relazione tra i semiassi e la semidistanza focale:

$$b^2=c^2-a^2 \qquad\Longleftrightarrow\qquad c^2=a^2+b^2 \tag{15}$$

La $(15)$ ha un'interpretazione geometrica. Se indichiamo con $O$ l'origine, il triangolo $OAB$ è rettangolo in $O$ e ha cateti di lunghezza $a$ e $b.$ Per il teorema di Pitagora, l'ipotenusa $AB$ ha quindi lunghezza $c.$

Verifichiamo ora che ogni punto $P=(x,y)$ della $(2)$ soddisfa la $(11).$ Isolando $y^2$ nella $(2),$ ricaviamo:

$$y^2=b^2\left(\frac{x^2}{a^2}-1\right)$$

Sostituendo questa espressione nelle formule delle distanze dai fuochi e usando la $(15),$ otteniamo:

$$
\begin{align}
\overline{PF_1} &= \sqrt{\left(\frac{cx}{a}+a\right)^2} = \left|\frac{cx}{a}+a\right| \\[6pt]
\overline{PF_2} &= \sqrt{\left(\frac{cx}{a}-a\right)^2} = \left|\frac{cx}{a}-a\right| \tag{16}
\end{align}
$$

Dalla $(2)$ segue che $|x|\geq a,$ quindi $|cx/a|\geq c\gt a.$ Le due espressioni all'interno dei valori assoluti nella $(16)$ sono entrambe positive per $x\geq a$ ed entrambe negative per $x\leq -a.$ Perciò $\overline{PF_1}-\overline{PF_2}$ vale $2a$ sul ramo destro e $-2a$ sul ramo sinistro, come richiesto dalla $(11).$ Abbiamo così ricavato l'equazione canonica $(2)$ dell'iperbole a partire dalla definizione focale $(3).$

## Iperbole con centro in un punto qualsiasi

Come cambia l'equazione dell'iperbole quando trasliamo il centro dall'origine a un punto $C=(h,k)$ generico? Per rispondere a questa domanda dobbiamo considerare che la traslazione lascia invariate le lunghezze dei semiassi e la distanza tra i fuochi. Rispetto al nuovo centro, le coordinate di un punto $P=(x,y)$ sono:

$$
\begin{align}
x' &= x-h \\[6pt]
y' &= y-k \tag{17}
\end{align}
$$

Se l'asse trasverso è parallelo all'asse $x,$ sostituendo i valori della $(17)$ nella $(2)$ otteniamo:

$$\frac{(x-h)^2}{a^2}-\frac{(y-k)^2}{b^2}=1 \tag{18}$$

Per determinare le coordinate dei vertici, dei vertici secondari e dei fuochi, sommiamo $h$ alle loro ascisse e $k$ alle loro ordinate. Con $c=\sqrt{a^2+b^2}$ si ha:

$$
\begin{align}
A' &= (h-a,k) & A &= (h+a,k) \\[6pt]
B' &= (h,k-b) & B &= (h,k+b) \\[6pt]
F_1 &= (h-c,k) & F_2 &= (h+c,k) \tag{19}
\end{align}
$$

Anche gli asintoti si traslano con il centro e dalla $(7)$ otteniamo:

$$
\begin{align}
y-k &= \pm\frac{b}{a}(x-h) \tag{20}
\end{align}
$$

Quando invece l'asse trasverso è verticale se applichiamo la stessa traslazione alla $(8)$ abbiamo:

$$\frac{(y-k)^2}{a^2}-\frac{(x-h)^2}{b^2}=1 \tag{21}$$

In questo caso i vertici, i fuochi e gli asintoti sono rispettivamente:

$$
\begin{align}
A' &= (h,k-a) & A &= (h,k+a) \\[6pt]
F_1 &= (h,k-c) & F_2 &= (h,k+c) \\[6pt]
y-k &= \pm\frac{a}{b}(x-h) \tag{22}
\end{align}
$$

Consideriamo, ad esempio, l'iperbole di vertici $(2,1)$ e $(2,7)$ e fuochi $(2,-1)$ e $(2,9).$ L'asse trasverso è la retta $x=2.$ Per determinare $a$ e $c$ calcoliamo le distanze di un vertice e di un fuoco dal centro $C,$ punto medio del segmento che unisce i vertici:

$$
\begin{align}
C &= \left(2,\frac{1+7}{2}\right)=(2,4) \\[6pt]
a &= 7-4=3 \\[6pt]
c &= 9-4=5 \\[6pt]
b &= \sqrt{25-9}=4 \tag{23}
\end{align}
$$

Sostituendo i valori della $(23)$ nella $(21),$ otteniamo l'equazione dell'iperbole:

$$\frac{(y-4)^2}{9}-\frac{(x-2)^2}{16}=1 \tag{24}$$

## Riduzione alla forma canonica

Proviamo ora a determinare il centro e le lunghezze dei semiassi di un'iperbole a partire dalla sua equazione generale data dalla $(1).$ Se manca il termine misto $xy,$ possiamo ridurre l'equazione alla forma canonica completando il quadrato in ciascuna variabile. Consideriamo, ad esempio, l'iperbole di equazione:

$$16x^2-9y^2-64x-18y-89=0 \tag{25}$$

Raggruppando i termini in $x$ e in $y$ e raccogliendo i coefficienti dei termini quadratici, la $(25)$ diventa:

$$16(x^2-4x)-9(y^2+2y)=89 \tag{26}$$

Completando i quadrati, otteniamo così:

$$
\begin{align}
16(x^2-4x+4)-9(y^2+2y+1) &= 89+64-9 \\[6pt]
16(x-2)^2-9(y+1)^2 &= 144 \\[6pt]
\frac{(x-2)^2}{9}-\frac{(y+1)^2}{16} &= 1 \tag{27}
\end{align}
$$

Dal confronto tra la $(27)$ e la $(18)$ ricaviamo il centro e i semiassi dell'iperbole. Poiché l'asse trasverso è parallelo all'asse $x,$ usiamo la $(19)$ per determinare le coordinate dei vertici e dei fuochi:

$$
\begin{align}
a &= 3 & b &= 4 \\[6pt]
C &= (2,-1) & c &= \sqrt{9+16}=5 \\[6pt]
A' &= (-1,-1) & A &= (5,-1) \\[6pt]
B' &= (2,-5) & B &= (2,3) \\[6pt]
F_1 &= (-3,-1) & F_2 &= (7,-1) \tag{28}
\end{align}
$$

Gli asintoti passano per il centro $C=(2,-1)$ e hanno equazioni:

$$
\begin{align}
y+1 &= \pm\frac{4}{3}(x-2) \tag{29}
\end{align}
$$

## Eccentricità e direttrici

L'eccentricità di un'iperbole è il rapporto tra la semidistanza focale $c$ e la lunghezza $a$ del semiasse trasverso. Dalla $(15)$ ricaviamo:

$$e = \frac{c}{a} = \frac{\sqrt{a^2 + b^2}}{a} \tag{30}$$

L'eccentricità misura l'apertura dell'iperbole. Quando $e$ è vicino a $1,$ i rami sono stretti. A parità di $a,$ al crescere di $e$ i fuochi si allontanano dal centro e i rami si allargano. Poiché l'eccentricità dipende solo dal rapporto $c/a$ tra la semidistanza focale $c$ e la lunghezza del semiasse trasverso $a,$ due iperboli con la stessa eccentricità hanno la stessa forma anche se hanno dimensioni diverse.

![IMG.5](../svg/hyperbola-5.svg)

Poiché $c\gt a,$ l'eccentricità è sempre maggiore di $1.$ Da $b^2 = c^2 - a^2$ segue che:

$$\frac{b}{a} = \sqrt{e^2 - 1} \tag{31}$$

Nella $(7)$ i coefficienti angolari dei due asintoti sono $\pm b/a.$ Sostituendo a $b/a$ l'espressione ricavata nella $(31),$ otteniamo:

$$
\begin{align}
m_1 &= \sqrt{e^2-1} \\[6pt]
m_2 &= -\sqrt{e^2-1} \tag{32}
\end{align}
$$

Al crescere di $e,$ aumenta quindi l'angolo acuto che ciascun asintoto forma con l'asse $x.$ Se $a=b,$ l'iperbole è equilatera, i suoi asintoti sono perpendicolari e la sua eccentricità è $e=\sqrt{2}.$ Con i fuochi sull'asse $x$ l'equazione canonica diventa:

$$x^2 - y^2 = a^2 \tag{33}$$

![IMG.4](../svg/hyperbola-4.svg)

Introduciamo adesso il concetto di direttrice. A ciascun fuoco $F$ dell'iperbole è associata una retta $d,$ detta direttrice, tale che per ogni punto $P$ dell'iperbole il rapporto tra la distanza di $P$ dal fuoco e quella di $P$ dalla retta è uguale all'eccentricità $e:$

$$\frac{PF}{Pd} = e$$

Per l'iperbole di equazione $(2),$ le direttrici associate ai fuochi $F_1=(-c,0)$ e $F_2=(c,0)$ hanno rispettivamente equazioni $x=-a/e$ e $x=a/e.$

## Equazioni polari e parametriche

Vediamo adesso come ricavare le equazioni polari dell'iperbole dal rapporto tra le distanze di un punto dal fuoco e dalla direttrice corrispondente. Per farlo, scegliamo come polo il fuoco $F_1=(-c,0)$ e orientiamo l'asse polare nel verso positivo dell'asse $x.$

Chiamiamo lato retto la corda passante per $F_1$ e perpendicolare all'asse trasverso. Sostituendo $x=-c$ nella $(2)$ e richiamando la $(15),$ otteniamo l'equazione che determina le ordinate degli estremi della corda:

$$y^2=\frac{b^4}{a^2} \tag{34}$$

Dalla $(34)$ ricaviamo le ordinate $\pm b^2/a,$ quindi la corda ha lunghezza $2b^2/a.$ La metà di questa lunghezza si esprime in funzione dell'eccentricità mediante la $(31)$:

$$\ell=\frac{b^2}{a}=a(e^2-1) \tag{35}$$

Un punto $P$ di coordinate polari $(r,\theta)$ ha ascissa $x=-c+r\cos\theta$ e dista $r$ da $F_1.$ Poiché la direttrice corrispondente ha equazione $x=-a/e,$ dalla definizione di eccentricità e dalla $(35),$ con $c=ae,$ ricaviamo:

$$
\begin{align}
r &= e\left|x+\frac{a}{e}\right| \\[6pt]
  &= \left|er\cos\theta-\ell\right| \tag{36}
\end{align}
$$

Poiché $a/e\lt a,$ la direttrice separa i due rami. Sul ramo sinistro si ha $x+a/e\lt 0,$ mentre sul ramo destro $x+a/e\gt 0.$ Eliminando il valore assoluto nella $(36)$ e risolvendo rispetto a $r,$ otteniamo le equazioni polari dei due rami dell'iperbole:

$$
\begin{align}
r_{\text{sinistro}} &= \frac{\ell}{1+e\cos\theta} \\[6pt]
r_{\text{destro}} &= \frac{\ell}{e\cos\theta-1} \tag{37}
\end{align}
$$

Poiché $r\gt 0,$ i denominatori nella $(37)$ devono essere positivi. Per il ramo sinistro deve quindi essere $\cos\theta\gt -1/e$ e per il ramo destro $\cos\theta\gt 1/e.$

Possiamo descrivere ciascun ramo anche esprimendo le coordinate cartesiane in funzione di un parametro reale $t.$ Come il coseno e il seno parametrizzano la circonferenza $x^2+y^2=1,$ così il coseno e il seno iperbolici parametrizzano il ramo destro dell'iperbole equilatera $x^2-y^2=1$:

$$
\begin{align}
x &= \cosh t = \frac{e^t+e^{-t}}{2} \\[6pt]
y &= \sinh t = \frac{e^t-e^{-t}}{2} \tag{38}
\end{align}
$$

Nella $(38)$ la lettera $e$ indica la base dei logaritmi naturali. Dalle definizioni del coseno e del seno iperbolici segue l'identità:

$$\cosh^2 t-\sinh^2 t=1 \tag{39}$$

Confrontando la $(39)$ con la $(2),$ ricaviamo le equazioni parametriche dell'iperbole:

$$
\begin{align}
x &= \pm a\cosh t \\[6pt]
y &= b\sinh t \tag{40}
\end{align}
$$

Poiché $\cosh t\geq 1$ per ogni $t\in\mathbb{R},$ nella $(40)$ il segno positivo individua il ramo destro e quello negativo il ramo sinistro.

## Iperbole e rette

Ora proviamo a determinare come la posizione di una retta nel piano influisca sul numero dei punti di intersezione con l'iperbole di equazione $(2).$ Consideriamo dapprima una retta non verticale di equazione:

$$y=mx+q \tag{41}$$

Sostituendo la $(41)$ nella $(2)$ e moltiplicando entrambi i membri per $a^2b^2,$ otteniamo un'equazione per le ascisse dei punti di intersezione:

$$
\begin{align}
b^2x^2-a^2(mx+q)^2 &= a^2b^2 \\[6pt]
(b^2-a^2m^2)x^2-2a^2mqx-a^2(q^2+b^2) &= 0 \tag{42}
\end{align}
$$

Se $m\neq\pm b/a,$ il coefficiente di $x^2$ è diverso da zero e la $(42)$ è un'equazione di secondo grado. Il suo discriminante è:

$$\Delta=4a^2b^2(q^2+b^2-a^2m^2) \tag{43}$$

Il segno di $\Delta$ determina quindi la posizione della retta rispetto all'iperbole nel seguente modo.

+ Quando $\Delta\gt 0,$ la retta è secante e incontra l'iperbole in due punti distinti.
+ Se $\Delta=0,$ la retta è tangente e la radice doppia della $(42)$ è l'ascissa del punto di tangenza.
+ Se $\Delta\lt 0,$ la retta è esterna e non ha punti in comune con l'iperbole.

Per una retta verticale $x=h,$ dalla $(2)$ ricaviamo:

$$y^2=b^2(h^2/a^2-1)$$

Questa retta è quindi secante per $|h|\gt a,$ tangente per $|h|=a$ ed esterna all'iperbole per $|h|\lt a.$

Vediamo come si può determinare la tangente in un punto $P_0=(x_0,y_0)$ dell'iperbole con $y_0\neq 0,$ imponendo che $x_0$ sia la radice doppia della $(42).$ Poiché la retta passa per $P_0,$ vale $mx_0+q=y_0$ e quindi si ottiene:

$$
\begin{align}
(b^2-a^2m^2)x_0-a^2mq &= 0 \\[6pt]
b^2x_0-a^2my_0 &= 0 \\[6pt]
m &= \frac{b^2x_0}{a^2y_0} \tag{44}
\end{align}
$$

Sostituendo la $(44)$ in $y-y_0=m(x-x_0)$ e tenendo conto che $P_0$ soddisfa la $(2),$ ricaviamo l'equazione della tangente:

$$
\begin{align}
\frac{xx_0}{a^2}-\frac{yy_0}{b^2} &=\frac{x_0^2}{a^2}-\frac{y_0^2}{b^2}=1 \tag{45}
\end{align}
$$

La $(45)$ vale anche nei vertici, dove $y_0=0$ e $x_0=\pm a.$ In entrambi i casi si riduce a $x=x_0,$ che è l'equazione della tangente verticale.

Resta infine il caso in cui la retta ha la stessa direzione di uno degli asintoti della $(7),$ ossia quando $m=\pm b/a.$ In questo caso il termine di secondo grado nella $(42)$ si annulla e, dividendo per $-a^2,$ otteniamo:

$$2mqx+q^2+b^2=0 \tag{46}$$

Se $q=0,$ la retta coincide con un asintoto e la $(46)$ non ha soluzioni, poiché $b^2\gt 0.$ Se invece $q\neq 0,$ la $(46)$ è di primo grado e ha un'unica soluzione $x=-(q^2+b^2)/(2mq).$ La retta incontra quindi l'iperbole in un solo punto senza essere tangente.

## Riepilogo

[class="entry-summary"]
- **Definizione** Un'_iperbole_ è l'insieme dei punti del piano per i quali il valore assoluto della differenza delle distanze da due punti fissi è una costante positiva minore della distanza tra i due punti. I due punti fissi si chiamano _fuochi_ (singolare _fuoco_).
- **Equazione** $\displaystyle \frac{x^2}{a^2}-\frac{y^2}{b^2}=1$ (asse trasverso orizzontale)
- **Equazione** $\displaystyle \frac{y^2}{a^2}-\frac{x^2}{b^2}=1$ (asse trasverso verticale)
- **Centro** $(0,0)$ in entrambe le forme canoniche
- **Fuochi** $(\pm c,0)$ se l'asse trasverso è orizzontale e $(0,\pm c)$ se è verticale, con $c=\sqrt{a^2+b^2}.$
- **Intersezioni con l'asse x** $(a,0)$ e $(-a,0)$ se l'asse trasverso è orizzontale, nessuna se è verticale
- **Intersezioni con l'asse y** $(0,a)$ e $(0,-a)$ se l'asse trasverso è verticale, nessuna se è orizzontale
- **Asintoti** $\displaystyle y=\pm\frac{b}{a}x$ se l'asse trasverso è orizzontale e $\displaystyle y=\pm\frac{a}{b}x$ se è verticale
- **Eccentricità** $\displaystyle e=\frac{c}{a}\gt 1$
- **Proprietà focale** Per ogni punto $P$ dell'iperbole, il valore assoluto della differenza delle sue distanze dai fuochi è pari a $2a.$
- **Caso particolare** Se $a=b,$ l'iperbole è equilatera e i suoi asintoti sono perpendicolari.
[/class]
