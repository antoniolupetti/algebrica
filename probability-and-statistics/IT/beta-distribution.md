---
title: Beta Distribution
source: https://algebrica.org/beta-distribution/
license: CC BY-NC 4.0
tags:
  - beta-distribution
  - beta-function
  - continuous-random-variables
  - expected-value
  - gamma-function
  - normal-approximation
  - probability
  - probability-density-function
  - statistics
  - uniform-distribution
  - variance
---
## Definizione

La distribuzione beta è una distribuzione di probabilità continua definita sull'intervallo aperto $(0, 1)$ ed è caratterizzata da due parametri positivi, $\alpha$ e $\beta,$ che determinano la forma della densità di probabilità su tale intervallo, data dalla seguente formula:

$$f(x; \alpha, \beta) = \frac{x^{\alpha - 1}(1 - x)^{\beta - 1}}{B(\alpha, \beta)} \tag{1}$$

Il denominatore $B(\alpha, \beta)$ della densità $(1)$ si può esprimere in termini della funzione gamma mediante l'identità:

$$B(\alpha, \beta) = \dfrac{\Gamma(\alpha)\Gamma(\beta)}{\Gamma(\alpha + \beta)}$$

Per $\alpha \gt 0$ e $\beta \gt 0,$ la funzione beta è definita dal seguente integrale:

$$B(\alpha, \beta) = \int_0^1 t^{\alpha - 1}(1 - t)^{\beta - 1} \ dt \tag{2}$$

Per la $(2),$ il denominatore della $(1)$ coincide con l'integrale del numeratore su $(0, 1),$ per cui si ha:

$$\int_0^1 f(x; \alpha, \beta) \ dx = 1 \tag{3}$$

Integrando la densità $(1)$ da $0$ a $x,$ con $0 \le x \le 1,$ si ottiene la funzione di ripartizione:

$$
\begin{align}
F(x; \alpha, \beta) &= P(X \le x) \notag \\[6pt]
&= \frac{1}{B(\alpha, \beta)} \int_0^x t^{\alpha - 1}(1 - t)^{\beta - 1} \ dt \tag{4}
\end{align}
$$

Il rapporto nella $(4)$ è la funzione beta incompleta regolarizzata e si indica con il simbolo:

$$I_x(\alpha, \beta) \tag{5}$$

Poiché la densità è nulla fuori da $(0, 1),$ la funzione di ripartizione vale $0$ per $x \le 0$ e $1$ per $x \ge 1.$ Per studiare l'andamento della densità $(1),$ scegliamo $\alpha$ e $\beta$ e fissiamo:

$$f(x) = f(x; \alpha, \beta)$$

Poiché $B(\alpha, \beta)$ è costante rispetto a $x,$ possiamo moltiplicare la $(1)$ per $B(\alpha, \beta)$ e derivare il prodotto al secondo membro, ottenendo:

$$
\begin{align}
B(\alpha, \beta) f'(x)
&= (\alpha - 1)x^{\alpha - 2}(1 - x)^{\beta - 1} \notag \\[6pt]
&\quad - (\beta - 1)x^{\alpha - 1}(1 - x)^{\beta - 2} \notag \\[6pt]
&= x^{\alpha - 2}(1 - x)^{\beta - 2}
\big[(\alpha - 1)(1 - x) - (\beta - 1)x\big] \tag{6}
\end{align}
$$

Dalla $(6)$ si ricava che $f'(x)$ ha il segno dell'espressione tra parentesi quadre. Quando i due parametri sono entrambi maggiori di $1$ o entrambi minori di $1,$ questa espressione cambia segno nell'unico punto in cui si annulla, ovvero in:

$$x_0 = \frac{\alpha - 1}{\alpha + \beta - 2} \tag{7}$$

+ Se $\alpha \gt 1$ e $\beta \gt 1,$ la densità raggiunge il massimo nel punto $x_0$ della $(7),$ che è quindi l'unica moda.
+ Se $0 \lt \alpha \lt 1$ e $0 \lt \beta \lt 1,$ la densità ha un minimo in $x_0$ e il suo grafico ha la forma di una U.
+ Se uno dei parametri è maggiore o uguale a $1$ e l'altro è minore o uguale a $1,$ con $(\alpha, \beta) \neq (1, 1),$ la densità è monotona.
+ Se $\alpha = \beta = 1,$ la densità è costante.

Poiché $B(\alpha, \beta) = B(\beta, \alpha),$ scambiare i due parametri nella $(1)$ equivale a sostituire $x$ con $1-x,$ come mostra la seguente identità:

$$f(x; \beta, \alpha) = f(1-x; \alpha, \beta) \tag{8}$$

