---
title: Intersection of Two Lines
source: https://algebrica.org/intersection-of-two-lines/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - determinant
  - line-equation
  - linear-systems
---
## Intersezione di due rette in forma esplicita

L'intersezione di due rette $r$ e $s$ del piano cartesiano è l'insieme dei punti che appartengono a entrambe le rette. Poiché un punto appartiene a una retta se e solo se le sue coordinate soddisfano l'equazione, per determinare l'intersezione dobbiamo risolvere il sistema formato dalle equazioni delle due rette. Se le rette hanno un solo punto in comune, le coordinate di questo punto costituiscono l'unica soluzione del sistema. Consideriamo dapprima due rette non verticali $r$ e $s$ e indichiamo con $m_1$ e $m_2$ i rispettivi coefficienti angolari e con $q_1$ e $q_2$ le rispettive ordinate all'origine. Scrivendo le equazioni in forma esplicita otteniamo il sistema:

$$ \tag{1}
\begin{cases}
y=m_1x+q_1 \\[6pt]
y=m_2x+q_2
\end{cases}
$$

Uguagliando i secondi membri delle equazioni del sistema $(1)$ e raccogliendo i termini in $x$ otteniamo:

$$ \tag{2}
\begin{align}
m_1x+q_1 &= m_2x+q_2 \\[6pt]
(m_1-m_2)x &= q_2-q_1
\end{align}
$$

Se $m_1\ne m_2,$ dividendo entrambi i membri dell'ultima uguaglianza della $(2)$ per $m_1-m_2$ ricaviamo l'ascissa del punto di intersezione $P$:

$$x_P=\frac{q_2-q_1}{m_1-m_2} \tag{3}$$

Per calcolare l'ordinata di $P$ sostituiamo la $(3)$ nella prima equazione del sistema $(1)$ e riduciamo i termini allo stesso denominatore:

$$ \tag{4}
\begin{align}
y_P &= m_1\frac{q_2-q_1}{m_1-m_2}+q_1 \\[6pt]
    &= \frac{m_1q_2-m_1q_1+q_1(m_1-m_2)}{m_1-m_2} \\[6pt]
    &= \frac{m_1q_2-m_2q_1}{m_1-m_2}
\end{align}
$$

## Posizione reciproca di due rette

Quando $m_1=m_2,$ la $(2)$ si riduce a $0=q_2-q_1.$ Se $q_1\ne q_2,$ questa uguaglianza è impossibile per qualunque valore di $x.$ Le rette sono quindi parallele e distinte e il sistema $(1)$ non ha soluzioni.

Se invece $q_1=q_2,$ le due equazioni del sistema $(1)$ coincidono. A ogni valore di $x$ corrisponde un punto comune alle due rette, che sono dunque coincidenti, e il sistema ammette infinite soluzioni.

![IMG. 1](../svg/lines-4.svg)

Quando $m_1\ne m_2,$ le rette sono incidenti. Nella figura seguente le proiezioni del loro unico punto comune $P$ sugli assi individuano l'ascissa $x_P$ e l'ordinata $y_P$ calcolate con la $(3)$ e la $(4).$

![IMG. 2](../svg/intersection-of-two-lines-1.svg)

## Intersezione di due rette in forma implicita

Vediamo adesso come determinare il punto di intersezione di due rette scritte in forma implicita, considerando anche il caso in cui una delle due rette sia verticale e quindi priva di coefficiente angolare. Siano $r$ e $s$ le due rette le cui equazioni formano il seguente sistema:

$$ \tag{5}
\begin{cases}
ax+by+c=0 \\[6pt]
a'x+b'y+c'=0
\end{cases}
$$

Affinché entrambe le equazioni rappresentino delle rette, le coppie $(a,b)$ e $(a',b')$ devono essere entrambe diverse da $(0,0).$ Per stabilire quante soluzioni ammette il sistema $(5)$ consideriamo il determinante della matrice dei coefficienti delle incognite:

$$
\Delta=\begin{vmatrix}
a & b \\[6pt]
a' & b'
\end{vmatrix}=ab'-a'b \tag{6}
$$

Se $b\ne 0$ e $b'\ne 0,$ i coefficienti angolari sono:

$$
\begin{align}
m_1 &= -\frac{a}{b} \\[6pt]
m_2 &= -\frac{a'}{b'}
\end{align}
$$

La condizione $m_1=m_2$ equivale quindi a $ab'=a'b,$ ossia a $\Delta=0.$ Il determinante della $(6)$ è definito anche quando uno o entrambi i coefficienti di $y$ sono nulli. Quando $\Delta\ne 0,$ il sistema ha un'unica soluzione e le rette sono incidenti mentre se $\Delta=0,$ le coppie $(a,b)$ e $(a',b')$ sono proporzionali, quindi esiste un numero $\lambda\ne 0$ tale che $(a',b')=\lambda(a,b).$ Dividendo la seconda equazione per $\lambda$ otteniamo due equazioni con gli stessi coefficienti di $x$ e di $y.$ Se $c'/\lambda\ne c,$ le rette sono parallele e distinte e il sistema non ha soluzioni mentre se $c'/\lambda=c,$ le due equazioni descrivono la stessa retta e il sistema ha infinite soluzioni.

