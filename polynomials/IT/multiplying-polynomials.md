---
title: Multiplying Polynomials
source: https://algebrica.org/multiplying-polynomials/
license: CC BY-NC 4.0
tags:
  - distributive-property
  - foil-method
  - multiplication-of-polynomials
  - notable-products
  - polynomial
  - polynomial-degree
  - polynomial-ring
---

## Definizione

Consideriamo due polinomi di grado rispettivamente $n$ e $m$:

$$ \tag{1}
\begin{align}
P(x) &= \sum_{i=0}^{n} a_i x^i \\[6pt]
Q(x) &= \sum_{j=0}^{m} b_j x^j
\end{align}
$$

Per calcolare il prodotto dei polinomi in $(1),$ osserviamo che:

$$a_i x^i \cdot b_j x^j = a_i b_j x^{i+j} \tag{2}$$

Per la $(2),$ il coefficiente di $x^k$ si ottiene quindi sommando i prodotti $a_i b_j$ per le coppie di indici tali che $i+j=k.$ Ponendo $j=k-i$ e assumendo $a_i=0$ per $i \gt n$ e $b_j=0$ per $j \gt m,$ otteniamo la formula della moltiplicazione:

$$ \tag{3}
(P \cdot Q)(x) = \sum_{k=0}^{n+m} \left( \sum_{i=0}^{k} a_i b_{k-i} \right) x^k
$$

Per due polinomi non nulli a coefficienti reali o complessi, il grado del prodotto è uguale alla somma dei gradi dei due fattori:

$$
\deg(P \cdot Q) = n+m = \deg P + \deg Q \tag{4}
$$

Se almeno uno dei fattori è nullo, anche il prodotto è nullo. Nella pratica, per calcolare il prodotto dei polinomi in $(1)$ senza scrivere la doppia sommatoria della $(3),$ possiamo applicare la proprietà distributiva, moltiplicando ciascun termine di $P(x)$ per ogni termine di $Q(x)$ secondo la $(2)$ e sommando i coefficienti dei termini simili. Se contiamo anche i termini con coefficiente nullo, otteniamo $(n+1)(m+1)$ prodotti e poiché gli esponenti $i+j$ variano da $0$ a $n+m,$ dopo la riduzione dei termini simili restano al più $n+m+1$ monomi. Ad esempio, moltiplicando $x^2+2x+1$ per $x-2$ otteniamo $3 \cdot 2 = 6$ prodotti:

$$
\begin{align}
(x^2+2x+1)(x-2) &= x^3-2x^2+2x^2-4x+x-2 \\[6pt]
                &= x^3-3x-2
\end{align}
$$

Come per la somma e la differenza, vediamo come si esegue la moltiplicazione in colonna, calcolando $(x+2)(x+3).$ Moltiplichiamo $x+3$ prima per $x$ e poi per $2$ e scriviamo i due prodotti su righe separate, allineando i termini dello stesso grado e facendo poi le somme:

$$
\begin{array}{rcrrr}
x(x+3) & = & x^2 & +3x & \\[6pt]
2(x+3) & = &     &  2x & +6 \\[6pt]
\hline
(x+2)(x+3) & = & x^2 & +5x & +6
\end{array}
$$


## Proprietà algebriche

In generale, se $R$ è un anello commutativo con unità e $P,Q,S$ sono polinomi in $R[x],$ la moltiplicazione è un'operazione distributiva rispetto all'addizione sia a sinistra sia a destra e quindi valgono le seguenti relazioni:

$$ \tag{5}
\begin{align}
P \cdot (Q+S) &= PQ+PS \\[6pt]
(P+Q) \cdot S &= PS+QS
\end{align}
$$

Valgono inoltre le proprietà commutativa e associativa:

$$ \tag{6}
\begin{align}
PQ &= QP \\[6pt]
(PQ) \cdot S &= P \cdot (QS)
\end{align}
$$

Il polinomio costante $1$ è l'elemento neutro della moltiplicazione, poiché per ogni $P \in R[x]$ vale l'identità:

$$
P \cdot 1 = 1 \cdot P = P \tag{7}
$$

Poiché i polinomi formano un gruppo abeliano rispetto all'addizione, dalle proprietà $(5),$ $(6)$ e $(7)$ segue che $R[x]$ è un anello commutativo con unità. Applicando due volte la proprietà distributiva $(5)$ al prodotto di due binomi, otteniamo:

$$ \tag{8}
\begin{align}
(a+b)(c+d) &= a(c+d)+b(c+d) \\[6pt]
           &= ac+ad+bc+bd
\end{align}
$$

