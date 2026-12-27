---
title: Translation and Rotation of Axes
source: https://algebrica.org/translation-and-rotation-of-axes/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - conic-sections
  - coordinate-transformations
  - rotation
  - translation
---
## Traslazione degli assi

Fissiamo nel piano due assi cartesiani ortogonali e consideriamo una conica assegnata mediante la sua equazione generale.

$$
\begin{align}
Ax^2+Bxy+Cy^2+Dx+Ey+F &= 0 \tag{1}
\end{align}
$$

Nella $(1)$ i coefficienti sono reali e almeno uno fra $A,$ $B$ e $C$ è diverso da zero. Ci proponiamo di scegliere un sistema di riferimento nel quale l'equazione della stessa curva assuma la forma più semplice possibile.

Cominciamo con lo spostare l'origine da $O=(0,0)$ a $O'=(h,k),$ mantenendo invariati la direzione e il verso di ciascun asse. Se un punto $P$ ha coordinate $(x,y)$ nel riferimento originario, per determinarne le coordinate $(X,Y)$ nel nuovo riferimento dobbiamo sottrarre alle coordinate di $P$ quelle di $O'.$ A sinistra riportiamo le formule della traslazione e a destra le formule inverse.

$$
\begin{align}
X &= x-h & x &= X+h \\[6pt]
Y &= y-k & y &= Y+k \tag{2}
\end{align}
$$

Vediamo come scegliere $h$ e $k$ quando nella $(1)$ manca il termine misto e i coefficienti di $x^2$ e di $y^2$ sono entrambi diversi da zero. Sostituiamo nella $(1)$ con $B=0$ le espressioni di $x$ e $y$ date dalla $(2).$

$$
\begin{align}
A(X+h)^2+C(Y+k)^2+D(X+h)+E(Y+k)+F &= 0 \tag{3}
\end{align}
$$

Nello sviluppo della $(3)$ i coefficienti di $X$ e di $Y$ sono rispettivamente $2Ah+D$ e $2Ck+E.$ Per eliminare entrambi i termini di primo grado annulliamo i due coefficienti e risolviamo rispetto a $h$ e $k.$

$$
\begin{align}
h &= -\frac{D}{2A} & k &= -\frac{E}{2C} \tag{4}
\end{align}
$$

Il punto $O'$ determinato dalla $(4)$ è il centro della conica. Infatti, nelle nuove coordinate rimangono soltanto i quadrati e il termine costante, per cui se $(X,Y)$ soddisfa l'equazione, anche $(-X,-Y)$ la soddisfa.

Possiamo ricavare le stesse coordinate [completando il quadrato](../completing-the-square/). Applichiamo questo procedimento a un'ellisse di cui vogliamo determinare il centro e i semiassi.

$$
\begin{align}
4x^2+9y^2-16x+18y-11 &= 0 \\[6pt]
4(x^2-4x)+9(y^2+2y) &= 11 \\[6pt]
4(x-2)^2+9(y+1)^2 &= 36 \tag{5}
\end{align}
$$

Dall'ultima equazione della $(5)$ leggiamo le coordinate del centro $O'=(2,-1).$ Poniamo $X=x-2$ e $Y=y+1$ e dividiamo entrambi i membri per $36.$

$$
\begin{align}
\frac{X^2}{9}+\frac{Y^2}{4} &= 1 \tag{6}
\end{align}
$$

La $(6)$ rappresenta la stessa ellisse della $(5)$ in un riferimento con origine nel centro. Il semiasse parallelo all'asse $x$ ha lunghezza $3$ e quello parallelo all'asse $y$ ha lunghezza $2.$

Se manca uno dei due quadrati, la $(4)$ non è applicabile. Ad esempio, nell'equazione $y^2+4y+2x-2=0$ una traslazione non può eliminare il termine $2x.$ Completiamo allora il quadrato in $y$ per individuare il vertice della parabola.

$$
\begin{align}
(y+2)^2 &= -2(x-3) \tag{7}
\end{align}
$$

Dalla $(7)$ ricaviamo $X=x-3$ e $Y=y+2.$ Nel nuovo riferimento l'equazione è $Y^2=-2X,$ quindi la parabola ha vertice $(3,-2)$ e si apre verso sinistra.

## Rotazione degli assi

Supponiamo ora che nella $(1)$ sia presente il termine misto. Sostituendo le $(2)$ nel prodotto $Bxy$ otteniamo $BXY+BkX+BhY+Bhk.$ Il coefficiente di $XY$ è ancora $B,$ qualunque sia la nuova origine. Per eliminare il termine misto dobbiamo quindi cambiare la direzione degli assi.

Manteniamo fissa l'origine e ruotiamo gli assi di un angolo $\alpha,$ misurato positivamente in senso antiorario. Il versore del nuovo asse $x'$ forma un angolo $\alpha$ con l'asse $x,$ mentre quello dell'asse $y'$ forma un angolo $\alpha+\pi/2.$ Calcoliamo le componenti di ciascun versore mediante il coseno e il seno dell'angolo corrispondente.

