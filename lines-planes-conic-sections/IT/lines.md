---
title: Lines
source: https://algebrica.org/lines/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - cartesian-plane
  - collinear-points
  - line-equation
  - pencil-of-lines
  - slope
---
## Definizione

Una retta è un insieme di punti che si estende all'infinito, senza spessore né estremi. In generale, se consideriamo il piano cartesiano, una retta è l'insieme delle soluzioni di un'equazione di primo grado nelle variabili $x$ e $y,$ la cui forma implicita, detta anche forma generale, è data da:

$$ax + by + c = 0 \tag{1}$$

La $(1)$ si dice implicita perché l'equazione non è risolta rispetto a nessuna delle due variabili. I suoi coefficienti sono numeri reali, con almeno uno tra $a$ e $b$ diverso da zero. Nella forma implicita i coefficienti non sono unici poiché, moltiplicando la $(1)$ per una costante non nulla $\lambda$ otteniamo:

$$\lambda ax + \lambda by + \lambda c = 0 \tag{2}$$

La $(2)$ ha le stesse soluzioni della $(1)$ e descrive quindi la stessa retta. La retta passa per l'origine se e solo se $c=0,$ perché per $x=y=0$ il primo membro della $(1)$ si riduce a $c.$ Se $b\ne 0,$ possiamo isolare $y$ nella $(1)$ e ottenere la forma esplicita della retta:

$$y = -\frac{a}{b}x-\frac{c}{b} \tag{3}$$

Poniamo ora:

$$ \tag{4}
\begin{align}
m = -\frac{a}{b} \quad \quad
q &= -\frac{c}{b}
\end{align}
$$

Con le sostituzioni della $(4)$ possiamo scrivere la $(3)$ nella forma esplicita, dove $m$ è il coefficiente angolare e $q$ è l'ordinata all'origine:

$$y=mx+q \tag{5}$$

In altri termini $m$ misura la variazione di $y$ per ogni incremento unitario di $x$ e $q$ è l'ordinata del punto $(0,q)$ in cui la retta incontra l'asse delle $y.$ Se una retta non verticale passa per l'origine, $q=0$ e la sua equazione si riduce a $y=mx.$

![IMG. 1](../svg/lines-6.svg)


Quando $b=0,$ necessariamente $a\ne 0$ e l'equazione si riduce alla retta verticale:

$$x=-\frac{c}{a}$$

Quando invece $a=0,$ otteniamo la retta orizzontale:

$$y=-\frac{c}{b}$$

In ciascuno dei casi esaminati, un punto appartiene alla retta se e solo se le sue coordinate ne soddisfano l'equazione. Verifichiamo, ad esempio, se il punto $P(2,5)$ appartiene alla retta $y=2x+1$ e per farlo sostituiamo $x=2$ e $y=5$ nell'equazione, ottenendo:

$$ \tag{6}
\begin{align}
5 &= 2\cdot 2+1 \\[6pt]
5 &= 5
\end{align}
$$

Poiché l'uguaglianza $(6)$ è verificata, $P$ appartiene alla retta.

## Distanza tra due punti

La distanza tra due punti $P(x_P,y_P)$ e $Q(x_Q,y_Q)$ del piano cartesiano è la lunghezza del segmento $PQ$ che li congiunge. Per calcolarla consideriamo una situazione come quella in figura:

![IMG. 2](../svg/lines-5.svg)


Indichiamo con $R(x_Q,y_P)$ il punto in cui la parallela all'asse $x$ passante per $P$ incontra la parallela all'asse $y$ passante per $Q.$ Il triangolo $PRQ$ è rettangolo in $R$ e ha per ipotenusa il segmento $PQ.$ Nella figura $x_P\lt x_Q$ e $y_P\lt y_Q,$ quindi le lunghezze dei cateti sono:

$$ \tag{7}
\begin{align}
|PR| &= x_Q-x_P \\[6pt] 
|RQ| &= y_Q-y_P
\end{align}
$$

In generale, per ottenere le lunghezze dei cateti prendiamo i valori assoluti delle differenze e per il teorema di Pitagora otteniamo:

$$
\begin{align}
|PQ|^2 &= |PR|^2+|RQ|^2 \\[6pt]
       &= (x_Q-x_P)^2+(y_Q-y_P)^2
\end{align}
$$

Poiché la distanza è sempre non negativa, prendiamo la radice quadrata di entrambi i membri e otteniamo:

$$d(P,Q)=\sqrt{(x_Q-x_P)^2+(y_Q-y_P)^2}$$

