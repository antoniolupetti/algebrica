---
title: Normal Distribution
source: https://algebrica.org/normal-distribution/
license: CC BY-NC 4.0
tags:
  - central-limit-theorem
  - continuous-random-variables
  - expected-value
  - normal-distribution
  - probability
  - probability-density-function
  - standard-normal-distribution
  - statistics
  - variance
---
## Definizione

La distribuzione normale, detta anche distribuzione gaussiana, è una distribuzione di probabilità continua che descrive una variabile aleatoria continua $X$ i cui valori si concentrano attorno a un valore centrale, con scostamenti via via meno frequenti al crescere della loro ampiezza. Questa distribuzione si indica con:

$$X \sim \mathcal{N}(\mu, \sigma^{2})\tag{1}$$

Una variabile aleatoria $X$ che segue questa distribuzione si dice dunque normale o gaussiana e la sua funzione di densità di probabilità è data da:

$$\mathcal{N}(x; \mu, \sigma) = \frac{1}{\sqrt{2\pi}\sigma} e^{-\frac{(x-\mu)^{2}}{2\sigma^{2}}} \tag{2}$$

La media $\mu\in\mathbb{R}$ individua il centro della curva, mentre la deviazione standard $\sigma\gt 0$ ne determina la larghezza, come mostra la figura:

![IMG. 1](../svg/normal-distribution-1.svg)

La retta $x=\mu$ divide in due parti uguali l'area sotto la curva. Per simmetria, $P(X\lt\mu)=P(X\gt\mu)=1/2.$ La curva ha due punti di flesso che si trovano nelle posizioni:

$$
\begin{align}
x &= \mu - \sigma \\[6pt]
x &= \mu + \sigma
\end{align}
$$

Un'altra caratteristica della curva è che alle due estremità la densità tende a zero e quindi l'asse delle $x$ è un asintoto orizzontale. Al variare di $\mu,$ la curva trasla lungo l'asse orizzontale conservando la propria forma. Ricapitolando, la $(1)$ ha media:

$$E(X) = \mu \tag{3}$$

La sua varianza è invece data da:

$$\mathrm{Var}(X) = \sigma^{2} \tag{4}$$

E dalla $(4)$ la deviazione standard è:

$$\mathrm{SD}(X) = \sigma \tag{5}$$

Come abbiamo accennato sopra, l'area sotto la curva è pari a uno e questo valore si calcola con l'integrale improprio della funzione di densità della $(2)$ che si può scrivere nel seguente modo:

$$\frac{1}{\sqrt{2\pi}\sigma} \int_{-\infty}^{+\infty} e^{-\frac{(x-\mu)^{2}}{2\sigma^{2}}} \ dx = 1 \tag{6}$$

Integrando la densità tra $x_0$ e $x_1$ si ottiene la probabilità che $X$ assuma un valore in questo intervallo. Nella figura tale probabilità corrisponde all'area evidenziata:

![IMG. 2](../svg/normal-distribution-2.svg)

Dalla $(2)$ si ottiene:

$$ \tag{7}
\begin{align}
P(x_0 \lt X \lt x_1) &= \int_{x_0}^{x_1} \mathcal{N}(x; \mu, \sigma) \ dx \\[6pt]
&= \frac{1}{\sqrt{2\pi}\sigma} \int_{x_0}^{x_1} e^{-\frac{(x-\mu)^{2}}{2\sigma^{2}}} \ dx
\end{align}
$$

Poiché la densità normale non ammette una primitiva elementare, si può approssimare la probabilità nella $(7)$ mediante integrazione numerica.

## Distribuzione normale standard

La distribuzione normale della $(1)$ si può ricondurre a una forma detta normale standard, con media $0$ e deviazione standard $1.$ Questa forma si ottiene introducendo una variabile standardizzata $Z,$ definita in questo modo:

$$Z = \frac{X - \mu}{\sigma} \tag{8}$$

