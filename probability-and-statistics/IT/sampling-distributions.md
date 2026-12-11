---
title: Sampling Distributions
source: https://algebrica.org/sampling-distributions/
license: CC BY-NC 4.0
tags:
  - sampling-distributions
  - statistics
---

## Definizione di campione

In alcuni problemi statistici, le dimensioni della popolazione o la complessità delle rilevazioni non consentono di esaminare direttamente ogni elemento. In questi casi si raccolgono osservazioni su unità estratte dalla popolazione. Le osservazioni raccolte formano il campione. L'estrazione casuale riduce il rischio di distorsioni dovute al criterio di selezione. Questo procedimento si chiama campionamento. Fissati il metodo di campionamento e la numerosità del campione, la distribuzione campionaria di una statistica è la distribuzione di probabilità dei valori che essa assume al variare del campione. 

Bisogna precisare che una statistica è una funzione dei dati campionari e, in generale, se si ripete il campionamento dalla stessa popolazione mantenendo fissa la numerosità del campione, il valore della statistica può variare da un campione all'altro secondo la legge di probabilità descritta dalla sua distribuzione campionaria.

## Media campionaria

Un esempio di statistica è la media campionaria, che si usa per stimare la media della popolazione e se consideriamo un campione di $n$ osservazioni $X_1,\ldots,X_n,$ la formula è data dalla seguente espressione:

$$
\begin{align}
\overline{X} &= \frac{1}{n} \sum_{i=1}^{n} X_i \tag{1}
\end{align}
$$

Facciamo un esempio di calcolo, considerando un campione di cinque osservazioni fatto in questo modo:

| $i$ | 1 | 2 | 3 | 4 | 5 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| $X_i$ | 4 | 6 | 5 | 7 | 8 |

Nella tabella, all'osservazione $i$-esima corrisponde il relativo valore campionario di $X_i.$ Se applichiamo la $(1)$ ai suddetti valori, otteniamo una stima della media della popolazione pari a $6$:

$$
\begin{align}
\overline{X} &= \frac{1}{5}(4 + 6 + 5 + 7 + 8) \\[6pt]
&= \frac{30}{5} = 6
\end{align}
$$

Per il teorema del limite centrale, se le osservazioni sono indipendenti e provengono dalla stessa popolazione con media $\mu$ e varianza finita $\sigma^2 \gt 0,$ quando prendiamo un $n$ sufficientemente grande, la distribuzione della media campionaria $\overline{X}$ si approssima con una normale di media $\mu$ e varianza $\sigma^2/n.$ Per esprimere questo risultato introduciamo la seguente variabile standardizzata:

$$
Z = \frac{\overline{X} - \mu}{\sigma / \sqrt{n}} \tag{2}
$$

Al crescere di $n,$ la distribuzione di $Z$ converge alla normale standard $\mathcal{N}(0,1),$ qualunque sia la forma della distribuzione della popolazione. La numerosità di $n$ necessaria per ottenere una buona approssimazione dipende dalla popolazione anche se in genere si usano alcune considerazioni orientative elencate di seguito:

+ Per molte distribuzioni con varianza finita si adotta come soglia un valore di $n \ge 30.$
+ Se la distribuzione della popolazione approssima molto bene una distribuzione normale, l'approssimazione può essere buona anche per $n \lt 30.$
+ Se la distribuzione invece è fortemente asimmetrica o presenta valori anomali, possono occorrere più di $100$ osservazioni.

Tenete comunque presente che, in generale, aumentando la numerosità del campione si ottiene una migliore approssimazione normale della distribuzione della media. Elaborare più osservazioni, però, può richiedere più tempo e nella scelta della numerosità conviene sempre valutare se il guadagno in accuratezza giustifica il maggior costo di calcolo.

- - -

Consideriamo un'azienda che produce macchine industriali la cui durata di funzionamento segue una distribuzione normale di media $5000$ ore e deviazione standard $200$ ore. Vogliamo calcolare la probabilità che la durata media di un campione casuale di $25$ macchine sia inferiore a $4950$ ore. Come abbiamo detto sopra, poiché le singole durate hanno distribuzione normale e sono indipendenti, anche la media campionaria $\overline{X}$ ha distribuzione normale, con media e deviazione standard, espresse in ore, pari a:

$$
\begin{align}
\mu &= 5000 \notag \\[6pt]
\frac{\sigma}{\sqrt{n}} &= \frac{200}{\sqrt{25}} = 40 \tag{3}
\end{align}
$$

Applicando la $(2)$ alla soglia di $4950$ ore con i valori della $(3),$ otteniamo:

$$
z = \frac{4950 - 5000}{40} = \frac{-50}{40} = -1{,}25
$$

La soglia si trova quindi $1{,}25$ deviazioni standard al di sotto del valore atteso della media campionaria e la probabilità che stiamo cercando si può esprimere in funzione di $Z$ come segue:

$$
P(\overline{X} \lt 4950) = P(Z \lt -1{,}25) \tag{4}
$$

Adesso dobbiamo ricorrere alle tavole della normale standard e da esse si ricava che la probabilità che la durata media delle $25$ macchine sia inferiore a $4950$ ore è circa il $10{,}56\%:$

$$
P(Z \lt -1{,}25) \approx 0{,}1056 \tag{5}
$$

