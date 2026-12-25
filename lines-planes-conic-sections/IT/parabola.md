---
title: Parabola
source: https://algebrica.org/parabola/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - conic-sections
  - directrix
  - focus
  - parabola
  - tangent-line
  - vertex
---
## Definizione

Una conica è una curva algebrica di secondo grado nel piano, definita come l'insieme dei punti $(x,y)\in\mathbb{R}^2$ che soddisfano un'equazione di secondo grado nelle variabili $x$ e $y$ della forma seguente:

$$f(x,y) = a_{11}x^2 + 2a_{12}xy + a_{22}y^2 + 2a_{13}x + 2a_{23}y + a_{33} = 0 \tag{1}$$

I coefficienti $a_{ij}$ sono reali e almeno uno tra $a_{11},$ $a_{12}$ e $a_{22}$ è diverso da zero. Tra le coniche descritte dalla $(1),$ la parabola si ottiene quando un piano interseca un doppio cono circolare retto senza passare per il vertice ed è parallelo a una sola generatrice del cono. In questo caso, l'intersezione genera un'unica curva illimitata:

![IMG.1](../svg/parabola-1.svg)

Se consideriamo nel piano una retta $d,$ detta direttrice, e un punto fisso $F$ esterno a $d,$ detto fuoco, una parabola è il luogo geometrico dei punti $P$ equidistanti dal fuoco e dalla direttrice. Se $H$ è la proiezione ortogonale di $P$ su $d,$ questa condizione si scrive con la seguente uguaglianza:

$$\overline{PF}=\overline{PH}$$

![IMG.2](../svg/parabola-2.svg)

La retta passante per il fuoco e perpendicolare alla direttrice è l'asse di simmetria della parabola. Il vertice $V$ è il punto in cui la parabola interseca il proprio asse ed è quindi il punto medio del segmento che unisce il fuoco alla sua proiezione ortogonale sulla direttrice.

Se scegliamo come origine il vertice della parabola e come asse $y$ il suo asse di simmetria, la $(1)$ si riduce a:

$$a_{11}x^2+2a_{23}y=0 \tag{2}$$ 
Risolvendo la $(2)$ rispetto a $y$ e ponendo $a=-a_{11}/2a_{23},$ otteniamo l'equazione canonica della parabola che è data da:

$$y=ax^2 \tag{3}$$

Nel sistema di riferimento scelto per la $(2),$ se il fuoco ha coordinate $F=(0,p),$ con $p\neq 0,$ la direttrice ha equazione $y=-p.$ Per un punto $P=(x,y)$ la condizione di equidistanza diventa:

$$\sqrt{x^2+(y-p)^2}=|y+p| \tag{4}$$

Poiché entrambi i membri della $(4)$ sono non negativi, elevandoli al quadrato otteniamo un'equazione equivalente:

$$
\begin{align}
x^2+(y-p)^2 &= (y+p)^2 \\[6pt]
x^2 &= 4py \\[6pt]
y &= \frac{1}{4p}x^2 \tag{5}
\end{align}
$$

Confrontando la $(5)$ con la $(3)$ ricaviamo:

$$
\begin{align}
a &= \frac{1}{4p} \qquad p=\frac{1}{4a} \tag{6}
\end{align}
$$

Il fuoco $F$ e la direttrice $d$ della parabola sono quindi:

$$
\begin{align}
F &= \left(0,\frac{1}{4a}\right) \qquad y=-\frac{1}{4a} \tag{7}
\end{align}
$$

Se $a\gt 0,$ la parabola ha la concavità rivolta verso l'alto e il fuoco si trova sul semiasse positivo delle $y$ mentre quando $a\lt 0,$ la concavità è rivolta verso il basso e il fuoco si trova sul semiasse negativo delle $y.$ A parità di distanza dal vertice lungo l'asse, la parabola è tanto più stretta quanto maggiore è il valore assoluto di $a:$

![IMG.3](../svg/parabola-3.svg)

## Equazione generale della parabola con asse verticale

Una parabola con asse parallelo all'asse $y$ ha equazione generale:

$$y = ax^2 + bx + c \tag{8}$$

Il coefficiente $a$ è diverso da zero perché l'equazione è di secondo grado in $x.$

![IMG 4.](../svg/parabola-5.svg)

Indicando con $\Delta=b^2-4ac$ il discriminante e completando il quadrato nella $(8)$ otteniamo:

$$y = a\left(x + \frac{b}{2a}\right)^2 - \frac{\Delta}{4a} \tag{9}$$

L'equazione $(9)$ si può scrivere nella forma del vertice, in cui $h$ e $k$ sono rispettivamente l'ascissa e l'ordinata del vertice $V$ della parabola:

$$y=a(x-h)^2+k \tag{10}$$

In particolare si ha che:

$$
\begin{align}
h &= -\frac{b}{2a} \qquad k=-\frac{\Delta}{4a} \tag{11}
\end{align}
$$

L'asse di simmetria della parabola descritta dalla $(10)$ è la retta verticale di equazione:

$$x = h = -\frac{b}{2a}$$

Il vertice è:

$$V\left(-\frac{b}{2a}, -\frac{\Delta}{4a}\right)$$

Il fuoco $F$ e la direttrice $d$ hanno spostamenti verticali con segno rispetto al vertice pari a:

$$
\begin{align}
F :\ \frac{1}{4a} \qquad d:\ -\frac{1}{4a} \tag{12}
\end{align}
$$

Il fuoco ha la stessa ascissa $h$ del vertice. Sommando all'ordinata $k$ del vertice i rispettivi spostamenti indicati nella $(12)$ e sostituendo i valori di $h$ e $k$ della $(11),$ otteniamo le coordinate del fuoco e l'equazione della direttrice:

$$
\begin{align}
F &= \left(h,k+\frac{1}{4a}\right) = \left(-\frac{b}{2a},\frac{1-\Delta}{4a}\right) \\[6pt]
d &:\ y=k-\frac{1}{4a}=-\frac{1+\Delta}{4a} \tag{13}
\end{align}
$$

Dall'equazione generale seguono due casi particolari. Quando $b = 0$ e $c \neq 0,$ l'equazione diventa $y = ax^2 + c,$ con vertice $V(0, c)$ e asse di simmetria coincidente con l'asse $y.$ Quando invece $c = 0$ e $b \neq 0,$ l'equazione diventa $y = ax^2 + bx,$ con vertice:

$$V\left(-\frac{b}{2a}, -\frac{b^2}{4a}\right) \tag{14}$$

## Parabola con asse orizzontale

Scambiando $x$ e $y$ nella $(3)$ otteniamo l'equazione di una parabola con vertice nell'origine e asse coincidente con l'asse $x$:

$$x = ay^2 \tag{15}$$

![IMG 5.](../svg/parabola-4.svg)

Con lo stesso scambio nella $(7)$ ricaviamo le coordinate del fuoco e l'equazione della direttrice:

$$
\begin{align}
F &= \left(\frac{1}{4a},0\right) \qquad x=-\frac{1}{4a} \tag{16}
\end{align}
$$

Quando $a > 0,$ la parabola è rivolta verso destra come nell'immagine, mentre quando $a < 0$ è rivolta verso sinistra. Scambiando $x$ e $y$ nella $(8)$ otteniamo l'equazione generale della parabola con asse parallelo all'asse $x$:

$$x = ay^2 + by + c \tag{17}$$ 

L'asse di simmetria della $(17)$ è la retta orizzontale:

$$y = -\frac{b}{2a} \tag{18}$$

Se il vertice è $V=(h,k),$ completando il quadrato nella $(17)$ otteniamo:

$$x-h=a(y-k)^2 \tag{19}$$

Ponendo $\Delta=b^2-4ac$ e scambiando i ruoli di $x$ e $y$ nella $(11)$ e nella $(13)$ ricaviamo:

$$
\begin{align}
V &= (h,k) = \left(-\frac{\Delta}{4a},-\frac{b}{2a}\right) \\[6pt]
F &= \left(h+\frac{1}{4a},k\right) = \left(\frac{1-\Delta}{4a},-\frac{b}{2a}\right) \\[6pt]
d &:\ x=h-\frac{1}{4a}= -\frac{1+\Delta}{4a} \tag{20}
\end{align}
$$

## Traslazione della parabola

La forma del vertice $(10)$ ha una semplice interpretazione geometrica. Trasliamo la parabola $(3)$ in modo da portare il vertice dall'origine al punto $V=(h,k).$ Al punto $(x,y)$ della parabola traslata corrisponde il punto $(x-h,y-k)$ della parabola iniziale. Si ha quindi:

$$y-k=a(x-h)^2 \tag{21}$$

La stessa traslazione applicata alla parabola $(15)$ dà la $(19).$ In entrambi i casi anche il fuoco e la direttrice vengono traslati del vettore $(h,k).$

Vediamo, ad esempio, come determinare la traslazione a partire dall'equazione:

$$y=2x^2-12x+13$$

Completiamo il quadrato raccogliendo $2$ nei primi due termini:

$$
\begin{align}
y &= 2(x^2-6x)+13 \\[6pt]
  &= 2(x^2-6x+9-9)+13 \\[6pt]
  &= 2(x-3)^2-18+13 \\[6pt]
  &= 2(x-3)^2-5 \tag{22}
