---
title: Central Limit Theorem
source: https://algebrica.org/central-limit-theorem/
license: CC BY-NC 4.0
tags:
  - central-limit-theorem
  - expected-value
  - normal-distribution
  - probability
  - sample-mean
  - variance
---
## Enunciato

Siano $X_1,X_2,\ldots$ variabili aleatorie indipendenti e identicamente distribuite, con media $\mu$ e varianza finita $\sigma^2\gt 0.$ Il teorema del limite centrale afferma che, al crescere di $n,$ la somma standardizzata delle prime $n$ variabili converge in distribuzione alla normale standard. La distribuzione delle variabili può anche essere discreta. Indichiamo la somma delle prime $n$ variabili nel seguente modo:

$$S_n=X_1+\cdots+X_n$$

Come sappiamo, il valore atteso $E(\cdot)$ è lineare e quindi la media della somma è la somma delle medie. Poiché gli addendi di $S_n$ sono indipendenti, anche le loro varianze si sommano. Per cui si ha:

$$
\begin{align}
E(S_n) &= n\mu \notag \\[6pt]
\mathrm{Var}(S_n) &= n\sigma^2 \tag{1}
\end{align}
$$

Per standardizzare $S_n$ sottraiamo quindi $n\mu$ e dividiamo per la deviazione standard $\sigma\sqrt{n}.$ Se indichiamo con $\Phi$ la funzione di ripartizione della normale standard, come abbiamo visto nella voce dedicata, il teorema stabilisce che, per ogni $z\in\mathbb{R},$ vale la seguente relazione:

$$\lim_{n\to\infty}P\left(\frac{S_n-n\mu}{\sigma\sqrt{n}}\le z\right)=\Phi(z) \tag{2}$$

In pratica, la $(2)$ consente di approssimare, con un certo grado di errore che dipende da $n$ e dalla distribuzione degli addendi, le probabilità relative alla somma $S_n$ con quelle di una normale di media e varianza come quelle della $(1).$ Ad esempio, consideriamo la media campionaria:

$$\bar X_n=\frac{S_n}{n}$$

Per la $(1)$ otteniamo come media $\mu$ e varianza $\sigma^2/n.$ Standardizzando quindi $\bar X_n$, si ottiene la stessa variabile che compare nella $(2)$:

$$\frac{\bar X_n-\mu}{\sigma/\sqrt{n}}=\frac{S_n-n\mu}{\sigma\sqrt{n}} \tag{3}$$

Facciamo un esempio di applicazione del teorema considerando che in un turno il deposito di un corriere smista $200$ pacchi. Supponiamo che i loro pesi siano indipendenti e abbiano la stessa distribuzione, con media $12$ kg e deviazione standard $5$ kg. Vogliamo stimare qual è la probabilità che il peso totale di tutti i $200$ pacchi, che indichiamo con $S_{200},$ superi $2500$ kg. Per prima cosa, dalla $(1)$ ricaviamo la media e la deviazione standard del totale:

$$
\begin{align}
E(S_{200}) &= 200\cdot 12=2400 \notag \\[6pt]
\mathrm{SD}(S_{200}) &= 5\sqrt{200}\approx 70{,}71 \tag{4}
\end{align}
$$

La soglia di $2500$ kg supera la media di $2500-2400=100$ kg. Per esprimere questo scarto in unità di deviazione standard, lo dividiamo per la deviazione standard del peso totale data dalla $(4)$ e otteniamo $100/(5\sqrt{200})=\sqrt{2}\approx 1{,}41.$ Applicando la $(2)$ alla coda destra, otteniamo:

$$
\begin{align}
P(S_{200}\gt 2500)
&\approx 1-\Phi\left(\frac{2500-2400}{5\sqrt{200}}\right) \notag \\[6pt]
&=1-\Phi(\sqrt{2})\approx 0{,}0786 \tag{5}
\end{align}
$$

Dalla $(5)$ si stima che il peso totale superi $2500$ kg con probabilità pari a circa il $7{,}9\%.$
