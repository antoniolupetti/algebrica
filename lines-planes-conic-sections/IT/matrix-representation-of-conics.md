---
title: Matrix Representation of Conics
source: https://algebrica.org/matrix-representation-of-conics/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - conic-sections
  - matrices
  - quadratic-forms
  - rank
  - symmetric-matrices
---
## La matrice di una conica

Nell'introduzione alle coniche abbiamo visto che l'equazione generale di una conica dipende da sei coefficienti reali $a_{ij}$ e si scrive nella forma:

$$
\begin{align}
f(x,y) &= a_{11}x^2 + 2a_{12}xy + a_{22}y^2 + 2a_{13}x + 2a_{23}y + a_{33} = 0 \tag{1}
\end{align}
$$

Affinché la $(1)$ sia di secondo grado, almeno uno dei coefficienti $a_{11},$ $a_{12}$ e $a_{22}$ deve essere diverso da zero.

Per rappresentare il polinomio $f(x,y)$ mediante un unico prodotto matriciale, disponiamo i sei coefficienti nella seguente matrice simmetrica:

$$
\begin{align}
A &= \begin{pmatrix}a_{11}&a_{12}&a_{13}\\[6pt]a_{12}&a_{22}&a_{23}\\[6pt]a_{13}&a_{23}&a_{33}\end{pmatrix} \tag{2}
\end{align}
$$

Consideriamo ora il vettore colonna $\mathbf{X}$ che costruiamo aggiungendo alle coordinate del punto $(x,y)$ una terza coordinata uguale a $1,$ in modo da ottenere le cosiddette coordinate omogenee:

$$
\begin{align}
\mathbf{X} &= \begin{pmatrix}x\\[6pt]y\\[6pt]1\end{pmatrix} \tag{3}
\end{align}
$$

Sviluppando il prodotto matriciale $\mathbf{X}^{\mathrm{T}}A\mathbf{X}$ otteniamo:

$$
\begin{align}
\mathbf{X}^{\mathrm{T}}A\mathbf{X} &= x(a_{11}x+a_{12}y+a_{13}) \\[6pt]
&\quad +y(a_{12}x+a_{22}y+a_{23}) \\[6pt]
&\quad +a_{13}x+a_{23}y+a_{33} \\[6pt]
&= f(x,y)
\end{align}
$$

Otteniamo così la forma matriciale della $(1)$ che è data da:

$$
\begin{align}
\mathbf{X}^{\mathrm{T}}A\mathbf{X} &= 0 \tag{4}
\end{align}
$$

Per un polinomio $f$ fissato, la matrice simmetrica $A$ che soddisfa l'identità $\mathbf{X}^{\mathrm{T}}A\mathbf{X}=f(x,y)$ è unica, perché il confronto dei coefficienti ne determina tutti gli elementi. Per studiare l'orientamento della conica, ovvero per determinare la direzione dei suoi assi di simmetria rispetto agli assi cartesiani, conviene separare i termini di secondo grado dagli altri termini della $(1).$ Indichiamo con $A_0$ la sottomatrice ottenuta eliminando da $A$ l'ultima riga e l'ultima colonna.

$$
\begin{align}
A_0 &= \begin{pmatrix}a_{11}&a_{12}\\[6pt]a_{12}&a_{22}\end{pmatrix}
\end{align}
$$

Indichiamo quindi con $\mathbf{v}$ il vettore colonna delle coordinate del punto $(x,y)$ e con $\mathbf{b}$ il vettore colonna dei coefficienti $a_{13}$ e $a_{23}$:

$$
\begin{align}
\mathbf{v} &= \begin{pmatrix}x\\[6pt]y\end{pmatrix} \qquad
\mathbf{b} = \begin{pmatrix}a_{13}\\[6pt]a_{23}\end{pmatrix} \tag{5}
\end{align}
$$

Il prodotto $\mathbf{v}^{\mathrm{T}}A_0\mathbf{v}$ dà la forma quadratica della $(1):$

$$a_{11}x^2+2a_{12}xy+a_{22}y^2$$

A questo punto, con la notazione della $(5)$ possiamo riscrivere la $(4)$ separando i termini secondo il loro grado in questo modo:

$$
\begin{align}
f(\mathbf{v}) &= \mathbf{v}^{\mathrm{T}}A_0\mathbf{v}+2\mathbf{b}^{\mathrm{T}}\mathbf{v}+a_{33}=0 \tag{6}
\end{align}
$$

Per vedere quali informazioni si possono ricavare da $A_0$ consideriamo le seguenti equazioni:

