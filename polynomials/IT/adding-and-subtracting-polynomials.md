---
title: Adding and Subtracting Polynomials
source: https://algebrica.org/adding-and-subtracting-polynomials/
license: CC BY-NC 4.0
tags:
  - addition-of-polynomials
  - multivariate-polynomial
  - polynomial
  - polynomial-ring
  - subtraction-of-polynomials
---

## Definizione

Consideriamo due polinomi $P(x)$ e $Q(x)$ nella seguente forma:

$$
\begin{align}
P(x) &= \sum_{k=0}^{n} a_k x^k \notag \\[6pt]
Q(x) &= \sum_{k=0}^{m} b_k x^k \tag{1}
\end{align}
$$

Poniamo $a_k=0$ per $k \gt n$ e $b_k=0$ per $k \gt m.$ La somma e la differenza dei polinomi della $(1)$ si ottengono rispettivamente sommando e sottraendo i coefficienti dei termini di uguale grado:

$$ \tag{2}
P(x) \pm Q(x) = \sum_{k=0}^{\max(n,m)} (a_k \pm b_k) x^k
$$

Se $\deg P=n$ e $\deg Q=m,$ nella $(2)$ non compaiono potenze di $x$ con esponente superiore a $\max\{n,m\}.$ Ne segue che:

$$ \tag{3}
\deg\bigl(P(x) \pm Q(x)\bigr) \leq \max\{n,m\}
$$

Se tutti i coefficienti si annullano, il risultato è il polinomio nullo, per il quale si pone $\deg 0=-\infty.$

Per applicare la $(2)$ conviene disporre i polinomi in colonna, allineando i termini di uguale grado. Nell'esempio seguente esplicitiamo i coefficienti nulli di $x^2$ in $P(x)$ e di $x$ in $Q(x)$:

$$
\begin{align}
P(x) &= 4x^3 &&+ 0x^2 &&+ 2x &&- 7 \notag \\[6pt]
Q(x) &= x^3 &&- 5x^2 &&+ 0x &&+ 3 \tag{4}
\end{align}
$$

Sommando i coefficienti di ciascuna colonna della $(4)$ otteniamo:

$$
\begin{align}
P(x) + Q(x)
  &= (4+1)x^3 + (0-5)x^2 + (2+0)x + (-7+3) \notag \\[6pt]
  &= 5x^3 - 5x^2 + 2x - 4 \tag{5}
\end{align}
$$

Per calcolare la differenza, sommiamo ai coefficienti di $P(x)$ gli opposti dei corrispondenti coefficienti di $Q(x)$:

$$
\begin{align}
P(x) - Q(x)
  &= (4-1)x^3 + (0+5)x^2 + (2-0)x + (-7-3) \notag \\[6pt]
  &= 3x^3 + 5x^2 + 2x - 10 \tag{6}
\end{align}
$$

Nella $(5)$ e nella $(6)$ i coefficienti di $x^3$ sono rispettivamente $5$ e $3.$ La somma e la differenza hanno quindi entrambe grado $3,$ e nella $(3)$ vale l'uguaglianza.

## Proprietà algebriche

Sia $R$ un anello e sia $R[x]$ l'anello dei polinomi nell'incognita $x$ a coefficienti in $R.$ Poiché nella $(2)$ si sommano i coefficienti delle stesse potenze di $x,$ l'addizione in $R[x]$ eredita da $R$ la proprietà commutativa $(7)$ e quella associativa $(8).$ Per ogni $P,Q,S \in R[x]$ si ha quindi:

$$
\begin{align}
P+Q &= Q+P \tag{7} \\[6pt]
(P+Q)+S &= P+(Q+S) \tag{8}
\end{align}
$$

Il polinomio nullo è l'elemento neutro della somma e l'opposto di $P$ si ottiene cambiando il segno di ciascun coefficiente. Infatti, per il polinomio $P$ della $(1)$ si ha:

$$
\begin{align}
P+0 &= P \tag{9} \\[6pt]
P+(-P) &= \sum_{k=0}^{n} \bigl(a_k+(-a_k)\bigr)x^k = 0 \tag{10}
\end{align}
$$

Per le proprietà dalla $(7)$ alla $(10),$ l'insieme $R[x]$ è un gruppo abeliano rispetto all'addizione. La sottrazione si definisce come addizione dell'opposto:

$$
P-Q = P+(-Q) \tag{11}
$$

In generale la sottrazione non è né commutativa né associativa. Per esempio, applicando la $(11)$ nell'anello $\mathbb{Z}[x]$ dei polinomi in $x$ a coefficienti interi, si ottiene:

$$
\begin{align}
2x-x &= x \neq -x = x-2x \tag{12} \\[6pt]
(x-1)-1 &= x-2 \neq x = x-(1-1) \tag{13}
\end{align}
$$

Le disuguaglianze $(12)$ e $(13)$ dipendono dal fatto che in $\mathbb{Z}$ si ha $1 \neq -1.$ Se invece ogni elemento di $R$ coincide con il proprio opposto, allora $-Q=Q$ e dalla $(11)$ segue che $P-Q=P+Q.$ In questo caso anche la sottrazione è commutativa e associativa.

La moltiplicazione, infine, è distributiva rispetto all'addizione sia a sinistra sia a destra:

$$
\begin{align}
P(Q+S) &= PQ+PS \tag{14} \\[6pt]
(P+Q)S &= PS+QS \tag{15}
\end{align}
$$

Se $R$ è commutativo, anche il prodotto in $R[x]$ è commutativo. Scambiando l'ordine dei fattori, si passa dalla distributività a sinistra $(14)$ a quella a destra $(15)$ e viceversa.

