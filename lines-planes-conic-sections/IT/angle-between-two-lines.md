---
title: Angle Between Two Lines
source: https://algebrica.org/angle-between-two-lines/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - angle-between-lines
  - slope
  - trigonometry
---
## Definizione

Due rette distinte nel piano sono parallele oppure incidenti. Le rette parallele formano un angolo di $0.$ Le rette incidenti formano due coppie di angoli opposti al vertice, e l'angolo tra le rette è il minore di essi. L'angolo è quindi compreso tra $0$ e $\pi/2.$

![IMG. 1](../svg/lines-2.svg)

Misuriamo le inclinazioni delle rette in senso antiorario a partire dal verso positivo dell'asse $x,$ scegliendo per ciascuna un valore nell'intervallo $[0,\pi).$ Se le inclinazioni sono $\theta_1$ e $\theta_2$ con $\theta_1 \le \theta_2,$ poniamo $\varphi = \theta_2 - \theta_1.$ Se $\varphi\le\pi/2,$ l'angolo cercato è $\theta=\varphi.$ Se invece $\varphi\gt\pi/2,$ prendiamo l'angolo supplementare $\theta=\pi-\varphi.$

## Calcolo mediante i coefficienti angolari

Supponiamo che nessuna delle due rette sia verticale e indichiamo con $m_1=\tan\theta_1$ e $m_2=\tan\theta_2$ i rispettivi coefficienti angolari. Per $\varphi\ne\pi/2,$ la formula della tangente di una differenza di angoli dà:

$$ \tag{1}
\begin{align}
\tan\varphi &= \tan(\theta_2-\theta_1) \\[6pt]
 &= \frac{\tan\theta_2-\tan\theta_1}{1+\tan\theta_1\tan\theta_2}
\end{align}
$$

Poiché $\tan(\pi-\varphi)=-\tan\varphi,$ in entrambi i casi $\tan\theta=|\tan\varphi|.$ Sostituendo nella $(1)$ i coefficienti angolari otteniamo:

$$\tan\theta=\left|\frac{m_2-m_1}{1+m_1m_2}\right| \tag{2}$$

Se $m_1=m_2,$ la $(2)$ dà $\theta=0$ e le rette sono parallele. Se invece $m_1m_2=-1,$ le rette sono perpendicolari e la $(2)$ non è definita, perché $\theta=\pi/2.$

Se una sola retta è verticale e l'altra ha inclinazione $\alpha,$ possiamo calcolare direttamente la differenza tra le inclinazioni. In questo caso $\theta=|\pi/2-\alpha|.$

Determiniamo, ad esempio, l'angolo tra le rette $2x - y - 4 = 0$ e $3x + 4y - 12 = 0.$ I loro coefficienti angolari sono $m_1 = 2$ e $m_2 = -3/4,$ quindi dalla $(2)$ ricaviamo:

$$ \tag{3}
\begin{align}
\tan\theta &= \left|\frac{-3/4-2}{1+2(-3/4)}\right| \\[6pt]
 &= \left|\frac{-11/4}{-1/2}\right|=\frac{11}{2}
\end{align}
$$

L'angolo è $\theta = \arctan\frac{11}{2} \approx 1.391$ radianti, cioè circa $79.70°.$