$$
\begin{align}
x^2+y^2-1 &= 0 \\[6pt]
x^2+y^2 &= 0 \tag{7}
\end{align}
$$

In entrambe le equazioni della $(7)$ i coefficienti di $x^2$ e $y^2$ sono uguali a $1$ e manca il termine misto $xy.$ La matrice $A_0$ è quindi la matrice identità di ordine due, con $1$ sulla diagonale principale e $0$ nelle altre due posizioni:

$$
\begin{align}
A_0 &= \begin{pmatrix}
1 & 0 \\[6pt]
0 & 1
\end{pmatrix}
\end{align}
$$

Poiché $x^2+y^2$ è il quadrato della distanza del punto $(x,y)$ dall'origine, possiamo interpretare geometricamente le due equazioni della $(7).$ Riscrivendo la prima nella forma $x^2+y^2=1,$ otteniamo una circonferenza di centro $(0,0)$ e raggio $1.$ Nella seconda equazione invece la distanza è nulla, quindi otteniamo una conica degenere in quanto l'unico punto che la soddisfa è l'origine. Questo esempio mostra che, per stabilire di quale conica si tratta, la sola matrice $A_0$ della parte quadratica non è in generale sufficiente ma occorre considerare anche i termini di primo grado e il termine costante della $(6).$

- - -

Vediamo ora come costruire le matrici $A$ e $A_0$ a partire dalla seguente equazione di una conica:

$$
\begin{align}
5x^2-4xy+8y^2-16x-8y-16 &= 0 \tag{8}
\end{align}
$$

Dalla $(8)$ ricaviamo direttamente gli elementi della diagonale principale di $A,$ ossia $5,$ $8$ e $-16.$ Dividendo per due i coefficienti di $xy,$ $x$ e $y$ otteniamo i tre elementi al di sopra della diagonale e, per simmetria, quelli al di sotto:

$$
\begin{align}
A &= \begin{pmatrix}5&-2&-8\\[6pt]-2&8&-4\\[6pt]-8&-4&-16\end{pmatrix} \tag{9}
\end{align}
$$

Eliminando dalla matrice $A$ l'ultima riga e l'ultima colonna, otteniamo la matrice $A_0$ della parte quadratica:

$$
\begin{align}
A_0 &= \begin{pmatrix}
5 & -2 \\[6pt]
-2 & 8
\end{pmatrix} \tag{10}
\end{align}
$$

## Ruolo del determinante

Una conica è degenere se il polinomio della $(1)$ si scompone sul campo dei numeri complessi nel prodotto di due polinomi di primo grado e questa condizione equivale all'annullarsi del determinante della matrice $A$ vista nella $(2)$ e quindi a:

$$
\begin{align}
\det A &= 0 \tag{11}
\end{align}
$$

Per dimostrarlo supponiamo che la conica sia degenere. Indichiamo con $\mathbf{l}$ e $\mathbf{m}$ le colonne dei coefficienti dei due fattori ed esprimiamo ciascun fattore moltiplicando la corrispondente riga dei coefficienti per la colonna $\mathbf{X}$ ottenendo:

$$
\begin{align}
f(x,y) &= (\mathbf{l}^{\mathrm{T}}\mathbf{X})(\mathbf{m}^{\mathrm{T}}\mathbf{X}) \\[6pt]
&= \mathbf{X}^{\mathrm{T}}\mathbf{l}\mathbf{m}^{\mathrm{T}}\mathbf{X} \tag{12}
\end{align}
$$

Bisogna considerare innanzi tutto che la matrice $\mathbf{l}\mathbf{m}^{\mathrm{T}}$ che compare nella $(12)$ non è in generale simmetrica e per ottenerne una di questo tipo senza modificare il polinomio, possiamo calcolare la media fra questa matrice e la sua trasposta. Infatti, scambiando l'ordine dei due fattori nella $(12),$ il prodotto rimane invariato e per l'unicità della rappresentazione simmetrica osservata dopo la $(4),$ otteniamo:

$$
\begin{align}
A &= \frac{1}{2}\left(\mathbf{l}\mathbf{m}^{\mathrm{T}}+\mathbf{m}\mathbf{l}^{\mathrm{T}}\right) \tag{13}
\end{align}
$$

Dalla $(13)$ segue che ogni colonna di $A$ è una combinazione lineare di $\mathbf{l}$ e $\mathbf{m}.$ Il rango di $A$ è quindi al più due e vale la $(11).$

