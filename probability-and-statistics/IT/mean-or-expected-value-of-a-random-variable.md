---
title: Mean or Expected Value of a Random Variable
source: https://algebrica.org/mean-or-expected-value-of-a-random-variable/
license: CC BY-NC 4.0
tags:
  - expected-value
  - mean
  - probability
  - random-variables
  - statistics
---

## Media e valore atteso di una variabile aleatoria

Il valore atteso di una variabile aleatoria è la media della sua distribuzione di probabilità. Consideriamo, ad esempio, il risultato $X$ del lancio di un dado a sei facce, in cui ciascun esito possibile ha probabilità $1/6.$ In questo caso il valore atteso è dato dalla media aritmetica: 

$$E(X) = \frac{1+2+3+4+5+6}{6} = 3{,}5 \tag{1}$$

Il valore $3{,}5$ si ottiene considerando tutti e sei i possibili risultati del dado. Per calcolare invece la media campionaria si considerano solo i risultati osservati, quindi se in tre lanci escono $2,$ $4$ e $6,$ la loro media è:

$$(2+4+6)/3=4$$

In termini formali, consideriamo una variabile aleatoria $X$ definita su uno spazio di probabilità in cui $\Omega$ è l'insieme dei possibili esiti, $\omega$ indica un singolo esito e $P$ è la misura che assegna a ciascun evento la sua probabilità. Se $X$ è integrabile, ossia se $E(|X|) \lt +\infty,$ il suo valore atteso è finito ed è dato da:

$$\mu = E(X) = \int_{\Omega} X(\omega) \ dP(\omega) \tag{2}$$

Il legame tra media campionaria e valore atteso è espresso da quella che è definita la legge forte dei grandi numeri. Ai nostri fini basta conoscere che se $X$ è integrabile e $X_1,X_2,\ldots$ sono variabili aleatorie indipendenti con la stessa distribuzione di $X,$ la loro media converge con probabilità uno al valore atteso:

$$\lim_{n\to\infty}\frac{X_1+\cdots+X_n}{n}=E(X) \tag{3}$$

Nel caso discreto, la definizione $(2)$ si applica come nel calcolo del dado della $(1)$ e cioè si moltiplica ogni possibile valore $x$ di $X$ per la sua probabilità $f(x)=P(X=x)$ e si sommano i prodotti:

$$\mu = E(X) = \sum_x x f(x) \tag{4}$$

Quando $X$ ammette una densità di probabilità $f,$ alla somma nella $(4)$ corrisponde l'integrale di $xf(x)$ e la media si calcola nel seguente modo:

$$\mu = E(X) = \int_{-\infty}^{+\infty} x f(x) \ dx \tag{5}$$

Vediamo ora alcune proprietà della media, supponendo di avere due variabili aleatorie integrabili $X$ e $Y$ definite sullo stesso spazio di probabilità. Per la proprietà di monotonia se $X \ge Y$ allora vale:

$$E(X) \ge E(Y) \tag{6}$$

Se moltiplichiamo una variabile aleatoria $X$ per una costante reale $c,$ il suo valore atteso è dato dalla seguente uguaglianza:

$$E(cX) = cE(X) \tag{7}$$

Infine, il valore atteso della somma di due variabili aleatorie è la somma dei rispettivi valori attesi e cioè:

$$E(X + Y) = E(X) + E(Y) \tag{8}$$

L'identità vale anche quando $X$ e $Y$ sono dipendenti. Combinando l'additività con l'omogeneità e con l'identità $E(c) = c,$ si ottiene $E(aX + b) = aE(X) + b$ per ogni coppia di costanti reali $a$ e $b.$

## Esempi

Facciamo ora un esempio di calcolo della media nel caso discreto scegliendo, in modo casuale, due pezzi provenienti da un processo produttivo nel quale ciascun pezzo ha probabilità $0{,}1$ di essere difettoso. Supponiamo che i difetti dei due pezzi siano indipendenti. Se $X$ indica il numero di pezzi difettosi tra i due selezionati, qual è il suo valore atteso? Innanzi tutto sappiamo che i possibili valori di $X$ sono $0,$ $1$ e $2$ e quindi possiamo rappresentare la distribuzione di probabilità nella seguente tabella:

| $x$ | $0$ | $1$ | $2$ |
|:--:|:--:|:--:|:--:|
| $f(x)$ | $0{,}9^2$ | $2 \cdot 0{,}1 \cdot 0{,}9$ | $0{,}1^2$ |
| $f(x)$ | $0{,}81$ | $0{,}18$ | $0{,}01$ |

Per calcolare la media usiamo la $(4)$ e sostituendo le probabilità della tabella si ottiene:

$$
\begin{align}
\mu = E(X) &= 0 \cdot 0{,}81 + 1 \cdot 0{,}18 + 2 \cdot 0{,}01 \\[6pt]
    &= 0 + 0{,}18 + 0{,}02 \\[6pt]
    &= 0{,}20
\end{align}
$$

In un campione di due pezzi il numero atteso di pezzi difettosi è $0{,}2.$

- - -

