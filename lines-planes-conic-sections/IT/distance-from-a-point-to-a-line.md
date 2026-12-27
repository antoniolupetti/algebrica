---
title: Distance from a Point to a Line
source: https://algebrica.org/distance-from-a-point-to-a-line/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - distance-point-line
  - line-equation
  - normal-vector
---
## Definizione

La distanza di un punto $P(x_P, y_P)$ da una retta $r$ di equazione $ax + by + c = 0$ con $(a,b)\ne(0,0)$ è la lunghezza del segmento che congiunge $P$ al piede della perpendicolare sulla retta. Questa distanza è data da:

$$d = \frac{\left|ax_P + by_P + c\right|}{\sqrt{a^2 + b^2}} \tag{1}$$

I coefficienti $a,$ $b,$ $c$ sono quelli della forma implicita $ax + by + c = 0,$ quindi occorre scrivere la retta in questa forma prima di sostituire le coordinate di $P.$

![IMG. 1](../svg/lines-1.svg)

## Dimostrazione

Indichiamo con $H$ il piede della perpendicolare condotta da $P$ alla retta $r.$ Poiché il vettore $\mathbf{n}=(a,b)$ è perpendicolare a $r,$ per un opportuno numero reale $t$ le coordinate di $H$ sono:

$$ \tag{2}
\begin{align}
x_H &= x_P+ta \\[6pt]
y_H &= y_P+tb
\end{align}
$$

Per determinare $t$ imponiamo che $H$ appartenga a $r.$ Sostituendo le coordinate della $(2)$ nell'equazione della retta otteniamo:

$$ \tag{3}
\begin{align}
a(x_P+ta)+b(y_P+tb)+c &= 0 \\[6pt]
t(a^2+b^2) &= -(ax_P+by_P+c)
\end{align}
$$

Poiché $a^2+b^2\gt 0,$ possiamo ricavare $t$ dalla $(3).$ Applicando la formula della distanza tra due punti a $P$ e $H$ otteniamo:

$$ \tag{4}
\begin{align}
|PH| &= \sqrt{(ta)^2+(tb)^2} \\[6pt]
     &= |t|\sqrt{a^2+b^2} \\[6pt]
     &= \frac{|ax_P+by_P+c|}{\sqrt{a^2+b^2}}
\end{align}
$$

La $(4)$ dimostra la $(1).$ Se $P$ appartiene a $r,$ il numeratore si annulla e la distanza è zero.

## Forma normale della retta

Il denominatore della $(1)$ è la lunghezza del vettore normale $\mathbf{n}.$ Moltiplicando l'equazione di $r$ per una costante non nulla, il numeratore e il denominatore della $(1)$ vengono moltiplicati per il valore assoluto della stessa costante. La distanza rimane quindi invariata.

Dividendo l'equazione implicita per $\pm\sqrt{a^2+b^2},$ con il segno scelto in modo da rendere non positivo il termine costante, riscriviamo la retta in forma normale:

$$x\cos\alpha + y\sin\alpha = p \tag{5}$$

Nella $(5)$ i coefficienti di $x$ e $y$ sono il coseno e il seno di $\alpha,$ quindi sono le componenti del vettore normale unitario $(\cos\alpha,\sin\alpha).$ L'angolo $\alpha$ è misurato dal verso positivo dell'asse $x$ a questa normale. La costante $p\ge0$ è la distanza dell'origine dalla retta. Per $P=(0,0),$ la formula della distanza dà $d=|c|/\sqrt{a^2+b^2}.$

Quando $p\gt 0,$ il termine costante non positivo determina il segno del divisore. Il vettore normale unitario è allora unico, e $\alpha$ è determinato modulo $2\pi,$ quindi la coppia $(\alpha, p)$ identifica la retta. Una retta passante per l'origine ha $p=0,$ quindi entrambi i vettori normali unitari opposti sono ammissibili e $\alpha$ è determinato soltanto modulo $\pi.$

## Esempio

Determiniamo la distanza del punto $(4, 1)$ dalla retta $y = x - 1.$ Scrivendo la retta in forma implicita otteniamo $x - y - 1 = 0,$ quindi $a = 1,$ $b = -1,$ $c = -1.$ Sostituendo i dati nella $(1)$ otteniamo:

$$ \tag{6}
\begin{align}
d &= \frac{|4-1-1|}{\sqrt{1^2+(-1)^2}} \\[6pt]
  &= \frac{2}{\sqrt{2}}=\sqrt{2}
\end{align}
$$

Il punto dista quindi circa $1.41$ unità dalla retta.