Dalla relazione inversa della $(8),$ $X=\mu+\sigma Z,$ si può risalire facilmente al valore originario di $X.$ Poiché una trasformazione affine di una variabile normale come quella della $(8)$ è ancora normale, si ha che la normale standard è definita come:

$$Z \sim \mathcal{N}(0,1)\tag{9}$$

Per un generico intervallo $[x_0, x_1],$ come quello della figura riportata in alto, l'area sotto la curva, e quindi la probabilità, è data dal seguente integrale:

$$P(x_0 \lt X \lt x_1) = \frac{1}{\sqrt{2\pi}\sigma} \int_{x_0}^{x_1} e^{-\frac{(x-\mu)^{2}}{2\sigma^{2}}} \ dx \tag{10}$$

Ponendo $z=(x-\mu)/\sigma$ nell'integrale della $(10),$ come nella $(8),$ si ottengono i seguenti estremi:

$$
\begin{align}
z_0 &= \frac{x_0-\mu}{\sigma} \notag \\[6pt]
z_1 &= \frac{x_1-\mu}{\sigma} \tag{11}
\end{align}
$$

Poiché $dx=\sigma \ dz,$ il fattore $\sigma$ si semplifica con quello al denominatore della $(10)$ e così otteniamo:

$$\tag{12}
\begin{align}
P(x_0 \lt X \lt x_1)
&= \frac{1}{\sqrt{2\pi}}\int_{z_0}^{z_1} e^{-z^2/2} \ dz \\[12pt]
&= P(z_0 \lt Z \lt z_1)
\end{align}
$$

Quindi, per calcolare la probabilità nella $(12)$ basta sottrarre dal valore cumulato in $z_1$ quello in $z_0.$

## Funzione di ripartizione

Introduciamo adesso il concetto di funzione di ripartizione per esprimere la probabilità cumulata che compare nel calcolo della $(12).$ Per la normale standard $Z,$ questa funzione si indica con $\Phi$ e associa a ogni $z\in\mathbb{R}$ la probabilità che $Z$ sia minore o uguale a $z$:

$$
\begin{align}
\Phi(z) &= P(Z \le z) \notag \\[6pt]
        &= \frac{1}{\sqrt{2\pi}}\int_{-\infty}^{z} e^{-t^2/2} \ dt \tag{13}
\end{align}
$$

Con questa notazione, la probabilità nella $(12)$ si scrive $P(z_0\lt Z\lt z_1)=\Phi(z_1)-\Phi(z_0).$

Per riscrivere l'integrale nella $(13)$ in termini della funzione degli errori, ricordiamo la sua definizione:

$$\mathrm{erf}(x)=\frac{2}{\sqrt{\pi}}\int_0^x e^{-u^2} \ du \tag{14}$$

Come abbiamo visto all'inizio, anche nella $(13)$ l'integrale della densità da $-\infty$ a $0$ vale $1/2$ e quindi nel tratto da $0$ a $z,$ la sostituzione $u=t/\sqrt{2}$ riconduce l'integrale alla forma della $(14)$ e si ottiene:

$$
\begin{align}
\Phi(z) &= \frac{1}{2}+\frac{1}{\sqrt{\pi}}\int_0^{z/\sqrt{2}} e^{-u^2} \ du \notag \\[6pt]
        &= \frac{1}{2}\left(1+\mathrm{erf}\left(\frac{z}{\sqrt{2}}\right)\right) \tag{15}
\end{align}
$$

Per $z=0$ la $(15)$ dà $\Phi(0)=1/2$ e, per simmetria, l'area a sinistra di $-z$ è uguale a quella a destra di $z,$ quindi si ha:

$$\Phi(-z)=1-\Phi(z) \tag{16}$$

La $(16)$ è una relazione fondamentale perché permette di usare una tavola della normale standard anche quando riporta soltanto valori per $z\ge 0.$ In generale, per una variabile $X\sim\mathcal{N}(\mu,\sigma^2),$ basta standardizzare la soglia $x$ come nella $(8)$ e leggere la probabilità cumulata corrispondente che è data da:

$$P(X\le x)=\Phi\left(\frac{x-\mu}{\sigma}\right) \tag{17}$$

## Quantili

Nella $(17)$ abbiamo ricavato la probabilità cumulata a partire da una soglia, ma in alcuni problemi è nota la probabilità $\alpha\in(0,1)$ e quello che si vuole determinare è la soglia data dalla funzione inversa di $\Phi:$

$$z_\alpha=\Phi^{-1}(\alpha)$$

Questa soglia è definita quantile di ordine $\alpha$ della normale standard e soddisfa la seguente relazione:

$$P(Z\le z_\alpha)=\Phi(z_\alpha)=\alpha \tag{18}$$

In pratica, un quantile $z_\alpha$ è l'argomento al quale, nella tavola di $\Phi,$ corrisponde il valore $\alpha.$ Tra i quantili più usati nella stima per intervalli si hanno i seguenti valori:

| $\alpha$   | $0.90$ | $0.95$  | $0.975$ | $0.99$ | $0.995$ |
| ---------- | ------ | ------- | ------- | ------ | ------- |
| $z_\alpha$ | $1.28$ | $1.645$ | $1.96$  | $2.33$ | $2.58$  |

Ad esempio, usiamo la tabella per determinare il valore $t\ge 0$ per cui l'intervallo $[-t,t]$ contiene il $95\%$ della probabilità. Sempre per la simmetria della $(16)$ si ha:

$$
\begin{align}
P(|Z|\le t) &= \Phi(t)-\Phi(-t) \notag \\[6pt]
            &= 2\Phi(t)-1 \tag{19}
\end{align}
$$

Ponendo $2\Phi(t)-1=0.95$ nella $(19),$ si ottiene $\Phi(t)=0.975$ e, cercando questo valore nella tabella, si legge che $t=z_{0.975}\approx 1.96.$

## Regola dei tre sigma

Vediamo ora la regola dei tre sigma, che si ricava ponendo $t=1,2,3$ nella $(19),$ in modo da ottenere le probabilità che una variabile normale $X$ disti dalla media al più una, due o tre deviazioni standard.

![IMG. 3](../svg/normal-distribution-3.svg)

Nella figura, le aree sotto la curva si leggono a partire dalla media:

+ L'intervallo $[\mu-\sigma,\mu+\sigma]$ contiene circa il $68\%$ della probabilità, ripartito per simmetria in due aree di circa il $34{,}1\%$ ciascuna.
+ Estendendo l'intervallo fino a $\mu\pm2\sigma,$ si aggiunge circa il $13{,}6\%$ su ciascun lato e la probabilità complessiva sale a circa il $95\%.$
+ Estendendolo fino a $\mu\pm3\sigma,$ si aggiunge un ulteriore $2{,}1\%$ circa su ciascun lato e si raggiunge il $99{,}7\%$ circa.

Queste percentuali corrispondono ai valori della probabilità calcolata per la normale standard dati da:

$$
\begin{align}
P(|Z|\le 1) &= 2\Phi(1)-1 \approx 68{,}27\% \\[6pt]
P(|Z|\le 2) &= 2\Phi(2)-1 \approx 95{,}45\% \\[6pt]
P(|Z|\le 3) &= 2\Phi(3)-1 \approx 99{,}73\%
\end{align}
$$

Oltre le tre suddette deviazioni standard rimane circa lo $0{,}3\%$ della probabilità, diviso in parti uguali tra le due code. In certi problemi questa probabilità è trascurabile.

La distribuzione normale può anche approssimare una distribuzione discreta. Per esempio, una variabile binomiale è la somma di $n$ variabili di Bernoulli indipendenti con la stessa probabilità di successo $p.$ Per il [teorema centrale del limite](central-limit-theorem.md), se $0\lt p\lt 1$ è fissato e $n$ cresce, la distribuzione binomiale standardizzata converge in distribuzione alla normale standard.