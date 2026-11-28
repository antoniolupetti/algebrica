---
title: Order and Equivalence Relations
source: https://algebrica.org/order-and-equivalence-relations/
license: CC BY-NC 4.0
tags:
  - binary-relation
  - equivalence-class
  - equivalence-relation
  - partial-order
  - partition
  - total-order
---

## Relazioni binarie e d'ordine

Consideriamo gli elementi di un insieme $A$ e, data una coppia ordinata $(a,b),$ fissiamo un criterio per stabilire se $a$ è in qualche relazione con $b.$ Possiamo indicare il criterio raccogliendo tutte le coppie che lo soddisfano in un insieme $R$. Poiché entrambe le componenti di ciascuna coppia appartengono ad $A,$ ciascuna coppia è un elemento del prodotto cartesiano $A\times A.$ Si definisce pertanto relazione binaria su $A$ un qualsiasi sottoinsieme $R$ di tale prodotto e per indicare che la coppia $(a,b)$ appartiene alla relazione, quando $R\subseteq A\times A$ si usa, la seguente notazione:

$$
\begin{align}
a\mathrel{R}b &\iff (a,b)\in R \tag{1}
\end{align}
$$

Nella $(1)$ occorre considerare solo coppie ordinate, in quanto può accadere che $a$ sia in relazione con $b$ senza che $b$ sia necessariamente in relazione con $a.$ Per esempio, prendiamo $A=\{2,3,6\}$ e poniamo in relazione $a$ con $b$ quando $b$ è un multiplo intero di $a.$ Individuiamo quindi tutte le coppie della relazione:

$$
\begin{align}
R &= \{(2,2),(3,3),(6,6),(2,6),(3,6)\} \tag{2}
\end{align}
$$

Notate che nella $(2)$ è presente la coppia $(2,6)$ perché $2$ divide $6$ mentre non lo è la coppia $(6,2)$ perché $6$ non divide $2.$ La relazione di divisibilità tra interi positivi definisce un ordine in cui $a$ precede $b$ o coincide con esso quando $b$ è un multiplo di $a.$ Nell'esempio della $(2),$ sia $2$ sia $3$ precedono $6,$ mentre $2$ e $3$ sono tra loro incomparabili. Questo è un esempio di ordine parziale, quindi in generale, una relazione su $A,$ indicata con $\preceq,$ si definisce un ordine parziale se è riflessiva, antisimmetrica e transitiva. Formalmente, per ogni $a,b,c\in A$ queste tre condizioni si scrivono nel seguente modo:

$$
\begin{align}
&a\preceq a \tag{3}\\[6pt]
&(a\preceq b \ \text{e}\ b\preceq a) \implies a=b \tag{4}\\[6pt]
&(a\preceq b \ \text{e}\ b\preceq c) \implies a\preceq c \tag{5}
\end{align}
$$

Un insieme $A$ munito di una relazione che soddisfa le condizioni da $(3)$ a $(5)$ si definisce parzialmente ordinato. Oltre alla divisibilità, un altro esempio è dato dall'inclusione tra i sottoinsiemi di un qualunque insieme $S.$ Infatti ogni sottoinsieme è contenuto in sé stesso, due sottoinsiemi che si contengono a vicenda coincidono e dalla relazione $X\subseteq Y\subseteq Z$ segue che $X\subseteq Z.$ Se $S$ contiene due elementi distinti $p$ e $q,$ i singoletti $\{p\}$ e $\{q\}$ sono incomparabili, perché nessuno dei due contiene l'altro. 

Quando invece ogni coppia di elementi è confrontabile, l'ordine si dice totale e oltre alle proprietà dell'ordine parziale si richiede che valga la seguente condizione:

$$
\begin{align}
&\forall a,b\in A, \qquad a\preceq b \ \text{oppure}\ b\preceq a \tag{6}
\end{align}
$$

In un insieme parzialmente ordinato, un sottoinsieme si chiama catena se ogni coppia di suoi elementi soddisfa la condizione $(6)$ rispetto all'ordine dell'insieme di partenza. Per esempio, per $p\in S,$ in $\mathcal{P}(S),$ dove $\mathcal{P}(S)$ è l'insieme delle parti, gli elementi $\emptyset,\{p\},S$ formano una catena, perché vale:

$$\emptyset\subseteq\{p\}\subseteq S$$

Vediamo cosa succede quando ci troviamo con elementi incomparabili nella ricerca di un massimo. Consideriamo $B$ un sottoinsieme di un insieme parzialmente ordinato e $m\in B$ un suo elemento generico. Diciamo che $m$ è il massimo di $B$ se ogni $b\in B$ soddisfa la relazione $b\preceq m,$ mentre diciamo che $m$ è massimale quando nessun elemento di $B$ è strettamente maggiore di $m.$ Per questa ragione possono quindi esserci elementi di $B$ incomparabili con $m$ quando $m$ è massimale, mentre un massimo è confrontabile con tutti gli elementi di $B.$ In termini formali si ha:

$$
\begin{align}
m\text{ è il massimo di }B &\iff \forall \ b\in B,\quad b\preceq m \tag{7}\\[6pt]
m\text{ è massimale in }B &\iff \forall \ b\in B,\quad m\preceq b \implies b=m \tag{8}
\end{align}
$$

