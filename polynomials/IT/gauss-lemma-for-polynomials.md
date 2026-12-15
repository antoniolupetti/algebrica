---
title: Gauss's Lemma for Polynomials
source: https://algebrica.org/gauss-lemma-for-polynomials/
license: CC BY-NC 4.0
tags:
  - gauss-lemma
  - integer-polynomial
  - irreducible-polynomial
  - polynomial-content
  - polynomial-factorization
  - primitive-polynomial
---

## Definizione

Il lemma di Gauss afferma che il prodotto di due polinomi primitivi a coefficienti interi è primitivo. Un polinomio non nullo a coefficienti interi si dice primitivo se il massimo comune divisore dei suoi coefficienti è $1.$ In generale, il massimo comune divisore positivo dei coefficienti di un polinomio non nullo $A\in\mathbb{Z}[x]$ si chiama contenuto di $A$ e si indica con $c(A).$ Dividendo tutti i coefficienti per $c(A)$ otteniamo un polinomio primitivo $A_0,$ detto parte primitiva di $A$ (da non confondersi con le funzioni primitive nei problemi di integrazione). Ad esempio, poiché il massimo comune divisore di $12,$ $10$ e $2$ è $2,$ possiamo scrivere:

$$
\begin{align}
A(x) &= 12x^2+10x+2 \notag \\[6pt]
     &= 2(6x^2+5x+1) \tag{1}
\end{align}
$$

Nella $(1)$ il contenuto è $2$ e la parte primitiva è $6x^2+5x+1.$ Per dimostrare il lemma, consideriamo $A$ e $B$ due polinomi primitivi in $\mathbb{Z}[x]$ (ricordiamo che $\mathbb{Z}[x]$ è l'anello dei polinomi nella variabile $x$ a coefficienti interi). Supponiamo per assurdo che $c(AB)\gt 1.$ In questo caso esisterebbe un numero primo $p$ che divide $c(AB)$ e quindi tutti i coefficienti di $AB.$ Riduciamo ora i coefficienti dei due polinomi modulo $p,$ cioè sostituiamo a ciascun coefficiente la sua classe di resto nel campo $\mathbb{F}_p.$ Poiché $A$ e $B$ sono primitivi, ciascuno ha almeno un coefficiente non divisibile per $p$ e le loro riduzioni, che indichiamo con $\overline{A}$ e $\overline{B},$ sono quindi entrambe non nulle. Poiché la riduzione modulo $p$ conserva somme e prodotti, per ipotesi abbiamo:

$$
\begin{align}
\overline{A}\overline{B} &= \overline{AB}=0 \tag{2}
\end{align}
$$

La $(2)$ è impossibile perché il prodotto dei coefficienti direttivi di $\overline{A}$ e $\overline{B}$ è diverso da zero in $\mathbb{F}_p$ e quindi nessun primo divide tutti i coefficienti di $AB,$ dimostrando il lemma. Il lemma permette di calcolare il contenuto del prodotto anche quando i due polinomi non sono necessariamente primitivi. Per due polinomi non nulli a coefficienti interi $A$ e $B$ otteniamo:

$$
\begin{align}
AB &= (c(A)A_0)(c(B)B_0)=c(A)c(B)A_0B_0 \tag{3}
\end{align}
$$

Per il lemma di Gauss, $A_0B_0$ è primitivo, quindi $c(AB)=c(A)c(B).$ Consideriamo, ad esempio, i seguenti polinomi primitivi:

$$
\begin{align}
A(x) &= 2x+3 \notag \\[6pt]
B(x) &= 3x+2 \notag
\end{align}
$$

Per il lemma di Gauss sappiamo, ancora prima di eseguire la moltiplicazione, che il loro prodotto sarà un polinomio primitivo e infatti si ottiene:

$$(2x+3)(3x+2)=6x^2+13x+6 \tag{4}$$

Nella $(4)$ Il massimo comune divisore di $6,$ $13$ e $6$ è $1,$ quindi il prodotto $6x^2+13x+6$ è primitivo.

- - -

Per studiare la fattorizzazione di un polinomio a coefficienti interi è spesso conveniente lavorare con coefficienti razionali, poiché in $\mathbb{Q}[x]$ possiamo eseguire la divisione euclidea per qualsiasi polinomio non nullo. Occorre però stabilire se, passando da $\mathbb{Z}$ a $\mathbb{Q},$ un polinomio primitivo irriducibile possa diventare riducibile. In questo caso, proprio il lemma di Gauss permette di escludere questa possibilità. Possiamo infatti dimostrare che un polinomio primitivo $P$ di grado positivo è irriducibile in $\mathbb{Z}[x]$ se e solo se è irriducibile in $\mathbb{Q}[x].$

Partiamo dal considerare che in $\mathbb{Z}[x]$ le sole unità sono $1$ e $-1.$ Poiché $P$ è primitivo, nessun'altra costante intera divide $P,$ quindi una scomposizione non banale in $\mathbb{Z}[x]$ ha due fattori di grado positivo e vale anche in $\mathbb{Q}[x].$ Viceversa, supponiamo che $P=FG,$ con $F$ e $G$ di grado positivo a coefficienti razionali e scegliamo due interi positivi $m$ e $n$ che eliminano i denominatori di $F$ e di $G.$ Ponendo $A=mF$ e $B=nG,$ dalla $(3)$ otteniamo:

$$
\begin{align}
mnP &= AB=c(A)c(B)A_0B_0 \tag{4}
\end{align}
$$

Poiché $P$ e $A_0B_0$ sono primitivi, confrontando i contenuti nella $(4)$ ricaviamo:

$$mn=c(A)c(B) \tag{5}$$

A questo punto, dividendo la $(4)$ per $mn$ e usando la $(5)$ otteniamo $P=A_0B_0,$ con entrambi i fattori a coefficienti interi e dello stesso grado di $F$ e $G$ e questo conclude la dimostrazione dell'equivalenza.

Applichiamo il procedimento appena descritto alla parte primitiva della $(1).$ Per determinarne le radici risolviamo l'equazione:

$$6x^2+5x+1=0$$

Dalla formula risolutiva delle equazioni di secondo grado otteniamo:

$$
\begin{align}
x_{1,2} &= \frac{-5\pm\sqrt{5^2-4\cdot 6\cdot 1}}{2\cdot 6} \notag \\[6pt]
        &= \frac{-5\pm 1}{12} \tag{6}
\end{align}
$$

Le soluzioni sono:

$$
\begin{align}
x_1 &= -\frac{4}{12}=-\frac{1}{3} \notag \\[6pt]
x_2 &= -\frac{6}{12}=-\frac{1}{2} \tag{7}
\end{align}
$$

A ciascuna radice $x_i$ della $(7)$ corrisponde il fattore monico $x-x_i,$ quindi i due fattori sono:

$$
\begin{align}
x-x_1 &= x+\frac{1}{3} \notag \\[6pt]
x-x_2 &= x+\frac{1}{2} \tag{8}
\end{align}
$$

Poiché il coefficiente direttivo $6$ è il prodotto dei due denominatori, possiamo utilizzarlo per ottenere una scomposizione in $\mathbb{Z}[x]$ nel seguente modo:

$$
\begin{align}
6x^2+5x+1 &= 6\left(x+\frac{1}{3}\right)\left(x+\frac{1}{2}\right) \notag \\[6pt]
           &= (3x+1)(2x+1) \tag{9}
\end{align}
$$

I fattori $3x+1$ e $2x+1$ sono dunque irriducibili in $\mathbb{Q}[x]$ perché hanno grado uno. Poiché sono primitivi, sono irriducibili anche in $\mathbb{Z}[x].$