Se $y_P=y_Q,$ la distanza si riduce a $|x_Q-x_P|,$ mentre se si ha $x_P=x_Q$ è $|y_Q-y_P|.$

## Coefficiente angolare

Nella $(4)$ abbiamo espresso il coefficiente angolare $m$ in funzione dei coefficienti $a$ e $b$ dell'equazione della retta. Vediamo ora come ricavare lo stesso valore dalle coordinate di due suoi punti distinti:

$$P(x_P,y_P) \quad \quad Q(x_Q,y_Q)$$

Se la retta non è verticale, possiamo scrivere la $(5)$ per ciascun punto e sottraendo membro a membro la prima equazione dalla seconda otteniamo:

$$ \tag{8}
\begin{align}
y_P &= mx_P+q \\[6pt]
y_Q &= mx_Q+q \\[6pt]
y_Q-y_P &= m(x_Q-x_P)
\end{align}
$$

Poiché $x_Q\ne x_P,$ dividendo entrambi i membri della $(8)$ per $x_Q-x_P$ si ha:

$$m=\frac{y_Q-y_P}{x_Q-x_P} \tag{9}$$

Nella figura 2 le differenze che compaiono nella $(9)$ sono proprio le lunghezze dei cateti che abbiamo scritto prima nella $(7).$ Facciamo adesso una considerazione sul segno di $m,$ e indichiamo con $\theta$ l'angolo misurato in senso antiorario dal verso positivo dell'asse $x$ alla retta, con $0\le\theta\lt\pi.$ Supponiamo che $x_P\lt x_Q.$ Sempre nella figura 2 le ordinate crescono al crescere delle ascisse e l'angolo in $P$ coincide con $\theta,$ quindi si ha:

$$
\begin{align}
m &= \frac{|RQ|}{|PR|}=\tan\theta
\end{align}
$$

Se invece le ordinate decrescono, la differenza $y_Q-y_P$ è negativa e l'angolo in $P$ misura $\pi-\theta.$ In questo caso il rapporto tra le lunghezze dei cateti è $-m$ e coincide con $\tan(\pi-\theta)=-\tan\theta.$ Quindi, in entrambi i casi si ha che:

$$m=\tan\theta \tag{10}$$

La $(10)$ vale anche per una retta orizzontale, per la quale $\theta=0$ e $m=0.$ Per una retta verticale $\theta=\pi/2$ e il coefficiente angolare non è definito, perché nella $(9)$ il denominatore si annulla.

Ad esempio, la bisettrice del primo e del terzo quadrante ha inclinazione $\pi/4,$ quindi per la $(10)$ ha coefficiente angolare $1$ e poiché passa per l'origine, la sua equazione è $y=x.$ Analogamente, la bisettrice del secondo e del quarto quadrante ha inclinazione $3\pi/4,$ coefficiente angolare $-1$ ed equazione $y=-x.$

Per fare un esempio, proviamo a calcolare l'inclinazione della seguente retta:

$$5x+2y=10$$ 

Dalla $(4)$ ricaviamo $m=-5/2,$ quindi per la $(10)$ dobbiamo determinare l'angolo $\theta$ la cui tangente è $-5/2,$ ricorrendo all'arcotangente. Ricordiamo che il valore principale di $\arctan(-5/2)$ è compreso tra $-\pi/2$ e $0$ e poiché la tangente ha periodo $\pi,$ dobbiamo aggiungere $\pi$ a questo valore per ottenere un angolo con la stessa tangente, compreso tra $\pi/2$ e $\pi.$ L'inclinazione della retta è dunque:

$$
\begin{align}
\theta &= \pi+\arctan\left(-\frac{5}{2}\right) \\[6pt]
       &\approx 1.951 \ \mathrm{rad} \approx 111.8^\circ
\end{align}
$$

## Retta passante per uno o due punti

Nella $(9)$ abbiamo ricavato il coefficiente angolare dalle coordinate di due punti della retta ma supponiamo ora di conoscere il coefficiente angolare $m$ e un solo punto $P(x_P,y_P)$ e vogliamo determinare l'equazione della retta che passa per quel punto. Sostituendo nella $(8)$ le coordinate di $Q$ con quelle di un punto generico $X(x,y)$ della retta otteniamo:

$$y-y_P=m(x-x_P) \tag{11}$$

