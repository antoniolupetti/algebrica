---
title: Polynomials
source: https://algebrica.org/polynomials/
license: CC BY-NC 4.0
tags:
  - degree-of-a-polynomial
  - end-behavior
  - polynomial
  - polynomial-equation
  - polynomial-function
---

## Definizione

Un polinomio in una variabile a coefficienti reali è una somma finita di monomi e si può scrivere nella forma seguente:

$$P(x) = a_{n}x^{n}+a_{n-1}x^{n-1}+\dotsb +a_{1}x+a_{0} \tag{1}$$

Nella $(1)$ l'esponente $n$ è un intero non negativo e $a_0,a_1,\ldots,a_n\in\mathbb{R}$ sono i coefficienti del polinomio. Il coefficiente $a_0$ si chiama termine noto. Se $a_k\neq 0,$ il monomio $a_kx^k$ ha grado $k.$ Gli esponenti indicano la posizione dei coefficienti nella successione $(a_0,a_1,\ldots,a_n,0,0,\ldots)$ che identifica il polinomio, quindi due polinomi sono  uguali se e solo se, per ogni potenza di $x,$ i rispettivi coefficienti coincidono. Più in generale, i coefficienti di un polinomio possono appartenere a un campo arbitrario $\mathbb{F},$ quindi si indica con $\mathbb{F}[x]$ l'insieme di tutti i polinomi di $x$ a coefficienti in $\mathbb{F}$ (noi considereremo esclusivamente polinomi in $\mathbb{R}[x]).$ 

Il grado di un polinomio non nullo è il maggiore intero $k$ per cui $a_k\neq 0$ e si indica con $\deg P$ oppure $\deg P(x).$ Ad esempio, il seguente polinomio ha grado $3$ perché il maggior esponente che compare con coefficiente non nullo è $3:$

$$P(x) = 2x^3 - 5x^2 + 3x - 7$$

Nella $(1),$ se $P$ è non nullo, scegliamo $n$ in modo che $a_n\neq 0.$ In tal caso $n$ è il grado del polinomio e $a_n$ è il coefficiente direttivo. Un polinomio costante $P(x)=c$ con $c\neq 0$ ha grado zero. Per il polinomio nullo si pone per convenzione $\deg 0=-\infty.$ In generale, il grado pone vincoli alla forma del grafico di un polinomio. Ad esempio il grafico di un polinomio di primo grado è una retta della forma:

$$y = mx + q \tag{2}$$

Nella $(2)$ $m$ è il coefficiente angolare e $q$ è l'ordinata all'origine. Per esempio, l'equazione $y=2x+1$ ha il seguente grafio:

![IMG. 1](../svg/polynomials-1.svg)


Il grafico di un polinomio di secondo grado, invece, è una parabola della forma:

$$y = ax^2 + bx + c \tag{3}$$

Il segno di $a$ determina se la parabola ha concavità verso l'alto o verso il basso, i coefficienti $a$, $b$ e $c$ ne determinano il vertice e $c$ è l'ordinata all'origine. Ad esempio, il seguente grafico mostra la parabola $y=x^2+4x-4$ che ha concavità verso l'alto perché il coefficiente di $x^2$ è positivo.

![IMG. 2](../svg/polynomials-2.svg)


Il grafico di un polinomio di terzo grado, o cubico, è una curva cubica della forma:

$$y = ax^3 + bx^2 + cx + d  \tag{4}$$

Come vedremo più avanti, il segno di $a$ determina l'andamento della curva agli estremi e $d$ è l'ordinata all'origine. Per esempio, il grafico di $y=x^3-3x$ passa per l'origine e presenta un massimo locale in $A(-1,2)$ e un minimo locale in $B(1,-2):$

![IMG. 3](../svg/polynomials-4.svg)


Oltre che per il grado, possiamo classificare i polinomi in base al numero di termini non nulli che rimangono dopo aver sommato i monomi simili. Un polinomio con uno, due o tre termini si dice rispettivamente monomio, binomio o trinomio. Consideriamo ad esempio i seguenti polinomi:

$$
\begin{align}
&x^3 \tag{5} \\[6pt]
&x^3-3x \tag{6} \\[6pt]
&x^3-3x+2 \tag{7}
\end{align}
$$

Il polinomio della $(5)$ è un monomio, quello della $(6)$ è un binomio e l'ultimo nella $(7)$ un trinomio che hanno tutti grado tre perché in ciascuno il termine di grado massimo è $x^3.$

## Operazioni con i polinomi

Vediamo adesso alcune proprietà dei polinomi utili nelle operazioni delle espressioni che li coinvolgono. Partiamo dal considerare i seguenti polinomi:

$$
\begin{align}
P(x) &= \sum_{k=0}^{n} a_k x^k \\[6pt]
Q(x) &= \sum_{k=0}^{m} b_k x^k
\end{align}
$$

Per ottenere la somma o la differenza di due polinomi, sommiamo o sottraiamo i coefficienti delle stesse potenze di $x$:

$$(P \pm Q)(x) = \sum_{k=0}^{\max(n,m)} (a_k \pm b_k) x^k \tag{8}$$

Dalla $(8)$ segue che il grado della somma o della differenza non supera il maggiore dei gradi dei due polinomi:

$$\deg(P\pm Q)\leq\max(\deg P,\deg Q)$$

Il grado diminuisce solo se i due polinomi hanno lo stesso grado e i termini di grado massimo si annullano tra loro.

Consideriamo, per esempio, due polinomi di terzo grado a coefficienti reali:

$$
\begin{align}
P(x) &= 2x^3 - 3x + 1 \\[6pt]
Q(x) &= x^3 + 4x^2 + 5x - 6
\end{align}
$$

In $P(x)$ manca il termine di secondo grado ($a_2 = 0)$ e quindi, applicando la $(8)$ otteniamo:

$$
\begin{align}
(P + Q)(x) &= (2 + 1)x^3 + (0 + 4)x^2 + (-3 + 5)x + (1 - 6) \\[6pt]
&= 3x^3 + 4x^2 + 2x - 5
\end{align}
$$

Vediamo ora come si ottiene il prodotto di due polinomi sempre nella forma $(1).$ Quello che bisogna fare è moltiplicare ogni termine di $P$ per ciascun termine di $Q$ e poiché gli esponenti si sommano, il coefficiente di $x^k$ è la somma dei prodotti $a_j b_{k-j}.$ Quindi, considerando nulli i coefficienti oltre il grado massimo di ciascun polinomio, otteniamo:

$$(P \cdot Q)(x) = \sum_{k=0}^{n+m} \left( \sum_{j=0}^{k} a_j b_{k-j} \right) x^k \tag{9}$$

Quando entrambi i fattori sono diversi dal polinomio nullo, il grado del prodotto soddisfa la seguente identità

$$\deg(P \cdot Q) = \deg P + \deg Q \tag{10}$$ 
Consideriamo, per esempio, i seguenti polinomi di primo e di secondo grado:

$$
\begin{align}
P(x) &= x + 2 \\[6pt]
Q(x) &= x^2 + 3x + 1
\end{align}
$$

Applicando la proprietà distributiva e sommando i monomi simili, otteniamo:

$$
\begin{align}
(P \cdot Q)(x) &= x(x^2 + 3x + 1) + 2(x^2 + 3x + 1) \\[6pt]
&= x^3 + 3x^2 + x + 2x^2 + 6x + 2 \\[6pt]
&= x^3 + 5x^2 + 7x + 2
\end{align}
$$

Analizziamo adesso il caso della divisione di un polinomio $P$ per un polinomio non nullo $D.$ Tipicamente possiamo scrivere $P$ come somma di un multiplo di $D$ e di un resto in modo che esiste un'unica coppia di polinomi $Q$ e $R,$ rispettivamente quoziente e resto, tale che:

$$P(x) = D(x)Q(x) + R(x) \tag{11}$$