Nella tavola della normale standard, la probabilità della $(5)$ si legge all'incrocio tra la riga $-1{,}2$ (e cioè fino alla prima cifra decimale) e la colonna $0{,}05$ (corrispondente alla cifra dei centesimi). Per chiarire il metodo vi suggerisco di consultare la voce dedicata alla tavola.

## Moda e mediana campionarie

Vediamo ora la moda campionaria che rappresenta il valore che compare con la frequenza più alta all'interno di un campione e individua il valore attorno al quale si concentra il maggior numero di osservazioni coincidenti. In termini formali, se $f(x_i)$ indica la frequenza del valore $x_i$ nel campione $X,$ un valore $x_k$ è una moda quando la sua frequenza soddisfa la seguente condizione:

$$
f(x_k) = \max_{x_i} f(x_i) \tag{6}
$$

Per fare un esempio, consideriamo un campione di sette osservazioni:

|  $i$  |  1  |  2  |  3  |  4  |  5  |  6  |  7  |
| :---: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| $X_i$ |  4  |  6  |  5  |  6  |  8  |  6  |  7  |

Poiché il valore $6$ compare tre volte, mentre ciascuno degli altri valori compare una sola volta il valore della moda campionaria è $6.$ Notate che la moda dipende dalla frequenza dei singoli valori e può non essere unica, perché se due o più valori hanno la stessa frequenza massima, ciascuno di essi è una moda e la distribuzione in questo caso si dice multimodale.

La mediana campionaria, invece, si determina ordinando le osservazioni e individuando il centro del campione, il che significa che almeno metà delle osservazioni è minore o uguale alla mediana e almeno metà è maggiore o uguale. Se $x_1,\ldots,x_n$ sono le osservazioni in ordine crescente, la mediana campionaria è data dalla seguente formula:

$$ \tag{7}
\tilde{x} =
\begin{cases}
x_{\frac{n+1}{2}}, & \text{se } n \text{ è dispari} \\[6pt]
\frac{1}{2}\left(x_{\frac{n}{2}} + x_{\frac{n}{2}+1}\right), & \text{se } n \text{ è pari}
\end{cases}
$$

Calcoliamo la mediana campionaria, consideriamo un campione con le seguenti osservazioni:

| $i$ | 1 | 2 | 3 | 4 | 5 | 6 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| $X_i$ | 4 | 5 | 6 | 8 | 9 | 10 |

Per prima cosa bisogna ordinare le osservazioni dal valore più piccolo al più grande (in questo caso lo sono già) e poi bisogna considerare la numerosità $n$ che in questo caso è pari. Dunque la mediana si calcola come media aritmetica dei due valori centrali che in questo caso occupano il terzo e il quarto posto, ed è pertanto pari a $7$:

$$
\begin{align}
\tilde{x} &= \frac{1}{2}\left(x_{\frac{n}{2}} + x_{\frac{n}{2}+1}\right) \\[6pt]
&= \frac{1}{2}(x_3 + x_4) \\[6pt]
&= \frac{1}{2}(6 + 8) = 7
\end{align}
$$

Tenete a mente che la mediana è una misura di tendenza centrale più robusta rispetto alla media, soprattutto quando i dati presentano valori anomali o hanno una distribuzione asimmetrica.

## Varianza e deviazione standard campionarie

Illustriamo adesso la varianza campionaria che misura la dispersione delle osservazioni attorno alla media del campione. Date le variabili aleatorie $X_1, X_2, \ldots, X_n,$ con $n \ge 2,$ la varianza campionaria $S^2$ è definita dalla seguente formula, in cui $\overline{X}$ è la media campionaria e $n$ la numerosità del campione:

$$ \tag{8}
S^2 = \frac{1}{n - 1} \sum_{i=1}^{n} (X_i - \overline{X})^2
$$

Quando il valore della $(8)$ è elevato significa che le osservazioni sono disperse, mentre una varianza piccola indica che sono più concentrate attorno alla media. Una formula equivalente della $(8)$ è data dalla seguente espressione che permette di calcolare la varianza campionaria senza determinare esplicitamente la media:

$$ \tag{9}
S^2 = \frac{1}{n(n - 1)} \left[ n \sum_{i=1}^{n} X_i^2 - \left( \sum_{i=1}^{n} X_i \right)^2 \right]
$$

La $(9)$ è molto comoda per risolvere problemi in cui si hanno già a disposizione la somma delle osservazioni e la somma dei loro quadrati. Quindi, avendo definito la $(9)$ possiamo definire la deviazione standard campionaria, la cui espressione è:

$$ \tag{10}
S = \sqrt{S^2} = \sqrt{\frac{1}{n - 1} \sum_{i=1}^{n} (X_i - \overline{X})^2}
$$

Definiamo come campo di variazione campionario quel valore che misura l'ampiezza complessiva dell'intervallo in cui cadono i dati ed è particolarmente sensibile ai valori estremi. Si calcola come differenza tra il valore massimo e il valore minimo osservati nel campione e la sua formula è data da: 

$$ \tag{11}
R = X_{\max} - X_{\min}
$$

Ad esempio, consideriamo il campione di cinque osservazioni riportato nella seguente tabella:

| $i$ | 1 | 2 | 3 | 4 | 5 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| $X_i$ | 12 | 9 | 15 | 11 | 13 |

Il valore massimo è $15$ e il minimo è $9,$ quindi dalla $(11)$ otteniamo un campo di variazione campionario pari a $R=15-9=6.$
