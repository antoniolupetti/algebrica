---
title: Polar Equation of a Line
source: https://algebrica.org/polar-equation-of-a-line/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - lines
  - polar-coordinates
---

## Definizione 

Abbiamo visto che l'equazione di una retta $r$ in coordinate cartesiane $x$ e $y$ si può scrivere nella seguente forma implicita:

$$ \tag{1}
\begin{align}
ax+by+c &= 0
\end{align}
$$

I coefficienti $a,$ $b$ e $c$ sono numeri reali, con $a$ e $b$ non entrambi nulli. Se $b\neq 0,$ il che significa che la retta non è verticale, possiamo riscrivere la $(1)$ rispetto a $y$ e nella seguente forma esplicita:

$$
\begin{align}
y &= mx+q
\end{align}
$$

Oltre a queste due rappresentazioni, possiamo esprimere l'equazione della stessa retta anche in coordinate polari e per ricavarla partiamo dalla forma implicita $(1),$ che ci permette di trattare anche le rette verticali. Per prima cosa fissiamo un polo $O$ nell'origine del sistema di riferimento cartesiano e scegliamo come asse polare il semiasse positivo delle $x.$ Se un punto $P$ ha coordinate polari $(\rho,\theta),$ con $\rho\geq 0,$ le sue coordinate cartesiane sappiamo essere:

$$ \tag{3}
\begin{align}
x &= \rho\cos\theta \\[6pt]
y &= \rho\sin\theta
\end{align}
$$

Sostituendo le espressioni di $x$ e $y$ date dalla $(3)$ nella $(1)$ otteniamo l'equazione polare della retta che è data da:

$$ \tag{4}
\rho(a\cos\theta+b\sin\theta)+c = 0
$$
## Rette e polo

Vediamo come usare la $(4)$ per stabilire se e a quale distanza dal polo una semiretta di origine $O$ incontra $r.$ Supponiamo che $r$ non passi per il polo, il che significa che $c\neq 0.$ Se il coefficiente di $\rho$ si annulla, la $(4)$ si riduce a $c=0$ e quindi non ha soluzioni. In caso contrario ricaviamo la seguente identità per $\rho$:

$$ \tag{5}
\begin{align}
\rho &= -\frac{c}{a\cos\theta+b\sin\theta}
\end{align}
$$

Se $c$ e il denominatore della $(5)$ hanno segno opposto, il quoziente è positivo e indica a quale distanza dal polo la semiretta individuata da $\theta$ incontra $r.$ Se invece hanno lo stesso segno, il quoziente è negativo ma questo vuol dire che non può esprimere una distanza che per definizione è sempre non negativa. 

![IMG. 1](../svg/polar-equation-of-a-line-2.svg)


In questo caso è la semiretta opposta a incontrare $r,$ perché sostituendo $\theta$ con $\theta+\pi$ il denominatore cambia segno. Infine, nel caso in cui il denominatore si annulla, la retta che contiene le due semirette è parallela a $r.$

- - -

Vediamo ora che cosa cambia se la retta passa per il polo. In questo caso $c=0$ e la $(4)$ è soddisfatta per $\rho=0$ qualunque sia il valore di $\theta.$ Queste coppie di coordinate polari individuano lo stesso punto $O$ e per determinare gli altri punti di $r$ possiamo dividere entrambi i membri della $(4)$ per $\rho$ottenendo così la seguente equazione nella sola coordinata angolare:

$$ \tag{6}
\begin{align}
a\cos\theta+b\sin\theta &= 0
\end{align}
$$

Se scegliamo un punto di $r$ diverso da $O$ e indichiamo con $\theta_0$ la sua coordinata angolare, poiché $\theta_0$ soddisfa la $(6),$ anche $\theta_0+\pi$ la soddisfa. Quindi, facendo variare $\rho$ da $0$ a $+\infty$ e tenendo fisso $\theta_0,$ percorriamo una delle due semirette in cui $O$ divide $r$ e ripetendo lo stesso procedimento per $\theta_0+\pi$ percorriamo l'altra. Poiché le due semirette formano l'intera retta, possiamo scrivere la sua equazione polare nella forma:

$$ \tag{7}
\begin{align}
\theta &= \theta_0+k\pi,\quad k\in\mathbb{Z},\quad \rho\geq 0
\end{align}
$$

Ad esempio, per la retta $y=x$ la $(6)$ diventa:

$$\sin\theta-\cos\theta=0$$

Scegliendo $\theta_0=\pi/4$ nella $(7)$ e limitandoci all'intervallo $[0,2\pi),$ otteniamo gli angoli $\pi/4$ e $5\pi/4,$ ai quali corrispondono rispettivamente le semirette che dal polo si estendono nel primo e nel terzo quadrante.

## Forma normale

Torniamo al primo caso visto nel paragrafo precedente,in cui la retta $r$ non passa per il polo e vediamo come possiamo determinarne la sua equazione polare conoscendo le coordinate di un solo punto di $r,$ quello più vicino al polo. Per prima cosa rappresentiamo  la perpendicolare da $O$ a $r$ e indichiamo con $H$ il suo punto di intersezione con $r.$ Le coordinate polari di $H$ sono $(p,\alpha),$ con $p=|OH|$ e $\alpha$ che è l'angolo che la semiretta $OH$ forma con l'asse polare.

