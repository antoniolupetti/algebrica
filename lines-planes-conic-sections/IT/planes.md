---
title: Planes
source: https://algebrica.org/planes/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - angle-between-planes
  - cross-product
  - distance-point-plane
  - euclidean-space
  - normal-vector
  - plane-equation
  - planes
---

## Che cosa determina un piano

Un piano è una superficie piana illimitata e priva di spessore. Come il punto e la [retta](../lines/), è una nozione primitiva della geometria euclidea, non definita mediante oggetti più semplici, e il suo comportamento è stabilito dagli assiomi che lo legano a punti e rette. Un piano è bidimensionale, perché due [direzioni indipendenti](../vector-spaces/) al suo interno bastano per raggiungere un qualsiasi suo punto a partire da un altro, e non esiste una terza direzione indipendente.

Tre punti $A,$ $B$ e $C$ che non appartengono a una stessa retta determinano uno e un solo piano.

![IMG. 1](../svg/planes-1.svg)

Tre punti allineati non lo determinano, perché ogni piano contenente la loro retta comune li contiene tutti e tre, e infiniti piani contengono una retta data.

![IMG. 2](../svg/planes-2.svg)

Gli altri modi di determinare un piano si riconducono a questo, perché ciascuna delle seguenti configurazioni contiene tre punti non allineati:

+ una retta e un punto esterno a essa
+ due rette distinte che si incontrano in un punto
+ due rette parallele distinte

Consideriamo la prima configurazione. Due punti distinti della retta insieme al punto esterno non sono allineati, quindi determinano un piano, e quel piano contiene l'intera retta. Il ragionamento per le altre due configurazioni è lo stesso, scegliendo un punto su una retta e due sull'altra.

Un piano ha due proprietà di incidenza. Una retta con due punti distinti in un piano giace interamente in quel piano, quindi un piano contiene ogni retta che congiunge due suoi punti. Due piani distinti sono disgiunti, e allora sono paralleli, oppure si incontrano lungo una retta, e non possono avere esattamente un punto in comune.

## Un punto e una direzione normale

Per un punto dato passano infiniti piani, quindi un punto da solo non determina un piano. Prescrivere una direzione perpendicolare al piano elimina la libertà rimanente. Questa condizione fornisce l'equazione di un piano.

Un [vettore](../vectors/) $\mathbf{n}$ è un vettore normale a un piano $\pi$ quando è ortogonale a ogni vettore che congiunge due punti di $\pi.$ Un piano ha infiniti vettori normali, perché $\lambda\mathbf{n}$ è ortogonale alle stesse direzioni per ogni $\lambda \neq 0,$ e questi sono tutti i suoi vettori normali, perché le direzioni ortogonali a un piano formano una retta.

Fissiamo un punto $P_0$ di $\pi$ e un vettore normale $\mathbf{n} \neq \mathbf{0}.$ Un punto $P$ dello spazio appartiene a $\pi$ se e solo se il vettore $P-P_0$ è ortogonale a $\mathbf{n}.$ Due vettori sono ortogonali quando il loro [prodotto scalare](../vectors/) è nullo. L'equazione vettoriale del piano è quindi:

$$\mathbf{n}\cdot(P-P_0) = 0$$

![IMG. 3](../svg/planes-3.svg)

Il punto di riferimento soddisfa l'equazione, perché in esso $P-P_0=\mathbf{0}$ e il prodotto scalare con il vettore nullo è zero. Viceversa, un punto $P$ che soddisfa l'equazione ha $P-P_0$ ortogonale a $\mathbf{n},$ e quindi giacente in $\pi,$ perciò $P$ appartiene a $\pi.$ L'insieme delle soluzioni è il piano $\pi.$

> Nel [piano cartesiano](../the-cartesian-coordinate-plane/) l'equazione $ax+by+c=0$ descrive una retta, e $(a,b)$ è un suo vettore normale. Questa è la stessa costruzione in una dimensione in più, con un vettore normale a tre componenti. Una sola [equazione lineare](../linear-equations/) elimina un grado di libertà dallo spazio ambiente, lasciando una retta in $\mathbb{R}^2$ e un piano in $\mathbb{R}^3.$