La $(11)$ è l'equazione della retta nella forma punto-coefficiente angolare. Se scegliamo come punto noto l'intersezione $(0,q)$ con l'asse $y$ ritroviamo la $(5).$ Determiniamo, ad esempio, la retta passante per il punto $P(2,3)$ con coefficiente angolare $-2.$ Sostituendo questi dati nella $(11)$ e isolando $y$ otteniamo:

$$ \tag{12}
\begin{align}
y-3 &= -2(x-2) \\[6pt]
y &= -2x+7
\end{align}
$$

Dalla $(12)$ ricaviamo che la retta interseca l'asse $y$ nel punto $(0,7).$ Supponiamo ora di conoscere, oltre al punto $P(x_P,y_P),$ un secondo punto $Q(x_Q,y_Q)$ della retta, distinto da $P.$ Se $x_Q\ne x_P,$ possiamo ricavare il coefficiente angolare dalla $(9)$ e sostituirlo nella $(11)$ ottenendo così l'equazione della retta passante per i due punti:

$$ \tag{13}
\begin{align}
y &= y_P+\frac{y_Q-y_P}{x_Q-x_P}(x-x_P)
\end{align}
$$

Se anche le ordinate sono diverse, sottraendo $y_P$ da entrambi i membri della $(13)$ e dividendo per $y_Q-y_P$ otteniamo la forma simmetrica dell'equazione della retta:

$$\frac{y-y_P}{y_Q-y_P}=\frac{x-x_P}{x_Q-x_P} \tag{14}$$

Eliminando i denominatori dalla $(14)$ otteniamo un'equazione che vale anche per le rette parallele agli assi:

$$(y-y_P)(x_Q-x_P)=(y_Q-y_P)(x-x_P) \tag{15}$$

Quando $x_Q=x_P,$ il primo membro della $(15)$ si annulla e, poiché i due punti sono distinti, si ha $y_Q-y_P\ne 0.$ Si ha quindi $x=x_P,$ che è l'equazione della retta verticale. Analogamente, se $y_Q=y_P,$ otteniamo la retta orizzontale $y=y_P.$ Determiniamo, ad esempio, la retta passante per $P(1,2)$ e $Q(3,6)$ andando a sostituire le coordinate dei due punti nella $(13):$

$$ \tag{16}
\begin{align}
y &= 2+\frac{6-2}{3-1}(x-1) \\[6pt]
  &= 2+2(x-1) \\[6pt]
  &= 2x
\end{align}
$$

Dalla $(16)$ vediamo che la retta passa per l'origine e ha coefficiente angolare $2.$ La $(15)$ si può anche usare per stabilire se tre punti distinti $A,$ $B$ e $C$ sono allineati. In questo caso basta verificare che le coordinate di $C$ soddisfino l'equazione della retta passante per $A$ e $B$ e cioè:

$$(y_C-y_A)(x_B-x_A)=(y_B-y_A)(x_C-x_A) \tag{17}$$

Quando $x_B\ne x_A$ e $x_C\ne x_A,$ dividendo entrambi i membri della $(17)$ per $(x_B-x_A)(x_C-x_A)$ otteniamo l'uguaglianza dei coefficienti angolari $m_{AB}=m_{AC}.$ La $(17)$ si può anche esprimere mediante il determinante della seguente matrice:

$$
\det\begin{pmatrix}
x_A & y_A & 1 \\[6pt]
x_B & y_B & 1 \\[6pt]
x_C & y_C & 1
\end{pmatrix}=0 \tag{18}
$$

Per verificare l'equivalenza tra la $(17)$ e la $(18)$ sottraiamo la prima riga dalla seconda e dalla terza. Il valore del determinante rimane invariato. Sviluppando lungo la terza colonna otteniamo:

$$
\begin{align}
\begin{vmatrix}
x_A & y_A & 1 \\[6pt]
x_B-x_A & y_B-y_A & 0 \\[6pt]
x_C-x_A & y_C-y_A & 0
\end{vmatrix}
&= \begin{vmatrix}
x_B-x_A & y_B-y_A \\[6pt]
x_C-x_A & y_C-y_A
\end{vmatrix} \\[6pt]
&= (x_B-x_A)(y_C-y_A) \\[6pt]
&\quad -(y_B-y_A)(x_C-x_A)
\end{align}
$$

Il determinante si annulla quindi se e solo se i due prodotti della $(17)$ sono uguali.

Consideriamo, ad esempio, i seguenti punti e verifichiamo che giacciono sulla stessa retta:

$$
\begin{align}
A&(-2,-3) \\[6pt]
B&(1,3) \\[6pt]
C&(3,7)
\end{align}
$$

