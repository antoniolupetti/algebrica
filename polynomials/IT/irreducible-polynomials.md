---
title: Irreducible Polynomials
source: https://algebrica.org/irreducible-polynomials/
license: CC BY-NC 4.0
tags:
  - coefficient-field
  - factor-theorem
  - irreducible-polynomial
  - polynomial-factorization
  - polynomial-root
---

## Definizione

Un polinomio $P(x)$ di grado positivo a coefficienti in un campo $\mathbb{F}$ si dice irriducibile su $\mathbb{F}$ se non può essere scritto come prodotto di due polinomi di grado positivo a coefficienti nello stesso campo. L'ipotesi di appartenenza allo stesso campo si basa sulla seguente ragione. Consideriamo ad esempio il seguente polinomio:

$$2x^2-1 \tag{1}$$

Sappiamo che per scomporre un polinomio di secondo grado occorrono due fattori di primo grado in quanto i gradi dei fattori si sommano. Se entrambi i fattori avessero coefficienti razionali, anche le radici di $2x^2-1$ sarebbero razionali. Se però risolviamo l'equazione $2x^2-1=0$ otteniamo due radici irrazionali:

$$x_{1,2}=\pm\frac{\sqrt{2}}{2}\tag{2}$$

Il polinomio della $(1)$ è quindi irriducibile su $\mathbb{Q},$ mentre su $\mathbb{R}$ ammette la seguente scomposizione:

$$
\begin{align}
2x^2-1 &= 2\left(x-\frac{\sqrt{2}}{2}\right)\left(x+\frac{\sqrt{2}}{2}\right) \tag{3}
\end{align}
$$

La scomposizione $(3)$ è completa perché ogni polinomio di primo grado è irriducibile. Infatti, il prodotto di due polinomi di grado positivo ha grado almeno $2.$ Dimostriamo ora che un polinomio di secondo o di terzo grado è irriducibile su $\mathbb{F}$ se e solo se non ha radici in $\mathbb{F}.$ Se $r\in\mathbb{F}$ è una radice di $P,$ per il teorema del fattore visto nella voce sulla divisione tra polinomi possiamo scrivere:

$$
\begin{align}
P(x) &= (x-r)Q(x) \tag{4}
\end{align}
$$

Poiché nella $(4)$ il quoziente $Q$ ha grado $\deg P-1,$ entrambi i fattori hanno grado positivo e quindi $P$ è riducibile. Viceversa, se $P$ è riducibile, almeno uno dei due fattori deve essere di primo grado. Infatti, se entrambi avessero grado almeno $2,$ si avrebbe $\deg P\geq 2+2=4,$ contro l'ipotesi. Il fattore di primo grado ha la forma $ax+b$ con $a\neq 0,$ per cui $-b/a$ è una radice di $P$ in $\mathbb{F}.$ Applichiamo il criterio che abbiamo appena dimostrato al seguente polinomio:

$$x^3-2 \tag{5}$$

Per il teorema delle radici razionali, poiché il coefficiente direttivo della $(5)$ è $1,$ le sole radici razionali possibili sono i divisori interi di $-2,$ cioè $1,-1,2$ e $-2,$ ma nessuno di questi numeri elevato al cubo è uguale a $2,$ quindi $x^3-2$ è irriducibile su $\mathbb{Q}.$ Tenete a mente, e questo è importante, che dal quarto grado in poi l'assenza di radici nel campo non basta a garantire l'irriducibilità del polinomio. Prendiamo ad esempio il polinomio:

$$x^4+x^2+1\tag{6}$$

Aggiungendo e sottraendo $x^2$ alla $(6)$ otteniamo la differenza di quadrati:

$$
\begin{align}
x^4+x^2+1 &= (x^2+1)^2-x^2 \notag \\[6pt]
           &= (x^2+x+1)(x^2-x+1) \tag{7}
\end{align}
$$

Entrambi i fattori della $(7)$ hanno discriminante $-3$ e sono quindi irriducibili su $\mathbb{R}.$ Il polinomio della $(6)$ è dunque riducibile su $\mathbb{R}$ pur non avendo radici reali.

- - -

Dimostriamo ora che su $\mathbb{C}$ gli unici polinomi irriducibili sono quelli di primo grado, mentre su $\mathbb{R}$ a questi si aggiungono i polinomi di secondo grado con discriminante negativo. Per il teorema fondamentale dell'algebra sappiamo che ogni polinomio a coefficienti complessi di grado positivo ha almeno una radice complessa. Se il grado è maggiore di uno, la $(4)$ permette quindi di scomporlo in due fattori di grado positivo in $\mathbb{C}[x].$