## Polinomi in più incognite

Vediamo adesso cosa accade nel caso di polinomi in più incognite, ricordando che due monomi sono simili se e solo se ciascuna incognita ha lo stesso esponente in entrambi. Per estendere la $(2)$ a $n$ incognite, raccogliamo gli esponenti, tutti interi non negativi, in una $n$-upla $\alpha=(\alpha_1,\dots,\alpha_n),$ detta multi-indice, e scriviamo:

$$
x^\alpha = x_1^{\alpha_1}\cdots x_n^{\alpha_n} \tag{16}
$$

Consideriamo un anello commutativo $R$ e i polinomi $P,Q \in R[x_1,\dots,x_n].$ Per confrontare i coefficienti dei monomi simili, dobbiamo riunire in un unico insieme finito $I$ i multi-indici che compaiono in almeno uno dei due polinomi. Assegnando il coefficiente zero ai termini mancanti, possiamo scrivere entrambi i polinomi con la notazione della $(16)$:

$$
\begin{align}
P &= \sum_{\alpha\in I} a_\alpha x^\alpha \notag \\[6pt]
Q &= \sum_{\alpha\in I} b_\alpha x^\alpha \tag{17}
\end{align}
$$

Poiché le due somme nella $(17)$ sono estese allo stesso insieme $I,$ possiamo sommare o sottrarre i coefficienti corrispondenti a ciascun multi-indice e ottenere:

$$
P \pm Q = \sum_{\alpha\in I} (a_\alpha \pm b_\alpha)x^\alpha \tag{18}
$$

Poiché nella $(18)$ si opera sui singoli coefficienti di $R,$ le proprietà dalla $(7)$ alla $(10)$ valgono anche per i polinomi in più incognite. Applichiamo la $(18)$ alla somma di due polinomi in $x$ e $y$:

$$
\begin{align}
P(x,y) &= 3x^2y + 2xy - y^2 + 4 \notag \\[6pt]
Q(x,y) &= x^2y - xy + 5y^2 - 1 \tag{19}
\end{align}
$$

Nella $(19)$ i termini $xy$ e $y^2$ hanno lo stesso grado, ma corrispondono ai multi-indici $(1,1)$ e $(0,2).$ Teniamo quindi distinti i due termini e otteniamo:

$$
\begin{align}
P+Q &= (3+1)x^2y + (2-1)xy + (-1+5)y^2 + (4-1) \notag \\[6pt]
    &= 4x^2y + xy + 4y^2 + 3
\end{align}
$$

## Esempi

Consideriamo i seguenti polinomi di secondo grado e sommiamoli:

$$
\begin{align}
P(x) &= x^2 + 3x - 1 \notag \\[6pt]
Q(x) &= 2x^2 - x + 5 \notag
\end{align}
$$

Sommando i coefficienti dei termini di uguale grado secondo la $(2)$ otteniamo:

$$
\begin{align}
P(x)+Q(x) &= (1+2)x^2 + (3-1)x + (-1+5) \notag \\[6pt]
          &= 3x^2 + 2x + 4
\end{align}
$$

Consideriamo ora due polinomi con lo stesso coefficiente di $x^2$ e calcoliamo la differenza:

$$
\begin{align}
P(x) &= 2x^2 + 3x - 1 \notag \\[6pt]
Q(x) &= 2x^2 - x + 5 \notag
\end{align}
$$

Nella differenza si elidono i termini di secondo grado, quindi la disuguaglianza $(3)$ è stretta:

$$
\begin{align}
P(x)-Q(x) &= (2-2)x^2 + (3+1)x + (-1-5) \notag \\[6pt]
          &= 4x - 6
\end{align}
$$

Consideriamo ora due polinomi di grado diverso e sommiamoli:

$$
\begin{align}
P(x) &= x^2 + 3x - 1 \notag \\[6pt]
Q(x) &= 2x^4 - x + 5 \notag
\end{align}
$$

Raggruppando i termini di primo grado e quelli costanti otteniamo:

$$
\begin{align}
P(x)+Q(x) &= 2x^4 + x^2 + (3-1)x + (-1+5) \notag \\[6pt]
          &= 2x^4 + x^2 + 2x + 4
\end{align}
$$

Consideriamo ora i seguenti polinomi in due incognite:

$$
\begin{align}
P(x,y) &= x^2 + 2xy - y \notag \\[6pt]
Q(x,y) &= -x^2 + 2xy + y \notag
\end{align}
$$

Applicando la $(18)$ alla somma e alla differenza otteniamo:

$$
\begin{align}
P+Q &= (1-1)x^2 + (2+2)xy + (-1+1)y \\[6pt]
    &= 4xy \\[6pt]
P-Q &= (1+1)x^2 + (2-2)xy + (-1-1)y \\[6pt]
    &= 2x^2 - 2y
\end{align}
$$

Consideriamo infine due polinomi in tre incognite:

$$
\begin{align}
P(x,y,z) &= xyz + 2xz - yz \notag \\[6pt]
Q(x,y,z) &= xyz + 2xy + yz \notag
\end{align}
$$

Raggruppando i termini simili otteniamo rispettivamente la somma e la differenza:

$$
\begin{align}
P+Q &= (1+1)xyz + 2xz + 2xy + (-1+1)yz \\[6pt]
    &= 2xyz + 2xz + 2xy \\[6pt]
P-Q &= (1-1)xyz + 2xz - 2xy + (-1-1)yz \\[6pt]
    &= 2xz - 2xy - 2yz
\end{align}
$$
