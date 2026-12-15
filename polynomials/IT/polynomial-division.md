---
title: Polynomial Division
source: https://algebrica.org/polynomial-division/
license: CC BY-NC 4.0
tags:
  - division-algorithm
  - euclidean-algorithm
  - factor-theorem
  - long-division
  - polynomial
  - polynomial-gcd
  - rational-function
  - remainder-theorem
---
## Definizione

La divisione tra polinomi, come la divisione euclidea tra interi, permette di scrivere il dividendo come somma di un multiplo del divisore e di un resto. Consideriamo l'anello $\mathbb{R}[x]$ dei polinomi nella variabile $x$ a coefficienti reali. Dati un dividendo $P(x)$ e un divisore $D(x)\neq 0$ in $\mathbb{R}[x],$ esistono un unico quoziente $Q(x)$ e un unico resto $R(x)$ nello stesso anello tali che valga la seguente relazione:

$$
\begin{align}
P(x) &= Q(x)D(x) + R(x) \tag{1}
\end{align}
$$

Nella $(1)$ il resto $R(x)$ deve essere nullo oppure avere grado strettamente inferiore a quello di $D(x).$ Nel primo caso si ha $P(x)=Q(x)D(x),$ quindi la divisione è esatta e si dice che $D(x)$ divide $P(x).$ Questo risultato vale più in generale in un anello $F[x]$ dei polinomi a coefficienti in un qualsiasi campo $F.$

Quando $P=0$ oppure $\deg P \lt \deg D,$ la $(1)$ è soddisfatta con $Q=0$ e $R=P$ mentre se $\deg P=n\geq m=\deg D,$ il resto non può contribuire al termine di grado $n$ del dividendo. Il prodotto $Q(x)D(x)$ deve quindi avere grado $n,$ da cui segue:

$$
\begin{align}
\deg Q(x) &= \deg P(x)-\deg D(x)=n-m \tag{2}
\end{align}
$$

Stabilito con la $(2)$ quale grado debba avere il quoziente, dimostriamo l'esistenza di $Q(x)$ e $R(x)$ per induzione sul grado del dividendo. Per $n\geq m,$ vogliamo sottrarre a $P(x)$ un multiplo $T(x)D(x)$ che ne elimini il termine di grado massimo $a_nx^n.$ Se $b_mx^m$ è il termine di grado massimo di $D(x),$ scegliamo quindi:

$$
\begin{align}
T(x) &= \frac{a_nx^n}{b_mx^m} = \frac{a_n}{b_m}x^{n-m} \tag{3}
\end{align}
$$

Poiché $b_m\neq 0,$ il rapporto $a_n/b_m$ è definito in $F.$ Poniamo:

$$
\begin{align}
P_1(x) &= P(x)-T(x)D(x) \tag{4}
\end{align}
$$

Per la scelta di $T(x)$ nella $(3)$, il termine $a_nx^n$ si cancella nella sottrazione, quindi se $P_1=0,$ la $(1)$ è già verificata per il dividendo nullo. In caso contrario si ha che $\deg P_1 \lt \deg P$ e la $(1)$ vale per l'ipotesi induttiva. Indicando con $Q_1(x)$ e $R(x)$ il quoziente e il resto della divisione di $P_1(x)$ per $D(x),$ dalla $(4)$ otteniamo la seguente uguaglianza:

$$
\begin{align}
P(x) &= T(x)D(x)+Q_1(x)D(x)+R(x) \notag \\[6pt]
     &= \big(T(x)+Q_1(x)\big)D(x)+R(x) \tag{5}
\end{align}
$$

Confrontando la $(5)$ con la $(1)$, si ottiene:

$$Q(x)=T(x)+Q_1(x) \tag{6}$$

La $(5)$, con il quoziente definito dalla $(6)$, conclude la dimostrazione dell'esistenza. Per dimostrare l'unicità, supponiamo che $P(x)$ ammetta due rappresentazioni della forma $(1)$ con lo stesso divisore $D(x)$ e che ciascun resto sia nullo o abbia grado inferiore a quello di $D(x)$:

$$
\begin{align}
P(x) &= Q_1(x) \cdot D(x) + R_1(x) \notag \\[6pt]
     &= Q_2(x) \cdot D(x) + R_2(x) \tag{7}
\end{align}
$$

Sottraendo le due uguaglianze della $(7)$ si ottiene:

$$(Q_1(x) - Q_2(x)) \cdot D(x) = R_2(x) - R_1(x)\tag{8}$$

Se $Q_1\neq Q_2,$ il primo membro della $(8)$ è un polinomio non nullo di grado almeno pari a $\deg D.$ La differenza $R_2-R_1,$ invece, è nulla oppure soddisfa $\deg(R_2-R_1)\lt\deg D.$ In entrambi i casi l'uguaglianza è impossibile. Ne segue che $Q_1=Q_2$ e, per la $(8)$, anche $R_1=R_2.$ Questo dimostra l'unicità del quoziente e del resto.

- - -

Vediamo ora due applicazioni della $(1)$. La prima riguarda le funzioni razionali. Per i valori di $x$ per cui $D(x)\neq 0,$ possiamo dividere entrambi i membri della $(1)$ per $D(x)$ e ottenere:

$$
\begin{align}
\frac{P(x)}{D(x)} &= Q(x)+\frac{R(x)}{D(x)} \tag{9}
\end{align}
$$

Quando il resto è diverso da zero, la frazione $R(x)/D(x)$ è una frazione propria ovvero il grado del numeratore è inferiore a quello del denominatore. La $(9)$ permette quindi di separare la parte polinomiale di una funzione razionale impropria prima di procedere alla scomposizione in fratti semplici. Consideriamo, per esempio, la seguente frazione impropria:

$$
\frac{2x^3-3x^2+x-5}{x-2}
$$

Dividendo il numeratore per il denominatore otteniamo il quoziente $2x^2+x+3$ e il resto $1.$ Per $x\neq 2$ possiamo quindi scrivere:

$$
\begin{align}
\frac{2x^3-3x^2+x-5}{x-2} &= 2x^2+x+3+\frac{1}{x-2} \tag{10}
\end{align}
$$

Moltiplicando entrambi i membri della $(10)$ per $x-2$ ritroviamo la relazione tra dividendo, divisore, quoziente e resto della $(1)$.

Una seconda applicazione della $(1)$ riguarda il calcolo del massimo comune divisore di due polinomi. Ogni divisore comune di $P$ e $D$ divide anche $R=P-QD.$ Viceversa, ogni divisore comune di $D$ e $R$ divide anche $P=QD+R.$ Le due coppie hanno quindi gli stessi divisori comuni, da cui segue la relazione:

$$
\begin{align}
\gcd(P,D) &= \gcd(D,R) \tag{11}
\end{align}
$$

Nella $(11)$ scegliamo come massimo comune divisore il polinomio monico, cioè quello con coefficiente direttivo uguale a $1.$ Questa identità è alla base dell'algoritmo di Euclide.

## Proprietà algebriche

Dall'unicità del quoziente e del resto nella $(1)$ segue che, fissato il divisore $D\neq 0,$ il quoziente e il resto dipendono linearmente dal dividendo. Infatti, applicando la $(1)$ a $P_1$ e $P_2$ con lo stesso divisore, per ogni $\alpha,\beta\in\mathbb{R}$ otteniamo:

$$
\begin{align}
\alpha P_1+\beta P_2
&= \alpha(Q_1D+R_1)+\beta(Q_2D+R_2) \notag \\[6pt]
&= (\alpha Q_1+\beta Q_2)D+(\alpha R_1+\beta R_2) \tag{12}
\end{align}
$$

Nella $(12)$ la somma $\alpha R_1+\beta R_2$ è nulla oppure ha grado inferiore a quello di $D.$ È quindi il resto della divisione, mentre il quoziente è $\alpha Q_1+\beta Q_2.$ In particolare, se aggiungiamo al dividendo un multiplo $AD$ del divisore, il quoziente diventa $Q+A$ e il resto rimane invariato. Infatti, per ogni polinomio $A$ si ha:

$$
\begin{align}
P+AD &= (Q+A)D+R \tag{13}
\end{align}
$$

Se invece moltiplichiamo il divisore per una costante $\lambda\neq 0,$ la $(1)$ diventa:

$$
\begin{align}
P &= \frac{Q}{\lambda}(\lambda D)+R \tag{14}
\end{align}
$$

Poiché $\lambda D$ ha lo stesso grado di $D,$ nella $(14)$ il resto è ancora $R,$ mentre il quoziente è $Q/\lambda.$ Vediamo ora cosa succede se moltiplichiamo il dividendo e il divisore per uno stesso polinomio $A\neq 0.$ In questo modo otteniamo:

$$
\begin{align}
AP &= Q(AD)+AR \tag{15}
\end{align}
$$

Se $R\neq 0,$ i gradi del resto e del divisore aumentano entrambi di $\deg A,$ quindi $\deg(AR)\lt\deg(AD).$ La $(15)$ mostra che il quoziente rimane $Q$ e il resto diventa $AR.$ Vediamo ora come cambia il resto se moltiplichiamo soltanto il dividendo per un altro polinomio. Riprendiamo i polinomi $P_1$ e $P_2$ della $(12)$ e scriviamo il loro prodotto nella forma:

$$
\begin{align}
P_1P_2 &= (Q_1D+R_1)(Q_2D+R_2) \notag \\[6pt]
       &= (Q_1Q_2D+Q_1R_2+Q_2R_1)D+R_1R_2 \tag{16}
\end{align}
$$

Dalla $(16)$ risulta che $P_1P_2$ e $R_1R_2$ differiscono per un multiplo di $D$ e quindi, per la $(13)$, hanno lo stesso resto. Se $R_1R_2$ è nullo oppure ha grado inferiore a quello di $D,$ è già il resto cercato, altrimenti basta dividere $R_1R_2$ per $D$ e prendere il resto.


## Divisione in colonna

Vediamo adesso come si possono dividere due polinomi ricorrendo alla classica divisione in colonna che sfrutta la proprietà della $(13)$, che in sostanza permette di sottrarre al dividendo un multiplo del divisore senza modificare il resto. Partiamo dal dividendo $P(x)$ e poniamo $Q(x)=0.$ A ogni passo procediamo come segue:

+ Prima di dividere, verifichiamo se il dividendo corrente è nullo o ha grado inferiore a quello di $D(x).$ In tal caso coincide con il resto $R(x)$ e il procedimento termina.
+ In caso contrario, dividiamo il termine di grado massimo del dividendo corrente per quello di $D(x)$ e aggiungiamo il risultato al quoziente $Q(x).$
+ Moltiplichiamo il termine appena trovato per $D(x)$ e sottraiamo il prodotto dal dividendo corrente. Ripetiamo il procedimento usando la differenza come nuovo dividendo.

Quando $D(x)=x-c,$ possiamo usare la regola di Ruffini, che opera sui soli coefficienti del dividendo. Per vedere come si procede in pratica nella divisione consideriamo i seguenti polinomi:

$$
\begin{align}
P(x) &= x^3+x^2+x+2 \notag \\[6pt]
D(x) &= x^2+1 \tag{17}
\end{align}
$$

Disponiamo i termini della $(17)$ in ordine di grado decrescente, con il dividendo a sinistra e il divisore a destra:

$$
\begin{array}{rrrr|rr}
x^3 & +x^2 & +x & +2 & x^2 & +1
\end{array}
$$

Dividendo $x^3$ per $x^2$ otteniamo $x,$ il primo termine del quoziente e per eliminare $x^3$ sottraiamo il prodotto $xD(x)=x^3+x$ dal dividendo:

$$
\begin{array}{rrrr|rr}
 x^3 & +x^2 & +x & +2 & x^2 & +1 \\
-x^3 &      & -x &    & x   &    \\
     &  x^2 &    & +2 &     &
\end{array}
$$

