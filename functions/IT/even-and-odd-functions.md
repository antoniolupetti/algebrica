---
title: Even and Odd Functions
source: https://algebrica.org/even-and-odd-functions/
license: CC BY-NC 4.0
tags:
  - even-function
  - function-parity
  - function-symmetry
  - odd-function
---

## Funzioni pari

La parità di una funzione si riconosce dalla simmetria del suo grafico rispetto all'asse delle $y$ o rispetto all'origine del piano cartesiano. Nel primo caso, cioè quando il grafico è simmetrico rispetto all'asse delle ordinate, la funzione si dice pari, mentre se è simmetrica rispetto all'origine, la funzione è dispari. Una funzione può anche non avere nessuna delle due simmetrie oppure averle entrambe, come accade per la funzione nulla. Sia $f: D \to \mathbb{R}$ definita su un dominio simmetrico rispetto all'origine, cioè tale che $-x\in D$ per ogni $x\in D.$ La funzione è pari se vale la seguente identità:

$$
f(-x) = f(x) \quad \forall \ x \in D \tag{1}
$$

Consideriamo ad esempio la funzione $f(x) = x^2$ che soddisfa la $(1)$ perché $(-x)^2 = x^2,$ come si vede dalla simmetria della parabola in figura:

![IMG. 1](../svg/even-and-odd-functions-1.svg)

In generale, per le funzioni potenza $f(x) = x^n,$ con $n \in \mathbb{N},$ la parità dipende dall'esponente. La funzione è pari quando $n$ è pari ed è dispari quando $n$ è dispari. Un altro esempio di parità è dato dalla funzione trigonometrica del coseno:

![IMG. 2](../svg/even-and-odd-functions-2.svg)

Come sappiamo, il coseno è periodico di periodo $2\pi$ e il suo grafico è simmetrico rispetto all'asse delle ordinate. La sua parità si esprime con l'identità $\cos(-x)=\cos x,$ valida per ogni $x$ reale. In particolare, per $x=\pi$ si ha:

$$\cos(\pi) = \cos(-\pi) = -1 \tag{2}$$

Un altro esempio di funzione pari è la funzione valore assoluto in quanto per ogni $x$ vale $|-x| = |x|:$

![IMG. 1](../../numbers/svg/absolute-value-1.svg)


La simmetria osservata in questi esempi è utile in diverse situazioni, una su tutte perché permette di calcolare l'integrale di una funzione pari su metà dell'intervallo. In termini formali se $f$ è integrabile e pari su $[-a,a],$ con $a \gt 0,$ dalla $(1)$ segue che gli integrali su $[-a,0]$ e su $[0,a]$ sono uguali e quindi basta sommarli ottenendo la seguente identità:

$$
\int_{-a}^{a} f(x) \ dx = 2\int_0^a f(x) \ dx \tag{3}
$$

![IMG. 3](../../integrals/svg/definite-integrals-5.svg)

## Funzioni dispari

Vediamo ora il caso delle funzioni dispari, considerando una funzione $f: D \to \mathbb{R}$ il cui dominio $D$ è simmetrico rispetto all'origine. La funzione $f$ è dispari se $\forall \ x \in D$ vale la seguente identità:

$$
f(-x) = -f(x) \tag{4}
$$

Riprendiamo il caso della funzione potenza $x^n,$ stavolta con l'esponente dispari e mostriamo il grafico della funzione $f(x) = x^3$ 

![IMG. 4](../svg/even-and-odd-functions-3.svg)

Come mostra la figura, il grafico è simmetrico rispetto all'origine. Più in generale, ogni potenza $x^{2n+1}$ con $n$ intero non negativo è dispari. Analogamente a quanto abbiamo visto col coseno, possiamo considerare la funzione seno come esempio di funzione dispari:

![IMG. 5](../svg/even-and-odd-functions-4.svg)

Il seno è periodico di periodo $2\pi$ e soddisfa $\sin(-x)=-\sin x$ per ogni $x$ reale. Per esempio, per $x=\pi/2$ si ha:

$$
\sin\left(-\frac{\pi}{2}\right) = -\sin\left(\frac{\pi}{2}\right) = -1 \tag{5}
$$

Come nel caso pari, la simmetria rispetto all'origine può essere utile in alcuni casi, e in particolare se $f$ è dispari e integrabile su $[-a,a],$ dalla $(4)$ segue che gli integrali definiti su $[-a,0]$ e su $[0,a]$ sono l'uno l'opposto dell'altro e quindi la loro somma dà sempre zero:

$$
\int_{-a}^{a} f(x) \ dx = 0 \tag{6}
$$

Quindi, per una forma dell'integranda complicata quanto si vuole, l'integrale si risolve immediatamente con la $(6)$ senza fare i calcoli.

![IMG. 6](../../integrals/svg/definite-integrals-6.svg)