Se i coefficienti sono reali e il grado è maggiore di due, basta una radice reale per ottenere la stessa conclusione in $\mathbb{R}[x].$ In assenza di radici reali, a ogni radice $z=\alpha+i\beta$ corrisponde una radice coniugata $\overline{z}.$ Poiché le due radici sono distinte, i rispettivi fattori lineari sono coprimi e il loro prodotto divide $P.$ Svolgendo il prodotto otteniamo quindi un polinomio a coefficienti reali:

$$
\begin{align}
(x-z)(x-\overline{z}) &= (x-\alpha)^2+\beta^2 \tag{8}
\end{align}
$$

Dividendo $P$ per il polinomio della $(8)$ otteniamo un quoziente a coefficienti reali di grado $\deg P-2\gt 0$ e anche in questo caso $P$ è riducibile, il che completa la dimostrazione.

## Esempi

Scomponiamo in fattori irriducibili su $\mathbb{R}$ e su $\mathbb{C}$ il seguente polinomio:

$$P(x)=x^3+x^2+x+1 \tag{9}$$

Poiché i termini della $(9)$ sono potenze consecutive di $x,$ moltiplicando per $x-1$ otteniamo:

$$
\begin{align}
(x-1)P(x) &= x^4-1 \notag \\[6pt]
           &= (x-1)(x+1)(x^2+1) \tag{10}
\end{align}
$$

Quindi cancellando il fattore $x-1$ nella $(10)$ otteniamo:

$$P(x)=(x+1)(x^2+1) \tag{11}$$

Abbiamo appena ottenuto una scomposizione completa su $\mathbb{R}$ perché $x^2+1$ ha discriminante negativo. Per determinare ora le radici di $P$ in $\mathbb{C}$ riprendiamo la prima identità della $(10):$

$$(x-1)P(x)=x^4-1 \tag{12}$$

Le soluzioni di $x^4=1$ sono $1,$ $-1,$ $i$ e $-i.$ Per $x=1$ si annulla soltanto il fattore $x-1,$ perché $P(1)=4.$ Per ciascuna delle altre tre soluzioni il fattore $x-1$ è diverso da zero e quindi deve annullarsi $P(x).$ Per il teorema del fattore otteniamo quindi la scomposizione in $\mathbb{C}:$

$$P(x)=(x+1)(x-i)(x+i) \tag{13}$$

- - -

Vediamo ora come cambia la scomposizione in fattori irriducibili al variare del campo dei coefficienti. Consideriamo il seguente polinomio:

$$Q(x)=x^4+1 \tag{14}$$

Su $\mathbb{R}$ aggiungiamo e sottraiamo $2x^2$ nella $(14)$ per completare il quadrato e ottenere una differenza di quadrati:

$$
\begin{align}
Q(x) &= x^4+2x^2+1-2x^2 \notag \\[6pt]
     &= (x^2+1)^2-(\sqrt{2}x)^2 \notag \\[6pt]
     &= (x^2-\sqrt{2}x+1)(x^2+\sqrt{2}x+1) \tag{15}
\end{align}
$$

Entrambi i fattori della $(15)$ hanno discriminante $2-4=-2$ e sono quindi irriducibili su $\mathbb{R}.$ Per scomporli su $\mathbb{C}$ risolviamo le due equazioni di secondo grado da cui otteniamo come radici:

$$
\begin{align}
x^2-\sqrt{2}x+1=0 &\implies x_{1,2}=\frac{\sqrt{2}\pm i\sqrt{2}}{2} \notag \\[6pt]
x^2+\sqrt{2}x+1=0 &\implies x_{3,4}=\frac{-\sqrt{2}\pm i\sqrt{2}}{2} \tag{16}
\end{align}
$$

A ciascuna delle quattro radici della $(16)$ corrisponde un fattore di primo grado, per cui su $\mathbb{C}$ otteniamo:

$$Q(x)=(x-x_1)(x-x_2)(x-x_3)(x-x_4) \tag{17}$$

Resta da stabilire se $Q$ sia riducibile su $\mathbb{Q}.$ Se lo fosse, potremmo scriverlo come prodotto di due polinomi monici di grado positivo a coefficienti razionali, poiché $Q$ è monico. L'assenza di radici reali di $Q$ esclude fattori di primo grado. Poiché la somma dei gradi è $4,$ i due fattori sarebbero entrambi di secondo grado e, privi di radici reali, irriducibili su $\mathbb{R}.$ Per il teorema di fattorizzazione unica, i due fattori dovrebbero coincidere, a meno dell'ordine, con quelli della $(15).$ In entrambi, però, il coefficiente di $x$ è irrazionale e pertanto $Q$ è irriducibile su $\mathbb{Q}.$
