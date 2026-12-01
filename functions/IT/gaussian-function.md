---
title: Gaussian Function
source: https://algebrica.org/gaussian-function/
license: CC BY-NC 4.0
tags:
  - exponential-function
  - functions
  - gaussian-function
  - improper-integrals
  - normal-distribution
  - probability-density-function
---

## Definizione

Una funzione gaussiana è una funzione di variabile reale definita, per tre parametri reali $a,$ $b$ e $c$ con $c \neq 0,$ dalla seguente formula:

$$f(x) = ae^{-\frac{(x-b)^{2}}{2c^{2}}} \tag{1}$$

Nel seguito assumiamo $a \gt 0$ e $c \gt 0.$ Il grafico della $(1)$ è una campana di altezza $a,$ centrata in $x=b,$ che si allarga al crescere di $c:$

![IMG. 1](../svg/gaussian-function-1.svg)

Per ricondurre la campana in figura a una curva di altezza unitaria centrata in $t=0$, poniamo $t=(x-b)/c$ e dividiamo la $(1)$ per $a$ ottenendo così la gaussiana in forma ridotta:

$$g(t)=e^{-t^{2}/2} \tag{2}$$

Per risalire al grafico di $f,$ a ogni punto $(t,g(t))$ associamo il punto:

$$(b+ct,ag(t)) \tag{3}$$

+ Il dominio della funzione è tutto $\mathbb{R}.$
+ Poiché $a \gt 0$ e l'esponenziale è positivo, si ha che $f(x) \gt 0$ per ogni $x.$
+ L'immagine della funzione è l'intervallo $(0, a].$
+ Il grafico è simmetrico rispetto alla retta $x = b.$
+ I limiti a $\pm \infty$ sono $0,$ quindi l'asse delle $x$ è un asintoto orizzontale della funzione.

Nella $(1)$ l'esponente è nullo per $x=b$ e negativo altrove, quindi $f(b)=a$ è il massimo della funzione. All'infinito le due code tendono a zero più rapidamente di ogni esponenziale $e^{-k|x|}$ con $k \gt 0,$ ossia:

$$\lim_{|x| \to +\infty} f(x)e^{k|x|} = 0 \tag{4}$$

## Derivata, monotonia, punti di flesso e concavità

Per determinare la monotonia della gaussiana, deriviamo la $(1)$ con la regola della catena e otteniamo la seguente uguaglianza:

$$
\begin{align}
f'(x) &= ae^{-\frac{(x-b)^2}{2c^2}}\left(-\frac{x-b}{c^2}\right) \\[6pt]
      &= -\frac{x-b}{c^2}f(x) \tag{5}
\end{align}
$$

Poiché $f(x) \gt 0,$ dalla $(5)$ segue che la gaussiana è strettamente crescente per $x \lt b$ e strettamente decrescente per $x \gt b$ e il punto di massimo in $x=b$ è il suo unico punto stazionario. Per individuare i punti di flesso, dobbiamo trovare i punti dove la derivata seconda cambia segno e quindi deriviamo la $(5)$ con la regola del prodotto e sostituiamo a $f'(x)$ la sua espressione, ottenendo:

$$
\begin{align}
f''(x) &= -\frac{f(x)}{c^2}-\frac{x-b}{c^2}f'(x) \\[6pt]
       &= -\frac{f(x)}{c^2}+\frac{(x-b)^2}{c^4}f(x) \\[6pt]
       &= \frac{f(x)}{c^4}\bigl((x-b)^2-c^2\bigr) \tag{6}
\end{align}
$$

Poiché $f(x) \gt 0,$ dalla $(6)$ segue che $f''(x)=0$ quando $(x-b)^2=c^2,$ ossia per $x=b-c$ e $x=b+c.$ Il segno della derivata seconda nei tre intervalli è dato da:

$$
\begin{align}
f''(x) &\lt 0 && \text{per } b-c \lt x \lt b+c \tag{7} \\[6pt]
f''(x) &\gt 0 && \text{per } x \lt b-c \text{ oppure } x \gt b+c \tag{8}
\end{align}
$$

La concavità è quindi rivolta verso il basso nell'intervallo della $(7)$ e verso l'alto nei due intervalli della $(8).$ Si hanno quindi due punti di flesso, di ascisse $b-c$ e $b+c$ e, per la $(1),$ di ordinata comune $ae^{-1/2}.$

## Come si misura la larghezza della campana

Come abbiamo visto all'inizio, la larghezza della campana è funzione del parametro $c$ della $(1)$. Una misura è data dalla distanza tra i due punti in cui il grafico incontra la retta $y=a/2,$ a metà della sua altezza massima. Per trovarne le ascisse poniamo $f(x)=a/2$ nella $(1),$ dividiamo per $a$ e prendiamo il logaritmo di entrambi i membri:

$$
\begin{align}
e^{-\frac{(x-b)^2}{2c^2}} &= \frac12 \\[6pt]
-\frac{(x-b)^2}{2c^2} &= -\ln 2 \\[6pt]
x &= b\pm c\sqrt{2\ln 2} \tag{9}
\end{align}
$$

