---
title: Algebraic Classification of Conics
source: https://algebrica.org/algebraic-classification-of-conics/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - conic-sections
  - degenerate-conics
  - determinants
  - invariants
---
## Invarianti di una conica

Abbiamo visto nell'introduzione alle coniche che, se una conica è non degenere e ha punti reali, possiamo classificarla in modo elementare in base al segno del discriminante della parte quadratica della sua equazione. Tuttavia, il solo discriminante non ci permette di distinguere, ad esempio, una circonferenza da un punto o dall'insieme vuoto. Vediamo ora come l'algebra lineare ci permetta di classificare algebricamente anche le coniche degeneri e quelle prive di punti reali. A questo scopo, dalle matrici associate all'equazione della conica ricaviamo alcune quantità, dette invarianti, che conservano il loro valore quando cambiamo l'origine o l'orientamento degli assi cartesiani e che ci permettono di riconoscere il tipo di conica senza dover prima determinare la posizione dei suoi assi. Consideriamo un'equazione di secondo grado a coefficienti reali e scriviamola in forma matriciale:

$$
\begin{align}
f(\mathbf{v}) &= \mathbf{v}^{\mathrm{T}}A_0\mathbf{v}+2\mathbf{b}^{\mathrm{T}}\mathbf{v}+a_{33}=0 \tag{1}
\end{align}
$$

Nella $(1),$ $\mathbf{v}=(x,y)^{\mathrm{T}}$ è il vettore colonna delle coordinate di un punto. La matrice simmetrica $A_0$ è associata alla parte quadratica ed è non nulla perché l'equazione è di secondo grado. Gli elementi fuori dalla diagonale di $A_0$ sono pari alla metà del coefficiente di $xy,$ mentre le componenti di $\mathbf{b}$ sono pari alla metà dei rispettivi coefficienti di primo grado. Indichiamo con $A$ la matrice completa della conica e scriviamo:

$$
\begin{align}
A &= \begin{pmatrix}A_0&\mathbf{b}\\[6pt]\mathbf{b}^{\mathrm{T}}&a_{33}\end{pmatrix} \qquad A_0 = \begin{pmatrix}a_{11}&a_{12}\\[6pt]a_{12}&a_{22}\end{pmatrix} \qquad \mathbf{b} = \begin{pmatrix}a_{13}\\[6pt]a_{23}\end{pmatrix} \tag{2}
\end{align}
$$

Per prima cosa dimostriamo che $\det A,$ $\det A_0$ e $\mathrm{tr}(A_0)$ sono invarianti rispetto ai cambiamenti rigidi di coordinate, considerando due sistemi di riferimento cartesiani ortonormali e indicando con $\mathbf{v}$ e $\mathbf{v}'$ le coordinate di uno stesso punto nel riferimento originario e in quello nuovo. La seguente relazione ci permette di ricavare le coordinate originarie del punto a partire da quelle nuove:

$$\mathbf{v}=R\mathbf{v}'+\mathbf{t}$$

Le colonne della matrice ortogonale $R$ sono i versori dei nuovi assi espressi nel riferimento originario, mentre il vettore $\mathbf{t}$ indica le coordinate della nuova origine nello stesso riferimento. Con questo cambiamento di coordinate, le matrici della $(2)$ si trasformano secondo le seguenti relazioni:

$$
\begin{align}
A' &= M^{\mathrm{T}}AM \qquad A_0' = R^{\mathrm{T}}A_0R \qquad M = \begin{pmatrix}R&\mathbf{t}\\[6pt]\mathbf{0}^{\mathrm{T}}&1\end{pmatrix} \tag{3}
\end{align}
$$

Poiché $R$ è una matrice ortogonale, si ha $R^{\mathrm{T}}=R^{-1},$ e dalla seconda uguaglianza della $(3)$ segue che $A_0'$ e $A_0$ sono matrici simili e hanno la stessa traccia e lo stesso determinante. Poiché $M$ è triangolare a blocchi, inoltre, abbiamo che $\det M=\det R=\pm1.$ Applicando alla prima uguaglianza della $(3)$ la proprietà moltiplicativa del determinante otteniamo le seguenti uguaglianze che dimostrano proprio l'invarianza:

$$
\begin{align}
\det A' &= (\det M)^2\det A=\det A \\[6pt]
\det A_0' &= \det A_0 \\[6pt]
\mathrm{tr}(A_0') &= \mathrm{tr}(A_0) \tag{4}
\end{align}
$$

## Centro e classificazione delle coniche

Vediamo adesso come si possono distinguere le coniche che ammettono un centro da quelle che ne sono prive, cercando un punto $C=(x_0,y_0)$ rispetto al quale il polinomio della $(1)$ assuma lo stesso valore in ogni coppia di punti simmetrici. Mostriamo innanzitutto che questa condizione equivale a un sistema di due equazioni lineari in $x_0$ e $y_0.$ Indichiamo con $\mathbf{c}=(x_0,y_0)^{\mathrm{T}}$ il vettore delle coordinate di $C.$ Se a partire da $C$ compiamo i due spostamenti opposti $\mathbf{w}$ e $-\mathbf{w},$ raggiungiamo due punti simmetrici rispetto a $C,$ le cui coordinate sono date da $\mathbf{c}+\mathbf{w}$ e $\mathbf{c}-\mathbf{w}.$ Affinché $C$ sia un centro algebrico della conica, richiediamo che per ogni vettore $\mathbf{w}$ valga la seguente uguaglianza:

$$f(\mathbf{c}+\mathbf{w})=f(\mathbf{c}-\mathbf{w}) \tag{5}$$

Per ricavare dalla $(5)$ le equazioni nelle coordinate del centro, esprimiamo entrambi i membri in funzione di $\mathbf{w},$ cominciando dal primo membro. Sostituendo $\mathbf{c}+\mathbf{w}$ a $\mathbf{v}$ nella $(1)$ e sviluppando i prodotti otteniamo:

$$
\begin{align}
f(\mathbf{c}+\mathbf{w}) &= \mathbf{w}^{\mathrm{T}}A_0\mathbf{w} \\[6pt]
&\quad +2(A_0\mathbf{c}+\mathbf{b})^{\mathrm{T}}\mathbf{w}+f(\mathbf{c}) \tag{6}
\end{align}
$$

Sostituendo $-\mathbf{w}$ a $\mathbf{w}$ nella $(6),$ cambia segno soltanto il termine di primo grado. Affinché la $(5)$ valga per ogni $\mathbf{w},$ è necessario e sufficiente che il coefficiente di questo termine sia nullo. Otteniamo così il sistema $A_0\mathbf{c}=-\mathbf{b},$ che con la notazione della $(2)$ si scrive:

$$
\begin{align}
a_{11}x_0+a_{12}y_0 &= -a_{13} \\[6pt]
a_{12}x_0+a_{22}y_0 &= -a_{23} \tag{7}
\end{align}
$$

Quando $\det A_0\neq0,$ il centro è unico, mentre se $\det A_0=0,$ la matrice $A_0$ ha rango uno e il sistema è impossibile oppure ammette un'intera retta di soluzioni. Nel caso del centro unico, trasliamo l'origine in $C$ e per la $(6)$ la nuova matrice è diagonale a blocchi, con blocchi $A_0$ e $f(\mathbf{c}).$ Applichiamo ora la prima uguaglianza della $(4)$ per ricavare il termine costante dell'equazione centrata ottenendo:

$$
\begin{align}
\det A &= f(\mathbf{c})\det A_0 \\[6pt]
f(\mathbf{c}) &= \frac{\det A}{\det A_0} \tag{8}
\end{align}
$$

- - -

Vediamo ora come ricavare il tipo di conica dalla $(8).$ Poiché $A_0$ è una matrice reale simmetrica, possiamo scegliere due autovettori ortogonali associati agli autovalori $\lambda_1$ e $\lambda_2.$ Assumendo come assi le rette passanti per il centro e parallele a questi autovettori, eliminiamo il termine misto. Abbiamo visto poco sopra che nelle nuove coordinate $(X,Y)$ il termine costante è dato dalla $(8)$ e quindi possiamo scrivere:

$$
\begin{align}
\lambda_1 X^2+\lambda_2 Y^2 &= -\frac{\det A}{\det A_0} \tag{9}
\end{align}
$$

Se $\det A_0=\lambda_1\lambda_2\lt0,$ i due autovalori hanno segno opposto. La $(9)$ rappresenta quindi un'iperbole se $\det A\neq0,$ mentre se $\det A=0$ rappresenta due rette reali che si intersecano nel centro. Invece, nel caso in cui $\det A_0\gt0,$ i due autovalori hanno lo stesso segno della loro somma $\mathrm{tr}(A_0).$ Quando $\det A\neq0,$ la $(9)$ ha soluzioni reali se e solo se il secondo membro ha lo stesso segno degli autovalori. Poiché il denominatore nella $(9)$ è positivo, questa condizione equivale alla seguente disuguaglianza:

$$
\begin{align}
\det A\cdot\mathrm{tr}(A_0) &\lt 0 \tag{10}
\end{align}
$$

Se la $(10)$ è soddisfatta, otteniamo un'ellisse reale. Se invece $\det A\cdot\mathrm{tr}(A_0)\gt0,$ otteniamo un'ellisse immaginaria, ossia una conica priva di punti reali. Se $\det A=0,$ l'unica soluzione reale della $(9)$ è il centro, nel quale si intersecano due rette immaginarie coniugate e quindi la conica è degenere. Nel caso dell'ellisse reale, l'uguaglianza dei due autovalori caratterizza la circonferenza e si verifica quando $a_{11}=a_{22}$ e $a_{12}=0.$

Resta adesso da esaminare il caso $\det A_0=0.$ Per farlo consideriamo l'asse $Y$ parallelo a un autovettore relativo all'autovalore nullo. L'altro autovalore è $\lambda=\mathrm{tr}(A_0)\neq0.$ Indichiamo con $2d$ e $2e$ i coefficienti lineari nelle nuove coordinate e calcoliamo il determinante della matrice completa dato da:

$$
\begin{align}
\lambda X^2+2dX+2eY+g &= 0 \\[6pt]
\det A &= \begin{vmatrix}\lambda&0&d\\[6pt]0&0&e\\[6pt]d&e&g\end{vmatrix}=-\lambda e^2 \tag{11}
\end{align}
$$

Se $\det A\neq0,$ dalla $(11)$ segue $e\neq0$ e risolvendo rispetto a $Y$ otteniamo una parabola. Nelle nuove coordinate, la seconda equazione del sistema $(7)$ diventa $0=-e.$ Poiché $e\neq0,$ il sistema non ammette soluzioni e la parabola è quindi priva di centro.

Quando invece $\det A=0,$ il termine in $Y$ scompare. In questo caso, per distinguere le possibili soluzioni dell'equazione in $X$ introduciamo la somma dei tre minori principali di ordine due della matrice $A$ data da:

$$
\begin{align}
\Delta_2 &= (a_{11}a_{22}-a_{12}^2)+(a_{11}a_{33}-a_{13}^2)+(a_{22}a_{33}-a_{23}^2) \tag{12}
\end{align}
$$

Per stabilire quante radici reali abbia l'equazione in $X$ della $(11)$ usando i coefficienti della $(1),$ dobbiamo verificare che $\Delta_2$ conservi lo stesso valore nei due sistemi di riferimento. Consideriamo prima solo una rotazione degli assi in modo che la matrice $M$ della $(3)$ sia ortogonale, per cui si ha:

$$A'=M^{-1}AM$$

Le matrici $A$ e $A'$ sono quindi simili e hanno lo stesso polinomio caratteristico. Di conseguenza resta invariato anche il coefficiente di $t$ in $\det(tI-A),$ che coincide con la somma $\Delta_2$ definita nella $(12).$ Nelle coordinate della $(11)$ con $e=0$ abbiamo invece $\Delta_2=\lambda g-d^2.$ Se trasliamo l'origine in $(h,k),$ i nuovi coefficienti sono:

$$
\begin{align}
d' &= d+\lambda h \\[6pt]
g' &= g+2dh+\lambda h^2 \tag{13}
\end{align}
$$

Sostituendo questi valori nell'espressione di $\Delta_2$ nelle nuove coordinate otteniamo:

$$
\begin{align}
\lambda g'-d'^2 &= \lambda(g+2dh+\lambda h^2)-(d+\lambda h)^2 \\[6pt]
&= \lambda g-d^2 \tag{14}
\end{align}
$$

La $(14)$ mostra che, quando $\det A=\det A_0=0,$ anche una traslazione lascia invariata $\Delta_2.$ Possiamo quindi calcolare $\Delta_2$ direttamente dai coefficienti della $(1).$ In questo caso la $(11)$ si riduce a:

$$\lambda X^2+2dX+g=0 \tag{15}$$

Poiché $Y$ non compare nell'equazione, per ogni radice reale $X_0$ possiamo scegliere $Y$ arbitrariamente. Otteniamo così l'intera retta $X=X_0,$ parallela all'asse $Y.$ Il discriminante della $(15)$ è:

$$4(d^2-\lambda g)=-4\Delta_2$$

Quando $\Delta_2\lt0,$ abbiamo due radici reali distinte che individuano due rette parallele. Se $\Delta_2=0,$ la radice doppia dà una retta con molteplicità due, mentre se $\Delta_2\gt0,$ non ci sono radici reali e quindi la conica non ha punti reali.

Raccogliamo i criteri di classificazione nel seguente riepilogo:

[class="entry-summary"]

- **Ellisse** $\det A\neq0,$ $\det A_0\gt 0,$ $\det A\cdot\mathrm{tr}(A_0)\lt 0$
- **Ellisse senza punti reali** $\det A\neq0,$ $\det A_0\gt 0,$ $\det A\cdot\mathrm{tr}(A_0)\gt 0$
- **Iperbole** $\det A\neq0,$ $\det A_0\lt 0$
- **Parabola** $\det A\neq0,$ $\det A_0=0$
- **Due rette immaginarie coniugate incidenti in un punto reale** $\det A=0,$ $\det A_0\gt 0$
- **Due rette reali distinte incidenti in un punto** $\det A=0,$ $\det A_0\lt 0$
- **Due rette reali parallele distinte** $\det A=0,$ $\det A_0=0,$ $\Delta_2\lt 0$
- **Due rette immaginarie coniugate parallele** $\det A=0,$ $\det A_0=0,$ $\Delta_2\gt 0$
- **Una retta contata due volte** $\det A=0,$ $\det A_0=0,$ $\Delta_2=0$

[/class]


## Esempio

Facciamo un esempio per stabilire quale conica rappresenta la seguente equazione:

$$
\begin{align}
x^2-2xy-3y^2+4y-1 &= 0 \tag{16}
\end{align}
$$

Dai coefficienti della $(16)$ ricaviamo la matrice completa:

$$
\begin{align}
A &= \begin{pmatrix}1&-1&0\\[6pt]-1&-3&2\\[6pt]0&2&-1\end{pmatrix}
\end{align}
$$

Il determinante della parte quadratica $A_0$ è quindi dato da:

$$\det A_0 = -3-1=-4 \tag{17}$$

Il segno di $\det A_0$ nella $(17)$ è compatibile sia con il caso di un'iperbole sia con una coppia di rette reali incidenti. Sviluppando il determinante di $A$ otteniamo:

$$\det A=1(3-4)+1(1)=0$$

Per determinare il punto di intersezione delle due rette risolviamo il sistema $(7).$ La prima equazione dà $x_0=y_0$ e la seconda diventa $-4y_0=-2,$ da cui $x_0=y_0=1/2.$ La conica è quindi degenere e le rette si intersecano nel punto $(1/2,1/2).$