Applicando la $(13)$ ai primi due punti otteniamo:

$$ \tag{19}
\begin{align}
y &= -3+\frac{3-(-3)}{1-(-2)}(x+2) \\[6pt]
  &= -3+2(x+2) \\[12pt]
  &= 2x+1
\end{align}
$$

Per $x=3$ la $(19)$ dà $y=7,$ quindi anche $C$ appartiene alla retta. Lo stesso risultato si ottiene sviluppando il determinante della $(18)$ lungo la prima riga e verificando che sia pari a zero:

$$
\begin{align}
\det\begin{pmatrix}
-2 & -3 & 1 \\[6pt]
1 & 3 & 1 \\[6pt]
3 & 7 & 1
\end{pmatrix}
&= -2(3-7)+3(1-3)+(7-9) = 0
\end{align}
$$

## Forma segmentaria

Supponiamo che i due punti che determinano la retta siano le sue intersezioni con gli assi cartesiani, $P(p,0)$ e $Q(0,q),$ con $p\ne 0$ e $q\ne 0.$ Le coordinate $p$ e $q$ sono le intercette della retta, dette rispettivamente ascissa e ordinata all'origine. 

![IMG. 3](../svg/lines-7.svg)

Per ricavare $p$ poniamo $y=0$ nell'equazione della retta, mentre per ricavare $q$ poniamo $x=0.$ Sostituendo le coordinate di $P$ e $Q$ nella $(13)$ otteniamo:

$$ \tag{20}
\begin{align}
y &= \frac{q-0}{0-p}(x-p) \\[6pt]
  &= -\frac{q}{p}x+q
\end{align}
$$

Dividendo entrambi i membri della $(20)$ per $q$ e portando il termine in $x$ al primo membro otteniamo l'equazione della retta in forma segmentaria:

$$\frac{x}{p}+\frac{y}{q}=1 \tag{21}$$

La $(21)$ richiede che entrambe le intercette esistano e siano diverse da zero. Sono quindi escluse le rette passanti per l'origine e quelle parallele a un asse. Determiniamo, ad esempio, l'equazione della retta che incontra gli assi in $P(3,0)$ e $Q(0,5).$ Nella $(21)$ poniamo $p=3$ e $q=5$ e otteniamo:

$$
\begin{align}
\frac{x}{3}+\frac{y}{5} &= 1 \\[6pt]
5x+3y-15 &= 0
\end{align}
$$

## Fasci di rette

Nella $(11)$ abbiamo determinato una retta assegnando un punto $P(x_P,y_P)$ e il coefficiente angolare $m.$ Vediamo ora quali famiglie di rette otteniamo se fissiamo soltanto un punto oppure soltanto la direzione.

Un fascio di rette si dice proprio se comprende tutte e sole le rette passanti per uno stesso punto $P,$ detto centro del fascio. Al variare di $m$ in $\mathbb{R},$ la $(11)$ descrive tutte le rette del fascio tranne la verticale $x=x_P.$ Per includere anche questa retta, scriviamo l'equazione del fascio in forma implicita:

$$a(x-x_P)+b(y-y_P)=0 \tag{22}$$

Nella $(22)$ il punto $P$ è fisso, mentre $a$ e $b$ variano tra i numeri reali senza annullarsi contemporaneamente. Se $b\ne 0,$ ritroviamo la $(11)$ con $m=-a/b.$ Se invece $b=0,$ rimane $a(x-x_P)=0$ e, poiché $a\ne 0,$ otteniamo $x=x_P.$

Un fascio di rette si dice improprio se comprende tutte e sole le rette aventi una stessa direzione. Se le rette del fascio non sono verticali, possiamo descriverle fissando $m$ nella $(5)$ e lasciando variare l'ordinata all'origine $q.$ In forma implicita fissiamo i coefficienti reali $a$ e $b,$ non entrambi nulli, e lasciamo variare il termine costante:

$$ax+by+k=0 \qquad k\in\mathbb{R} \tag{23}$$

Se $b\ne 0,$ le rette della $(23)$ hanno tutte lo stesso coefficiente angolare $m=-a/b$ e ordinata all'origine $q=-k/b.$ Se $b=0,$ otteniamo tutte le rette verticali $x=-k/a.$ Per ogni punto $P(x_P,y_P)$ passa una sola retta del fascio improprio, perché sostituendo le sue coordinate nella $(23)$ otteniamo un unico valore di $k,$ cioè $k=-ax_P-by_P.$