I due grafici sono quindi simmetrici rispetto alla retta $x = 1/2,$ che per $\alpha = \beta$ è un asse di simmetria della densità. In termini probabilistici, dalla $(8)$ segue che, se $X \sim \mathrm{Beta}(\alpha, \beta),$ allora $1-X \sim \mathrm{Beta}(\beta, \alpha).$ Nella seguente figura è rappresentato il caso $0 \lt \alpha = \beta \lt 1,$ in cui la densità raggiunge il minimo assoluto nel punto medio $x_0 = 1/2,$ come si ricava dalla $(7).$ I due rami della U sono simmetrici per la $(8)$ e la densità tende a $+\infty$ sia per $x \to 0^+$ sia per $x \to 1^-.$

![IMG. 1](../svg/beta-distribution-1.svg)

Per $\alpha = \beta \gt 1,$ la derivata nella $(6)$ passa da positiva a negativa nello stesso punto medio $x_0 = 1/2,$ che in questo caso è l'unica moda.

![IMG. 2](../svg/beta-distribution-2.svg)

Quando $\alpha$ e $\beta$ sono entrambi grandi, la distribuzione beta si può approssimare con una normale che ha la stessa media e la stessa varianza:

$$
\begin{align}
\mu &= \frac{\alpha}{\alpha + \beta} \notag \\[6pt]
\sigma^2 &= \frac{\alpha\beta}{(\alpha + \beta)^2(\alpha + \beta + 1)} \tag{9}
\end{align}
$$

Nel caso simmetrico della figura, ponendo $\alpha = \beta = k$ nella $(9)$ si ottiene:

$$\mathrm{Beta}(k,k) \approx \mathcal{N}\!\left(\frac{1}{2}, \frac{1}{4(2k + 1)}\right) \tag{10}$$

La media coincide con la moda $x_0 = 1/2,$ mentre la varianza decresce come $1/(8k).$ Per questo, al crescere di $k,$ la distribuzione si concentra intorno al punto medio.

## Media della distribuzione beta

La media di una variabile aleatoria con distribuzione beta dipende dai parametri $\alpha$ e $\beta$ ed è data dal seguente integrale:

$$\mu = E(X) = \int_{0}^{1} x f(x; \alpha, \beta) \ dx = \frac{\alpha}{\alpha + \beta} \tag{11}$$

Per dimostrare la $(11)$ partiamo col sostituirvi l'espressione della densità di probabilità, ottenendo:

$$E(X) = \int_{0}^{1} x \frac{x^{\alpha - 1} (1 - x)^{\beta - 1}}{B(\alpha, \beta)} \ dx$$

Raccogliendo la costante fuori dall'integrale e sommando gli esponenti delle potenze di $x$ si ricava:

$$E(X) = \frac{1}{B(\alpha, \beta)} \int_{0}^{1} x^{\alpha} (1 - x)^{\beta - 1} \ dx$$

L'integrale a secondo membro è la funzione beta $B(\alpha + 1, \beta),$ quindi la media si può scrivere nel seguente modo:

$$E(X) = \frac{B(\alpha + 1, \beta)}{B(\alpha, \beta)} \tag{12}$$

Per calcolare il rapporto della $(12),$ esprimiamo la funzione beta in termini della funzione gamma, ottenendo:

$$B(\alpha, \beta) = \frac{\Gamma(\alpha)\Gamma(\beta)}{\Gamma(\alpha + \beta)}$$

Sostituendo nella $(12)$ le espressioni delle due funzioni beta, si semplifica il fattore $\Gamma(\beta).$ Ai due rapporti che restano applichiamo l'uguaglianza $\Gamma(c+1)=c\Gamma(c),$ rispettivamente con $c=\alpha$ e $c=\alpha+\beta,$ e otteniamo proprio il valore della $(11):$

$$
\begin{align}
E(X) &= \frac{\Gamma(\alpha+1)\Gamma(\beta)}{\Gamma(\alpha+\beta+1)}
         \cdot \frac{\Gamma(\alpha+\beta)}{\Gamma(\alpha)\Gamma(\beta)} \notag \\[6pt]
&= \frac{\Gamma(\alpha+1)}{\Gamma(\alpha)}
   \cdot \frac{\Gamma(\alpha+\beta)}{\Gamma(\alpha+\beta+1)} \notag \\[6pt]
&= \frac{\alpha\Gamma(\alpha)}{\Gamma(\alpha)}
   \cdot \frac{\Gamma(\alpha+\beta)}{(\alpha+\beta)\Gamma(\alpha+\beta)} \notag \\[6pt]
&= \frac{\alpha}{\alpha+\beta}
\end{align}
$$

## Varianza della distribuzione beta

Vediamo ora di ricavare la varianza della distribuzione beta. Ricordiamo che per le distribuzioni continue vale la seguente espressione:

$$\sigma^2 = \mathrm{Var}(X) = E(X^2) - [E(X)]^2 \tag{13}$$

Calcoliamo prima il valore di $E(X^2)$ integrando il prodotto di $x^2$ per la densità $(1):$

$$
\begin{align}
E(X^2) &= \int_{0}^{1} x^2 f(x; \alpha, \beta) \ dx \\[6pt]
&= \frac{1}{B(\alpha, \beta)} \int_{0}^{1} x^{\alpha + 1} (1 - x)^{\beta - 1} \ dx \\[18pt]
&= \frac{B(\alpha + 2, \beta)}{B(\alpha, \beta)} \tag{14}
\end{align}
$$

