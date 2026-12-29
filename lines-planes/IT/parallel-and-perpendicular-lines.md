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
## Definizione

Due rette distinte $r$ e $s$ del piano sono parallele se non hanno punti in comune mentre se si incontrano in un punto, formando un angolo retto, sono perpendicolari.

![IMG. 1](../svg/lines-3.svg)

Supponiamo, come nell'immagine sopra, che nessuna delle due rette sia verticale. Due rette distinte $r$ e $s$ sono parallele se e solo se hanno la stessa inclinazione. Poiché il coefficiente angolare di una retta non verticale è la tangente della sua inclinazione, questa condizione equivale all'uguaglianza dei coefficienti angolari delle rette:

$$m_r=m_s \tag{1}$$

Dimostriamo ora che due rette non verticali sono perpendicolari se e solo se si ha:

$$m_rm_s=-1 \tag{2}$$

Indichiamo con $\theta_r$ e $\theta_s$ le rispettive inclinazioni, entrambe appartenenti all'intervallo $[0,\pi).$ Verifichiamo l'implicazione diretta, supponendo che $r$ e $s$ siano perpendicolari e dimostriamo che vale la $(2).$ Poiché le rette formano un angolo retto, le loro inclinazioni differiscono di $\pi/2.$ Distinguiamo quindi i due casi:

$$ \tag{3}
\begin{align}
\theta_s \gt \theta_r &\quad\Longrightarrow\quad \theta_s=\theta_r+\frac{\pi}{2} \\[6pt]
\theta_s \lt \theta_r &\quad\Longrightarrow\quad \theta_s=\theta_r-\frac{\pi}{2}
\end{align}
$$

Gli angoli $\theta_r+\pi/2$ e $\theta_r-\pi/2$ della $(3)$ differiscono di $\pi$ e hanno quindi la stessa tangente. Possiamo perciò calcolare $m_s$ usando $\theta_r+\pi/2$ in entrambi i casi. Poiché nessuna delle due rette è verticale e le rette sono perpendicolari, nessuna delle due può essere orizzontale. Questa condizione ci permette di avere $m_r\ne 0$ e quindi possiamo ricavare la seguente uguaglianza:

$$ \tag{4}
\begin{align}
m_s &= \tan\left(\theta_r+\frac{\pi}{2}\right) \\[6pt]
    &= \frac{\cos\theta_r}{-\sin\theta_r} \\[6pt]
    &= -\frac{1}{\tan\theta_r} \\[6pt]
    &= -\frac{1}{m_r}
\end{align}
$$

A questo punto se moltiplichiamo entrambi i membri della $(4)$ per $m_r$ otteniamo proprio la $(2)$ come volevamo dimostrare. Dimostriamo adesso l'implicazione inversa, supponendo che valga la $(2)$ e andando a dimostrare che $r$ e $s$ sono perpendicolari. Per il risultato della $(2)$ nessuno dei due coefficienti angolari può essere nullo, quindi dividendo per $m_r$ otteniamo $m_s=-1/m_r.$ Se adesso esprimiamo i coefficienti angolari in funzione delle inclinazioni e usiamo l'identità trigonometrica della $(4)$ in senso inverso otteniamo:

$$
\begin{align}
\tan\theta_s &= -\frac{1}{\tan\theta_r} \\[6pt]
             &= \tan\left(\theta_r+\frac{\pi}{2}\right)
\end{align}
$$

Come sappiamo, due angoli hanno la stessa tangente se e solo se differiscono di un multiplo intero di $\pi$ e dunque, per qualche $k\in\mathbb{Z}$ si ha che vale:

$$
\begin{align}
\theta_s &= \theta_r+\frac{\pi}{2}+k\pi \\[6pt]
\theta_s-\theta_r &= \frac{\pi}{2}+k\pi
\end{align}
$$

Poiché $\theta_r$ e $\theta_s$ appartengono a $[0,\pi),$ la loro differenza soddisfa la seguente disuguaglianza:

$$-\pi\lt\theta_s-\theta_r\lt\pi \tag{5}$$

Gli unici valori di $k$ compatibili con la $(5)$ sono:

$$
\begin{align}
k=0 &\quad\Longrightarrow\quad \theta_s-\theta_r=\frac{\pi}{2} \\[6pt]
k=-1 &\quad\Longrightarrow\quad \theta_s-\theta_r=-\frac{\pi}{2}
\end{align}
$$

In entrambi i casi si ha che $|\theta_s-\theta_r|=\pi/2,$ quindi $r$ e $s$ sono perpendicolari come volevamo dimostrare.

- - -

