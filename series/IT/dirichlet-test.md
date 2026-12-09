---
title: Dirichlet's Test
source: https://algebrica.org/dirichlet-test/
license: CC BY-NC 4.0
tags:
  - convergence
  - dirichlet-test
  - partial-sums
  - series
  - summation-by-parts
---

## Enunciato del criterio di Dirichlet

Il criterio di Dirichlet consente di stabilire la convergenza di una serie della seguente forma:

$$\sum a_n b_n \tag{1}$$

Si applica quando le somme parziali dei coefficienti $a_n$ sono limitate e i pesi $b_n$ decrescono a zero. Il criterio vale quindi anche per serie in cui il segno cambia senza seguire l'alternanza richiesta dal criterio di Leibniz. Per descrivere il criterio, consideriamo due successioni reali $(a_n)$ e $(b_n)$ e indichiamo con $A_n$ la somma dei primi $n$ termini di $(a_n).$ Supponiamo che per ogni $n\geq 1$ valga la seguente condizione:

$$b_n \geq b_{n+1}\geq 0 \tag{2}$$

Supponiamo inoltre che $b_n$ tenda a zero:

$$\lim_{n\to\infty}b_n = 0 \tag{3}$$

Supponiamo infine che esista una costante $M\gt 0$ tale che, per ogni $n\geq 1,$ valga la seguente disuguaglianza:

$$|A_n| = \left|\sum_{k=1}^{n}a_k\right|\leq M \tag{4}$$

Il criterio di Dirichlet afferma che, sotto le ipotesi $(2),$ $(3)$ e $(4),$ la seguente serie converge:

$$
\begin{align}
\sum_{n=1}^{\infty}a_n b_n \tag{5}
\end{align}
$$

Applichiamo il criterio di Dirichlet a una serie i cui termini hanno lo stesso valore assoluto di quelli della serie armonica, ma nella quale a due termini positivi seguono sempre due termini negativi:

$$
\begin{align}
1+\frac12-\frac13-\frac14+\frac15+\frac16-\frac17-\frac18+\cdots \tag{6}
\end{align}
$$

Prendendo il valore assoluto di ciascun termine della $(6)$ otteniamo la successione dei pesi, fatta in questo modo:

$$
\begin{align}
(b_n)_{n\geq 1}
&=\left(|1|,\left|\frac12\right|,\left|-\frac13\right|,\left|-\frac14\right|,\ldots\right) \notag \\[6pt]
&=\left(1,\frac12,\frac13,\frac14,\ldots\right) \tag{7}
\end{align}
$$

Dalla $(7)$ segue che $b_n=1/n$ decresce a zero e poiché nella $(6)$ il segno cambia ogni due termini, non possiamo usare il criterio di Leibniz. In questi casi ci viene in soccorso il criterio di Dirichlet, grazie al quale prendiamo come coefficienti $a_n$ i segni $+1,+1,-1,-1$ che si ripetono. Calcoliamo le prime quattro somme parziali:

$$
\begin{align}
A_1 &= 1 \notag \\[6pt]
A_2 &= 1+1=2 \notag \\[6pt]
A_3 &= 1+1-1=1 \notag \\[6pt]
A_4 &= 1+1-1-1=0 \tag{8}
\end{align}
$$

Poiché ogni gruppo di quattro coefficienti consecutivi ha somma nulla, le somme parziali ripetono i valori della $(8)$ nello stesso ordine. Vale dunque la $(4)$ con $M=2$ e poiché i pesi $b_n=1/n$ soddisfano le condizioni $(2)$ e $(3),$ il criterio di Dirichlet garantisce la convergenza della $(6).$

- - -

Per dimostrare il criterio di Dirichlet, dobbiamo applicare il criterio di Cauchy alla serie $(5)$ e mostrare che, scegliendo un valore $p$ abbastanza grande, per ogni $q\geq p$ possiamo rendere arbitrariamente piccolo il seguente valore assoluto:
$$\left|\sum_{k=p}^{q}a_k b_k\right|$$

Per prima cosa fissiamo $p$ e, per $k\geq p,$ indichiamo con $C_k$ la somma dei termini di $(a_n)$ a partire dall'indice $p$ fino all'indice $k.$ Ponendo $A_0=0$ e $C_{p-1}=0,$ dalla $(4)$ ricaviamo:

$$
\begin{align}
C_k &= \sum_{j=p}^{k}a_j=A_k-A_{p-1} \notag \\[6pt]
|C_k| &\leq |A_k|+|A_{p-1}|\leq 2M \tag{9}
\end{align}
$$

Per utilizzare la $(9)$ nella somma dei prodotti, scriviamo ciascun termine $a_k$ come differenza $C_k-C_{k-1}.$ Separando le due somme e cambiando indice nella seconda, otteniamo la seguente formula:

$$
\begin{align}
\sum_{k=p}^{q}a_k b_k
&=\sum_{k=p}^{q}C_k b_k-\sum_{k=p-1}^{q-1}C_k b_{k+1} \notag \\[6pt]
&=C_q b_q+\sum_{k=p}^{q-1}C_k(b_k-b_{k+1}) \tag{10}
\end{align}
$$