\end{align}
$$

Confrontando la $(22)$ con la $(10),$ riconosciamo che la traslazione di vettore $(3,-5)$ porta la parabola $y=2x^2$ in quella assegnata. Il vertice è quindi $V=(3,-5)$ e l'asse di simmetria è la retta $x=3.$ Poiché $a=2,$ dalla $(13)$ otteniamo:

$$
\begin{align}
F &= \left(3,-5+\frac{1}{8}\right)=\left(3,-\frac{39}{8}\right) \\[6pt]
d &:\ y=-5-\frac{1}{8}=-\frac{41}{8} \tag{23}
\end{align}
$$

## Il lato retto

Il lato retto di una parabola è la corda passante per il fuoco e parallela alla direttrice. Poiché la traslazione della $(21)$ conserva le distanze, basta calcolarne la lunghezza per $y=ax^2.$

![IMG 6.](../svg/parabola-6.svg)

Gli estremi $A$ e $B$ hanno la stessa ordinata del fuoco. Sostituendo nell'equazione della parabola il valore dato dalla $(7)$ otteniamo:

$$
\begin{align}
ax^2 &= \frac{1}{4a} \\[6pt]
x^2 &= \frac{1}{4a^2} \\[6pt]
x &= \pm\frac{1}{2|a|} \tag{24}
\end{align}
$$

Poiché la corda è orizzontale, la sua lunghezza è la differenza tra le ascisse ricavate nella $(24)$:

$$\overline{AB}=\frac{1}{2|a|}-\left(-\frac{1}{2|a|}\right)=\frac{1}{|a|} \tag{25}$$

Per la $(25),$ raddoppiando $|a|$ si dimezza la lunghezza del lato retto.

## Eccentricità ed equazione polare

L'eccentricità $e$ di una conica con fuoco $F$ e direttrice associata $d$ è il rapporto costante tra la distanza di un punto $P$ della conica dal fuoco e la distanza dello stesso punto dalla direttrice.

![IMG. 7](../svg/parabola-9.svg)

Indicando queste distanze rispettivamente con $r$ e $\delta,$ si ha che l'eccentricità $e$ è data dalla seguente uguaglianza:

$$e=\frac{r}{\delta} \tag{26}$$

Per $0\lt e\lt 1$ si ottiene un'ellisse, mentre per $e\gt 1$ un'iperbole. Quando $e=1$ la $(26)$ esprime la condizione di equidistanza $r=\delta$ che definisce la parabola.

- - -

Dalla $(26)$ possiamo ricavare l'equazione della conica in coordinate polari scegliendo il fuoco $F$ come polo. La distanza $r$ di $P$ dal fuoco coincide così con il raggio polare di $P.$ Come in figura, la direttrice ha equazione $x=-h,$ dove $h\gt 0$ è la distanza del fuoco dalla direttrice. Nel semipiano $x\gt-h,$ che contiene il fuoco, la distanza di $P$ dalla direttrice è:

$$\delta=x+h=r\cos\theta+h \tag{27}$$ 
Sostituendo la $(27)$ nella $(26)$ otteniamo:

$$
\begin{align}
r &= e(r\cos\theta+h) \\[6pt]
r(1-e\cos\theta) &= eh \\[6pt]
r &= \frac{eh}{1-e\cos\theta} \tag{28}
\end{align}
$$

Per $e=1$ tutta la parabola si trova nel semipiano $x\gt-h,$ poiché per $x\leq-h$ si avrebbe $r\geq -x\gt -x-h=\delta.$ Ponendo $e=1$ nella $(28)$ otteniamo, per $0\lt\theta\lt 2\pi,$ l'equazione polare della parabola:

$$r=\frac{h}{1-\cos\theta}\tag{29}$$

Per le altre posizioni della direttrice si ottengono le seguenti equazioni, valide per gli angoli che non annullano il denominatore:

$$
\begin{align}
x=h &\quad\Longrightarrow\quad r=\frac{h}{1+\cos\theta} \\[6pt]
y=\pm h &\quad\Longrightarrow\quad r=\frac{h}{1\pm\sin\theta} \tag{30}
\end{align}
$$

Torniamo alla parabola di equazione $(29).$ Poiché la direttrice è verticale, il lato retto $AB$ giace sulla verticale passante per il fuoco $F.$ Ai suoi estremi corrispondono quindi gli angoli $\theta=\pi/2$ e $\theta=3\pi/2.$ Per entrambi gli angoli il coseno è nullo e dalla $(29)$ ricaviamo $\overline{FA}=\overline{FB}=h.$ Dalla $(25)$ segue allora:

$$h=\frac{\overline{AB}}{2}=\frac{1}{2|a|} \tag{31}$$

