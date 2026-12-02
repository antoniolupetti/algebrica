---
title: Standard Normal Z Table
source: https://algebrica.org/standard-normal-z-table/
license: CC BY-NC 4.0
tags:
  - continuous-random-variables
  - cumulative-distribution-function
  - normal-distribution
  - probability
  - standard-normal-distribution
  - statistics
  - z-score
---
## Tavola della normale standard

Come abbiamo visto nella voce sulla distribuzione normale, se $X$ ha distribuzione $\mathcal{N}(\mu, \sigma^2),$ possiamo ottenere una variabile standardizzata $Z$ fatta in questo modo:

$$
\begin{align}
Z &= \frac{X-\mu}{\sigma} \tag{1}
\end{align}
$$

Per ogni scelta di $\mu$ e $\sigma>0,$ la variabile $Z$ definita dalla $(1)$ ha distribuzione normale standard $\mathcal{N}(0,1),$ con media $0$ e deviazione standard $1.$ La standardizzazione permette quindi di usare un'unica tavola, detta tavola $Z,$ per calcolare probabilità e valori critici di qualsiasi distribuzione normale. Per ogni valore di $z,$ la tavola riporta la probabilità cumulata alla sua sinistra che rappresenta il valore che la funzione di ripartizione $\Phi$ della normale standard assume proprio in $z:$

$$\Phi(z) = P(Z \le z) \tag{2}$$

Quindi la $(2)$ restituisce l'area sotto la curva normale standard da $-\infty$ fino a $z.$

![IMG. 1](../svg/standard-normal-z-table-1.svg)

Come sappiamo, il solo punto $z$ non contribuisce all'area sotto la curva, perché nelle distribuzioni continue la probabilità di un punto è pari a zero e quindi possiamo scrivere: 

$$P(Z = z) = 0\tag{3}$$

Per la $(3),$ la probabilità cumulata assume lo stesso valore sia che si includa o si escluda l'estremo $z,$ per cui vale la seguente uguaglianza:

$$P(Z < z) = P(Z \le z) \tag{4}$$

Vediamo adesso come è fatta la tavola $Z$ che nella sua forma completa copre un ampio intervallo di valori di $z.$ Di seguito riportiamo un estratto:

| z   | .00   | .01   | .02   | .03   | .04   | .05   | .06   | .07   | .08   | ... |
|-----|-------|-------|-------|-------|-------|-------|-------|-------|-------|-----|
| 0.0 | .5000 | .5040 | .5080 | .5120 | .5160 | .5199 | .5239 | .5279 | .5319 | ... |
| 0.1 | .5398 | .5438 | .5478 | .5517 | .5557 | .5596 | .5636 | .5675 | .5714 | ... |
| 0.2 | .5793 | .5832 | .5871 | .5910 | .5948 | .5987 | .6026 | .6064 | .6103 | ... |
| 0.3 | .6179 | .6217 | .6255 | .6293 | .6331 | .6368 | .6406 | .6443 | .6480 | ... |
| 0.4 | .6554 | .6591 | .6628 | .6664 | .6700 | .6736 | .6772 | .6808 | .6844 | ... |
| 0.5 | .6915 | .6950 | .6985 | .7019 | .7054 | .7088 | .7123 | .7157 | .7190 | ... |
| 0.6 | .7257 | .7291 | .7324 | .7357 | .7389 | .7422 | .7454 | .7486 | .7517 | ... |
| 0.7 | .7580 | .7611 | .7642 | .7673 | .7704 | .7734 | .7764 | .7794 | .7823 | ... |
| 0.8 | .7881 | .7910 | .7939 | .7967 | .7995 | .8023 | .8051 | .8078 | .8106 | ... |
| 0.9 | .8159 | .8186 | .8212 | .8238 | .8264 | .8289 | .8315 | .8340 | .8365 | ... |
| 1.0 | .8413 | .8438 | .8461 | .8485 | .8508 | .8531 | .8554 | .8577 | .8599 | ... |
| ... | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ... |