Torniamo ora al caso in cui $\Delta\ne 0,$ per il quale le rette $r$ e $s$ sono incidenti. Per ricavare le coordinate del loro punto di intersezione applichiamo il metodo di eliminazione al sistema $(5).$ Per eliminare $y$ moltiplichiamo la prima equazione per $b'$ e la seconda per $b,$ quindi sottraiamo la seconda dalla prima. Per eliminare $x$ moltiplichiamo le due equazioni iniziali rispettivamente per $a'$ e per $a,$ quindi sottraiamo la prima dalla seconda. Otteniamo così:

$$ \tag{7}
\begin{align}
(ab'-a'b)x &= bc'-b'c \\[6pt]
(ab'-a'b)y &= a'c-ac'
\end{align}
$$

Il coefficiente comune alle due equazioni della $(7)$ è il determinante definito nella $(6)$ e dividendo per $\Delta$ otteniamo le coordinate del punto di intersezione:

$$ \tag{8}
\begin{align}
x &= \frac{bc'-b'c}{\Delta} \\[6pt]
y &= \frac{a'c-ac'}{\Delta}
\end{align}
$$

Le formule della $(8)$ sono quelle che si ottengono applicando la regola di Cramer al sistema $(5).$ Determiniamo, ad esempio, il punto di intersezione delle rette $y=x+2$ e $y=-2x+8.$ Scrivendo le due equazioni in forma implicita otteniamo il sistema:

$$ \tag{9}
\begin{cases}
x-y+2=0 \\[6pt]
2x+y-8=0
\end{cases}
$$

Dalla $(6)$ ricaviamo $\Delta=1\cdot 1-2(-1)=3,$ quindi le rette sono incidenti. Sostituendo i coefficienti del sistema $(9)$ nella $(8)$ otteniamo:

$$ \tag{10}
\begin{align}
x &= \frac{(-1)(-8)-1\cdot 2}{3}=2 \\[6pt]
y &= \frac{2\cdot 2-1(-8)}{3}=4
\end{align}
$$

Dalla $(10)$ ricaviamo che le due rette si incontrano nel punto $(2,4).$ Consideriamo infine la retta verticale $x=3$ e la retta $y=2x-1.$ In forma implicita il sistema è:

$$ \tag{11}
\begin{cases}
x-3=0 \\[6pt]
2x-y-1=0
\end{cases}
$$

Nella prima equazione della $(11)$ il coefficiente di $y$ è nullo, ma il determinante del sistema è $\Delta=1(-1)-2\cdot 0=-1.$ Possiamo quindi applicare la $(8)$ anche in questo caso:

$$
\begin{align}
x_P &= \frac{0(-1)-(-1)(-3)}{-1}=3 \\[6pt]
y_P &= \frac{2(-3)-1(-1)}{-1}=5
\end{align}
$$

Le rette si incontrano nel punto $(3,5),$ come possiamo verificare sostituendo direttamente $x=3$ nell'equazione $y=2x-1.$

## Interpretazione matriciale

Negli gli esempi visti sopra il determinante $\Delta$ della $(6)$ è sempre diverso da zero e la risoluzione del sistema è piuttosto semplice. Quando invece $\Delta=0,$ per distinguere le rette parallele e distinte da quelle coincidenti possiamo applicare il teorema di Rouché-Capelli al sistema $(5)$ riscrivendolo nella seguente forma matriciale:

$$
\begin{align}
A &=
\begin{pmatrix}
a & b \\[6pt]
a' & b'
\end{pmatrix}
\qquad
\mathbf{b} =
\begin{pmatrix}
-c \\[6pt]
-c'
\end{pmatrix}

\end{align}
$$

Per il teorema di Rouché-Capelli il sistema ammette soluzioni solo se il rango di $A$ della matrice completa $(A\mid\mathbf{b})$ è lo stesso. Quando $\Delta\ne 0,$ il rango di $A$ è $2$ e coincide con quello della matrice completa, che ha soltanto due righe. Poiché il rango comune è uguale al numero delle incognite, il sistema ha un'unica soluzione e le rette sono quindi incidenti. Quando $\Delta=0,$ le due righe di $A$ sono non nulle e legate dalla seguente relazione:

$$(a',b')=\lambda(a,b) \tag{12}$$

Quindi il rango di $A$ in questo caso è $1.$ Se $c'=\lambda c,$ la stessa relazione di proporzionalità della $(12)$ vale anche per le righe della matrice completa, che ha quindi rango $1$ e il sistema ammette quindi infinite soluzioni dipendenti da un parametro e le rette sono coincidenti. 

Infine, se $c'\ne\lambda c,$ le righe della matrice completa sono linearmente indipendenti e il suo rango è $2.$ Poiché i ranghi delle due matrici sono diversi, il sistema non ha soluzioni e le rette sono parallele e distinte.