Nella $(9)$ il segno meno dà l'ascissa del punto a sinistra di $b,$ il segno più quella del punto a destra e la distanza tra questi punti è la cosiddetta larghezza a metà altezza (FWHM, dall'inglese "full width at half maximum"):

$$
\begin{align}
\mathrm{FWHM} &= \left(b+c\sqrt{2\ln 2}\right)-\left(b-c\sqrt{2\ln 2}\right) \\[6pt]
              &= 2c\sqrt{2\ln 2} \tag{10}
\end{align}
$$

La $(10)$ dimostra dunque che la larghezza dipende soltanto da $c,$ mentre l'altezza $a$ e la posizione $b$ del massimo non influiscono sulla misura.

## Area sotto una gaussiana

Dopo la larghezza, vediamo come calcolare l'area $A$ sotto la curva della gaussiana e per farlo dobbiamo ricondurre la $(1)$ all'[integrale di Gauss](../gaussian-integral/) ponendo:

$$t=(x-b)/(c\sqrt{2})$$

L'esponente della $(1)$ diventa così $-t^2$ e il differenziale è $dx=c\sqrt{2} \ dt$ e quindi si ha: 

$$
\begin{align}
A &= \int_{-\infty}^{+\infty} ae^{-\frac{(x-b)^2}{2c^2}} \ dx \\[6pt]
  &= ac\sqrt{2}\int_{-\infty}^{+\infty}e^{-t^2} \ dt \\[6pt]
  &= ac\sqrt{2\pi} \tag{11}
\end{align}
$$

Dalla $(11)$ si vede quindi che l'area è proporzionale all'altezza $a$ e al parametro $c$ che determina la larghezza della curva:

![IMG. 2](../svg/gaussian-function-2.svg)

Nel calcolo delle probabilità, la funzione gaussiana si usa come densità per descrivere come si distribuiscono i valori di una variabile aleatoria e l'area sotto la sua curva su un intervallo rappresenta la probabilità che la variabile assuma un valore in quell'intervallo. Poiché sappiamo che la probabilità complessiva è $1$, si sceglie un'altezza $a$ in modo che anche l'area totale sia $A=1$ e dalla $(11)$ si ricava $a=1/(c\sqrt{2\pi}).$ Sostituendo questo valore nella $(1)$ si ottiene la densità della distribuzione normale di media $b$ e deviazione standard $c,$ a cui è dedicata una specifica voce:

$$f(x)=\frac{1}{c\sqrt{2\pi}}e^{-\frac{(x-b)^2}{2c^2}} \tag{12}$$

## Prodotti e convoluzioni

Consideriamo due gaussiane della forma $(1),$ di altezze $a_1,a_2,$ centri $b_1,b_2$ e parametri di larghezza $c_1,c_2.$ Il loro prodotto si calcola moltiplicando i valori delle due funzioni nella stessa ascissa $x:$

$$
\begin{align}
f_1(x)f_2(x)
&=\left(a_1e^{-\frac{(x-b_1)^2}{2c_1^2}}\right)
  \left(a_2e^{-\frac{(x-b_2)^2}{2c_2^2}}\right) \\[6pt]
&=a_1a_2e^{-\frac{(x-b_1)^2}{2c_1^2}-\frac{(x-b_2)^2}{2c_2^2}}
\end{align}
$$

Per riscrivere il prodotto nella forma $(1),$ raccogliamo nell'esponente i termini in $x^2$ e in $x.$ Il loro confronto con i termini corrispondenti di $-(x-b)^2/(2c^2)$ determina la larghezza e il centro sulla base delle seguenti relazioni:

$$
\begin{align}
\frac{1}{c^2} &= \frac{1}{c_1^2}+\frac{1}{c_2^2} \notag \\[6pt]
\frac{b}{c^2} &= \frac{b_1}{c_1^2}+\frac{b_2}{c_2^2} \tag{13}
\end{align}
$$

Avendo determinato $c$ e $b$ dalla $(13),$ i due esponenti differiscono solo per una costante e il prodotto quindi diventa una gaussiana di centro $b$ e altezza $f_1(b)f_2(b),$ data da:

$$f_1(x)f_2(x)=f_1(b)f_2(b)e^{-\frac{(x-b)^2}{2c^2}} \tag{14}$$

Dalla $(13)$ segue che $c$ è minore sia di $c_1$ sia di $c_2,$ quindi il prodotto ha una campana più stretta di entrambe le gaussiane iniziali. Per due variabili normali indipendenti con densità $f_1$ e $f_2,$ la densità della somma è data dalla convoluzione:

$$(f_1*f_2)(x)=\int_{-\infty}^{+\infty}f_1(t)f_2(x-t) \ dt \tag{15}$$

La somma delle due variabili ha distribuzione normale con media $b_1+b_2$ e varianza $c_1^2+c_2^2.$ La sua deviazione standard $\sqrt{c_1^2+c_2^2}$ è maggiore sia di $c_1$ sia di $c_2,$ quindi la campana della convoluzione è più larga di ciascuna delle due campane iniziali.