$$
\begin{align}
\mathbf{u}_1 &= (\cos\alpha,\sin\alpha) \\[6pt]
\mathbf{u}_2 &= (-\sin\alpha,\cos\alpha) \tag{8}
\end{align}
$$

Se $(x',y')$ sono le nuove coordinate di $P,$ il vettore $\overrightarrow{OP}$ è uguale a $x'\mathbf{u}_1+y'\mathbf{u}_2.$ Sostituendo i versori della $(8)$ e uguagliando le componenti ricaviamo le formule della rotazione.

$$
\begin{align}
x &= x'\cos\alpha-y'\sin\alpha \\[6pt]
y &= x'\sin\alpha+y'\cos\alpha \tag{9}
\end{align}
$$

Per ottenere le formule inverse proiettiamo $\overrightarrow{OP}$ sui due versori della $(8).$ Poiché i versori sono ortogonali e hanno lunghezza unitaria, i due prodotti scalari danno direttamente le nuove coordinate.

$$
\begin{align}
x' &= x\cos\alpha+y\sin\alpha \\[6pt]
y' &= -x\sin\alpha+y\cos\alpha \tag{10}
\end{align}
$$

## Eliminazione del termine misto

Vediamo ora come determinare l'angolo $\alpha$ a partire dai coefficienti della $(1).$ Poniamo $c=\cos\alpha$ e $s=\sin\alpha.$ Dopo la sostituzione delle $(9)$ nella $(1)$ indichiamo con un apice i coefficienti dell'equazione nelle nuove coordinate.

$$
\begin{align}
A'x'^2+B'x'y'+C'y'^2+D'x'+E'y'+F' &= 0 \tag{11}
\end{align}
$$

Per calcolare il coefficiente del termine misto nella $(11)$ osserviamo che i termini $Ax^2,$ $Bxy$ e $Cy^2$ contribuiscono rispettivamente con $-2Acs,$ $B(c^2-s^2)$ e $2Ccs.$ Raccogliamo allo stesso modo i coefficienti degli altri termini.

$$
\begin{align}
A' &= Ac^2+Bcs+Cs^2 \\[6pt]
B' &= B(c^2-s^2)-2(A-C)cs \\[6pt]
C' &= As^2-Bcs+Cc^2 \\[6pt]
D' &= Dc+Es \\[6pt]
E' &= -Ds+Ec \\[6pt]
F' &= F \tag{12}
\end{align}
$$

Per annullare $B'$ applichiamo le formule di duplicazione alla seconda delle $(12).$ Uguagliando a zero il coefficiente del termine misto otteniamo un'equazione nell'angolo doppio.

$$
\begin{align}
B\cos(2\alpha) &= (A-C)\sin(2\alpha) \tag{13}
\end{align}
$$

Se $A\neq C,$ nella $(13)$ il coseno non può essere nullo, perché in tal caso il seno dovrebbe annullarsi contemporaneamente. Possiamo quindi dividere entrambi i membri della $(13)$ per $(A-C)\cos(2\alpha).$

$$
\begin{align}
\tan(2\alpha) &= \frac{B}{A-C} \tag{14}
\end{align}
$$

Possiamo quindi scegliere $\alpha=\frac{1}{2}\arctan\left(\frac{B}{A-C}\right).$ Due soluzioni consecutive della $(14)$ differiscono di $\pi/2$ e scambiano le direzioni dei due assi.

Se $A=C$ e $B\neq0,$ dalla $(13)$ segue $\cos(2\alpha)=0,$ per cui basta scegliere $\alpha=\pi/4.$ Se invece $A=C$ e $B=0,$ la parte quadratica è $A(x^2+y^2)$ e rimane invariata per ogni rotazione.

## Invarianza del discriminante

Dimostriamo che il discriminante $B^2-4AC$ conserva il proprio valore quando trasliamo o ruotiamo gli assi. Per una traslazione la tesi segue dalla $(2),$ poiché i termini di secondo grado conservano gli stessi coefficienti. Per studiare l'effetto di una rotazione calcoliamo la somma e la differenza di $A'$ e $C'$ a partire dalle $(12).$

$$
\begin{align}
A'+C' &= A+C \\[6pt]
A'-C' &= (A-C)\cos(2\alpha)+B\sin(2\alpha) \tag{15}
\end{align}
$$

Eleviamo al quadrato la seconda delle $(15)$ e l'espressione di $B'$ nella $(12).$ Sommandole, i prodotti misti si elidono e possiamo raccogliere il fattore $\cos^2(2\alpha)+\sin^2(2\alpha)=1.$

$$
\begin{align}
(A'-C')^2+B'^2 &= (A-C)^2+B^2 \tag{16}
\end{align}
$$

