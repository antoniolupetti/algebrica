---
title: Dirichlet Function
source: https://algebrica.org/dirichlet-function/
license: CC BY-NC 4.0
tags:
  - differentiability
  - discontinuity
  - lebesgue-integration
  - riemann-integrability
---
## Definizione

La funzione di Dirichlet $D : \mathbb{R} \to \{0, 1\}$ è la funzione indicatrice $\mathbf{1}_{\mathbb{Q}}$ dell'insieme dei numeri razionali. Ricordiamo che una funzione indicatrice di un generico insieme $A,$ denotata con $\mathbf{1}_A,$ vale $1$ quando $x$ appartiene ad $A$ e $0$ altrimenti. La funzione di Dirichlet assume quindi il valore $1$ quando $x$ è razionale e $0$ quando è irrazionale. In termini formali si scrive come:

$$ \tag{1}
D(x) = \mathbf{1}_{\mathbb{Q}}(x) =
\begin{cases}
1 & \text{se } x \in \mathbb{Q} \\[6pt]
0 & \text{se } x \in \mathbb{R} \setminus \mathbb{Q}
\end{cases}
$$

Le proprietà della $(1)$ sono riepilogate di seguito:

+ Il dominio è tutto $\mathbb{R}$
+ L'immagine è l'insieme $\{0, 1\}$
+ Per quanto riguarda la limitatezza si ha che $0 \leq D(x) \leq 1$ per ogni $x \in \mathbb{R}$
+ La funzione è pari, e quindi vale $D(-x) = D(x).$

La definizione $(1)$ permette anche di determinare i periodi di $D.$ Se $r$ è razionale, $x+r$ è razionale esattamente quando lo è $x,$ quindi per ogni $x$ vale:

$$D(x+r)=D(x) \tag{2}$$ 
Viceversa, se $r$ è un periodo, per $x=0$ la $(2)$ dà la seguente uguaglianza per cui $r$ è razionale:

$$D(r)=D(0)=1$$

I periodi della funzione sono perciò tutti e soli i razionali non nulli mentre non esiste un periodo fondamentale perché, per definizione, è dato dal più piccolo periodo positivo e per la funzione di Dirichlet un tale minimo non esiste, perché per ogni razionale $r \gt 0$ anche $r/2$ è razionale e soddisfa $0 \lt r/2 \lt r.$ 

Studiamo ora la continuità di $D,$ fissando un punto $x_0 \in \mathbb{R}.$ Poiché i razionali e gli irrazionali sono densi nella retta reale, in ogni intorno di $x_0$ la funzione assume entrambi i valori della $(1).$ Per ogni $\delta \gt 0$ possiamo quindi scegliere un punto $x$ per cui valgono entrambe le condizioni:

$$
\begin{gathered}
0 \lt |x-x_0| \lt \delta \\[6pt]
|D(x)-D(x_0)| = 1
\end{gathered} \tag{3}
$$

Se $D$ fosse continua in $x_0,$ per ogni $\varepsilon \gt 0$ potremmo scegliere un intorno di $x_0$ in cui per tutti i punti $x$ deve valere la seguente disuguaglianza:

$$|D(x)-D(x_0)| \lt \varepsilon$$

Scegliamo $\varepsilon=1/2$ perché è minore dello scarto $1$ che, per la $(3),$ si verifica in ogni intorno e notiamo che per quanto si riduca $\delta,$ esiste un punto $x$ dell'intorno per cui vale:

$$
|D(x)-D(x_0)| = 1 \gt \frac{1}{2} = \varepsilon \tag{4}
$$

La $(4)$ contraddice la condizione di continuità in $x_0$ e poiché $x_0$ è un punto arbitrario, possiamo concludere che $D$ è discontinua ovunque e quindi non derivabile. Lo stesso argomento mostra che in nessun punto $x_0$ esiste il limite di $D(x)$ per $x \to x_0,$ perché lungo i razionali la funzione vale sempre $1$ e lungo gli irrazionali sempre $0.$

Pur essendo discontinua in ogni punto, la funzione di Dirichlet si può ottenere anche a partire da funzioni continue mediante due passaggi al limite:

$$D(x) = \lim_{k \to \infty} \lim_{j \to \infty} \cos^{2j}(k!\pi x) \tag{5}$$

La $(5)$ mostra che la funzione di Dirichlet si ottiene da funzioni continue con due passaggi al limite puntuale. Un solo passaggio darebbe una funzione di prima classe di Baire, che su $\mathbb{R}$ ha un insieme denso di punti di continuità. Poiché $D$ è discontinua ovunque, la sua classe di Baire è esattamente due.

## Integrabilità secondo Riemann e Lebesgue

Vediamo ora come la densità dei razionali e degli irrazionali, già usata per dimostrare la discontinuità di $D,$ determini le somme di Darboux e per farlo consideriamo una partizione $P$ di $[a,b],$ con $a \lt b.$ In ciascun sottointervallo, $D$ assume entrambi i valori della $(1),$ quindi il minimo è $0$ e il massimo è $1.$ Perciò, sommando i prodotti di ciascun minimo o massimo per la lunghezza del relativo sottointervallo, otteniamo:

$$
\begin{align}
L(D,P) &= 0 \notag \\[6pt]
U(D,P) &= b-a \tag{6}
\end{align}
$$

Per il criterio di Darboux, $D$ sarebbe integrabile secondo Riemann se la differenza tra le due somme si potesse rendere arbitrariamente piccola, ma dalla $(6)$ si vede invece che tale differenza vale $b-a \gt 0$ per ogni partizione, e quindi $D$ non è integrabile secondo Riemann su $[a,b].$

La funzione $D$ è però integrabile secondo Lebesgue, perché i punti in cui vale $1$ formano un insieme numerabile e quindi di misura nulla. Poiché l'integrale di una funzione indicatrice coincide con la misura dell'insieme che essa indica, su ogni insieme misurabile $E \subseteq \mathbb{R}$ basta misurare i razionali contenuti in $E.$ Quindi, indicando con $\lambda$ la misura di Lebesgue, si ottiene la seguente uguaglianza:

$$
\int_E D(x) \ d\lambda = \lambda(E \cap \mathbb{Q}) = 0 \tag{7}
$$

Ponendo $E=\mathbb{R}$ nella $(7),$ si conclude che $D$ è integrabile secondo Lebesgue anche sull'intera retta reale.
