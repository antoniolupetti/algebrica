---
title: Logarithmic Differentiation
source: https://algebrica.org/logarithmic-differentiation/
license: CC BY-NC 4.0
tags:
  - chain-rule
  - derivatives
  - logarithmic-differentiation
  - logarithms
---
## La derivata logaritmica

La derivazione logaritmica consiste nel ricavare la derivata di una funzione $f$ da quella di $\ln|f(x)|$ in modo che, prima di derivare, possiamo usare le proprietà dei logaritmi per trasformare i prodotti in somme, i quozienti in differenze e gli esponenti in coefficienti. Questo è molto utile perché, in alcuni casi, semplifica significativamente i calcoli. Per illustrare il metodo, consideriamo una funzione $f$ derivabile e che non si annulla su un intervallo aperto $I.$ Applicando la regola di derivazione delle funzioni composte a $\ln|f(x)|,$ otteniamo la formula della derivazione logaritmica:

$$
\begin{align}
\frac{d}{dx}\ln|f(x)| &= \frac{f'(x)}{f(x)} \tag{1}
\end{align}
$$

Il quoziente al secondo membro della $(1)$ si chiama derivata logaritmica di $f.$ Il valore assoluto nel membro sinistro permette di applicare la formula sia ai valori negativi sia a quelli positivi di $f$ poiché, se $f(x) \lt 0,$ allora $|f(x)| = -f(x)$ e derivando $\ln(-f(x))$ si ottiene:

$$
\frac{d}{dx}\ln(-f(x)) = \frac{-f'(x)}{-f(x)} = \frac{f'(x)}{f(x)} \tag{2}
$$

Moltiplicando entrambi i membri della $(1)$ per $f(x),$ ricaviamo direttamente la derivata della funzione che è data dalla seguente espressione:

$$
\begin{align}
f'(x) &= f(x)\frac{d}{dx}\ln|f(x)| \tag{3}
\end{align}
$$

Per due funzioni $u$ e $v$ derivabili e non nulle su un intervallo, la derivata logaritmica del prodotto è data dalla seguente somma:

$$
\begin{align}
\frac{d}{dx}\ln|uv| &= \frac{d}{dx}\left(\ln|u|+\ln|v|\right) \\[6pt]
&= \frac{u'}{u}+\frac{v'}{v} \tag{4}
\end{align}
$$

La $(4)$ si estende a un prodotto di potenze con esponenti costanti. Siano $u_1,\ldots,u_m$ funzioni positive e derivabili su uno stesso intervallo e $\alpha_1,\ldots,\alpha_m$ esponenti reali costanti. Il prodotto ha la seguente forma:

$$
\begin{align}
y &= \prod_{j=1}^{m}u_j(x)^{\alpha_j} \tag{5}
\end{align}
$$

Il logaritmo trasforma il prodotto della $(5)$ in una somma in cui gli esponenti $\alpha_j$ sono coefficienti costanti. Derivando termine per termine e moltiplicando per $y,$ otteniamo:

$$
\begin{align}
\ln y &= \sum_{j=1}^{m}\alpha_j\ln u_j(x) \\[6pt]
\frac{y'}{y} &= \sum_{j=1}^{m}\alpha_j\frac{u_j'(x)}{u_j(x)} \\[6pt]
y' &= y\sum_{j=1}^{m}\alpha_j\frac{u_j'(x)}{u_j(x)} \tag{6}
\end{align}
$$

La $(6)$ permette quindi di derivare il prodotto della $(5)$ senza applicare ripetutamente la regola del prodotto, calcolando solo la derivata logaritmica di ciascuna base per poi completare le operazioni.

Nella $(6)$ gli esponenti sono costanti. Consideriamo ora $y=f(x)^{g(x)},$ con $f$ e $g$ derivabili su un intervallo in cui $f(x)\gt 0.$ Prendendo il logaritmo otteniamo $\ln y=g(x)\ln f(x).$ Poiché anche $g(x)$ dipende da $x,$ per derivare il secondo membro usiamo la regola del prodotto. Dalla $(1)$ segue quindi:

$$
\begin{align}
\frac{y'}{y} &= g'(x)\ln f(x)+g(x)\frac{f'(x)}{f(x)} \\[6pt]
y' &= f(x)^{g(x)}\left[g'(x)\ln f(x)+g(x)\frac{f'(x)}{f(x)}\right] \tag{7}
\end{align}
$$

## Esempi

Consideriamo ad esempio il seguente polinomio:

$$
y = (x-1)^3(x+2)^2 \tag{8}
$$

Per prima cosa dobbiamo verificare dove la funzione è non nulla, il che si ricava facilmente, ovvero nei punti $x \neq 1$ e $x \neq -2.$ Possiamo quindi applicare il logaritmo al suo valore assoluto e per le proprietà del logaritmo di un prodotto e di una potenza otteniamo:

$$
\ln|y| = 3\ln|x-1|+2\ln|x+2| \tag{9}
$$

Per calcolare $y'$ con la $(3),$ deriviamo il secondo membro della $(9)$ e moltiplichiamo il risultato per il polinomio della $(8).$ Otteniamo così:

$$
\begin{align}
y' &= (x-1)^3(x+2)^2\left(\frac{3}{x-1}+\frac{2}{x+2}\right) \\[6pt]
&= (x-1)^2(x+2)\left[3(x+2)+2(x-1)\right] \\[6pt]
&= (x-1)^2(x+2)(5x+4) \tag{10}
\end{align}
$$

In questo esempio la derivazione logaritmica offre un metodo alternativo alla regola del prodotto, poiché riconduce il calcolo alla derivazione della somma nella $(9).$

- - -

Nel prodotto della $(8)$ il logaritmo trasformava i fattori in addendi. Vediamo ora come cambia il calcolo quando la funzione di origine presenta un quoziente:

$$
\begin{align}
y &= \frac{\sqrt{x+1}}{x^2+1} \tag{11}
\end{align}
$$

Nell'intervallo $(-1,+\infty)$ la funzione $y$ è positiva e quindi possiamo applicare la $(1).$ Il logaritmo trasforma il quoziente della $(11)$ in una differenza e l'esponente della radice diventa un coefficiente, quindi otteniamo:

$$
\begin{align}
\ln y &= \frac{1}{2}\ln(x+1)-\ln(x^2+1) \tag{12}
\end{align}
$$

Derivando la $(12)$ e sostituendo a $y$ l'espressione della $(11),$ otteniamo:

$$
\begin{align}
\frac{y'}{y} &= \frac{1}{2(x+1)}-\frac{2x}{x^2+1} \\[6pt]
y' &= \frac{\sqrt{x+1}}{x^2+1}
\left(\frac{1}{2(x+1)}-\frac{2x}{x^2+1}\right) \tag{13}
\end{align}
$$

- - -

Supponiamo di voler calcolare con la $(1)$ la derivata di una funzione in cui anche l'esponente dipende da $x,$ con $x \gt 0$:

$$
y = x^x \tag{14}
$$

Poiché $x^x$ è positiva per $x \gt 0,$ possiamo prendere il logaritmo della $(14)$ e scrivere $\ln y = x\ln x.$ Derivando i due membri con la $(1)$ otteniamo:

$$
\begin{align}
\frac{y'}{y} &= \ln x + x\frac{1}{x} = \ln x+1 \\[6pt]
y' &= x^x(\ln x+1) \tag{15}
\end{align}
$$