Dimostriamo ora l'implicazione inversa, ovvero che se $\det A=0,$ allora la conica è degenere. A tal fine dobbiamo mostrare che il polinomio della $(1)$ si può scomporre nel prodotto di due polinomi di primo grado. Per ricavare questa scomposizione conviene esprimere la forma quadratica $\mathbf{X}^{\mathrm{T}}A\mathbf{X}$ come somma di quadrati moltiplicati per opportuni coefficienti. Poiché $A$ è una matrice reale simmetrica, il teorema spettrale ci permette di scegliere una base ortonormale di autovettori $\mathbf{q}_1,\mathbf{q}_2,\mathbf{q}_3,$ ai quali corrispondono gli autovalori $\lambda_1,\lambda_2,\lambda_3.$

Il determinante di $A$ è allora uguale al prodotto di questi autovalori. Poiché per ipotesi $\det A=0,$ almeno uno di essi è nullo e possiamo ordinare gli autovettori in modo che $\lambda_3=0.$ Indicando con $L_j=\mathbf{q}_j^{\mathrm{T}}\mathbf{X}$ le coordinate di $\mathbf{X}$ in questa base, otteniamo:

$$
\begin{align}
\mathbf{X}^{\mathrm{T}}A\mathbf{X} &= \lambda_1 L_1^2+\lambda_2 L_2^2+\lambda_3 L_3^2 \\[6pt]
&= \lambda_1 L_1^2+\lambda_2 L_2^2 \tag{14}
\end{align}
$$

Se scegliamo due numeri $u$ e $v$ in $\mathbb{C}$ tali che $u^2=\lambda_1$ e $v^2=-\lambda_2,$ la $(14)$ diventa una differenza di quadrati che possiamo scomporre in fattori nel seguente modo:

$$
\begin{align}
f(x,y) &= (uL_1+vL_2)(uL_1-vL_2) \tag{15}
\end{align}
$$

Ciascun fattore nella $(15)$ ha grado al più uno in $x$ e $y$ e poiché il prodotto ha grado due, entrambi hanno grado uno. La conica è dunque degenere e questo conclude la dimostrazione del criterio $(11).$

## Cambiamento di coordinate

Vediamo ora come cambiano le matrici $A$ e $A_0$ quando scegliamo una nuova origine e una nuova coppia di assi ortogonali, considerando $\mathbf{t}$ la colonna delle coordinate della nuova origine e $R$ la matrice ortogonale che ha per colonne i versori dei nuovi assi espressi nel riferimento originario. Se $\mathbf{v}'$ contiene le nuove coordinate di un punto, ricaviamo quelle originarie sommando a $R\mathbf{v}'$ il vettore $\mathbf{t}$:

$$
\begin{align}
\mathbf{v} &= R\mathbf{v}'+\mathbf{t} \tag{16}
\end{align}
$$

Aggiungendo la terza coordinata uguale a $1$ possiamo esprimere la $(16)$ mediante un'unica moltiplicazione matriciale di questo tipo:

$$
\begin{align}
\mathbf{X} &= M\mathbf{X}' \tag{17}
\end{align}
$$

$M$ è una matrice a blocchi costruita nel seguente modo:

$$
\begin{align}
M &= \begin{pmatrix}
R & \mathbf{t} \\[6pt]
\mathbf{0}^{\mathrm{T}} & 1
\end{pmatrix}
\end{align}
$$

Sostituendo la $(17)$ nella $(4)$ e applicando la regola di trasposizione di un prodotto, otteniamo:

$$
\begin{align}
\mathbf{X}^{\mathrm{T}}A\mathbf{X} &= (M\mathbf{X}')^{\mathrm{T}}A(M\mathbf{X}') \\[6pt]
&= \mathbf{X}'^{\mathrm{T}}(M^{\mathrm{T}}AM)\mathbf{X}' \tag{18}
\end{align}
$$

Dalla $(18)$ ricaviamo le seguenti leggi di trasformazione per la matrice della conica e per quella della parte quadratica:

$$
\begin{align}
A' &= M^{\mathrm{T}}AM \\[6pt]
A_0' &= R^{\mathrm{T}}A_0R \tag{19}
\end{align}
$$

La seconda delle $(19)$ mostra che una traslazione lascia invariata la matrice della parte quadratica. Possiamo quindi determinare le direzioni principali della conica prima di scegliere la nuova origine. Se $A_0$ è un multiplo della matrice identità, come nel caso della circonferenza, ogni coppia di direzioni ortogonali è una coppia di direzioni principali.
