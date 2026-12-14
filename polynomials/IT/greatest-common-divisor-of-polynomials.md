---
title: Greatest Common Divisor of Polynomials
source: https://algebrica.org/greatest-common-divisor-of-polynomials/
license: CC BY-NC 4.0
tags:
  - bezout-identity
  - coprime-polynomials
  - divisibility
  - euclidean-algorithm
  - greatest-common-divisor
  - polynomial-division
  - polynomial-gcd
---
## Definizione

Il massimo comun divisore (MCD) tra due polinomi $A$ e $B,$ non entrambi nulli, è il polinomio monico, ovvero quello con il coefficiente del termine di grado massimo uguale a $1,$ che divide entrambi ed è divisibile per ogni loro divisore comune e si indica con:

$$\gcd(A,B)$$

Lavorando nell'anello $\mathbb{R}[x]$ dei polinomi nella variabile $x$ a coefficienti reali, se le divisioni di $A$ e di $B$ per $C$ sono entrambe esatte, diciamo che $C$ è un divisore comune e scriviamo $C\mid A$ e $C\mid B.$ Però anche $kC$ divide entrambi i polinomi per ogni costante non nulla $k\in\mathbb{R},$ quindi per individuare un unico polinomio tra questi multipli dobbiamo scegliere quello in cui il coefficiente del termine di grado massimo è $1,$ come detto sopra nella definizione. Consideriamo, ad esempio, i seguenti polinomi e calcoliamo il loro MCD:

$$
\begin{align}
A(x) &= 2(x-1)^3(x+2) \notag \\[6pt]
B(x) &= 3(x-1)^2(x+2)^2 \tag{1}
\end{align}
$$

Se raccogliamo il fattore comune $(x-1)^2(x+2)$ nei due polinomi della $(1),$ restano rispettivamente $2(x-1)$ e $3(x+2),$ che non hanno fattori comuni di grado positivo. Poiché il fattore raccolto ha coefficiente direttivo uguale a $1,$ otteniamo che:

$$\gcd(A,B)=(x-1)^2(x+2)$$

Per calcolare il MCD di due polinomi non nulli, confrontiamo gli esponenti di ciascun fattore irriducibile monico comune alle due scomposizioni e scegliamo l'esponente minore perché ci dà la potenza più alta del fattore che divide entrambi i polinomi. In termini più formali, per due polinomi $A,B\in\mathbb{R}[x]$ non entrambi nulli, il polinomio monico $G=\gcd(A,B)$ soddisfa le seguenti condizioni per ogni $C\in\mathbb{R}[x]$ non nullo:

$$
\begin{align}
&G\mid A \quad \text{e} \quad G\mid B \notag \\[6pt]
&C\mid A \quad \text{e} \quad C\mid B \quad \Longrightarrow \quad C\mid G \tag{2}
\end{align}
$$

Poiché ogni divisore comune divide $G,$ nessuno di essi può avere grado maggiore di quello di $G.$ Per dimostrare l'unicità, supponiamo che due polinomi monici $G$ e $H$ soddisfino la $(2).$ Poiché entrambi sono divisori comuni di $A$ e $B,$ dalla seconda condizione segue che:

$$
\begin{align}
G &\mid H \notag \\[6pt]
H &\mid G \notag
\end{align}
$$

I due polinomi hanno quindi lo stesso grado e il quoziente della divisione di $G$ per $H$ è una costante. Poiché entrambi hanno coefficiente direttivo uguale a $1,$ anche il quoziente è $1$ e da questo segue che $G=H.$

Prima di vedere in pratica come si calcola il massimo comune divisore, è utile evidenziare che il suo valore dipende soltanto dai divisori comuni ai due polinomi. Questi divisori restano invariati se scambiamo l'ordine dei polinomi o moltiplichiamo ciascuno di essi per una costante non nulla. Per ogni $\alpha,\beta\in\mathbb{R}$ non nulli valgono quindi le seguenti uguaglianze:

$$
\begin{align}
\gcd(A,B) &= \gcd(B,A) \notag \\[6pt]
\gcd(\alpha A,\beta B) &= \gcd(A,B) \tag{3}
\end{align}
$$

Consideriamo ora il caso $B\mid A$ e $B\neq 0$ in cui ogni divisore di $B$ divide anche $A.$ Per ottenere il massimo comune divisore basta dividere $B$ per il suo coefficiente direttivo $b$ e poiché ogni polinomio non nullo divide il polinomio nullo, lo stesso ragionamento vale per la coppia $(B,0).$ Otteniamo così:

$$
\begin{align}
\gcd(A,B) &= \gcd(B,0)=\frac{B}{b} \quad \text{se } B\mid A \tag{4}
\end{align}
$$

Se la divisione di $A$ per $B$ è esatta, la $(4)$ ci dà direttamente il massimo comune divisore mentre se il resto è diverso da zero, possiamo applicare l'algoritmo di Euclide.

## Algoritmo di Euclide

L'algoritmo di Euclide permette di calcolare il massimo comune divisore senza scomporre i polinomi in fattori. Per prima cosa dividiamo $A$ per $B,$ con $B\neq 0,$ e indichiamo con $Q$ il quoziente e con $R$ il resto:

$$
\begin{align}
A &= QB+R \quad \text{con } R=0 \quad \text{oppure } \deg R \lt \deg B \tag{5}
\end{align}
$$

Se nella $(5)$ il resto è diverso da zero, dividiamo $B$ per $R.$ Possiamo infatti sostituire i due polinomi di partenza con il divisore e il resto senza cambiare il massimo comune divisore in quanto vale:

$$
\begin{align}
\gcd(A,B) &= \gcd(B,R) \tag{6}
\end{align}
$$