Se però viene chiesto di calcolare l'area geometrica $S$ data da $S_1 + S_2$ allora dobbiamo integrare $|f(x)|$ e poiché $|f|$ è pari, dalla $(3)$ segue:

$$
S = \int_{-a}^{a} |f(x)| \ dx = 2\int_0^a |f(x)| \ dx \tag{7}
$$

Per evitare fraintendimenti, ricordiamo che l'integrale misura l'area con segno e quindi poiché le due regioni in figura hanno la stessa area, ma si trovano rispettivamente sopra e sotto l'asse delle $x$, i loro contributi si compensano e vale la $(6)$. La $(7)$ risponde invece alla domanda del calcolo dell'area totale delle due regioni e in questo caso vale la $(7)$ poiché entrambe contribuiscono con segno positivo.

## Proprietà

Vediamo ora alcune proprietà della parità delle funzioni, iniziando dall'unica funzione che è sia pari che dispari, ovvero la funzione nulla:

$$f(x) = 0\tag{8}$$ 
Da dimostrare è piuttosto semplice, poiché se $f$ è al tempo stesso pari e dispari, dalle definizioni $(1)$ e $(4)$ segue che per ogni $x$ vale:

$$f(x) = f(-x) = -f(x) \tag{9}$$

Sommando $f(x)$ a entrambi i membri dell'uguaglianza $f(x) = -f(x)$ si ottiene $2f(x) = 0,$ da cui otteniamo proprio la $(8).$ Applichiamo ora le definizioni alla somma di due funzioni $f$ e $g.$ Se entrambe sono pari, per la $(1)$ ciascun addendo mantiene il proprio valore se sostituiamo $x$ con $-x,$ perciò vale la seguente uguaglianza:

$$
\begin{align}
(f+g)(-x) &= f(-x)+g(-x) \\[6pt]
          &= f(x)+g(x) = (f+g)(x) \tag{10}
\end{align}
$$

Se invece entrambe sono dispari, per la $(4)$ ciascun addendo cambia segno e si ha:

$$
\begin{align}
(f+g)(-x) &= -f(x)-g(x) \\[6pt]
          &= -(f+g)(x) \tag{11}
\end{align}
$$

Vediamo ora il caso del prodotto di $f$ per una costante $c$ da cui otteniamo:

$$
(cf)(-x) = cf(-x) \tag{12}
$$

Dalla $(12)$ segue quindi che $cf$ conserva la parità di $f.$ Nel caso invece del prodotto di due funzioni pari, entrambi i fattori restano invariati, quindi anche il prodotto è pari. Lo stesso accade per due funzioni dispari, perché i due cambiamenti di segno si compensano, e quindi otteniamo:

$$
\begin{align}
(fg)(-x) &= (-f(x))(-g(x)) \\[6pt]
         &= f(x)g(x) = (fg)(x) \tag{13}
\end{align}
$$

Supponiamo ora che $f$ sia derivabile su un intervallo aperto simmetrico rispetto all'origine. Per la regola di derivazione delle funzioni composte, la derivata di $f(-x)$ è $-f'(-x),$ perché la derivata di $-x$ è $-1.$ Quindi, se $f$ è pari, derivando i due membri della $(1)$ otteniamo:

$$
-f'(-x) = f'(x) \tag{14}
$$

Dalla $(14)$ segue che $f'(-x)=-f'(x),$ quindi $f'$ è dispari. Se invece $f$ è dispari, derivando la $(4)$ otteniamo:

$$
-f'(-x) = -f'(x) \tag{15}
$$

I due segni meno nella $(15)$ si cancellano, dunque $f'$ è pari. Quindi per la $(14)$ e la $(15)$ possiamo concludere che la derivazione inverte la parità.

Consideriamo ora la funzione composta $h(x)=f(g(x)).$ Se $g$ è pari, la $(1)$ dà $g(-x)=g(x),$ quindi la composizione è pari qualunque sia $f:$

$$
h(-x)=f(g(-x))=f(g(x))=h(x) \tag{16}
$$

Se invece $g$ è dispari, per la $(4)$ si ha:

$$
h(-x)=f(-g(x)) \tag{17}
$$

Dalla $(17)$ segue che, se la funzione esterna $f$ è pari, anche $h$ è pari, mentre se $f$ è dispari, anche $h$ è dispari.

## Esempi

Facciamo adesso alcuni esempi, iniziando col determinare la parità della seguente funzione:

$$
f(x)=\ln\left(\frac{1+x}{1-x}\right) \tag{18}
$$

Procediamo innanzi tutto col ricordare che il logaritmo è definito quando il suo argomento è positivo. Dobbiamo quindi risolvere la seguente disequazione, studiandone il segno:

$$
\frac{1+x}{1-x}\gt 0
$$

Svolgendo i passaggi si ricava facilmente che il dominio è $(-1,1),$ ed è quindi simmetrico rispetto all'origine. Sostituendo $-x$ a $x$ nella $(18),$ l'argomento del logaritmo diventa il reciproco di quello iniziale e la funzione è dunque dispari:

$$
\begin{align}
f(-x) &= \ln\left(\frac{1-x}{1+x}\right) \\[6pt]
      &= -\ln\left(\frac{1+x}{1-x}\right) = -f(x)
\end{align}
$$

Passiamo adesso a una somma di funzioni del seguente tipo:

$$
f(x)=\cos(2x)+\cos(3x) \tag{19}
$$

Se cambiamo il segno di $x$ cambia anche il segno di entrambi gli argomenti, ma ciascun coseno conserva il proprio valore. Quindi i due addendi sono pari e, per la $(10),$ anche la loro somma è pari. Consideriamo invece la somma:

$$
f(x)=\arctan x+\frac{x}{1+x^2} \tag{20}
$$

La funzione arcotangente è dispari e il secondo addendo cambia segno quando si passa da $x$ a $-x,$ perché cambia segno soltanto il numeratore. In questo caso quindi applichiamo la $(11)$ e la $(20)$ è dunque dispari. Per vedere invece che cosa cambia passando dalla somma al prodotto, prendiamo il prodotto di due funzioni dispari:

$$
f(x)=\sin x\sin(2x) \tag{21}
$$

In $-x$ i due fattori valgono rispettivamente $-\sin x$ e $-\sin(2x),$ quindi il segno meno si compensa come nella $(13),$ e il prodotto della $(21)$ è pari. Consideriamo adesso la funzione gaussiana e verifichiamo la parità della sua derivata:

$$
f(x)=e^{-x^2} \tag{22}
$$

Intanto, poiché $(-x)^2=x^2,$ la $(22)$ è pari. Calcoliamo ora la sua derivata con la regola della catena e otteniamo:

$$
f'(x)=-2xe^{-x^2}
$$

Quando sostituiamo $-x$ a $x,$ solo il fattore $-2x$ cambia segno, perciò la derivata è dispari, in accordo alla $(14).$ Applichiamo infine la $(17)$ alla funzione seguente composta:

$$
h(x)=\cos(\arctan x) \tag{23}
$$

Riprendendo l'arcotangente della $(20)$ notiamo che la funzione interna è dispari, perciò in $-x$ l'argomento del coseno diventa $-\arctan x.$ Poiché il coseno è pari, si ottiene ancora $\cos(\arctan x)$ che mostra che la $(23)$ è pari.

## Scomposizione in parti

Come abbiamo detto all'inizio, in generale una funzione non è né pari né dispari. Tuttavia, ogni funzione definita su un dominio simmetrico rispetto all'origine si può scrivere come somma di una funzione pari e di una funzione dispari. Consideriamo ad esempio una funzione $f$ di questo tipo e definiamo la seguente scomposizione:

$$ \tag{24}
\begin{align}
f_{\mathrm{e}}(x) &= \frac{f(x) + f(-x)}{2} \\[6pt]
f_{\mathrm{o}}(x) &= \frac{f(x) - f(-x)}{2}
\end{align}
$$

Nella $(24),$ sostituire $-x$ a $x$ scambia tra loro $f(x)$ e $f(-x)$ ma la loro somma rimane invariata, e quindi $f_{\mathrm{e}}$ è pari, mentre la loro differenza cambia segno, quindi $f_{\mathrm{o}}$ è dispari. Sommando le due parti, i termini in $f(-x)$ si cancellano e si ottiene:

$$
f_{\mathrm{e}}(x)+f_{\mathrm{o}}(x)=f(x) \tag{25}
$$

Per verificare che la scomposizione $(25)$ è unica, supponiamo di scrivere $f=g+h,$ con $g$ pari e $h$ dispari. Passando da $x$ a $-x,$ solo $h$ cambia segno, perciò valgono le due identità:

$$
\begin{align}
f(x) &= g(x)+h(x) \\[6pt]
f(-x) &= g(x)-h(x) \tag{26}
\end{align}
$$

Sommando le due equazioni della $(26)$ si ottiene $2g(x),$ mentre sottraendo la seconda dalla prima si ottiene $2h(x).$ Dopo la divisione per due, la $(24)$ dà $g=f_{\mathrm{e}}$ e $h=f_{\mathrm{o}}.$

Un esempio classico è dato dalla funzione $f(x)=e^x.$ Poiché $f(-x)=e^{-x},$ applicando la $(24)$ possiamo scrivere la $(25)$ nella forma:

$$
e^x = \frac{e^x+e^{-x}}{2} + \frac{e^x-e^{-x}}{2} \tag{27}
$$

Il primo addendo è, per definizione, il coseno iperbolico e il secondo è il seno iperbolico, perciò possiamo riscrivere la $(27)$ come:

$$
e^x = \cosh x + \sinh x \tag{28}
$$

In questo modo abbiamo ottenuto una forma compatibile con la $(25).$