## L'equazione scalare

Per trasformare l'equazione vettoriale in una relazione tra coordinate, introduciamo un sistema cartesiano nello spazio, con origine $O$ e tre assi mutuamente perpendicolari $x,$ $y,$ $z.$ Scriviamo in coordinate i due punti e il vettore normale come $P_0=(x_0,y_0,z_0),$ $P=(x,y,z)$ e $\mathbf{n}=(a,b,c).$ Il vettore che congiunge i due punti ha componenti:

$$P-P_0 = (x-x_0, y-y_0, z-z_0)$$

Il prodotto scalare è la somma dei prodotti delle componenti corrispondenti, quindi l'equazione vettoriale diventa:

$$a(x-x_0) + b(y-y_0) + c(z-z_0) = 0$$

Questa è la forma punto-normale, in cui il punto di riferimento e il vettore normale rimangono separati. Sviluppando i prodotti e raccogliendo le costanti otteniamo la forma generale dell'equazione di un piano:

$$ax + by + cz + d = 0 \quad \text{con}\ d = -(ax_0+by_0+cz_0)$$

I coefficienti delle tre variabili sono le componenti di un vettore normale, quindi determinano la direzione normale. Il termine costante determina la posizione del piano lungo quella direzione.

Viceversa, consideriamo un'equazione di primo grado qualsiasi $ax+by+cz+d=0$ con $(a,b,c) \neq (0,0,0),$ e supponiamo $a \neq 0,$ essendo gli altri casi simmetrici. Il punto $P_0=(-d/a, 0, 0)$ soddisfa l'equazione, quindi $d=-(ax_0+by_0+cz_0)$ per questa scelta di $P_0.$ Sostituendo questo valore di $d$ otteniamo la forma punto-normale del piano passante per $P_0$ con vettore normale $(a,b,c).$ Ogni equazione di primo grado in tre variabili i cui coefficienti non sono tutti nulli è dunque l'equazione di un piano.

Moltiplicare un'equazione per una costante non nulla ne lascia invariate le soluzioni, quindi i coefficienti di un piano sono determinati a meno di un fattore comune non nullo. Le equazioni $2x-y+z-3=0$ e $-4x+2y-2z+6=0$ descrivono lo stesso piano.

Poniamo $f(x,y,z)=ax+by+cz+d.$ Il piano è l'insieme in cui $f$ si annulla, e le regioni in cui $f>0$ e $f<0$ sono i due semispazi aperti da esso delimitati. Due punti si trovano dalla stessa parte se e solo se $f$ ha lo [stesso segno](../sign-function/) in entrambi i punti.

- - -

Consideriamo il piano passante per $P_0=(1,-2,4)$ con vettore normale $\mathbf{n}=(3,1,-2).$ Sostituendo le coordinate e le componenti nella forma punto-normale otteniamo:

$$3(x-1) + 1(y+2) - 2(z-4) = 0$$

Sviluppando i prodotti otteniamo $3x-3+y+2-2z+8=0,$ e raccogliendo le costanti ricaviamo la forma generale:

$$3x + y - 2z + 7 = 0$$

Sostituendo le coordinate di $P_0$ otteniamo $3-2-8+7=0,$ quindi il punto di riferimento appartiene al piano. Nell'origine il primo membro vale $7,$ mentre in $(0,0,10)$ vale $-13,$ quindi questi due punti si trovano da parti opposte rispetto al piano.

## Il piano passante per tre punti

Tre punti non allineati $A,$ $B,$ $C$ determinano un piano. I vettori $B-A$ e $C-A$ congiungono punti del piano, quindi giacciono entrambi in esso, e la non appartenenza dei punti a una stessa retta li rende non nulli e non paralleli. Il loro [prodotto vettoriale](../vectors/) è un vettore normale perché è ortogonale a entrambi:

$$\mathbf{n} = (B-A)\times(C-A)$$

![IMG. 4](../svg/planes-4.svg)

Ogni vettore giacente nel piano è una [combinazione lineare](../linear-combinations/) di $B-A$ e $C-A,$ e un vettore ortogonale a due vettori è ortogonale a tutte le loro combinazioni, quindi $\mathbf{n}$ è un vettore normale al piano. La sua norma è uguale all'area del parallelogramma generato dai due vettori, che è non nulla se e solo se essi non sono paralleli. Il prodotto vettoriale si annulla dunque solo quando i tre punti sono allineati.

- - -

Consideriamo il piano passante per $A=(1,0,2),$ $B=(3,1,2)$ e $C=(0,2,-1).$ I due vettori uscenti da $A$ sono:

$$B-A = (2,1,0) \qquad C-A = (-1,2,-3)$$

Il loro prodotto vettoriale si calcola come un [determinante](../determinant/), sviluppato lungo la prima riga:

$$
\begin{align}
\mathbf{n} &=
\begin{vmatrix}
\mathbf{i} & \mathbf{j} & \mathbf{k} \\[6pt]
2 & 1 & 0 \\[6pt]
-1 & 2 & -3
\end{vmatrix} \\[6pt]
&= \big(1(-3)-0(2)\big)\mathbf{i} - \big(2(-3)-0(-1)\big)\mathbf{j} + \big(2(2)-1(-1)\big)\mathbf{k} \\[6pt]
&= -3\mathbf{i} + 6\mathbf{j} + 5\mathbf{k}
\end{align}
$$

Usando $A$ come punto di riferimento, la forma punto-normale del piano è:

$$-3(x-1) + 6(y-0) + 5(z-2) = 0$$

Sviluppando e raccogliendo le costanti otteniamo $-3x+6y+5z-7=0,$ e cambiando il segno di ogni coefficiente otteniamo lo stesso piano scritto con il primo coefficiente positivo:

$$3x - 6y - 5z + 7 = 0$$

Sostituendo $B$ otteniamo $9-6-10+7=0,$ e sostituendo $C$ otteniamo $0-12+5+7=0,$ quindi entrambi i punti soddisfano l'equazione. Scegliere $B$ o $C$ come punto di riferimento cambia le espressioni intermedie e lascia invariato il piano.

## Equazioni vettoriali e parametriche

Una retta è determinata da un punto e una direzione, e un piano è determinato da un punto e due direzioni indipendenti. Sia $P_0$ un punto di $\pi$ e siano $\mathbf{u},$ $\mathbf{v}$ vettori non nulli e non paralleli giacenti in $\pi.$ Ogni punto $P$ del piano ha la forma:

$$P = P_0 + s\mathbf{u} + t\mathbf{v} \quad \text{con}\ s, t \in \mathbb{R}$$

![IMG. 5](../svg/planes-5.svg)

I due parametri sono [numeri reali](../real-numbers/) e corrispondono alle due dimensioni del piano, mentre le [equazioni di una retta](../vector-and-parametric-equations-of-a-line/) usano un solo parametro. Leggendo l'uguaglianza componente per componente, con $\mathbf{u}=(u_1,u_2,u_3)$ e $\mathbf{v}=(v_1,v_2,v_3),$ otteniamo le equazioni parametriche del piano:

$$
\begin{cases}
x = x_0 + su_1 + tv_1 \\[6pt]
y = y_0 + su_2 + tv_2 \\[6pt]
z = z_0 + su_3 + tv_3
\end{cases}
$$

Il passaggio da questa descrizione all'equazione scalare richiede un vettore normale. Il prodotto vettoriale $\mathbf{u}\times\mathbf{v}$ è un vettore di questo tipo. Nel verso opposto, due vettori direttori si ricavano da due soluzioni non nulle e non parallele dell'equazione omogenea $ax+by+cz=0,$ il cui insieme delle soluzioni è il [sottospazio](../subspaces/) dei vettori ortogonali a $\mathbf{n}.$