Come nel calcolo della media, esprimiamo il rapporto della $(14)$ in termini della funzione gamma. Applicando due volte la ricorrenza si ha $\Gamma(c+2)=(c+1)\Gamma(c+1)=(c+1)c\Gamma(c).$ Dopo aver semplificato il fattore comune $\Gamma(\beta),$ usiamo questa identità con $c=\alpha$ e con $c=\alpha+\beta:$

$$
\begin{align}
E(X^2) &= \frac{\Gamma(\alpha+2)\Gamma(\beta)}{\Gamma(\alpha+\beta+2)}
          \cdot \frac{\Gamma(\alpha+\beta)}{\Gamma(\alpha)\Gamma(\beta)} \notag \\[18pt]
&= \frac{\Gamma(\alpha+2)}{\Gamma(\alpha)}
   \cdot \frac{\Gamma(\alpha+\beta)}{\Gamma(\alpha+\beta+2)} \notag \\[12pt]
&= \frac{(\alpha+1)\alpha\Gamma(\alpha)}{\Gamma(\alpha)}
   \cdot \frac{\Gamma(\alpha+\beta)}{(\alpha+\beta+1)(\alpha+\beta)\Gamma(\alpha+\beta)} \notag \\[12pt]
&= \frac{\alpha(\alpha+1)}{(\alpha+\beta)(\alpha+\beta+1)} \tag{15}
\end{align}
$$

Come secondo passaggio, calcoliamo $[E(X)]^2$ elevando al quadrato la media ottenuta nella $(11):$

$$[E(X)]^2 = \left(\frac{\alpha}{\alpha+\beta}\right)^2 = \frac{\alpha^2}{(\alpha+\beta)^2} \tag{16}$$

Sostituendo la $(15)$ e la $(16)$ nella $(13)$ e riducendo allo stesso denominatore si ottiene:

$$
\begin{align}
\sigma^2 &= \frac{\alpha(\alpha+1)}{(\alpha+\beta)(\alpha+\beta+1)}
             - \frac{\alpha^2}{(\alpha+\beta)^2} \notag \\[12pt]
&= \frac{\alpha\big[(\alpha+1)(\alpha+\beta)-\alpha(\alpha+\beta+1)\big]}
        {(\alpha+\beta)^2(\alpha+\beta+1)} \notag \\[6pt]
&= \frac{\alpha\beta}{(\alpha+\beta)^2(\alpha+\beta+1)} \tag{17}
\end{align}
$$

## Casi particolari e distribuzioni correlate

Elenchiamo ora alcuni casi particolari per vedere come, al variare di $\alpha$ e $\beta,$ la probabilità possa distribuirsi uniformemente sull'intervallo $(0,1)$ oppure concentrarsi vicino a uno o a entrambi gli estremi. Vediamo il caso in cui, ponendo $\alpha=\beta=1$ nella $(1),$ entrambi gli esponenti si annullano e $B(1,1)=1.$ In questo modo si ottiene una distribuzione uniforme su $(0,1),$ per la quale le formule $(11)$ e $(17)$ danno:

$$f(x;1,1)=1 \qquad \mu=\frac{1}{2} \qquad \sigma^2=\frac{1}{12} \tag{18}$$

La densità nella $(18)$ è dunque il caso $a=0,$ $b=1$ della densità uniforme su $(a,b),$ che vale $1/(b-a)$ nell'intervallo e zero altrove. Se i due parametri diminuiscono entrambi a $1/2,$ la media resta $1/2$ e la varianza sale a $1/8.$ Poiché $B(1/2,1/2)=\pi,$ la $(1)$ diventa la densità della distribuzione dell'arcoseno:

$$f\left(x;\tfrac{1}{2},\tfrac{1}{2}\right)=\frac{1}{\pi\sqrt{x(1-x)}} \tag{19}$$

Nella $(19)$ il denominatore è massimo nel punto medio e tende a zero ai due estremi. La densità ha quindi un minimo in $x=1/2$ e cresce senza limite verso entrambi gli estremi, come nel caso della prima figura vista sopra. Un esempio di densità monotona si ottiene con $\alpha=2$ e $\beta=1,$ per cui si ha $B(2,1)=1/2$ e la densità cresce linearmente. Scambiando i parametri, dalla $(8)$ si ricava la densità triangolare decrescente sullo stesso intervallo:

$$
\begin{align}
f(x;2,1) &= 2x \notag \\[6pt]
f(x;1,2) &= f(1-x;2,1)=2(1-x) \tag{20}
\end{align}
$$

Se $U$ e $V$ sono due variabili aleatorie gamma indipendenti, con parametri di forma rispettivamente $\alpha$ e $\beta$ e lo stesso parametro di scala, il rapporto tra $U$ e la somma $U+V$ ha distribuzione beta:

$$\frac{U}{U+V}\sim\mathrm{Beta}(\alpha,\beta) \tag{21}$$