Per leggere la tavola si individua la riga usando la parte intera e la prima cifra decimale di $z,$ poi si sceglie la colonna corrispondente alla seconda cifra decimale e in questo modo, all'incrocio tra riga e colonna si legge la probabilità cumulata $\Phi(z).$ Per chiarire come si legge la tavola, cerchiamo la probabilità cumulata a sinistra di $z = 0.16.$ In $0.16,$ la cifra dei decimi è $1$ e quella dei centesimi è $6,$ quindi leggiamo la riga $0.1$ e la colonna $0.06.$ Al loro incrocio leggiamo $\Phi(0.16) \approx 0.5636$ e ciò significa che la probabilità che $Z$ assuma un valore minore o uguale a $0.16$ è circa il $56.36\%.$

| z   | .00   | .01   | .02   | .03   | .04   | .05   | .06   | .07   | .08   | ... |
|-----|-------|-------|-------|-------|-------|-------|-------|-------|-------|-----|
| 0.0 | .5000 | .5040 | .5080 | .5120 | .5160 | .5199 | .5239 | .5279 | .5319 | ... |
| 0.1 | .5398 | .5438 | .5478 | .5517 | .5557 | .5596 | .5636 | .5675 | .5714 | ... |
| ... | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ... |

La seguente figura rappresenta questa probabilità come area sotto la curva a sinistra di $z=0.16:$

$$P(Z < 0.16) \approx 0.5636 \tag{5}$$

![IMG. 2](../svg/standard-normal-z-table-2.svg)

Come sappiamo, l'area sotto la normale è pari a $1$, e quindi l'area a destra di $0.16$ si ottiene sottraendo dall'area totale, l'area a sinistra calcolata nella $(5).$ La probabilità che quindi $Z$ superi $0.16$ è data da:

$$
\begin{align}
P(Z > 0.16) &= 1 - \Phi(0.16) \\[6pt]
&\approx 1 - 0.5636 = 0.4364 \tag{6}
\end{align}
$$

Per identificare invece l'area tra $0$ e $0.16,$ sottraiamo da $\Phi(0.16)$ l'area a sinistra di $0,$ pari a $0.5$ per la simmetria della curva rispetto all'asse verticale e otteniamo:

$$
\begin{align}
P(0 < Z < 0.16) &= \Phi(0.16) - \Phi(0) \\[6pt]
&\approx 0.5636 - 0.5 = 0.0636 \tag{7}
\end{align}
$$

Per la stessa simmetria, l'area tra $-0.16$ e $0$ è uguale a quella tra $0$ e $0.16$ e quindi per l'intero intervallo raddoppiamo il risultato della $(7)$ e otteniamo:

$$
\begin{align}
P(-0.16 < Z < 0.16) &= 2P(0 < Z < 0.16) \\[6pt]
&\approx 2 \cdot 0.0636 = 0.1272 \tag{8}
\end{align}
$$

## Come combinare i valori della tavola

Adesso vediamo come estendere i calcoli dell'esempio precedente a una soglia $a$ o a un intervallo con estremi $a<b.$ Come nella $(6),$ per ottenere l'area a destra di $a$ sottraiamo dall'area totale, che è pari a $1,$ l'area alla sua sinistra:

$$
\begin{align}
P(Z>a) &= 1-\Phi(a) \tag{9}
\end{align}
$$

Per l'area compresa tra $a$ e $b$ procediamo come nella $(7),$ sottraendo dall'area a sinistra di $b$ quella a sinistra di $a:$

$$
\begin{align}
P(a<Z\le b) &= \Phi(b)-\Phi(a) \tag{10}
\end{align}
$$

Se la tavola riporta solo valori non negativi e uno degli estremi è negativo, possiamo ricavare la probabilità cumulata in quell'estremo per simmetria. Per $z>0,$ l'area a sinistra di $-z$ è uguale a quella a destra di $z,$ che per la $(9)$ vale $1-\Phi(z).$ Per esempio, applicando la $(10)$ con $a=-1.37$ e $b=2.01,$ otteniamo:

$$
\begin{align}
P(-1.37<Z\le 2.01) &= \Phi(2.01)-\Phi(-1.37) \\[6pt]
&= \Phi(2.01)+\Phi(1.37)-1 \\[6pt]
&\approx 0.9778+0.9147-1 = 0.8925 \tag{11}
\end{align}
$$

## Esempio

Per fare un esempio, consideriamo l'autonomia di una batteria che ha distribuzione normale con media $\mu = 8.0$ ore e deviazione standard $\sigma = 1.2$ ore e proviamo a calcolare la probabilità che una batteria duri meno di $6.5$ ore. Ricorriamo dunque alla standardizzazione, usando la $(1)$ e otteniamo:

$$z = \frac{x - \mu}{\sigma}$$

Per $x = 6.5$ ore, il valore standardizzato è dunque:

$$z = \frac{6.5 - 8.0}{1.2} = \frac{-1.5}{1.2} = -1.25$$

Quindi la probabilità cercata è $P(Z < -1.25) = \Phi(-1.25).$ Andiamo ora a cercare questo valore nella tabella $Z$:

| z     | .00   | .01   | .02   | .03   | .04   | .05   | .06   | .07   | .08   | ... |
|--------|-------|-------|-------|-------|-------|-------|-------|-------|-------|-----|
| -1.0   | .1587 | .1562 | .1539 | .1515 | .1492 | .1469 | .1446 | .1423 | .1401 | ... |
| -1.2   | .1151 | .1131 | .1112 | .1093 | .1075 | .1056 | .1038 | .1020 | .1003 | ... |
| -1.3   | .0968 | .0951 | .0934 | .0918 | .0901 | .0885 | .0869 | .0853 | .0838 | ... |
| ...    | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ... |

Per $z=-1.25,$ leggiamo la probabilità cercata all'incrocio tra la riga $-1.2$ e la colonna $0.05:$

$$
\begin{align}
P(X<6.5) &= P(Z<-1.25) \approx 0.1056 \tag{12}
\end{align}
$$

Quindi, nella figura, la probabilità espressa dalla $(12)$ corrisponde all'area sotto la normale standard a sinistra di $-1.25.$

![IMG. 3](../svg/standard-normal-z-table-3.svg)

Se la tavola riporta solo valori non negativi di $z,$ leggiamo $\Phi(1.25)\approx 0.8944.$ Per simmetria, l'area a sinistra di $-1.25$ è uguale a quella a destra di $1.25,$ quindi ritroviamo il valore della $(12):$

$$
\begin{align}
\Phi(-1.25) &= 1-\Phi(1.25) \\[6pt]
&\approx 1-0.8944 = 0.1056 \tag{13}
\end{align}
$$

Secondo i calcoli quindi, la probabilità che una batteria duri meno di $6.5$ ore è di circa il $10.56\%.$

- - -

Nell'esempio della batteria siamo partiti da $z$ per leggere la probabilità cumulata. Se invece conosciamo la probabilità $\alpha$ e dobbiamo cercare il valore di $z$ che lascia alla sua sinistra un'area pari ad $\alpha,$ dobbiamo leggere la tavola in senso inverso. Il valore cercato è il quantile di ordine $\alpha$ della normale standard, definito dalla seguente relazione:

$$
\begin{align}
\Phi(z_\alpha) &= P(Z\le z_\alpha)=\alpha \tag{14}
\end{align}
$$

Ad esempio, per $\alpha=0.85,$ cerchiamo tra le celle della tavola la probabilità più vicina a $0.85$ e quello che troviamo è $0.8508$ all'incrocio tra la riga $1.0$ e la colonna $0.04,$ da cui $z_{0.85}\approx 1.04.$

| z   | .00   | .01   | .02   | .03   | .04   | .05   | .06   | .07   | .08   | ... |
|-----|-------|-------|-------|-------|-------|-------|-------|-------|-------|-----|
| 0.9 | .8159 | .8186 | .8212 | .8238 | .8264 | .8289 | .8315 | .8340 | .8365 | ... |
| 1.0 | .8413 | .8438 | .8461 | .8485 | .8508 | .8531 | .8554 | .8577 | .8599 | ... |
| ... | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ...   | ... |