Consideriamo ora il caso di $S=\{p,q\},$ con $p\neq q,$ e togliamo $S$ stesso da $\mathcal{P}(S).$ Rimangono l'insieme vuoto e i due singoletti $\{p\}$ e $\{q\}.$ L'insieme vuoto è il minimo perché è contenuto in tutti gli insiemi rimasti. I due singoletti sono massimali per la $(8),$ perché nessuno degli insiemi rimasti li contiene propriamente. Per la $(7),$ un massimo dovrebbe contenere sia $p$ sia $q,$ ma l'unico sottoinsieme di $S$ con questa proprietà è $S$ stesso, che abbiamo escluso.

Invertendo il verso del confronto nelle $(7)$ e $(8)$ otteniamo le definizioni di minimo e di elemento minimale. Un elemento $m\in B$ è il minimo di $B$ se precede o uguaglia ogni elemento di $B.$ È minimale in $B$ se nessun elemento di $B$ è strettamente minore di $m.$ In termini formali si ha:

$$
\begin{align}
m\text{ è il minimo di }B &\iff \forall \ b\in B,\quad m\preceq b \tag{9}\\[6pt]
m\text{ è minimale in }B &\iff \forall \ b\in B,\quad (b\preceq m \implies b=m) \tag{10}
\end{align}
$$

## Relazioni di equivalenza

Passiamo ora alle relazioni di equivalenza ovvero una relazione $\sim$ su $A$ che è riflessiva, simmetrica e transitiva. Per ogni $a,b,c\in A,$ queste proprietà si esprimono rispettivamente come segue:

$$
\begin{align}
&a\sim a \tag{11}\\[6pt]
&a\sim b \implies b\sim a \tag{12}\\[6pt]
&(a\sim b \ \text{e}\ b\sim c) \implies a\sim c \tag{13}
\end{align}
$$

Se confrontiamo le precedenti relazioni con gli assiomi dell'ordine parziale notiamo che a cambiare è la seconda condizione. Infatti, la proprietà simmetrica della $(12)$ permette di scambiare i due elementi in ogni coppia appartenente alla relazione. Per esempio, $2$ ha la stessa parità di $6$ e $6$ ha la stessa parità di $2.$ Per quanto riguarda la riflessività $(11),$ ogni intero ha la stessa parità di sé stesso mentre per la transitività $(13),$ osserviamo che, se $a$ e $c$ hanno entrambi la parità di $b,$ sono entrambi pari o entrambi dispari. La relazione così definita su $\mathbb{Z}$ è dunque una relazione di equivalenza.

Se adesso fissiamo un elemento $a\in A,$ e raccogliamo tutti gli elementi equivalenti ad $a$ otteniamo un sottoinsieme  detto classe di equivalenza di $a$ che si indica con la seguente identità:

$$
\begin{align}
[a] &= \{x\in A\mid x\sim a\} \tag{14}
\end{align}
$$

Se applichiamo la $(14)$ alla relazione di parità, gli interi $2$ e $6$ rappresentano la stessa classe degli interi pari, mentre ad esempio $[3]$ è la classe degli interi dispari. Queste due classi formano una partizione di $\mathbb{Z}.$ Dimostriamo che le classi distinte di qualunque relazione di equivalenza su $A$ formano una partizione di $A$ e per farlo verifichiamo che siano non vuote, che la loro unione sia $A$ e che siano a due a due disgiunte. Per la proprietà riflessiva, ogni $a\in A$ appartiene a $[a],$ quindi le classi sono non vuote e ricoprono $A.$ Supponiamo ora che $z$ appartenga sia a $[a]$ sia a $[b].$ Per la definizione $(14),$ la prima appartenenza significa che $z\sim a,$ la seconda che $z\sim b.$ Per simmetria, da $z\sim a$ otteniamo $a\sim z.$ Applicando la transitività ad $a\sim z$ e $z\sim b,$ ricaviamo $a\sim b.$ Poiché vale anche $b\sim a,$ la transitività dà $x\sim a$ se e solo se $x\sim b.$ Ogni elemento di una classe appartiene dunque anche all'altra. Abbiamo così dimostrato che due classi di equivalenza con un elemento in comune coincidono:

$$
\begin{align}
[a]\cap[b]\neq\emptyset &\implies [a]=[b] \tag{15}
\end{align}
$$

Abbiamo dimostrato che le classi di una relazione di equivalenza su $A$ formano una partizione di $A.$ Dimostriamo ora che ogni partizione $\mathcal{P}$ di $A$ determina un'unica relazione di equivalenza su $A$ le cui classi sono proprio i sottoinsiemi che compongono $\mathcal{P},$ e sono detti blocchi della partizione. Per ogni $a,b\in A,$ poniamo:

$$
\begin{align}
a\sim b &\iff \exists\, C\in\mathcal{P}\colon a\in C \ \text{e}\ b\in C \tag{16}
\end{align}
$$

Ogni elemento appartiene a un blocco, quindi la relazione è riflessiva ma è anche simmetrica, perché scambiare $a$ e $b$ nella $(16)$ lascia invariato il blocco che li contiene. Per verificare la transitività, supponiamo che $a\sim b$ e $b\sim c.$ Il blocco che contiene $a$ e $b$ coincide con quello che contiene $b$ e $c,$ perché sappiamo che $b$ appartiene a un unico blocco, quindi anche $a$ e $c$ appartengono allo stesso blocco, perciò si può concludere che $a\sim c.$

La $(16)$ definisce una relazione di equivalenza per la quale $[a]$ coincide con il blocco che contiene $a.$ Per qualunque relazione di equivalenza, dalla $(14)$ segue che $a\sim b$ se e solo se $a\in[b].$ Una volta fissati i blocchi come classi, l'appartenenza di $a$ al blocco di $b$ determina quindi la relazione per ogni coppia $(a,b)$ e questo conclude la dimostrazione.