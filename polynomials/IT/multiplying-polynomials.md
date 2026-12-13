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

## Definizione e proprietà di base

Definizione 1. Sia $R$ un [anello](../rings/) commutativo e sia $R[x]$ l'anello dei [polinomi](../polynomials/) in un'indeterminata su $R$. Consideriamo due polinomi di grado rispettivamente $n$ e $m$:

$$
P(x) = \sum_{i=0}^{n} a_i x^i \qquad Q(x) = \sum_{j=0}^{m} b_j x^j
$$

Il prodotto $P(x) \cdot Q(x)$ è il polinomio il cui coefficiente di $x^k$ si ottiene sommando i prodotti $a_i b_j$ per tutte le coppie $(i, j)$ tali che $i + j = k$:

$$
(P \cdot Q)(x) = \sum_{k=0}^{n+m} \left( \sum_{i=0}^{k} a_i b_{k-i} \right) x^k
$$

Questa formula è la convoluzione di Cauchy delle successioni dei coefficienti. Definisce il prodotto indipendentemente da come si scrivono i coefficienti nulli oltre i gradi di $P$ e $Q$.

Il coefficiente di indice $k$ raccoglie tutti i contributi al termine di grado $k$ che si ottengono accoppiando un termine di grado $i$ in $P$ con un termine di grado $k - i$ in $Q$. 

La convenzione $a_i = 0$ per $i > n$ e $b_j = 0$ per $j > m$ estende le somme oltre il grado effettivo di ciascun polinomio senza modificare il risultato.

> Con l'[addizione](../adding-and-subtracting-polynomials/) e questo prodotto, $R[x]$ è un anello. Se $R$ è commutativo con unità, anche $R[x]$ lo è. Se $R$ è un dominio d'integrità, anche $R[x]$ lo è.

- - -
Il grado del prodotto soddisfa l'identità:

$$
\deg(P \cdot Q) = \deg P + \deg Q
$$

a condizione che entrambi i fattori siano polinomi non nulli. L'identità vale in ogni dominio d'integrità perché il coefficiente direttivo di $P \cdot Q$ è il prodotto $a_n b_m$, che è diverso da zero quando lo sono $a_n$ e $b_m$. La convenzione $\deg 0 = -\infty$ estende la relazione al caso in cui uno dei due fattori sia nullo, perché $-\infty + k = -\infty$ per ogni $k$ finito.

## Moltiplicazione termine a termine

In pratica, per calcolare il prodotto non occorre scrivere la doppia sommatoria. Si ottiene lo stesso risultato applicando più volte la proprietà distributiva, moltiplicando ciascun termine di un polinomio per ciascun termine dell'altro e sommando i termini simili.

Dati $P(x) = a_n x^n + a_{n-1} x^{n-1} + \cdots + a_0$ e $Q(x) = b_m x^m + b_{m-1} x^{m-1} + \cdots + b_0$, il prodotto si sviluppa come somma finita di prodotti a coppie della forma $a_i x^i \cdot b_j x^j = a_i b_j x^{i+j}$. Prima di ridurre i termini simili si ottengono $(n+1)(m+1)$ monomi. Sommando i termini di uguale grado ne rimangono al più $n + m + 1$, uno per ciascun grado intero da $0$ a $n + m$.

La disposizione in colonna, utile per la [somma e la differenza tra polinomi](../adding-and-subtracting-polynomials/), si usa anche per la moltiplicazione, ordinando per grado i prodotti parziali. Ogni termine di $P$ genera una riga di prodotti parziali con $Q$. Si allineano quindi le righe per grado e si sommano i coefficienti colonna per colonna, come nell'addizione.

## Proprietà della moltiplicazione tra polinomi

La moltiplicazione tra polinomi eredita le sue proprietà dalla moltiplicazione nell'anello di base $R$. Poiché il prodotto è definito coefficiente per coefficiente mediante convoluzione, ogni proprietà che vale per il prodotto in $R$ si trasferisce al prodotto in $R[x]$. Quattro proprietà caratterizzano la moltiplicazione in $(R[x], \cdot)$.

La prima è l'associatività. Per ogni terna di polinomi $P(x)$, $Q(x)$, $S(x)$:

$$
\bigl(P(x) \cdot Q(x)\bigr) \cdot S(x) = P(x) \cdot \bigl(Q(x) \cdot S(x)\bigr)
$$

La seconda è l'esistenza di un elemento neutro per la moltiplicazione. Il polinomio costante $1 \in R[x]$ soddisfa:

$$
P(x) \cdot 1 = 1 \cdot P(x) = P(x)
$$

per ogni polinomio $P(x)$.

- - -
La terza proprietà è la distributività a sinistra e a destra rispetto all'addizione:

$$
\begin{align}
P(x) \cdot \bigl(Q(x) + S(x)\bigr) &= P(x) \cdot Q(x) + P(x) \cdot S(x) \\[6pt]
\bigl(P(x) + Q(x)\bigr) \cdot S(x) &= P(x) \cdot S(x) + Q(x) \cdot S(x)
\end{align}
$$