## Parabola e rette

Vediamo ora come si determinano i punti di intersezione di una parabola nella fomra canonicadata dalla $(8)$ con una retta generica di equazione $y = mx + q.$ Per calcolarli bisogna trovare le soluzioni del seguente sistema:

$$ \tag{32}
\begin{cases}
y = ax^2 + bx + c \\[6pt]
y = mx + q
\end{cases}
$$

Uguagliando i secondi membri delle equazioni del sistema $(32)$ e raccogliendo i termini otteniamo:

$$
\begin{align}
&ax^2 + bx + c = mx + q \\[6pt]
&ax^2 + (b - m)x + (c - q) = 0 \tag{33}
\end{align}
$$

Le sue soluzioni sono le ascisse dei punti di intersezione della parabola con la retta:


![IMG 8.](../svg/parabola-7.svg)

La $(33)$ ha al più due radici distinte e il suo discriminante è:

$$\Delta = (b - m)^2 - 4a(c - q)$$
Quando $\Delta\gt 0,$ le radici della $(33)$ sono reali e distinte e la retta è secante alla parabola. Quando $\Delta=0,$ l'equazione ha una radice reale doppia e la retta è tangente alla parabola. Infine, se $\Delta\lt 0,$ l'equazione non ha radici reali e la retta è esterna alla parabola.

## Rette tangenti passanti per un punto

Il numero di tangenti alla parabola passanti per un punto $P$ dipende dalla sua posizione. Se $P$ è esterno alla parabola, per $P$ passano due tangenti. Se $P$ appartiene alla parabola, ne passa una sola. Se $P$ è interno, non ne passa alcuna.

![IMG 9.](../svg/parabola-8.svg)

Poiché la parabola $(8)$ non ha tangenti verticali, possiamo scrivere l'equazione di una tangente passante per $P=(x_0,y_0)$ nella forma $y-y_0=m(x-x_0).$ Per determinarne il coefficiente angolare consideriamo il sistema:

$$ \tag{34}
\begin{cases}
y - y_0 = m(x - x_0) \\[6pt]
y = ax^2 + bx + c
\end{cases}
$$

Eliminando $y$ dal sistema $(34)$ otteniamo un'equazione di secondo grado in $x$ i cui coefficienti dipendono da $m.$ Per imporre la tangenza uguagliamo a zero il discriminante di questa equazione e risolviamo rispetto a $m.$ Sostituendo ciascuna soluzione reale in $y-y_0=m(x-x_0)$ otteniamo le equazioni delle tangenti. Determiniamo, ad esempio, le tangenti passanti per $P(3,-6)$ alla parabola di equazione:

$$y = x^2 - 4 \tag{35}$$ 
Una retta non verticale passante per $P$ ha equazione:

$$y - y_0 = m(x - x_0) \tag{36}$$

Sostituendo $x_0 = 3$ e $y_0 = -6$ otteniamo:

$$y + 6 = m(x - 3)$$

Mettendo a sistema questa retta con la $(35)$ otteniamo:

$$
\begin{cases}
y = x^2 - 4 \\[6pt]
y + 6 = m(x - 3)
\end{cases}
$$

Eliminando $y$ dal sistema otteniamo:

$$
\begin{align}
&x^2 - 4 = m(x - 3) - 6 \\[6pt]
&x^2 - mx + 3m + 2 = 0
\end{align}
$$

Il discriminante di questa equazione di secondo grado in $x$ è:

$$
\begin{align}
\Delta &= (-m)^2 - 4(1)(3m + 2) \\[6pt]
     &= m^2 - 12m - 8 \tag{37}
\end{align}
$$

La condizione di tangenza è $\Delta=0,$ quindi $m$ soddisfa la seguente equazione, che risolviamo con la formula quadratica:

$$
\begin{align}
&m^2 - 12m - 8 = 0 \\[6pt]
&m = \frac{12 \pm \sqrt{144 + 32}}{2} = \frac{12 \pm 4\sqrt{11}}{2} = 6 \pm 2\sqrt{11}
\end{align}
$$

I due coefficienti angolari sono quindi:

$$
\begin{align}
m_1 &= 6 - 2\sqrt{11} \\[6pt]
m_2 &= 6 + 2\sqrt{11} \tag{38}
\end{align}
$$

Sostituendo i valori di $m$ della $(38)$ in $y+6=m(x-3)$ otteniamo le due tangenti passanti per $P(3,-6)$:

$$
\begin{align}
y &= \left(6 - 2\sqrt{11}\right)x + 6\sqrt{11} - 24 \\[6pt]
y &= \left(6 + 2\sqrt{11}\right)x - 6\sqrt{11} - 24
\end{align}
$$