Ripetiamo ora il passaggio della $(6)$ finché il resto è diverso da zero. Quando la divisione è esatta, la $(4)$ ci dà il massimo comune divisore come quoziente tra l'ultimo divisore e il suo coefficiente direttivo. Per chiarire il procedimento, applichiamolo ai seguenti polinomi:

$$
\begin{align}
A(x) &= x^3-2x+1 \notag \\[6pt]
B(x) &= x^2-1 \tag{7}
\end{align}
$$

Per eliminare il termine $x^3$ da $A(x)$ nella $(7)$ sottraiamo $xB(x)$ e dividiamo poi $B(x)$ per il resto $1-x$ della prima divisione, ottenendo:

$$
\begin{align}
A(x) &= xB(x)+(1-x) \notag \\[6pt]
B(x) &= -(x+1)(1-x) \tag{8}
\end{align}
$$

La seconda divisione della $(8)$ è esatta e poiché il coefficiente direttivo di $1-x$ è $-1,$ cambiando segno otteniamo:

$$\gcd(A,B)=x-1 \tag{9}$$

Il procedimento appena visto è lo stesso che usiamo per calcolare il massimo comune divisore di due interi con la differenza che negli interi prendiamo il valore assoluto dell'ultimo divisore, mentre nei polinomi lo dividiamo per il suo coefficiente direttivo.

## Polinomi coprimi

Due polinomi $A$ e $B$ si dicono coprimi se i loro unici divisori comuni sono le costanti non nulle. Poiché l'unica costante monica è $1,$ questa condizione equivale a richiedere che:

$$
\begin{align}
G &= \gcd(A,B) = 1 \tag{10}
\end{align}
$$

In generale, dividendo due polinomi non entrambi nulli per il loro massimo comune divisore $G,$ otteniamo due polinomi coprimi. Infatti, se i quozienti avessero un fattore comune $C$ di grado positivo, anche $GC$ dividerebbe entrambi i polinomi di partenza e avrebbe grado maggiore di $G.$ Dividendo i polinomi della $(7)$ per il massimo comune divisore $x-1$ trovato nella $(9),$ otteniamo:

$$
\begin{align}
\frac{A(x)}{x-1} &= x^2+x-1 \notag \\[6pt]
\frac{B(x)}{x-1} &= x+1 \tag{11}
\end{align}
$$

Per verificare che i due quozienti della $(11)$ sono coprimi basta osservare che il primo vale $-1$ per $x=-1$ e quindi non è divisibile per $x+1.$

## Identità di Bézout

L'identità di Bézout afferma che il massimo comune divisore $G$ di due polinomi $A,B\in\mathbb{R}[x]$ non entrambi nulli si può esprimere come combinazione lineare di $A$ e $B$ a coefficienti polinomiali. In pratica esistono due polinomi $S$ e $T,$ detti coefficienti di Bézout, tali che vale la seguente relazione:

$$
\begin{align}
S(x)A(x)+T(x)B(x) &= G(x) \tag{12}
\end{align}
$$

Se $A$ e $B$ sono coprimi, per la $(10)$ il secondo membro della $(12)$ vale $1$ e se $SA+TB=1,$ ogni divisore comune di $A$ e $B$ divide anche $1$ ed è quindi costante. Vediamo ora come si calcolano i coefficienti $S$ e $T$ ripercorrendo a ritroso le divisioni dell'algoritmo di Euclide. Ricavando di volta in volta il resto dalla relazione $(5),$ con sostituzioni successive possiamo esprimere l'ultimo divisore come combinazione lineare dei polinomi di partenza, e dividendo entrambi i membri per il coefficiente direttivo di questo divisore otteniamo la $(12).$ Nell'esempio della $(8)$ basta isolare il resto $1-x$ e cambiare segno per ottenere il massimo comune divisore della $(9)$:

$$
\begin{align}
1-x &= A(x)-xB(x) \notag \\[6pt]
x-1 &= -A(x)+xB(x) \tag{13}
\end{align}
$$

Dalla $(13)$ ricaviamo $S(x)=-1$ e $T(x)=x.$ Per vedere un altro esempio e come procedere quando occorrono più sostituzioni, consideriamo i seguenti polinomi:

$$
\begin{align}
A(x) &= x^3+2x+1 \notag \\[6pt]
B(x) &= x^2+1 \tag{14}
\end{align}
$$

Applichiamo l'algoritmo di Euclide ai polinomi della $(14)$:

$$
\begin{align}
A(x) &= xB(x)+(x+1) \notag \\[6pt]
B(x) &= (x-1)(x+1)+2 \notag \\[6pt]
x+1 &= \frac{x+1}{2}\cdot 2 \tag{15}
\end{align}
$$

L'ultimo resto non nullo è $2.$ Lo isoliamo nella seconda riga della $(15)$ e sostituiamo a $x+1$ l'espressione ricavata dalla prima:

$$
\begin{align}
2 &= B(x)-(x-1)(x+1) \notag \\[6pt]
  &= B(x)-(x-1)\big(A(x)-xB(x)\big) \notag \\[6pt]
  &= (1-x)A(x)+(x^2-x+1)B(x) \tag{16}
\end{align}
$$

Dividiamo entrambi i membri della $(16)$ per $2$ in modo da ottenere il massimo comune divisore monico:

$$
\begin{align}
\frac{1-x}{2}A(x)+\frac{x^2-x+1}{2}B(x) &= 1 \tag{17}
\end{align}
$$

Confrontando la $(17)$ con la $(12)$ otteniamo $S(x)=(1-x)/2$ e $T(x)=(x^2-x+1)/2.$ Il secondo membro è $1,$ quindi i polinomi della $(14)$ sono coprimi.
