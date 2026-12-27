---
title: Parallel and Perpendicular Lines
source: https://algebrica.org/parallel-and-perpendicular-lines/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - line-equation
  - parallel-lines
  - perpendicular-lines
  - slope
---
## Coefficienti angolari

Due rette distinte $r$ e $s$ del piano sono parallele se non hanno punti in comune. Se invece si incontrano formando un angolo retto, si dicono perpendicolari.

![IMG. 1](../svg/lines-3.svg)

Supponiamo dapprima che nessuna delle due rette sia verticale. Le rette $r$ e $s$ sono parallele se e solo se hanno la stessa inclinazione. Poiché il coefficiente angolare di una retta non verticale è la tangente della sua inclinazione, questa condizione equivale all'uguaglianza dei coefficienti angolari:

$$m_r=m_s \tag{1}$$

Se le rette sono perpendicolari, le loro inclinazioni differiscono di $\pi/2.$ Poiché la tangente ha periodo $\pi,$ nel calcolo di $m_s=\tan\theta_s$ possiamo usare $\theta_r+\pi/2$ anche quando $\theta_s=\theta_r-\pi/2.$ Otteniamo così:

$$ \tag{2}
\begin{align}
m_s &= \tan\left(\theta_r+\frac{\pi}{2}\right) \\[6pt]
    &= -\frac{1}{\tan\theta_r} \\[6pt]
    &= -\frac{1}{m_r}
\end{align}
$$

Viceversa, se vale la $(2),$ le rette hanno inclinazioni che differiscono di $\pi/2,$ quindi sono perpendicolari. Possiamo dunque esprimere la condizione di perpendicolarità nella forma $m_rm_s=-1.$

## Condizioni in forma implicita

Per includere anche le rette verticali, scriviamo le equazioni di $r$ e $s$ in forma implicita:

$$ \tag{3}
\begin{align}
r &: ax+by+c=0 \\[6pt]
s &: a'x+b'y+c'=0
\end{align}
$$

Le coppie $(a,b)$ e $(a',b')$ sono entrambe diverse da $(0,0).$ Se $b$ e $b'$ sono diversi da zero, sostituendo $m_r=-a/b$ e $m_s=-a'/b'$ nella $(1)$ otteniamo la condizione di parallelismo:

$$ab'-a'b=0 \tag{4}$$

La $(4)$ esprime l'annullamento del determinante dei coefficienti di $x$ e $y$ nella $(3).$ Se $b=0,$ allora $a\ne 0$ e la $(4)$ richiede che anche $b'=0.$ Le due rette sono quindi entrambe verticali.

Sostituendo gli stessi coefficienti angolari nella condizione $m_rm_s=-1$ ed eliminando i denominatori otteniamo la condizione di perpendicolarità:

$$aa'+bb'=0 \tag{5}$$

La $(5)$ vale anche se una delle rette è verticale. Se, ad esempio, $b=0,$ allora $a\ne 0$ e la $(5)$ si riduce a $a'=0,$ cioè alla condizione che $s$ sia orizzontale.

## Parallela e perpendicolare per un punto

Determiniamo ora la parallela e la perpendicolare a $r$ passanti per $P(x_P,y_P).$ Ogni retta passante per $P$ ha equazione $u(x-x_P)+v(y-y_P)=0,$ con $(u,v)\ne(0,0).$ Per ottenere la stessa direzione di $r$ scegliamo $u=a$ e $v=b.$ Per la perpendicolare scegliamo invece $b$ e $-a,$ che soddisfano la $(5)$ perché $ab+b(-a)=0.$ Le due equazioni sono rispettivamente:

$$ \tag{6}
\begin{align}
a(x-x_P)+b(y-y_P) &= 0 \\[6pt]
b(x-x_P)-a(y-y_P) &= 0
\end{align}
$$

Se $P$ appartiene a $r,$ la prima equazione della $(6)$ descrive $r$ stessa. Se $a$ e $b$ sono entrambi diversi da zero, possiamo anche usare la forma punto-coefficiente angolare con i coefficienti angolari della $(1)$ e della $(2).$ Otteniamo così:

$$ \tag{7}
\begin{align}
y-y_P &= m_r(x-x_P) \\[6pt]
y-y_P &= -\frac{1}{m_r}(x-x_P)
\end{align}
$$

Consideriamo, ad esempio, la retta $r$ di equazione $2x+3y-6=0$ e il punto $P(4,-1).$ Sostituendo questi dati nella $(6)$ otteniamo:

$$ \tag{8}
\begin{align}
2(x-4)+3(y+1) &= 0 \\[6pt]
3(x-4)-2(y+1) &= 0
\end{align}
$$

Sviluppando i prodotti nella $(8)$ e raccogliendo i termini costanti otteniamo $2x+3y-5=0$ per la parallela e $3x-2y-14=0$ per la perpendicolare.
