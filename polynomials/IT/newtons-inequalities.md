---
title: Newton's Inequalities
source: https://algebrica.org/newtons-inequalities/
license: CC BY-NC 4.0
tags:
  - elementary-symmetric-polynomials
  - newton-inequalities
  - polynomial-roots
  - vieta-formulas
---

## Definizione

Per introdurre le disuguaglianze di Newton partiamo da un polinomio di secondo grado con coefficienti reali e $a\neq 0,$ nella forma standard:

$$ax^2+bx+c \tag{1}$$

Quando il polinomio della $(1)$ ha due radici reali, sappiamo che il suo discriminante $\Delta$ è maggiore o uguale a zero. Se indichiamo con $r$ e $s$ le radici, dalle formule di Viète otteniamo:

$$
\begin{align}
b^2-4ac &= a^2(r+s)^2-4a^2rs \\[6pt]
        &= a^2(r-s)^2 \tag{2}
\end{align}
$$

Poiché $a^2(r-s)^2\geq 0,$ dalla $(2)$ segue che $b^2-4ac\geq 0,$ da cui $b^2\geq 4ac.$ Le disuguaglianze di Newton estendono questo confronto a ogni terna di coefficienti consecutivi di un polinomio di grado superiore al secondo, quando tutte le radici del polinomio sono reali. Consideriamo quindi un polinomio $P$ di grado $n\geq 2$ a coefficienti reali e indichiamo con $a_k$ il coefficiente di $x^k.$ Per ottenere il corrispondente coefficiente normalizzato $c_k$ di $P,$ dividiamo $a_k$ per il coefficiente binomiale $\binom{n}{k}$ con $0\leq k\leq n$ e otteniamo:

$$
\begin{align}
P(x) &= \sum_{k=0}^{n}a_kx^k \\[6pt]
c_k &= \frac{a_k}{\binom{n}{k}}\tag{3}
\end{align}
$$

Se tutte le radici di $P$ sono reali, i coefficienti normalizzati definiti nella $(3)$ soddisfano le disuguaglianze di Newton, espresse dalla seguente formula per ogni indice $k=1,\ldots,n-1:$

$$
c_k^2\geq c_{k-1}c_{k+1} \tag{4}
$$

Per dimostrare la $(4)$ cerchiamo una disuguaglianza tra un polinomio $Q$ e le sue prime due derivate, in quanto, scegliendo opportunamente $Q,$ i loro valori in zero ci permettono di ricavare i tre coefficienti consecutivi di $P$ che vogliamo confrontare. Definiamo quindi un polinomio $Q$ di grado $m\geq 2,$ con radici reali $r_1,\ldots,r_m$ contate con le rispettive molteplicità. Per ogni $x$ reale diverso dalle radici ricaviamo le seguenti identità:

$$
\begin{align}
\frac{Q'(x)}{Q(x)} &= \sum_{i=1}^{m}\frac{1}{x-r_i} \\[6pt]
\frac{Q''(x)}{Q(x)}-\left(\frac{Q'(x)}{Q(x)}\right)^2
&= -\sum_{i=1}^{m}\frac{1}{(x-r_i)^2} \tag{5}
\end{align}
$$

Applichiamo ora la disuguaglianza di Cauchy-Schwarz ai numeri $1/(x-r_i)$ e ai corrispondenti $m$ termini uguali a uno, ottenendo:

$$
\left(\sum_{i=1}^{m}\frac{1}{x-r_i}\right)^2
\leq m\sum_{i=1}^{m}\frac{1}{(x-r_i)^2} \tag{6}
$$

Sostituendo la $(5)$ nella $(6)$ e moltiplicando per $Q(x)^2,$ otteniamo:

$$
(m-1)Q'(x)^2\geq mQ(x)Q''(x) \tag{7}
$$

La $(7)$ vale anche quando $Q(x)=0,$ perché il membro destro si annulla e quello sinistro è un quadrato moltiplicato per il numero positivo $m-1.$ Ora, per usare la $(7)$ nel confronto tra i coefficienti di $P,$ scegliamo un polinomio $Q=P^{(k-1)},$ di grado $m=n-k+1$ che ha tutte le radici reali. Infatti, a ogni derivazione la molteplicità di ogni radice multipla diminuisce di uno e, per il teorema di Rolle, tra due radici distinte consecutive esiste almeno un punto in cui la derivata si annulla. Si ottengono così tutte le radici della derivata, e il ragionamento si ripete fino a $Q.$ Con questa scelta di $Q,$ possiamo valutare la $(7)$ in zero e isolare i tre coefficienti di $P.$ Dopo $j$ derivazioni, i termini di grado inferiore a $j$ scompaiono, il termine $a_jx^j$ diventa $j!a_j$ e quelli di grado superiore si annullano in zero, perciò si ha:

$$P^{(j)}(0)=j!a_j \tag{8}$$

Per applicare la $(7)$ conviene esprimere le derivate direttamente mediante i coefficienti normalizzati. Infatti, sostituendo $a_j=\binom{n}{j}c_j$ nella $(8),$ otteniamo $P^{(j)}(0)=\frac{n!}{(n-j)!}c_j.$ Per $j=k-1$ il fattore è $A=n!/m!,$ perché $n-(k-1)=m.$ Per i due ordini successivi il denominatore scende a $(m-1)!$ e poi a $(m-2)!,$ per cui:

$$
\begin{align}
Q(0) &= A c_{k-1} \\[6pt]
Q'(0) &= m A c_k \\[6pt]
Q''(0) &= m(m-1) A c_{k+1} \tag{9}
\end{align}
$$

Sostituiamo la $(9)$ nella $(7)$ valutata in zero ottenendo:

$$
(m-1)m^2 A^2 c_k^2 \geq (m-1)m^2 A^2 c_{k-1}c_{k+1} \tag{10}
$$

Poiché $m\geq 2$ e $A\gt 0,$ il fattore comune $(m-1)m^2A^2$ è positivo e quindi possiamo usarlo per dividere entrambi i membri della $(10),$ ottenendo $c_k^2\geq c_{k-1}c_{k+1},$ che dimostra la $(4)$ per ogni $k=1,\ldots,n-1.$

- - -

Vediamo ora come usare le disuguaglianze di Newton nella $(4)$ per escludere che un polinomio di terzo grado abbia tre radici reali a partire dai soli coefficienti. Consideriamo il seguente polinomio:

$$P(x)=x^3+bx^2+cx+d$$

I suoi coefficienti normalizzati, in ordine di potenza crescente, sono $d,c/3,b/3,1.$ Applicando la $(4)$ prima con $k=1$ e poi con $k=2,$ ricaviamo due condizioni necessarie affinché tutte e tre le radici siano reali:

$$
\begin{align}
c^2 &\geq 3bd \tag{11}\\[6pt]
b^2 &\geq 3c \tag{12}
\end{align}
$$

Consideriamo ad esempio questo polinomio:

$$P(x)=x^3-6x^2+13x-8 \tag{13}$$

Nella $(12)$ il membro sinistro vale $36$ e quello destro vale $39$ e il fatto che $36$ sia minore di $39$ basta a escludere che le tre radici del polinomio siano reali. Quindi, poiché il polinomio della $(13)$ è cubico e ha coefficienti reali, ha necessariamente una radice reale e due radici complesse coniugate.

Possiamo ora chiederci se le condizioni $(11)$ e $(12)$ siano sufficienti a garantire tre radici reali. Facciamo un esempio con il seguente polinomio:

$$x^3+1 \tag{14}$$

Nella $(14)$ abbiamo che $b=c=0$ e $d=1,$ quindi la $(11)$ e la $(12)$ si riducono a $0\geq 0,$ eppure l'equazione $x^3+1=0$ equivale a $x^3=-1,$ che ha una sola soluzione reale, $x=-1.$ Quindi possiamo concludere che le due condizioni di Newton, anche quando sono entrambe soddisfatte, non garantiscono che il polinomio, in questo caso di terzo grado, abbia tre radici reali.

## Somme simmetriche

La $(4)$ si può esprimere in modo alternativo attraverso quelle che sono definite somme simmetriche. In particolare, dati $n$ numeri reali $u_1,\ldots,u_n,$ indichiamo con $e_k$ la somma dei prodotti di $k$ termini con indici distinti e poniamo $e_0=1.$ Nello sviluppo del seguente prodotto, $e_k$ è il coefficiente di $x^{n-k}:$

$$
\prod_{i=1}^{n}(x+u_i)=\sum_{k=0}^{n}e_kx^{n-k} \tag{15}
$$

Nella $(15)$ ciascun coefficiente $e_k$ è la somma di $\binom{n}{k}$ prodotti. La loro media è il coefficiente normalizzato di $x^{n-k}:$

$$E_k=\frac{e_k}{\binom{n}{k}} \tag{16}$$

Il polinomio della $(15)$ ha radici reali $-u_i,$ quindi la $(4)$ per $1\leq k\leq n-1$ dà:

$$
E_k^2\geq E_{k-1}E_{k+1} \tag{17}
$$

Per tre numeri $u,v,w$ e $k=1,$ la $(17)$ confronta il quadrato della media aritmetica con la media dei prodotti a due a due. Poiché dalla $(16)$ segue che $E_0=1,$ la differenza tra i due membri è:

$$
\begin{align}
E_1^2-E_2
&=\left(\frac{u+v+w}{3}\right)^2-\frac{uv+uw+vw}{3} \\[6pt]
&=\frac{(u-v)^2+(u-w)^2+(v-w)^2}{18} \tag{18}
\end{align}
$$

I quadrati al numeratore della $(18)$ si annullano contemporaneamente quando $u=v=w,$ che è dunque il caso di uguaglianza.

> Per numeri positivi, dalle disuguaglianze di Newton seguono quelle di Maclaurin: $E_1\geq E_2^{1/2}\geq\cdots\geq E_n^{1/n}.$ Il primo termine è la media aritmetica dei numeri dati e l'ultimo è la loro media geometrica.