Nella $(10)$ il termine con indice $p-1$ si annulla perché $C_{p-1}=0,$ mentre per $p\leq k\lt q$ i due termini contenenti $C_k$ si raccolgono in $C_k(b_k-b_{k+1}).$ Per la $(2)$ sia $b_q$ sia le differenze $b_k-b_{k+1}$ sono non negativi e quindi, applicando la disuguaglianza triangolare e usando la disuguaglianza $|C_k|\leq 2M$ della $(9),$ otteniamo:

$$
\begin{align}
\left|\sum_{k=p}^{q}a_k b_k\right|
&\leq 2M\left(b_q+\sum_{k=p}^{q-1}(b_k-b_{k+1})\right) \notag \\[6pt]
&=2M(b_q+b_p-b_q)=2M b_p \tag{11}
\end{align}
$$

Nella $(11)$ la somma delle differenze è telescopica e vale $b_p-b_q.$ Aggiungendo $b_q$ rimane $b_p,$ da cui la stima $2M b_p.$ Dato $\varepsilon\gt 0,$ per la $(3)$ possiamo scegliere $N$ tale che $2M b_p\lt\varepsilon$ per ogni $p\geq N.$ La $(11)$ garantisce allora che il valore assoluto della somma da $p$ a $q$ è minore di $\varepsilon$ per ogni $q\geq p\geq N.$ Quindi, per il criterio di Cauchy la serie $(5)$ converge e la dimostrazione è conclusa.

## Stima del resto

Vediamo ora quale informazione fornisce la $(11)$ sull'errore che commettiamo arrestando la somma al termine di indice $n.$ Indichiamo con $S$ la somma della serie e con $S_n$ la sua somma parziale e poniamo $p=n+1$ nella $(11),$ passando poi al seguente limite:

$$
\begin{align}
|S-S_n|
&=\lim_{q\to\infty}\left|\sum_{k=n+1}^{q}a_k b_k\right|
\leq 2M b_{n+1} \tag{12}
\end{align}
$$

Otteniamo una costante $2M$ che deriva dalla stima delle somme $C_k$ nella $(9).$ Se conosciamo più precisamente il comportamento dei coefficienti, possiamo ottenere un limite superiore più piccolo. Vediamo come questo accade per una serie a segni alterni, ponendo:

$$a_k=(-1)^{k-1}$$

Qualunque sia l'indice iniziale $p,$ in un gruppo di lunghezza pari i segni si cancellano a coppie, mentre in un gruppo di lunghezza dispari rimane soltanto il primo segno. Ne segue che $|C_k|\leq 1$ per ogni $k\geq p.$ Quando i pesi $b_k$ soddisfano le condizioni $(2)$ e $(3),$ il criterio di Dirichlet dà quindi la convergenza della serie alternata. Inoltre, usando $1$ al posto di $2M$ nella $(11)$ e passando al limite come nella $(12),$ otteniamo:

$$
\begin{align}
\left|S-\sum_{k=1}^{n}(-1)^{k-1}b_k\right|\leq b_{n+1} \tag{13}
\end{align}
$$

La stima del resto di Leibniz $(13)$ mostra che l'errore non supera il valore assoluto del primo termine omesso.

## Esempio

Dimostriamo con il criterio di Dirichlet che la seguente serie converge:

$$
\begin{align}
\sum_{n=1}^{\infty}\frac{\sin n}{n} \tag{14}
\end{align}
$$

La $(14)$ è nella forma $(5)$ e poniamo dunque:

$$
\begin{align}
a_n &= \sin n \notag \\[6pt]
b_n &= \frac{1}{n} \notag
\end{align}
$$

Poiché i pesi $1/n$ sono positivi e decrescono a zero, le condizioni $(2)$ e $(3)$ sono soddisfatte. Bisogna ora verificare che le somme parziali soddisfino la $(4):$

$$A_n=\sum_{k=1}^{n}\sin k$$

Per calcolare $A_n,$ scriviamo il seno come differenza di due coseni usando le formule trigonometriche di addizione e sottrazione:

$$
\begin{align}
2\sin\left(\tfrac12\right)\sin k
&=\cos\left(k-\tfrac12\right)-\cos\left(k+\tfrac12\right) \tag{15}
\end{align}
$$

Sommando la $(15)$ per $k$ da $1$ a $n,$ il coseno che compare con segno negativo per l'indice $k$ si cancella con quello che compare con segno positivo per l'indice successivo e rimangono quindi soltanto il primo e l'ultimo elemento:

$$
\begin{align}
2\sin\left(\tfrac12\right)A_n
&=\cos\left(\tfrac12\right)-\cos\left(n+\tfrac12\right) \tag{16}
\end{align}
$$

Poiché ogni coseno ha valore assoluto al più uguale a $1$ e $\sin(1/2)\gt 0,$ dalla $(16)$ otteniamo:

$$
\begin{align}
|A_n| &\leq \frac{2}{2\sin(1/2)}
       =\frac{1}{\sin(1/2)} \tag{17}
\end{align}
$$

Il limite superiore nella $(17)$ è indipendente da $n,$ quindi vale anche la $(4)$ e pertanto la serie $(14)$ converge.