![IMG. 2](../svg/polar-equation-of-a-line-1.svg)

Dimostriamo che un punto $P$ di coordinate polari $(\rho,\theta)$ appartiene a $r$ se e solo se le sue coordinate soddisfano la seguente equazione, detta equazione polare della retta in forma normale:

$$ \tag{8}
\begin{align}
\rho\cos(\theta-\alpha) &= p
\end{align}
$$

Supponiamo che $P$ appartenga a $r.$ Poiché $r$ è perpendicolare a $OH$ in $H,$ la proiezione ortogonale di $P$ su $OH$ è $H.$ L'angolo orientato da $OH$ a $OP$ è $\theta-\alpha,$ quindi si ha:

$$|OH|=|OP|\cos(\theta-\alpha) \tag{9}$$

Sostituendo nella $(9)$ $p$ a $|OH|$ e $\rho$ a $|OP|$ otteniamo la $(8).$ Viceversa, se vale la $(8),$ la proiezione ortogonale di $P$ sulla retta $OH$ si trova sulla semiretta $OH$ a distanza $p$ da $O$ e coincide quindi con $H.$ Quindi segue che $P$ appartiene alla perpendicolare a $OH$ passante per $H,$ ossia a $r.$ In questo modo abbiamo così dimostrato entrambe le implicazioni. Vediamo ora come possiamo usare la $(8)$ per stabilire quali semirette di origine $O$ incontrano $r.$ Poiché $p\gt 0$ e $\rho\gt 0,$ dalla $(8)$ segue che $\cos(\theta-\alpha)\gt 0.$ Possiamo quindi dividere entrambi i membri per questo valore e scrivere la $(8)$ in forma esplicita, ottenendo:

$$ \tag{10}
\begin{align}
\rho &= \frac{p}{\cos(\theta-\alpha)}
\end{align}
$$

Ricordando che il coseno è positivo per $-\pi/2\lt\theta-\alpha\lt\pi/2$ aggiungendo $\alpha$ ai tre membri della disuguaglianza otteniamo (a meno di multipli interi di $2\pi)$ l'intervallo:

$$ \tag{11}
\begin{align}
\alpha-\frac{\pi}{2} &\lt \theta \lt \alpha+\frac{\pi}{2}
\end{align}
$$

Per $\theta=\alpha$ la $(10)$ dà $\rho=p$ e ritroviamo il punto $H$ mentre se $\theta$ si avvicina a uno dei due estremi dell'intervallo $(11)$ dall'interno, il coseno tende a zero per valori positivi e $\rho$ tende a $+\infty.$ In corrispondenza dei due estremi le semirette di origine $O$ sono perpendicolari a $OH$ e quindi sono anche parallele a $r.$

Possiamo ricavare $p$ e $\alpha$ direttamente dai coefficienti dell'equazione cartesiana $(1).$ Supponiamo che $c\lt 0.$ Se $c\gt 0,$ basta moltiplicare entrambi i membri dell'equazione per $-1.$ Si hanno allora le seguenti relazioni:

$$ \tag{12}
\begin{align}
\cos\alpha &= \frac{a}{\sqrt{a^2+b^2}} \\[6pt]
\sin\alpha &= \frac{b}{\sqrt{a^2+b^2}} \\[6pt]
p &= \frac{|c|}{\sqrt{a^2+b^2}}
\end{align}
$$

## Esempio

Proviamo a determinare l'equazione polare della seguente retta:

$$3x+4y-10=0$$

Calcoliamo anche la distanza dal polo del punto in cui la retta incontra il semiasse positivo delle $x.$ Poiché $c=-10,$ possiamo applicare direttamente le formule della $(12).$ Il vettore normale $(3,4)$ ha lunghezza pari a :

$$\sqrt{3^2+4^2}=5$$

Quindi otteniamo:
$$ \tag{13}
\begin{align}
\cos\alpha &= \frac{3}{5} \\[6pt]
\sin\alpha &= \frac{4}{5} \\[6pt]
p &= \frac{10}{5}=2
\end{align}
$$

Dalle prime due uguaglianze della $(13)$ vediamo che il seno e il coseno di $\alpha$ sono entrambi positivi, quindi $H$ si trova nel primo quadrante. Poiché $\tan\alpha=4/3,$ possiamo scegliere $\alpha=\arctan(4/3).$ Sostituendo nella $(8)$ otteniamo l'equazione polare della retta in forma normale:

$$ \tag{14}
\begin{align}
\rho\cos\left(\theta-\arctan\frac{4}{3}\right) &= 2
\end{align}
$$

Il semiasse positivo delle $x$ coincide con l'asse polare, quindi poniamo $\theta=0$ nella $(14).$ Poiché $\cos(-\alpha)=\cos\alpha,$ dalla $(13)$ ricaviamo  $\rho$ che è pari a:

$$\rho=2/(3/5)=10/3$$

Ponendo $y=0$ nell'equazione cartesiana della retta otteniamo $3x-10=0,$ da cui $x=10/3,$ quindi il punto di intersezione ha quindi coordinate cartesiane $(10/3,0)$ e dista $10/3$ dal polo.