Il nuovo dividendo $x^2+2$ e il divisore hanno lo stesso termine di grado massimo, quindi il secondo termine del quoziente è $x^2/x^2=1.$ Sottraiamo dunque $D(x)$ dal nuovo dividendo:

$$
\begin{array}{rrrr|rr}
 x^3 & +x^2 & +x & +2 & x^2 & +1 \\
-x^3 &      & -x &    & x   & +1 \\
     &  x^2 &    & +2 &     &    \\
     & -x^2 &    & -1 &     &    \\
     &      &    &  1 &     &
\end{array}
$$

Ci fermiamo perché il polinomio costante $1$ ha grado $0,$ inferiore al grado del divisore. Con $Q(x)=x+1$ e $R(x)=1,$ la $(1)$ diventa:

$$
\begin{align}
x^3+x^2+x+2 &= (x+1)(x^2+1)+1 \tag{18}
\end{align}
$$

Come mostra l'esempio della $(18)$, il procedimento è lo stesso della classica divisione in colonna tra numeri interi, con la differenza che costruiamo il quoziente termine per termine anziché cifra per cifra.


## Teorema del resto e del fattore

Quando il divisore è della forma $x-c,$ il teorema del resto permette di calcolare il resto senza eseguire la divisione in colonna. Il teorema infatti afferma che, per ogni $P(x)\in\mathbb{R}[x]$ e ogni $c\in\mathbb{R},$ il resto della divisione di $P(x)$ per $x-c$ è uguale a $P(c).$ Per dimostrarlo, iniziamo ad osservare che il divisore ha grado $1,$ quindi il resto è nullo oppure ha grado $0.$ In entrambi i casi il resto $R(x)$ è una costante, che indichiamo con $r,$ quindi la $(1)$ assume la seguente forma:

$$
\begin{align}
P(x) &= Q(x)(x-c)+r \tag{19}
\end{align}
$$

Se nella $(19)$ poniamo $x=c,$ il termine che contiene il quoziente si annulla e rimane soltanto il resto:

$$
\begin{align}
P(c) &= Q(c)(c-c)+r = r \tag{20}
\end{align}
$$

Poiché la divisione è esatta se e solo se il resto è nullo, dalla $(20)$ segue il teorema del fattore per il quale un polinomio $x-c$ è un fattore di $P(x)$ se e solo se $P(c)=0,$ ossia se $c$ è una radice di $P(x).$ Applichiamo ora entrambi i teoremi per stabilire se $x-2$ è un fattore del polinomio:

$$
\begin{align}
P(x) &= 2x^3-3x^2+x-5 \tag{21}
\end{align}
$$

Per la $(20)$, il resto si ottiene ponendo $x=2$ nella $(21)$:

$$
\begin{align}
P(2) &= 2\cdot 2^3-3\cdot 2^2+2-5 \notag \\[6pt]
     &= 16-12+2-5 = 1 \tag{22}
\end{align}
$$

Per verificare il resto trovato nella $(22)$ e calcolare anche il quoziente, eseguiamo la divisione in colonna:

$$
\begin{array}{rrrr|rr}
 2x^3 & -3x^2 &  +x & -5 & x    & -2   \\
-2x^3 & +4x^2 &     &    & 2x^2 & +x+3 \\
      &   x^2 &  +x & -5 &      &      \\
      &  -x^2 & +2x &    &      &      \\
      &       &  3x & -5 &      &      \\
      &       & -3x & +6 &      &      \\
      &       &     &  1 &      &
\end{array}
$$

Dividendo successivamente $2x^3,$ $x^2$ e $3x$ per $x,$ otteniamo i tre termini del quoziente $Q(x)=2x^2+x+3.$ Con $r=1,$ la $(19)$ diventa:

$$
\begin{align}
2x^3-3x^2+x-5 &= (2x^2+x+3)(x-2)+1 \tag{23}
\end{align}
$$

Il resto della divisione nella $(23)$ coincide con il valore $P(2)=1$ calcolato nella $(22)$ e poiché il resto è diverso da zero, $x-2$ non è un fattore di $P(x).$
