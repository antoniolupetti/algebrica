---
title: Algebraic Reduction of Conics to Canonical Form
source: https://algebrica.org/algebraic-reduction-of-conics-to-canonical-form/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - canonical-form
  - conic-sections
  - diagonalization
  - eigenvalues
  - eigenvectors
  - quadratic-forms
---

## Introduzione

Ridurre l'equazione di una conica alla sua forma canonica significa scegliere un sistema di coordinate cartesiane in cui l'equazione della conica assuma una forma più semplice. Come vedremo in questa voce, per una conica reale e non degenere, una rotazione degli assi permette di eliminare l'eventuale termine misto $xy$ dalla sua equazione generale, semplificandola:

$$
\begin{align}
a_{11}x^2+2a_{12}xy+a_{22}y^2+2a_{13}x+2a_{23}y+a_{33} &= 0 \tag{1}
\end{align}
$$

Nella $(1)$ il termine misto è $2a_{12}xy$ ed eliminandolo possiamo trattare separatamente le nuove coordinate $x'$ e $y'$ e completare il quadrato per ciascuna variabile che compare al secondo grado. Dopo questo passaggio, possiamo applicare una traslazione dell'origine ed eliminare i termini di primo grado nel caso dell'ellisse e dell'iperbole. Nel caso della parabola, invece, possiamo eliminare il termine di primo grado nella variabile che compare al quadrato e il termine costante, così da esprimere una coordinata come multiplo del quadrato dell'altra. Per determinare la rotazione e la traslazione a partire dai coefficienti della $(1),$ riscriviamo l'equazione in forma matriciale:

$$
\begin{align}
\mathbf{v}^{\mathrm{T}}A_0\mathbf{v}+2\mathbf{b}^{\mathrm{T}}\mathbf{v}+a_{33} &= 0 \tag{2}
\end{align}
$$

Ricordiamo che nella $(2)$ $\mathbf{v}=(x,y)^{\mathrm{T}}$ è il vettore colonna delle coordinate di un punto generico $P=(x,y)$ del piano, mentre $A_0$ è la matrice che descrive la parte quadratica:

$$A_0 = \begin{pmatrix}a_{11}&a_{12}\\[6pt]a_{12}&a_{22}\end{pmatrix} \tag{3}$$

Il vettore $\mathbf{b}$ contiene i coefficienti dei termini lineari divisi per due. Infine ricordiamo che $A$ è la matrice a blocchi che descrive la conica:

$$
\begin{align}
A = \begin{pmatrix}A_0&\mathbf{b}\\[6pt]\mathbf{b}^{\mathrm{T}}&a_{33}\end{pmatrix}
\end{align}
$$

## Come eliminare il termine misto

Come abbiamo anticipato nell'introduzione, per eliminare il termine misto dalla $(1)$ dobbiamo stabilire come orientare i nuovi assi cartesiani e per farlo utilizziamo gli autovettori della matrice $A_0$ vista nella $(3).$ Mostriamo che il termine misto scompare se scegliamo come versori dei nuovi assi due autovettori ortogonali di $A_0.$ Poiché $A_0$ è una matrice reale e simmetrica, per il teorema spettrale ammette una base ortonormale di autovettori $\mathbf{u}_1$ e $\mathbf{u}_2$ relativi agli autovalori $\lambda_1$ e $\lambda_2.$

Disponiamo questi autovettori per colonne in una matrice $R.$ Se $\det R=-1,$ cambiamo il verso di $\mathbf{u}_2$ affinché $R$ sia una matrice di rotazione. Dalle relazioni $A_0\mathbf{u}_j=\lambda_j\mathbf{u}_j$ e $R^{\mathrm{T}}R=I$ segue che:

$$
\begin{align}
A_0R &= R\begin{pmatrix}\lambda_1&0\\[6pt]0&\lambda_2\end{pmatrix} \qquad R^{\mathrm{T}}A_0R = \begin{pmatrix}\lambda_1&0\\[6pt]0&\lambda_2\end{pmatrix} \tag{4}
\end{align}
$$

Poniamo $\mathbf{v}=R\mathbf{v}',$ con $\mathbf{v}'=(x',y')^{\mathrm{T}}.$ Poiché $\mathbf{v}^{\mathrm{T}}=\mathbf{v}'^{\mathrm{T}}R^{\mathrm{T}},$ la parte quadratica della $(2)$ diventa:

$$
\begin{align}
\mathbf{v}^{\mathrm{T}}A_0\mathbf{v} &= \mathbf{v}'^{\mathrm{T}}R^{\mathrm{T}}A_0R\mathbf{v}'
\end{align}
$$

Sostituendo al prodotto $R^{\mathrm{T}}A_0R$ la matrice diagonale della $(4)$ ed eseguendo le moltiplicazioni, otteniamo:

$$\tag{5}
\begin{align}
\mathbf{v}^{\mathrm{T}}A_0\mathbf{v} &= \begin{pmatrix}x'&y'\end{pmatrix}
\begin{pmatrix}\lambda_1&0\\[6pt]0&\lambda_2\end{pmatrix}
\begin{pmatrix}x'\\[6pt]y'\end{pmatrix} \\[6pt]
&= \begin{pmatrix}x'&y'\end{pmatrix}
\begin{pmatrix}\lambda_1x'\\[6pt]\lambda_2y'\end{pmatrix} \\[6pt]
&= \lambda_1x'^2+\lambda_2y'^2
\end{align}
$$

In questo modo abbiamo eliminato dalla $(5)$ il termine in $x'y'.$ Per esprimere anche la parte lineare nelle nuove coordinate, indichiamo con $d$ ed $e$ le componenti del vettore $\mathbf{b}$ lungo i nuovi assi, ossia poniamo:

$$(d,e)^{\mathrm{T}}=R^{\mathrm{T}}\mathbf{b}$$

Poiché nella $(2)$ la parte lineare è $2\mathbf{b}^{\mathrm{T}}\mathbf{v},$ i coefficienti di $x'$ e $y'$ sono rispettivamente $2d$ e $2e.$ La $(2)$ diventa quindi:

$$
\begin{align}
\lambda_1x'^2+\lambda_2y'^2+2dx'+2ey'+a_{33} &= 0 \tag{6}
\end{align}
$$

Con la rotazione degli assi abbiamo quindi eliminato il termine misto dall'equazione della conica. Per completare la riduzione alla forma canonica, vediamo ora come scegliere la nuova origine a seconda che nella $(6)$ compaiano entrambi i termini quadratici o uno solo.

## Traslazione degli assi per l'ellisse e l'iperbole

Consideriamo dapprima l'ellisse e l'iperbole. In entrambi i casi nella $(6)$ compaiono i termini in $x'^2$ e in $y'^2,$ poiché $\det A_0=\lambda_1\lambda_2\neq0.$ Dopo l'esempio sull'ellisse esamineremo il caso della parabola, per la quale compare un solo termine quadratico. Va precisato inoltre che il procedimento per l'ellisse vale anche per la circonferenza, che si ottiene quando $\lambda_1=\lambda_2.$ In questo caso $A_0$ è un multiplo della matrice identità, per cui il termine misto è già assente nella $(1)$ e basta traslare l'origine nel centro. Per determinare la nuova origine, raggruppiamo nella $(6)$ i termini in $x'$ e quelli in $y'$ e completiamo il quadrato:

$$
\begin{align}
\lambda_1x'^2+2dx' &= \lambda_1\left(x'+\frac{d}{\lambda_1}\right)^2-\frac{d^2}{\lambda_1} \\[6pt]
\lambda_2y'^2+2ey' &= \lambda_2\left(y'+\frac{e}{\lambda_2}\right)^2-\frac{e^2}{\lambda_2}
\end{align}
$$

Scegliendo come nuove coordinate le espressioni tra parentesi, ricaviamo la traslazione che porta l'origine nel centro della conica:

$$\tag{7}
\begin{align}
X &= x'+\frac{d}{\lambda_1} \\[6pt]
Y &= y'+\frac{e}{\lambda_2}
\end{align}
$$

Con la sostituzione $(7)$ il termine costante diventa:

$$k=a_{33}-d^2/\lambda_1-e^2/\lambda_2$$

Nel nuovo riferimento la matrice completa della conica è diagonale e ha la forma seguente:

$$
A' = \begin{pmatrix}
\lambda_1 & 0 & 0 \\[6pt]
0 & \lambda_2 & 0 \\[6pt]
0 & 0 & k
\end{pmatrix}
$$

Poiché la rotazione e la traslazione conservano i determinanti di $A$ e di $A_0,$ abbiamo $\det A=\det A'=\lambda_1\lambda_2 k.$ Portando il termine costante $k$ al secondo membro e ponendo $K=-k,$ otteniamo:

$$
\begin{align}
\lambda_1X^2+\lambda_2Y^2 &= K \tag{8}
\end{align}
$$

Nella $(8)$ il termine $K$ vale:

$$K = -k = -\frac{\det A}{\det A_0}$$

Poiché la conica è non degenere, $K\neq0.$ Dividendo entrambi i membri della $(8)$ per $K,$ otteniamo:

$$\frac{\lambda_1}{K}X^2+\frac{\lambda_2}{K}Y^2=1$$

Se entrambi i coefficienti sono positivi, otteniamo la forma canonica di un'ellisse. Se invece hanno segno opposto, otteniamo quella di un'iperbole. I valori assoluti dei coefficienti sono i reciproci dei quadrati delle lunghezze dei semiassi. Nelle direzioni di $\mathbf{u}_1$ e $\mathbf{u}_2$ tali lunghezze sono rispettivamente:

$$
\begin{align}
a_1 &= \sqrt{\left\lvert\frac{K}{\lambda_1}\right\rvert} \qquad a_2 = \sqrt{\left\lvert\frac{K}{\lambda_2}\right\rvert}
\end{align}
$$

- - -

Facciamo un esempio considerando la seguente ellisse e determiniamo il centro, gli assi e i fuochi nel sistema di riferimento originario:

$$
\begin{align}
5x^2-4xy+8y^2-16x-8y-16 &= 0 \tag{9}
\end{align}
$$

Dai coefficienti della $(9)$ ricaviamo:

$$
\begin{align}
A_0 &= \begin{pmatrix}5&-2\\[6pt]-2&8\end{pmatrix} \qquad \mathbf{b} = \begin{pmatrix}-8\\[6pt]-4\end{pmatrix} \tag{10}
\end{align}
$$

Poiché $\det A_0=36\neq0,$ possiamo determinare il centro $C=(x_0,y_0)$ prima di ruotare gli assi. Ricordiamo che il vettore $\mathbf{c}=(x_0,y_0)^{\mathrm{T}}$ delle coordinate del centro soddisfa il sistema $A_0\mathbf{c}=-\mathbf{b}.$ Sostituendo i dati della $(10)$ otteniamo:

$$\tag{11}
\begin{align}
5x_0-2y_0 &= 8 \\[6pt]
-2x_0+8y_0 &= 4
\end{align}
$$

Dalla seconda equazione del sistema $(11)$ ricaviamo $x_0=4y_0-2.$ Sostituendo questa espressione nella prima equazione otteniamo:

$$
\begin{aligned}
5(4y_0-2)-2y_0 &= 8 \\[6pt]
18y_0 &= 18 \\[6pt]
y_0 &= 1
\end{aligned}
$$

Sostituendo $y_0=1$ nell'espressione di $x_0$ ricaviamo $x_0=4\cdot 1-2=2.$ Il centro dell'ellisse è quindi $C=(2,1).$ Vediamo ora come individuare le direzioni degli assi calcolando gli autovalori di $A_0$ e risolvendo l'equazione caratteristica data da:

$$\tag{12}
\begin{align}
\det(A_0-\lambda I) &= (5-\lambda)(8-\lambda)-4 \\[6pt]
&= \lambda^2-13\lambda+36 \\[6pt]
&= (\lambda-4)(\lambda-9)=0
\end{align}
$$

Per $\lambda_1=4$ le componenti degli autovettori soddisfano l'equazione $x-2y=0,$ mentre per $\lambda_2=9$ soddisfano $2x+y=0.$ Scegliamo i vettori $(2,1)$ e $(-1,2),$ entrambi di norma $\sqrt{5}.$ Normalizzandoli e disponendoli per colonne otteniamo:

$$
\begin{align}
R &= \frac{1}{\sqrt{5}}\begin{pmatrix}2&-1\\[6pt]1&2\end{pmatrix} \tag{13}
\end{align}
$$

Con la nuova origine in $C$ e gli assi orientati secondo le colonne della $(13),$ il cambiamento di coordinate è dato da:

$$\tag{14}
\begin{align}
x &= 2+\frac{2X-Y}{\sqrt{5}} \\[6pt]
y &= 1+\frac{X+2Y}{\sqrt{5}}
\end{align}
$$

Il termine costante nel nuovo riferimento è il valore del polinomio della $(9)$ nel centro, ossia $k=f(2,1)=-36.$ Sostituendo nella $(8)$ il valore $K=-k=36$ e gli autovalori della $(12)$ otteniamo:

$$\tag{15}
\begin{align}
4X^2+9Y^2 &= 36 \\[6pt]
\frac{X^2}{9}+\frac{Y^2}{4} &= 1
\end{align}
$$

Dalla $(15)$ infine otteniamo le lunghezze dei semiassi $a=3$ e $b=2.$ Ponendo nella $(14)$ prima $Y=0$ e poi $X=0,$ ricaviamo rispettivamente le equazioni dell'asse maggiore e dell'asse minore nel riferimento originario:

$$
\begin{align}
x-2y &= 0 \\[6pt]
2x+y-5 &= 0
\end{align}
$$

Poiché la semidistanza focale è $c=\sqrt{a^2-b^2}=\sqrt{5},$ i fuochi hanno coordinate $(\pm\sqrt{5},0)$ nel nuovo riferimento e quindi dalla $(14)$ ricaviamo:

$$
\begin{align}
F_1 &= (4,2) \\[6pt]
F_2 &= (0,0)
\end{align}
$$
## Traslazione degli assi per la parabola

Vediamo ora come determinare la nuova origine nel caso della parabola, per la quale nella $(6)$ compare un solo termine quadratico. Infatti, poiché $\det A_0=\lambda_1\lambda_2=0$ e $A_0$ non è la matrice nulla, uno solo dei due autovalori è nullo. Scegliamo come versore dell'asse $y'$ un autovettore $\mathbf{u}_2$ relativo all'autovalore nullo. Ricordiamo che la traccia di $A_0$ è la somma degli elementi della diagonale principale della matrice, ossia $\mathrm{tr}(A_0)=a_{11}+a_{22},$ e coincide con la somma degli autovalori. Poiché $\lambda_2=0,$ abbiamo quindi:

$$\lambda_1=\lambda=\mathrm{tr}(A_0)$$

Ponendo $\lambda_1=\lambda$ e $\lambda_2=0$ nella $(6)$ e calcolando il determinante della matrice completa nel riferimento ruotato, otteniamo:

$$\tag{16}
\begin{align}
\lambda x'^2+2dx'+2ey'+a_{33} &= 0 \\[6pt]
\det A &= \begin{vmatrix}
\lambda & 0 & d \\[6pt]
0 & 0 & e \\[6pt]
d & e & a_{33}
\end{vmatrix} = -\lambda e^2
\end{align}
$$

Poiché $\det A\neq0,$ dalla $(16)$ segue $e\neq0.$ Possiamo quindi completare il quadrato in $x'$ e assorbire il termine costante con una traslazione lungo l'asse $y'.$ Tenendo conto di entrambi gli spostamenti, ricaviamo la traslazione che porta l'origine nel vertice della parabola:

$$\tag{17}
\begin{align}
X &= x'+\frac{d}{\lambda} \\[6pt]
Y &= y'+\frac{a_{33}-d^2/\lambda}{2e}
\end{align}
$$

Nelle coordinate $(17)$ l'equazione diventa:

$$\lambda X^2+2eY=0\tag{18}$$

Se $-2e/\lambda\lt0,$ invertiamo il verso di entrambi gli assi affinché la parabola si apra nel verso positivo dell'asse $Y.$ Confrontando la $(18)$ con la forma canonica della parabola e usando $e^2=-\det A/\lambda$ dalla $(16),$ ricaviamo la distanza $p$ del vertice dal fuoco:

$$
\begin{align}
X^2 &= 4pY \\[6pt]
p &= \frac{\lvert e\rvert}{2\lvert\lambda\rvert} \\[6pt]
  &= \frac{1}{2}\sqrt{-\frac{\det A}{\mathrm{tr}(A_0)^3}}
\end{align}
$$

Quindi l'asse della parabola passa per il vertice ed è parallelo all'autovettore $\mathbf{u}_2$ relativo all'autovalore nullo.

- - -

Determiniamo ora il vertice, l'asse e il fuoco della parabola di equazione:

$$
\begin{align}
x^2+2xy+y^2+2x-14y+17 &= 0 \tag{19}
\end{align}
$$

Gli elementi di $A_0$ sono tutti uguali a $1.$ I vettori $(1,1)$ e $(-1,1)$ sono quindi autovettori relativi rispettivamente agli autovalori $2$ e $0.$ Proiettando il vettore $(x,y)$ sui corrispondenti versori ricaviamo le coordinate nel riferimento ruotato:

$$\tag{20}
\begin{align}
x' &= \frac{x+y}{\sqrt{2}} \\[6pt]
y' &= \frac{y-x}{\sqrt{2}}
\end{align}
$$

Possiamo riscrivere la $(19)$ mediante la $(20)$ e completare il quadrato in $x'$ ottenendo:

$$\tag{21}
\begin{align}
2x'^2-6\sqrt{2}x'-8\sqrt{2}y'+17 &= 0 \\[6pt]
\left(x'-\frac{3}{\sqrt{2}}\right)^2 &= 4\sqrt{2}\left(y'-\frac{1}{\sqrt{2}}\right)
\end{align}
$$

Per portare l'origine nel vertice scegliamo come nuove coordinate le espressioni tra parentesi nella $(21)$:

$$
\begin{align}
X &= x'-\frac{3}{\sqrt{2}} \\[6pt]
Y &= y'-\frac{1}{\sqrt{2}}
\end{align}
$$

Otteniamo così la forma canonica $X^2=4\sqrt{2}Y.$ Per la $(20)$ l'asse $X=0$ ha equazione $x+y=3.$ Imponendo anche $Y=0$ ricaviamo $y-x=1,$ quindi $V=(1,2).$ Poiché $4p=4\sqrt{2},$ il fuoco dista $\sqrt{2}$ dal vertice nel verso positivo dell'asse $Y$:

$$
\begin{align}
F &= (1,2)+\sqrt{2}\frac{(-1,1)}{\sqrt{2}} \\[6pt]
  &= (0,3)
\end{align}
$$