Le condizioni di parallelismo e di perpendicolarità appena ricavate non si applicano alle rette verticali, per le quali il coefficiente angolare sappiamo non essere definito. Per ottenere condizioni valide anche in questo caso, partiamo dalle equazioni in forma implicita di $r$ e $s:$

$$ \tag{6}
\begin{align}
r &: ax+by+c=0 \\[6pt]
s &: a'x+b'y+c'=0
\end{align}
$$

Supponiamo che le coppie $(a,b)$ e $(a',b')$ siano entrambe diverse da $(0,0).$ Se $b$ e $b'$ sono diversi da zero, ricaviamo dalle equazioni della $(6)$ i rispettivi coefficienti angolari:

$$
\begin{align}
m_r &= -\frac{a}{b} \\[6pt]
m_s &= -\frac{a'}{b'}
\end{align}
$$

Sostituendo queste espressioni nella $(1)$ ed eliminando i denominatori, otteniamo la condizione perché le due rette abbiano la stessa direzione:

$$ab'-a'b=0 \tag{7}$$

Per interpretare la $(7),$ disponiamo in una matrice i coefficienti di $x$ e di $y$ delle equazioni di $r$ e di $s$ e calcoliamone il determinante:

$$
\det\begin{pmatrix}
a & b \\
a' & b'
\end{pmatrix}
=ab'-a'b
$$

Il determinante di questa matrice $2\times 2$ si annulla se e solo se le due righe sono proporzionali, il che significa che esiste un numero reale $k\ne 0$ tale che $a'=ka$ e $b'=kb$ e in questo caso le due rette hanno la stessa direzione. Se anche $c'=kc,$ l'equazione di $s$ si ottiene moltiplicando entrambi i membri dell'equazione di $r$ per $k$ e le rette coincidono, in caso contrario sono parallele e distinte. Se, ad esempio, $r$ è verticale, si ha $b=0$ e $a\ne 0$ e la $(7)$ si riduce a $ab'=0,$ che equivale a $b'=0.$ In questo caso, dunque, la $(7)$ è soddisfatta se e solo se anche $s$ è verticale. Sostituendo gli stessi coefficienti angolari nella $(2)$ ed eliminando i denominatori otteniamo la condizione di perpendicolarità data da:

$$aa'+bb'=0 \tag{8}$$

Verifichiamo che la $(8)$ esprima la condizione di perpendicolarità anche quando una delle due rette è verticale. Se, ad esempio, $r$ è verticale, si ha $b=0$ e la $(8)$ si riduce ad $aa'=0.$ Poiché $a\ne 0,$ questa uguaglianza equivale ad $a'=0$ e l'equazione di $s$ assume quindi la forma $b'y+c'=0,$ con $b'\ne 0,$ e descrive una retta orizzontale, perpendicolare a $r.$

## Famiglie di rette

Data la retta $r$ di equazione $ax+by+c=0,$ vogliamo scrivere le equazioni di tutte le rette parallele a $r$ e di tutte le rette perpendicolari a $r.$

Per la $(7),$ se $s$ ha la stessa direzione di $r,$ i coefficienti di $x$ e di $y$ nella sua equazione sono proporzionali a quelli di $r.$ Esiste dunque un numero reale $k\ne 0$ tale che $a'=ka$ e $b'=kb.$ Dividendo l'equazione di $s$ per $k$ e ponendo $\lambda=c'/k,$ otteniamo:

$$\tag{9}
\begin{align}
r &: ax+by+c=0 \\[6pt]
s_\lambda &: ax+by+\lambda=0
\end{align}
$$

Se $\lambda=c,$ le due rette coincidono. Se invece $\lambda\ne c,$ le due rette non hanno punti in comune, perché sottraendo membro a membro le equazioni della $(9)$ si otterrebbe $c-\lambda=0.$ Per descrivere tutte le parallele distinte da $r$ basta quindi far variare il termine noto $\lambda$ in $\mathbb{R}$ escludendo il valore $c.$

Per ottenere una retta perpendicolare a $r$ scambiamo i coefficienti di $x$ e di $y$ e cambiamo segno a uno dei due. La coppia $(b,-a)$ soddisfa infatti la $(8),$ poiché $ab+b(-a)=0.$ Inoltre, possiamo scrivere la $(8)$ nella forma $ba'-(-a)b'=0.$ Per la $(7),$ la coppia $(a',b')$ è quindi proporzionale a $(b,-a).$ Dividendo anche in questo caso per il fattore di proporzionalità, otteniamo l'equazione di tutte le perpendicolari a $r$:

$$t_\lambda : bx-ay+\lambda=0 \qquad \lambda\in\mathbb{R} \tag{10}$$

## Parallela e perpendicolare per un punto

Se guardiamo l'immagine sopra, è intuitivo osservare che, data una retta si possano tracciare infinite rette parallele e infinite rette perpendicolari riferite a questa retta. Pensiamo, ad esempio, all'asse delle ascisse, per cui le sue parallele sono tutte le altre rette orizzontali, mentre le sue perpendicolari sono tutte le rette verticali. L'insieme di tutte le rette del piano aventi una stessa direzione prende il nome di fascio improprio di rette. Nel nostro esempio, le rette orizzontali, compreso l'asse delle ascisse, formano un fascio improprio e le rette verticali ne formano un altro. Se fissiamo un punto $P(x_P,y_P),$ per $P$ passano una sola retta orizzontale, di equazione $y=y_P,$ e una sola retta verticale, di equazione $x=x_P.$ Consideriamo ora una generica retta $r$ e osserviamo che le rette $s_\lambda$ della $(9)$ formano il fascio delle rette aventi la stessa direzione di $r,$ mentre le rette $t_\lambda$ della $(10)$ formano il fascio delle perpendicolari a $r.$ Per stabilire quale retta di ciascun fascio passi per il punto $P,$ sostituiamo le coordinate del punto nelle rispettive equazioni e ricaviamo $\lambda:$

$$
\begin{align}
ax_P+by_P+\lambda=0 &\quad\Longrightarrow\quad \lambda=-ax_P-by_P \\[6pt]
bx_P-ay_P+\lambda=0 &\quad\Longrightarrow\quad \lambda=-bx_P+ay_P
\end{align}
$$

In ciascun fascio la condizione di passaggio per $P$ determina un unico valore di $\lambda$ e quindi una sola retta. A questo punto, sostituendo i valori trovati nella $(9)$ e nella $(10)$ otteniamo:

$$ \tag{11}
\begin{align}
a(x-x_P)+b(y-y_P) &= 0 \\[6pt]
b(x-x_P)-a(y-y_P) &= 0
\end{align}
$$

Se $P$ appartiene a $r,$ si ha:

$$\lambda=-ax_P-by_P=c$$

La prima equazione della $(11)$ descrive quindi $r$ stessa. Per $P$ non passa alcuna retta parallela a $r$ e distinta da essa.

Quando $r$ è verticale, $b=0$ e le equazioni della $(11)$ si riducono rispettivamente a $x=x_P$ e $y=y_P$ mentre se $r$ è orizzontale allora $a=0$ e otteniamo invece $y=y_P$ e $x=x_P.$ Se $a$ e $b$ sono entrambi diversi da zero, possiamo ricavare le equazioni della parallela e della perpendicolare a $r$ passanti per $P$ anche a partire dal coefficiente angolare $m_r.$ Per la $(1)$ la parallela ha coefficiente angolare $m_r,$ mentre per la $(4)$ la perpendicolare ha coefficiente angolare $-1/m_r.$ Scrivendo le due equazioni nella forma detta punto-coefficiente angolare, otteniamo:

$$ \tag{12}
\begin{align}
y-y_P &= m_r(x-x_P) \\[6pt]
y-y_P &= -\frac{1}{m_r}(x-x_P)
\end{align}
$$

Determiniamo, ad esempio, le equazioni della parallela e della perpendicolare a $r$ passanti per $P(4,-1),$ supponendo che $r$ abbia equazione:

$$2x+3y-6=0 \tag{13}$$

Possiamo usare le equazioni della $(12)$ oppure partire direttamente dai coefficienti della $(13).$ Scegliamo questa seconda via. Per la $(9)$ le rette aventi la stessa direzione di $r$ hanno equazione:

$$2x+3y+\lambda=0 \tag{14}$$

Invece per la $(10)$ le rette perpendicolari a $r$ hanno equazione:

$$3x-2y+\lambda=0 \tag{15}$$

Imponendo alla $(14)$ e alla $(15)$ il passaggio per $P$ otteniamo rispettivamente:

$$
\begin{align}
2\cdot 4+3(-1)+\lambda &= 0 \\[6pt]
3\cdot 4-2(-1)+\lambda &= 0
\end{align}
$$

Dalla prima equazione ricaviamo $\lambda=-5$ e dalla seconda $\lambda=-14.$ La parallela a $r$ passante per $P$ ha quindi equazione:

$$2x+3y-5=0$$

Invece la perpendicolare a $r$ passante per $P$ ha equazione:

$$3x-2y-14=0$$