La quarta è la commutatività, che vale quando l'anello di base $R$ è commutativo. Per ogni coppia di polinomi:

$$
P(x) \cdot Q(x) = Q(x) \cdot P(x)
$$

Insieme alla struttura di gruppo abeliano di $(R[x], +)$, discussa nella sezione sulla [somma e differenza tra polinomi](../adding-and-subtracting-polynomials/), queste quattro proprietà fanno di $(R[x], +, \cdot)$ un anello commutativo con unità.

> A differenza dell'addizione, la moltiplicazione tra polinomi non si definisce combinando i coefficienti di uguale grado. Al coefficiente di $x^k$ contribuisce ogni coppia di gradi $(i, j)$ con $i + j = k$. È questa la differenza tra il prodotto e un'operazione eseguita sui singoli coefficienti.

## Esempio 1

Consideriamo i seguenti polinomi di grado $2$:

$$
P(x) = 2x^2 + 3x - 1
$$

$$
Q(x) = x^2 - 2x + 4
$$

Il prodotto si calcola moltiplicando ogni termine di $P(x)$ per $Q(x)$:

$$
\begin{align}
P(x) \cdot Q(x) &= 2x^2 (x^2 - 2x + 4) \\[6pt]
                &\quad + 3x (x^2 - 2x + 4) \\[6pt]
                &\quad + (-1)(x^2 - 2x + 4)
\end{align}
$$

Sviluppando ciascuna riga si ottiene:

$$
\begin{align}
2x^2 (x^2 - 2x + 4) &= 2x^4 - 4x^3 + 8x^2 \\[6pt]
3x (x^2 - 2x + 4)   &= 3x^3 - 6x^2 + 12x \\[6pt]
(-1)(x^2 - 2x + 4)  &= -x^2 + 2x - 4
\end{align}
$$

Allineando i prodotti parziali per grado e sommando i coefficienti colonna per colonna si ottiene:

$$
\begin{align}
P(x) \cdot Q(x) &= 2x^4 + (-4 + 3)x^3 + (8 - 6 - 1)x^2 + (12 + 2)x + (-4) \\[6pt]
                &= 2x^4 - x^3 + x^2 + 14x - 4
\end{align}
$$

I gradi di $P(x)$ e $Q(x)$ sono entrambi uguali a $2$, quindi il grado del prodotto è $4$, in accordo con l'identità $\deg(P \cdot Q) = \deg P + \deg Q$.

## Esempio 2

Quando uno dei fattori è un [monomio](../monomials/), la moltiplicazione si riduce a una sola applicazione della proprietà distributiva: si moltiplica ogni termine dell'altro polinomio per il monomio e non occorre ridurre termini simili, perché i prodotti parziali hanno gradi distinti a due a due. Consideriamo:

$$
P(x) = 3x^2
$$

$$
Q(x) = x^3 - 5x^2 + 2x - 7
$$

Moltiplicando ciascun termine di $Q(x)$ per $3x^2$ si ottiene:

$$
\begin{align}
P(x) \cdot Q(x) &= 3x^2 \cdot x^3 + 3x^2 \cdot (-5x^2) + 3x^2 \cdot 2x + 3x^2 \cdot (-7) \\[6pt]
                &= 3x^5 - 15x^4 + 6x^3 - 21x^2
\end{align}
$$

Il grado del risultato è $5 = 2 + 3$, in accordo con la regola generale.

## Esempio 3

Quando i coefficienti direttivi sono opposti, il termine di grado massimo si elide in alcuni prodotti e si conserva in altri, a seconda del segno della costante per cui si moltiplica ciascun polinomio. Consideriamo i seguenti polinomi:

$$
P(x) = x^2 + x + 1
$$

$$
Q(x) = x^2 - x + 1
$$

Moltiplicando ciascun termine di $P(x)$ per $Q(x)$ si ottiene:

$$
\begin{align}
P(x) \cdot Q(x) &= x^2(x^2 - x + 1) + x(x^2 - x + 1) + 1 \cdot (x^2 - x + 1) \\[6pt]
                &= (x^4 - x^3 + x^2) + (x^3 - x^2 + x) + (x^2 - x + 1) \\[6pt]
                &= x^4 + x^2 + 1
\end{align}
$$

I termini di grado intermedio si elidono a coppie e rimangono soltanto $x^4$, $x^2$ e $1$. L'identità che ne risulta:

$$
(x^2 + x + 1)(x^2 - x + 1) = x^4 + x^2 + 1
$$

è uno dei [prodotti notevoli](../notable-products/) discussi nella voce dedicata, in cui la scomposizione di $x^4 + x^2 + 1$ si ricava dalla differenza di due quadrati.

## Moltiplicazione di due binomi e metodo FOIL

Per due [binomi](../binomials/), il metodo FOIL è una forma compatta della proprietà distributiva. Il nome è una sigla per First, Outer, Inner, Last. Per un prodotto della forma $(a+b)(c+d)$:

$$
(a + b)(c + d) = ac + ad + bc + bd
$$

i quattro monomi dello sviluppo corrispondono nell'ordine ai prodotti dei primi termini, dei termini esterni, di quelli interni e degli ultimi termini dei due binomi. Il metodo aiuta a ricordare come applicare sistematicamente la proprietà distributiva al prodotto di due binomi. 

Il metodo non si estende ai fattori con più di due termini, per i quali occorre applicare il procedimento generale, moltiplicando ogni termine di un polinomio per ogni termine dell'altro. La voce sui [binomi](../binomials/) tratta il metodo con esempi svolti.

## Prodotti notevoli

Tra le identità polinomiali ricorrenti vi sono i [prodotti notevoli](../notable-products/), tra cui il quadrato e il cubo di un binomio:

$$
(a + b)^2 = a^2 + 2ab + b^2
$$

$$
(a + b)^3 = a^3 + 3a^2 b + 3ab^2 + b^3
$$

e la differenza di due quadrati:

$$
a^2 - b^2 = (a + b)(a - b)
$$

Il [teorema binomiale](../binomial-theorem/) dà lo sviluppo generale di $(a+b)^n$ per un intero non negativo $n$. I suoi coefficienti sono i [coefficienti binomiali](../binomial-coefficient/). La voce dedicata ricava la formula dalla proprietà distributiva e ne elenca i casi particolari più comuni.

## Moltiplicazione di polinomi in più indeterminate

La definizione del prodotto si estende senza modifiche sostanziali ai polinomi in più indeterminate. 

Definizione 2. Sia $R[x_1, \dots, x_n]$ l'anello dei polinomi in $n$ indeterminate su un anello commutativo $R$. Un polinomio in questo anello è una somma finita di monomi della forma $a_{\alpha} x_1^{\alpha_1} \cdots x_n^{\alpha_n}$, indicizzati da multi-indici $\alpha = (\alpha_1, \dots, \alpha_n)$ di interi non negativi.

Dati due polinomi di questo tipo $P = \sum_{\alpha} a_{\alpha} x^{\alpha}$ e $Q = \sum_{\beta} b_{\beta} x^{\beta}$, il prodotto è definito da:

$$
P \cdot Q = \sum_{\gamma} \left( \sum_{\alpha + \beta = \gamma} a_{\alpha} b_{\beta} \right) x^{\gamma}
$$

La somma su $\alpha + \beta = \gamma$ è estesa a tutte le coppie di multi-indici la cui somma, componente per componente, dà $\gamma$. La costruzione si riduce al caso di una sola indeterminata quando $n = 1$ e ne conserva le proprietà algebriche: associatività, commutatività (quando $R$ è commutativo), distributività ed esistenza dell'elemento neutro per la moltiplicazione. Il grado totale del prodotto è uguale alla somma dei gradi totali dei fattori, con la stessa convenzione per il polinomio nullo.

- - -
Consideriamo come esempio i seguenti polinomi in due indeterminate:

$$
P(x, y) = x + 2y
$$

$$
Q(x, y) = x^2 - xy + y^2
$$

Moltiplicando ciascun termine di $P$ per $Q$ si ottiene:

$$
\begin{align}
P(x, y) \cdot Q(x, y) &= x(x^2 - xy + y^2) + 2y(x^2 - xy + y^2) \\[6pt]
                      &= x^3 - x^2 y + x y^2 + 2x^2 y - 2x y^2 + 2 y^3 \\[6pt]
                      &= x^3 + x^2 y - x y^2 + 2 y^3
\end{align}
$$

Il grado totale di $P$ è $1$ e quello di $Q$ è $2$, quindi il grado totale del prodotto è $3$, come previsto.

## Moltiplicazione e scomposizione in fattori

Il problema inverso della moltiplicazione tra polinomi è la [scomposizione in fattori](../unique-factorization-of-polynomials/). Dato un polinomio $P(x)$, si cercano polinomi $P_1(x), \dots, P_k(x)$ di grado minore il cui prodotto sia uguale a $P(x)$. Moltiplicazione e scomposizione sono legate dall'[algoritmo di divisione tra polinomi](../polynomial-division/), che determina, per ogni coppia di polinomi $P(x)$ e $D(x)$ con $D(x) \neq 0$, un unico quoziente $Q(x)$ e un unico resto $R(x)$ tali che:

$$
P(x) = Q(x) \cdot D(x) + R(x) \qquad \deg R < \deg D
$$

Quando il resto è nullo, la scomposizione $P=QD$ è esatta e $D$ è un fattore di $P$. I metodi di scomposizione combinano moltiplicazione, divisione e informazioni sulle [radici](../roots-of-a-polynomial/) di $P$. Le voci dedicate trattano il [metodo AC](../factoring-polynomials-ac-method/), il [completamento del quadrato](../completing-the-square/) e la [regola di Ruffini](../synthetic-division/).
