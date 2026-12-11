---
title: Exponential Distribution
source: https://algebrica.org/exponential-distribution/
license: CC BY-NC 4.0
tags:
  - continuous-random-variables
  - expected-value
  - exponential-distribution
  - gamma-distribution
  - memoryless-property
  - probability-density-function
  - survival-function
  - variance
---
## Definizione

Una variabile aleatoria continua $X$ ha distribuzione esponenziale di parametro $\lambda \gt 0$ se la sua densità di probabilità è data da:

$$
f(x;\lambda) =
\begin{cases}
\lambda e^{-\lambda x} & \text{se } x \ge 0 \\[6pt]
0 & \text{se } x \lt 0
\end{cases}
\tag{1}
$$

Per $x=0$ il grafico della densità parte dal valore massimo $f(0;\lambda)=\lambda.$ Al crescere di $x,$ la densità decresce esponenzialmente verso zero:

![IMG. 1](../svg/exponential-distribution-1.svg)

Per calcolare l'area sotto la curva basta integrare la densità $(1)$ da zero a $+\infty$ e otteniamo che, come nel caso della normale, il valore è pari a 1: 

$$ \tag{2}
\begin{align}
\int_{-\infty}^{+\infty} f(x;\lambda) \ dx
&= \int_0^{+\infty} \lambda e^{-\lambda x} \ dx \\[6pt]
&= \lim_{b\to+\infty}\left(1-e^{-\lambda b}\right) = 1
\end{align}
$$

Se gli arrivi dei clienti a uno sportello seguono un processo di Poisson a tasso costante $\lambda,$ la densità $(1)$ descrive il tempo di attesa tra due arrivi consecutivi e $\lambda$ indica il numero medio di arrivi per unità di tempo. Lo stesso modello descrive la durata di una lampadina, o di un generico componente, se si assume che il tasso istantaneo di guasto sia costante e pari a $\lambda.$ In entrambi gli esempi il tempo medio di attesa è il reciproco del tasso $\lambda,$ quindi la media di una distribuzione esponenziale è pari a:

$$\mu = E(X) = \frac{1}{\lambda} \tag{3}$$

Per dimostrare la $(3),$ ricordiamo che la media di una variabile aleatoria continua $X$ con densità $f$ si ottiene integrando il prodotto di $x$ per $f(x):$

$$\mu = E(X) = \int_{-\infty}^{+\infty} x f(x) \ dx$$

Poiché per la $(1)$ la densità della distribuzione esponenziale è nulla per $x \lt 0,$ basta integrare per $x \geq 0$ ottenendo:

$$
\begin{align}
E(X) &= \int_0^{+\infty} x\lambda e^{-\lambda x} \ dx \\[6pt]
&= \left[-xe^{-\lambda x}\right]_0^{+\infty}
   + \int_0^{+\infty} e^{-\lambda x} \ dx \\[6pt]
&= \left[-\frac{e^{-\lambda x}}{\lambda}\right]_0^{+\infty}
 = \frac{1}{\lambda}
\end{align}
$$

Calcoliamo ora la varianza, che per una variabile aleatoria continua $X$ con densità $f$ e media $\mu$ è data da:

$$
\begin{align}
\sigma^2 = \mathrm{Var}(X)
&= \int_{-\infty}^{+\infty} (x-\mu)^2 f(x) \ dx \notag \\[6pt]
&= E(X^2)-\mu^2 \tag{4}
\end{align}
$$

Nella $(4)$ la media è già nota dalla $(3).$ Per calcolare $E(X^2)$ moltiplichiamo la densità $(1)$ per $x^2$ e integriamo per parti:

$$ \tag{5}
\begin{align}
E(X^2) &= \int_0^{+\infty} x^2\lambda e^{-\lambda x} \ dx \\[6pt]
       &= \left[-x^2e^{-\lambda x}\right]_0^{+\infty}
          + 2\int_0^{+\infty} xe^{-\lambda x} \ dx \\[6pt]
       &= \frac{2}{\lambda}E(X) = \frac{2}{\lambda^2}
\end{align}
$$

Sostituendo nella $(4)$ i valori di $\mu$ ed $E(X^2)$ dati rispettivamente dalla $(3)$ e dalla $(5),$ si ottiene:

$$\sigma^2 = \frac{2}{\lambda^2}-\left(\frac{1}{\lambda}\right)^2 = \frac{1}{\lambda^2} \tag{6}$$

Per la $(6),$ la deviazione standard è $\sigma=1/\lambda$ e coincide con il tempo medio di attesa.

## Caratteristiche

Vediamo ora alcune caratteristiche della della distribuzione esponenziale a partire della sua funzione di sopravvivenza $S(x),$ che esprime la probabilità che il tempo di attesa $X$ superi un certo valore $x.$ Ricordiamo intanto che la funzione di ripartizione $F(x)=P(X\le x)$ dà la probabilità che l'evento si verifichi entro il tempo $x$ e quindi la funzione di sopravvivenza rappresenta la probabilità complementare e si può esprimere come:

$$S(x)=P(X\gt x)=1-F(x) \tag{7}$$

Per $x\ge 0,$ la probabilità della $(7)$ coincide con l'area sotto la curva della $(1)$ a destra di $x$ e si può quindi ottenere come:

$$
\begin{align}
S(x) &= \int_x^{+\infty} \lambda e^{-\lambda u} \ du \notag \\[6pt]
     &= \left[-e^{-\lambda u}\right]_x^{+\infty} = e^{-\lambda x} \tag{8}
\end{align}
$$

Un'altra caratteristica fondamentale della distribuzione esponenziale è la cosiddetta assenza di memoria. In pratica se un generico evento non si è ancora verificato al tempo $s,$ il tempo di attesa residuo ha la stessa distribuzione del tempo di attesa iniziale. Per dimostrarlo, partiamo dalla definizione di probabilità condizionata e dalla funzione di sopravvivenza $(8),$ ottenendo:

$$
\begin{align}
P(X\gt s+t\mid X\gt s)
&= \frac{S(s+t)}{S(s)} \notag \\[6pt]
&= \frac{e^{-\lambda(s+t)}}{e^{-\lambda s}} \notag \\[12pt]
&= e^{-\lambda t}=P(X\gt t) \tag{9}
\end{align}
$$

Tra le distribuzioni continue dei tempi di attesa non negativi, la distribuzione esponenziale è l'unica a soddisfare la $(9)$ per ogni $s,t\ge 0.$ Riprendiamo l'esempio della lampadina e supponiamo che la sua durata $X,$ misurata in ore, segua una distribuzione esponenziale con tasso di guasto $\lambda=0{,}002$ per ora. Dalla funzione di sopravvivenza $(8)$ ricaviamo la probabilità che la lampadina funzioni per più di $400$ ore:

$$P(X\gt 400)=S(400)=e^{-0{,}002\cdot 400}=e^{-0{,}8}\approx 44{,}9\%$$

Per l'assenza di memoria $(9),$ questa è anche la probabilità che una lampadina ancora funzionante dopo $200$ ore duri più di altre $400$ ore. Per calcolare la probabilità che il guasto avvenga tra le $200$ e le $600$ ore, dalla probabilità di superare le $200$ ore sottraiamo quella di superare le $600$ ore e otteniamo:

$$
\begin{align}
P(200\lt X\lt 600) &= S(200)-S(600) \\[6pt]
&= e^{-0{,}4}-e^{-1{,}2} \approx 36{,}9\%
\end{align}
$$

## Relazione con la distribuzione gamma

Come ultima osservazione, vale la pena vedere come si ricava la distribuzione esponenziale dalla distribuzione gamma. Per $x\gt 0,$ la densità della distribuzione gamma con parametro di forma $\alpha\gt 0$ e parametro di scala $\beta\gt 0$ è data dalla seguente espressione:

$$g(x;\alpha,\beta)=\frac{x^{\alpha-1}e^{-x/\beta}}{\beta^\alpha\Gamma(\alpha)} \tag{10}$$

Ponendo $\alpha=1$ nella $(10),$ sia $x^{\alpha-1}$ sia $\Gamma(1)$ valgono uno. Se scriviamo $\lambda=1/\beta,$ ritroviamo la densità esponenziale $(1):$

$$ \tag{11}
\begin{align}
g(x;1,\beta) &= \frac{1}{\beta}e^{-x/\beta} \\[6pt]
             &= \lambda e^{-\lambda x}
\end{align}
$$

Per la $(3),$ il parametro di scala $\beta=1/\lambda$ coincide in questo caso con il tempo medio di attesa.