Passiamo ora al caso continuo, calcolando qual è la durata media di una lampadina se la sua durata può variare da $0$ a $25$ ore. Indichiamo con $X$ la durata in ore e assumiamo che abbia la seguente densità di probabilità:

$$
f(x) =
\begin{cases}
\dfrac{2x}{25^2} & 0 \le x \le 25 \\[6pt]
0 & \text{altrove}
\end{cases}
$$

Per calcolare la durata media applichiamo la $(5)$ alla densità e poiché $f(x)$ è nulla fuori dall'intervallo $[0,25],$ basta integrare tra gli estremi dell'intervallo ottenendo:

$$
\begin{align}
E(X) &= \int_0^{25} x \cdot \frac{2x}{25^2} \ dx \\[6pt]
     &= \frac{2}{25^2} \int_0^{25} x^2 \ dx \\[6pt]
     &= \frac{2}{25^2} \left[\frac{x^3}{3}\right]_0^{25} \\[6pt]
     &= \frac{50}{3} \tag{9}
\end{align}
$$

La $(9)$ dà una durata media di circa $16{,}67$ ore.

## Valore atteso di una funzione di due variabili aleatorie

Le formule $(4)$ e $(5)$ si estendono anche a una quantità che dipende da due variabili aleatorie del tipo:

$$Z=g(X,Y)$$

Supponiamo che $g$ sia misurabile e che $E(|Z|) \lt +\infty.$ Per calcolare $E(Z)$ si usa la distribuzione congiunta di $X$ e $Y.$ Nel caso discreto, ogni valore $g(x,y)$ è ponderato con la probabilità $f_{X,Y}(x,y)=P(X=x,Y=y)$ della coppia corrispondente. Il valore atteso è quindi:

$$E(Z) = \sum_x \sum_y g(x,y) f_{X,Y}(x,y) \tag{10}$$

Se la coppia $(X,Y)$ ammette una densità congiunta $f_{X,Y},$ alla somma della $(10)$ corrisponde un integrale doppio:

$$
\begin{align}
E(Z) &= \iint_{\mathbb{R}^2} g(x,y) f_{X,Y}(x,y) \ dy \ dx \\[6pt]
     &= \int_{-\infty}^{+\infty} \left(\int_{-\infty}^{+\infty} g(x,y) f_{X,Y}(x,y) \ dy\right) \ dx \tag{11}
\end{align}
$$

Consideriamo ad esempio un sacchetto che contiene tre gettoni numerati da $1$ a $3.$ Estraiamo un gettone a caso, poi lo rimettiamo nel sacchetto e ripetiamo l'estrazione. Se $X$ e $Y$ sono i due numeri estratti, qual è in media la distanza tra loro, dove per distanza intendiamo $Z=|X-Y|?$  Sappiamo innanzi tutto che le nove possibili coppie ordinate sono equiprobabili, quindi ciascuna ha probabilità $1/9.$ Nella tabella riportiamo il valore di $|x-y|$ per ogni coppia:

| $x$ | $y=1$ | $y=2$ | $y=3$ |
|:--:|:--:|:--:|:--:|
| $1$ | $0$ | $1$ | $2$ |
| $2$ | $1$ | $0$ | $1$ |
| $3$ | $2$ | $1$ | $0$ |

In pratica, le celle si leggono in questo modo: la distanza vale $0$ in tre casi, $1$ in quattro casi e $2$ nei due casi rimanenti. Usando la $(10)$ quindi otteniamo:

$$E(Z)=0\cdot\frac{3}{9}+1\cdot\frac{4}{9}+2\cdot\frac{2}{9}=\frac{8}{9} \tag{12}$$

Il risultato della $(12)$ significa che in media, i due numeri estratti distano quindi poco meno di $1$.

- - - 

Consideriamo un rettangolo di base $X$ e altezza $Y,$ misurate in metri. Le due misure sono indipendenti e uniformemente distribuite, la base tra $1$ e $2$ metri e l'altezza tra $1$ e $3$ metri. Qual è il valore atteso dell'area $Z=XY?$ Sappiamo che una densità uniforme è costante sul suo intervallo e l'area sotto il suo grafico deve essere $1.$ Per la base, l'intervallo ha lunghezza $2-1=1,$ quindi la densità vale $1,$ mentre per l'altezza, l'intervallo ha lunghezza $3-1=2,$ quindi la densità vale $1/2.$ Poiché $X$ e $Y$ sono indipendenti, la densità congiunta per le coppie con $1\le x\le 2$ e $1\le y\le 3$ è data da:

$$f_{X,Y}(x,y)=1\cdot(1/2)=1/2$$

Fuori da questi intervalli la densità congiunta è invece zero. Quindi, usando la $(11)$ otteniamo:

$$
\begin{align}
E(Z) &= \int_1^2 \left(\int_1^3 \frac{xy}{2} \ dy\right) \ dx \\[6pt]
     &= \int_1^2 \frac{x}{2}\left[\frac{y^2}{2}\right]_1^3 \ dx \\[6pt]
     &= \int_1^2 2x \ dx = \left[x^2\right]_1^2 = 3 \tag{13}
\end{align}
$$

L'area media del rettangolo è dunque di $3$ metri quadrati.