Il resto $R$ può essere nullo oppure ha grado strettamente minore di quello del divisore $D.$ Inoltre, per ogni $x$ tale che $D(x)\neq 0,$ dividendo entrambi i membri della $(11)$ per $D(x)$ otteniamo la seguente espressione della funzione razionale:

$$\frac{P(x)}{D(x)} = Q(x) + \frac{R(x)}{D(x)} \tag{12}$$

La voce sulla divisione tra polinomi contiene un'illustrazione dettagliata del procedimento per calcolare il quoziente e il resto della $(11)$ e della $(12)$.

## Comportamento all'infinito

Nei grafici precedenti, i due rami della parabola sono rivolti verso l'alto, mentre la cubica scende a sinistra e sale a destra. Per spiegare questa differenza basta considerare il termine di grado massimo $a_nx^n$ del polinomio $(1).$ Infatti, per ogni $k\lt n,$ il rapporto tra $a_kx^k$ e $a_nx^n$ tende a zero:

$$\lim_{|x|\to\infty}\frac{a_kx^k}{a_nx^n}=\lim_{|x|\to\infty}\frac{a_k}{a_nx^{n-k}}=0 \tag{13}$$

Se $n$ è pari e positivo, $x^n$ tende a $+\infty$ in entrambe le direzioni mentre se $n$ è dispari, $x^n$ tende a $-\infty$ a sinistra e a $+\infty$ a destra. Quando il coefficiente direttivo è negativo, questo inverte i segni di entrambi i limiti. La tabella riassume i quattro casi per $n\geq 1.$

| Grado $n$ | $a_n$ | $x \to -\infty$ | $x \to +\infty$ | Direzione | Andamento agli estremi |
|---|---|---|---|---|---|
| pari | $>0$ | $+\infty$ | $+\infty$ | uguale | $\nwarrow$ $\nearrow$ |
| pari | $<0$ | $-\infty$ | $-\infty$ | uguale | $\swarrow$ $\searrow$ |
| dispari | $>0$ | $-\infty$ | $+\infty$ | opposta | $\swarrow$ $\nearrow$ |
| dispari | $<0$ | $+\infty$ | $-\infty$ | opposta | $\nwarrow$ $\searrow$ |

Come esempio del caso descritto nella prima riga della tabella, consideriamo il seguente polinomio:

$$P(x)=x^4-4x^2+3$$

Poiché il grado è pari e il coefficiente direttivo è positivo, $P(x)$ tende a $+\infty$ sia per $x\to-\infty$ sia per $x\to+\infty.$ Come si vede dal grafico, tra i due minimi la curva presenta un massimo locale.

![IMG. 4](../svg/polynomials-5.svg)

| Grado $n$ | $a_n$ | $x \to -\infty$ | $x \to +\infty$ | Direzione | Andamento agli estremi |
|---|---|---|---|---|---|
| pari | $\gt 0$ | $+\infty$ | $+\infty$ | uguale | $\nwarrow$ $\nearrow$ |

Passiamo ora al caso della terza riga della tabella iniziale e consideriamo il polinomio:

$$Q(x)=x^3+5x^2+5x+1$$

Questo polinomio ha grado dispari e coefficiente direttivo positivo, quindi tende a $-\infty$ per $x\to-\infty$ e a $+\infty$ per $x\to+\infty$.

![IMG. 5](../svg/polynomials-3.svg)

| Grado $n$ | $a_n$ | $x \to -\infty$ | $x \to +\infty$ | Direzione | Andamento agli estremi |
|---|---|---|---|---|---|
| dispari | $>0$ | $-\infty$ | $+\infty$ | opposta | $\swarrow$ $\nearrow$ |


Ogni polinomio di grado dispari con coefficiente direttivo positivo ha questo andamento, verso il basso a sinistra e verso l'alto a destra. Il grado e il coefficiente direttivo determinano i due limiti all'infinito perché $a_nx^n$ domina tutti i termini di grado inferiore al crescere di $|x|$.