La $(8)$ si sintetizza nella sigla FOIL (First, Outer, Inner, Last) che aiuta a ricordare l'ordine dei prodotti: in pratica, il prodotto $ac$ si ottiene dai primi termini, $ad$ dai termini esterni, $bc$ da quelli interni e $bd$ dagli ultimi. Il metodo FOIL si applica al prodotto di due binomi. Negli altri casi si usa direttamente la proprietà distributiva.

Per alcuni casi particolari della $(8),$ come il quadrato di un binomio e il prodotto della somma di due termini per la loro differenza, si rimanda alla voce sui prodotti notevoli e al teorema binomiale che permette di sviluppare un binomio della forma $(a+b)^n$ per ogni intero non negativo $n.$

## Polinomi in più variabili

Per estendere la $(2)$ a più variabili, occorre sommare gli esponenti di ciascuna variabile separatamente. Per prima cosa riuniamo gli esponenti interi non negativi nel multi-indice $\alpha=(\alpha_1,\dots,\alpha_n)$ e scriviamo:

$$x^\alpha=x_1^{\alpha_1}\cdots x_n^{\alpha_n}$$ 

Sia $R$ un anello commutativo con unità e consideriamo due polinomi in $R[x_1,\dots,x_n]$ scritti come somme finite:

$$ \tag{9}
\begin{align}
P &= \sum_{\alpha} a_{\alpha} x^{\alpha} \\[6pt]
Q &= \sum_{\beta} b_{\beta} x^{\beta}
\end{align}
$$

Come nella $(3),$ per ottenere il coefficiente di $x^\gamma$ sommiamo i prodotti $a_\alpha b_\beta$ per tutte le coppie di multi-indici tali che $\alpha+\beta=\gamma,$ dove la somma dei multi-indici si calcola componente per componente. Per i polinomi in $(9)$ otteniamo:

$$
P \cdot Q = \sum_{\gamma} \left( \sum_{\alpha+\beta=\gamma} a_{\alpha} b_{\beta} \right) x^{\gamma} \tag{10}
$$

Come nel prodotto tra polinomi di una singola variabile, valgono anche in questo caso le proprietà $(5),$ $(6)$ e $(7).$ Inoltre, quando $R$ è un dominio d'integrità, il grado totale del prodotto di due polinomi non nulli è la somma dei loro gradi totali, come nella $(4).$

## Esempi

Facciamo ora alcuni esempi di calcolo del prodotto partendo dai seguenti polinomi:

$$
\begin{align}
P(x) &= 3x^2 - 2x + 4 \\[6pt]
Q(x) &= x^2 + 1
\end{align}
$$

Per la proprietà distributiva $(5),$ moltiplichiamo ciascun termine di $P(x)$ per $Q(x)$ e sommiamo i coefficienti dei termini dello stesso grado:

$$ \tag{11}
\begin{align}
P(x)Q(x) &= 3x^2Q(x) - 2xQ(x) + 4Q(x) \\[6pt]
         &= 3x^4 + 3x^2 \\[6pt]
         &\quad - 2x^3 - 2x \\[6pt]
         &\quad + 4x^2 + 4 \\[6pt]
         &= 3x^4 - 2x^3 + 7x^2 - 2x + 4
\end{align}
$$

Consideriamo ora i seguenti polinomi:

$$
\begin{align}
P(x) &= 3x^2 \\[6pt]
Q(x) &= x^3 - 5x^2 + 2x - 7
\end{align}
$$

Per la $(2),$ moltiplichiamo ciascun coefficiente di $Q(x)$ per $3$ e aumentiamo di $2$ l'esponente di ogni termine:

$$ \tag{12}
\begin{align}
P(x)Q(x) &= 3x^2(x^3 - 5x^2 + 2x - 7) \\[6pt]
         &= 3x^5 - 15x^4 + 6x^3 - 21x^2
\end{align}
$$

Consideriamo infine due polinomi in due incognite:

$$
\begin{align}
P(x,y) &= x + 2y \\[6pt]
Q(x,y) &= x^2 - xy + y^2
\end{align}
$$

Applichiamo la proprietà distributiva come nella $(11),$ raggruppando i termini con gli stessi esponenti di $x$ e di $y$:

$$ \tag{13}
\begin{align}
P(x,y)Q(x,y) &= x(x^2-xy+y^2) + 2y(x^2-xy+y^2) \\[6pt]
             &= x^3 - x^2y + xy^2 \\[6pt]
             &\quad + 2x^2y - 2xy^2 + 2y^3 \\[6pt]
             &= x^3 + x^2y - xy^2 + 2y^3
\end{align}
$$

I monomi $x^2y$ e $xy^2$ hanno entrambi grado totale $3,$ ma non sono simili perché gli esponenti delle due incognite sono diversi.