Per far comparire il discriminante sottraiamo $(A'+C')^2$ dal primo membro della $(16)$ e $(A+C)^2$ dal secondo. Per la prima delle $(15)$ le quantità sottratte sono uguali.

$$
\begin{align}
B'^2-4A'C' &= B^2-4AC \tag{17}
\end{align}
$$

La $(17)$ conclude la dimostrazione. In particolare, quando la rotazione elimina il termine misto, il discriminante è uguale a $-4A'C'.$ Se il discriminante è positivo, i due coefficienti hanno segni opposti. Se è negativo, hanno lo stesso segno. Quando è nullo, uno solo dei due quadrati rimane nell'equazione. Nella [rappresentazione matriciale delle coniche](../matrix-representation-of-conics/) ritroveremo questo criterio esprimendo il discriminante mediante il determinante della parte quadratica.

## Grafico di una parabola con asse inclinato

Applichiamo le formule di rotazione per determinare il vertice e l'asse della parabola descritta dalla seguente equazione.

$$
\begin{align}
3x^2+2\sqrt{3}xy+y^2+4x-4\sqrt{3}y &= 0 \tag{18}
\end{align}
$$

Il discriminante della $(18)$ è $(2\sqrt{3})^2-4\cdot3\cdot1=0,$ quindi la parte quadratica è di tipo parabolico. Dalla $(14)$ ricaviamo $\tan(2\alpha)=2\sqrt{3}/(3-1)=\sqrt{3}.$ Scegliamo $\alpha=\pi/6$ e sostituiamo questo valore nelle $(10).$

$$
\begin{align}
x' &= \frac{\sqrt{3}x+y}{2} \\[6pt]
y' &= \frac{-x+\sqrt{3}y}{2} \tag{19}
\end{align}
$$

La parte quadratica della $(18)$ è il quadrato di $\sqrt{3}x+y.$ Riconosciamo quindi nel primo membro entrambe le combinazioni di $x$ e $y$ che compaiono nelle $(19).$

$$
\begin{align}
(\sqrt{3}x+y)^2 &= 4(-x+\sqrt{3}y) \\[6pt]
4x'^2 &= 8y' \\[6pt]
y' &= \frac{x'^2}{2} \tag{20}
\end{align}
$$

Dalla $(20)$ vediamo che la curva è una parabola con vertice nell'origine e concavità rivolta nel verso positivo dell'asse $y'.$ Il suo asse di simmetria ha equazione $x'=0,$ ossia $y=-\sqrt{3}x.$ Per tracciarla poniamo $x'=\pm2.$ In entrambi i casi $y'=2,$ quindi nel riferimento ruotato i punti $P=(2,2)$ e $Q=(-2,2)$ sono simmetrici rispetto all'asse della parabola.

![IMG. 1](../svg/introduction-to-conics-2.svg)

## Grafico di un'iperbole con centro fuori dall'origine

Vediamo infine come combinare una traslazione e una rotazione per tracciare l'iperbole descritta dalla seguente equazione.

$$
\begin{align}
xy-x-2y+1 &= 0 \tag{21}
\end{align}
$$

Poiché nella $(21)$ abbiamo $A=C=0$ e $B=1,$ la $(13)$ permette di scegliere $\alpha=\pi/4.$ Prima di ruotare gli assi cerchiamo il centro. Raccogliamo i termini che contengono $y$ e sottraiamo $x-2$ a entrambi i membri.

$$
\begin{align}
(x-2)y &= x-1 \\[6pt]
(x-2)(y-1) &= 1 \tag{22}
\end{align}
$$

Il prodotto nella $(22)$ rimane invariato se entrambi i fattori cambiano segno, quindi $S=(2,1)$ è il centro della conica. Trasliamo l'origine in $S$ e ruotiamo gli assi di $\pi/4.$ Indichiamo con $(x'',y'')$ le coordinate finali e applichiamo in successione le $(2)$ e le $(9).$

$$
\begin{align}
x-2 &= \frac{x''-y''}{\sqrt{2}} \\[6pt]
y-1 &= \frac{x''+y''}{\sqrt{2}} \tag{23}
\end{align}
$$

Per le $(23)$ il prodotto nella $(22)$ diventa la metà di una differenza di quadrati. Otteniamo così l'equazione canonica dell'iperbole.

$$
\begin{align}
\frac{x''^2}{2}-\frac{y''^2}{2} &= 1 \tag{24}
\end{align}
$$

La $(24)$ rappresenta un'iperbole equilatera. I vertici hanno coordinate $(\pm\sqrt{2},0)$ nel nuovo riferimento e corrispondono ai punti $(3,2)$ e $(1,0)$ in quello originario. Dalla $(22)$ si leggono gli asintoti $x=2$ e $y=1.$ Poiché i due fattori hanno lo stesso segno, un ramo si trova a destra e al di sopra di $S,$ l'altro a sinistra e al di sotto di $S.$

![IMG. 2](../svg/introduction-to-conics-3.svg)