Il prodotto misto elimina i parametri. Un punto $P$ appartiene al piano se e solo se $P-P_0,$ $\mathbf{u}$ e $\mathbf{v}$ sono complanari, e tre vettori sono complanari se e solo se il loro [prodotto misto](../vectors/) si annulla:

$$
\begin{vmatrix}
x-x_0 & y-y_0 & z-z_0 \\[6pt]
u_1 & u_2 & u_3 \\[6pt]
v_1 & v_2 & v_3
\end{vmatrix} = 0
$$

Sviluppando il determinante lungo la prima riga otteniamo l'equazione scalare, e i tre complementi algebrici sono le componenti di $\mathbf{u}\times\mathbf{v}.$

- - -

Il piano dell'esempio precedente passa per $A=(1,0,2)$ e contiene le direzioni $\mathbf{u}=(2,1,0)$ e $\mathbf{v}=(-1,2,-3),$ quindi le sue equazioni parametriche sono:

$$
\begin{cases}
x = 1 + 2s - t \\[6pt]
y = s + 2t \\[6pt]
z = 2 - 3t
\end{cases}
$$

La coppia $s=1,$ $t=0$ dà il punto $B=(3,1,2),$ e la coppia $s=0,$ $t=1$ dà $C=(0,2,-1).$ Ogni coppia $(s,t)$ determina un punto del piano, e ogni punto del piano proviene da esattamente una coppia, perché $\mathbf{u}$ e $\mathbf{v}$ sono indipendenti.

## Piani coordinati e piani paralleli a un asse

I tre piani coordinati hanno equazioni ottenute ponendo una coordinata uguale a zero. Il piano $xy$ è formato dai punti con $z=0,$ e il suo vettore normale è $\mathbf{k}=(0,0,1).$ Analogamente, $y=0$ è il piano $xz$ con vettore normale $\mathbf{j},$ e $x=0$ è il piano $yz$ con vettore normale $\mathbf{i}.$ Un'equazione $z=k$ descrive il piano parallelo al piano $xy$ a distanza con segno $k$ da esso, e lo stesso vale per $x=k$ e $y=k.$

![IMG. 6](../svg/planes-6.svg)

Se una variabile manca nell'equazione, il suo coefficiente è nullo e il piano è parallelo all'asse corrispondente. Quando $c=0,$ il vettore normale $(a,b,0)$ è ortogonale a $\mathbf{k},$ quindi la direzione dell'asse $z$ giace nel piano e il piano è parallelo a quell'asse, contenendolo quando anche $d=0.$ Nello spazio, l'equazione $2x+3y-6=0$ descrive il piano parallelo all'asse $z$ che interseca il piano $xy$ lungo la retta con la stessa equazione.

![IMG. 7](../svg/planes-7.svg)

Una sola equazione descrive una retta nel piano e un piano nello spazio, e solo lo spazio ambiente distingue le due interpretazioni.

> Ogni variabile mancante fornisce una direzione di un asse coordinato parallela al piano. Una variabile mancante dà un piano parallelo a un asse, e due variabili mancanti danno un'equazione come $z=k,$ un piano parallelo a due assi e perpendicolare al terzo.

- - -

Quando un piano incontra tutti e tre gli assi in punti diversi dall'origine, la sua equazione ammette la forma segmentaria. Sotto questa condizione i quattro coefficienti sono non nulli, e dividendo $ax+by+cz+d=0$ per $-d$ otteniamo:

$$\frac{x}{p} + \frac{y}{q} + \frac{z}{r} = 1$$

In questa equazione $p=-d/a,$ $q=-d/b$ e $r=-d/c.$ Ponendo $y=z=0$ otteniamo $x=p,$ quindi $p$ è l'ascissa dell'intersezione con l'asse $x,$ e $q,$ $r$ sono le intercette corrispondenti sugli altri due assi. Il piano $2x+3y+6z-12=0$ diventa:

$$\frac{x}{6} + \frac{y}{4} + \frac{z}{2} = 1$$

Il piano incontra quindi gli assi in $(6,0,0),$ $(0,4,0)$ e $(0,0,2).$

## Piani paralleli e perpendicolari

Due piani sono paralleli quando non hanno punti in comune oppure coincidono, e questo avviene se e solo se i loro vettori normali sono paralleli. Per i due piani $\pi: ax+by+cz+d=0$ e $\sigma: a'x+b'y+c'z+d'=0,$ la condizione è:

$$(a',b',c') = \lambda(a,b,c) \quad \text{con}\ \lambda \neq 0$$

I termini costanti determinano se i due piani coincidono o sono distinti. Se la quaterna $(a',b',c',d')$ è proporzionale a $(a,b,c,d),$ le due equazioni differiscono per un fattore non nullo e descrivono un solo piano. Se la proporzionalità vale per i primi tre coefficienti ma non per il quarto, i piani sono paralleli e distinti.

![IMG. 8](../svg/planes-8.svg)

Due piani sono perpendicolari se e solo se il prodotto scalare delle terne dei loro coefficienti si annulla:

$$aa' + bb' + cc' = 0$$

L'uguaglianza $\mathbf{n}\cdot\mathbf{n}'=0$ significa che $\mathbf{n}$ è parallelo al piano $\sigma.$ Un piano è dunque perpendicolare a $\pi$ se e solo se è parallelo alla direzione normale a $\pi.$ Le possibili direzioni normali ortogonali a $\mathbf{n}$ formano un piano, quindi per un punto dato passano infiniti piani perpendicolari a un piano dato.

![IMG. 9](../svg/planes-9.svg)

Per i piani paralleli, il vettore normale è fissato a meno di un fattore non nullo. Pertanto per un punto dato passa esattamente un piano parallelo a $\pi.$

- - -

I piani $2x-3y+z-4=0$ e $-4x+6y-2z-1=0$ hanno vettori normali $(2,-3,1)$ e $(-4,6,-2)=-2(2,-3,1),$ quindi sono paralleli. Moltiplicando la prima equazione per $-2$ otteniamo $-4x+6y-2z+8=0,$ il cui termine costante è diverso da $-1,$ quindi i due piani sono distinti.

Il piano $x+y+z=0$ ha vettore normale $(1,1,1),$ e il prodotto scalare $(2,-3,1)\cdot(1,1,1)=2-3+1$ si annulla, quindi questo piano è perpendicolare a $2x-3y+z-4=0.$

Per trovare il piano passante per $Q=(0,1,2)$ e parallelo a $2x-3y+z-4=0,$ manteniamo il vettore normale e scriviamo l'equazione come $2x-3y+z+d'=0$ con $d'$ incognito. Imponendo che $Q$ la soddisfi otteniamo $0-3+2+d'=0,$ quindi $d'=1$ e il piano è $2x-3y+z+1=0.$

## L'angolo tra due piani

Due piani distinti e non paralleli si incontrano lungo una retta. Intersecando la configurazione con un piano perpendicolare a quella retta si ottengono due rette, una da ciascun piano, e l'[angolo](../angles-and-angular-measure/) che esse formano è l'angolo tra i due piani. I quattro angoli attorno alla retta comune formano due coppie di angoli uguali, e un angolo di una coppia è supplementare a un angolo dell'altra, quindi scegliamo il valore non ottuso, compreso tra $0$ e $\pi/2.$

L'angolo è determinato dai vettori normali. Nel piano secante, $\mathbf{n}$ e $\mathbf{n}'$ sono perpendicolari alle rette ottenute dai rispettivi piani. Due rette e le loro perpendicolari formano angoli uguali o supplementari, quindi l'angolo tra i vettori normali è l'angolo tra i piani oppure il suo supplementare, a seconda di quale delle due normali opposte si sceglie per ciascun piano. Prendendo il [valore assoluto](../absolute-value/) del prodotto scalare otteniamo l'angolo non ottuso:

$$\cos\theta = \frac{|\mathbf{n}\cdot\mathbf{n}'|}{\|\mathbf{n}\|\|\mathbf{n}'\|}$$

Il secondo membro è il valore assoluto della [similarità del coseno](../cosine-similarity/) dei due vettori normali.

Per vettori normali paralleli, $\cos\theta=1$ e $\theta=0,$ quindi i piani sono paralleli. Per vettori normali ortogonali, $\cos\theta=0$ e $\theta=\pi/2,$ quindi i piani sono perpendicolari.

- - -

Consideriamo i piani $2x-y+2z-5=0$ e $x+2y-2z-1=0.$ I loro vettori normali sono $\mathbf{n}=(2,-1,2)$ e $\mathbf{n}'=(1,2,-2),$ con prodotto scalare:

$$\mathbf{n}\cdot\mathbf{n}' = 2(1) + (-1)(2) + 2(-2) = -4$$

Entrambi i vettori hanno norma $3,$ perché $4+1+4=9$ e $1+4+4=9,$ quindi il [coseno](../sine-and-cosine/) dell'angolo è:

$$\cos\theta = \frac{|-4|}{3 \cdot 3} = \frac{4}{9}$$

L'[arcocoseno](../arccosine-function/) dà l'angolo $\theta=\arccos\frac{4}{9} \approx 1.11$ radianti, cioè $63.61°.$

## Distanza di un punto da un piano

La distanza di un punto $Q$ da un piano $\pi$ è la lunghezza del segmento che congiunge $Q$ al piede della perpendicolare condotta da $Q$ a $\pi,$ ed è la minima tra le distanze di $Q$ dai punti del piano. Prendiamo un punto qualsiasi $P_0$ di $\pi$ e scomponiamo $Q-P_0$ in una componente parallela a $\mathbf{n}$ e una componente ortogonale a esso. La componente ortogonale giace nel piano e non contribuisce alla distanza, quindi la distanza è la norma della [proiezione](../inner-product-spaces/) di $Q-P_0$ su $\mathbf{n}:$

$$D = \frac{|\mathbf{n}\cdot(Q-P_0)|}{\|\mathbf{n}\|}$$

![IMG. 10](../svg/planes-10.svg)

In coordinate, con $Q=(x_Q,y_Q,z_Q),$ il numeratore si sviluppa come:

$$\mathbf{n}\cdot(Q-P_0) = ax_Q + by_Q + cz_Q - (ax_0+by_0+cz_0)$$

Il punto $P_0$ appartiene al piano, quindi $-(ax_0+by_0+cz_0)=d.$ Il denominatore è la norma di $(a,b,c),$ e questo fornisce la distanza in funzione dei soli coefficienti:

$$D = \frac{|ax_Q + by_Q + cz_Q + d|}{\sqrt{a^2+b^2+c^2}}$$

Il numeratore è il primo membro dell'equazione valutato in $Q,$ e si annulla se e solo se $Q$ appartiene al piano. Moltiplicare l'equazione per un fattore non nullo moltiplica il numeratore e il denominatore per la stessa quantità, quindi $D$ dipende dal piano e non dall'equazione scelta per scriverlo. La formula è anche indipendente dal punto di riferimento $P_0.$

Ponendo $Q=O$ otteniamo la distanza dell'origine dal piano:

$$D = \frac{|d|}{\sqrt{a^2+b^2+c^2}}$$

Due piani paralleli distinti possono essere scritti con lo stesso vettore normale, come $ax+by+cz+d=0$ e $ax+by+cz+d'=0.$ Sostituendo un punto del secondo nella formula per il primo otteniamo la distanza tra essi, perché in quel punto $ax_Q+by_Q+cz_Q=-d':$

$$D = \frac{|d-d'|}{\sqrt{a^2+b^2+c^2}}$$

- - -

Consideriamo il punto $Q=(4,1,-3)$ e il piano $3x-6y-5z+7=0$ ottenuto in precedenza. Sostituendo le coordinate di $Q$ nel numeratore otteniamo:

$$|3(4) - 6(1) - 5(-3) + 7| = |12-6+15+7| = 28$$

La norma del vettore normale $(3,-6,-5)$ è $\sqrt{9+36+25}=\sqrt{70},$ quindi la distanza è:

$$D = \frac{28}{\sqrt{70}} = \frac{2\sqrt{70}}{5} \approx 3.35$$

## La retta di intersezione di due piani

Due piani $\pi$ e $\sigma$ i cui vettori normali non sono paralleli si intersecano lungo una retta $r.$ Il prodotto vettoriale $\mathbf{n}\times\mathbf{n}'$ è ortogonale a entrambi i vettori normali, quindi è parallelo a entrambi i piani e alla loro retta comune. Un vettore direttore di $r$ è dunque:

$$\mathbf{v} = \mathbf{n}\times\mathbf{n}'$$

La sola direzione non individua la posizione della retta, e un punto di $r$ è una qualsiasi soluzione comune delle due equazioni. Le due equazioni coinvolgono tre incognite, quindi possiamo assegnare a una coordinata un valore conveniente, ottenendo un [sistema di due equazioni in due incognite](../systems-of-linear-equations-in-two-variables/). La scelta deve essere compatibile con la retta, perché porre $z=0$ non funziona quando $r$ è parallela al piano $xy$ senza giacere in esso, e in quel caso si fissa un'altra coordinata.

- - -

Consideriamo i piani $x+y+z-1=0$ e $2x-y+3z-4=0.$ I vettori normali $\mathbf{n}=(1,1,1)$ e $\mathbf{n}'=(2,-1,3)$ non sono proporzionali, quindi i due piani si incontrano lungo una retta la cui direzione è:

$$
\begin{align}
\mathbf{v} &=
\begin{vmatrix}
\mathbf{i} & \mathbf{j} & \mathbf{k} \\[6pt]
1 & 1 & 1 \\[6pt]
2 & -1 & 3
\end{vmatrix} \\[6pt]
&= \big(1(3)-1(-1)\big)\mathbf{i} - \big(1(3)-1(2)\big)\mathbf{j} + \big(1(-1)-1(2)\big)\mathbf{k} \\[6pt]
&= 4\mathbf{i} - \mathbf{j} - 3\mathbf{k}
\end{align}
$$

Ponendo $y=0$ nelle due equazioni rimane un sistema in $x$ e $z:$

$$
\begin{cases}
x + z = 1 \\[6pt]
2x + 3z = 4
\end{cases}
$$

La prima equazione dà $x=1-z,$ e sostituendo nella seconda otteniamo $2-2z+3z=4,$ quindi $z=2$ e $x=-1.$ Il punto $P_0=(-1,0,2)$ appartiene a entrambi i piani, e la retta di intersezione ha equazioni parametriche:

$$
\begin{cases}
x = -1 + 4t \\[6pt]
y = -t \\[6pt]
z = 2 - 3t
\end{cases}
$$

Il [sistema formato dalle equazioni di due piani](../systems-of-linear-equations-in-three-variables/) determina la loro posizione reciproca. Il [teorema di Rouché-Capelli](../rouche-capelli-theorem/) distingue i tre casi. Terne di coefficienti non proporzionali danno una [matrice dei coefficienti](../matrices/) di [rango](../rank-of-a-matrix/) $2,$ quindi le soluzioni dipendono da un parametro e sono i punti di una retta. Terne proporzionali con termini costanti non proporzionali danno un sistema impossibile e due piani paralleli distinti. Quaterne proporzionali danno due equazioni che differiscono per un fattore, quindi un solo piano.
