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

La distanza di un punto da una retta è la lunghezza del segmento che congiunge un generico punto $P$ al piede della perpendicolare sulla retta. Consideriamo la forma esplicita di una retta:

$$ \tag{1}
\begin{align}
y &= mx+q
\end{align}
$$

Fissiamo un punto $P(x_P,y_P)$ del piano e conduciamo per $P$ la perpendicolare a $r.$ Indichiamo con $H$ il punto in cui la perpendicolare incontra $r.$ La distanza di $P$ da $r$ è la lunghezza del segmento $PH.$

![IMG. 1](../svg/lines-1.svg)

Per calcolare questa distanza scriviamo l'equazione di $r$ in forma implicita. Sottraendo $y$ da entrambi i membri otteniamo $0=mx+q-y.$ Scambiando i membri e ordinando i termini otteniamo:

$$ \tag{2}
\begin{align}
mx-y+q &= 0
\end{align}
$$

Ponendo $a=m,$ $b=-1$ e $c=q,$ possiamo riscrivere la $(2)$ nella forma implicita generale che ricordiamo è data dalla seguente espressione:

$$ \tag{3}
\begin{align}
ax+by+c &= 0
\end{align}
$$

Usando i coefficienti della $(3)$ possiamo esprimere la distanza di $P$ da $r$ con la formula

$$ \tag{4}
\begin{align}
d(P,r) &= \frac{|ax_P+by_P+c|}{\sqrt{a^2+b^2}}
\end{align}
$$

Se moltiplichiamo l'equazione di $r$ per una costante non nulla, il numeratore e il denominatore della $(4)$ si moltiplicano per il valore assoluto della stessa costante. La distanza rimane quindi invariata.

Per esprimere la distanza direttamente in funzione dei coefficienti della retta in forma esplicita $y=mx+q,$ sostituiamo nella formula precedente $a=m,$ $b=-1$ e $c=q,$ ottenendo:

$$ \tag{5}
\begin{align}
d(P,r) &= \frac{|mx_P-y_P+q|}{\sqrt{m^2+1}}
\end{align}
$$

Per dimostrare la $(4)$ determiniamo le coordinate di $H$ e calcoliamo la lunghezza del segmento $PH.$ A questo scopo cerchiamo un vettore perpendicolare alla retta $r$ e scegliamo su $r$ un punto $Q(x_Q,y_Q)$ diverso da $H.$


![IMG. 2](../svg/distance-from-a-point-to-a-line-2.svg)


Poiché le coordinate di $Q(x_Q,y_Q)$ e di $H(x_H,y_H)$ soddisfano la $(3),$ sottraendo membro a membro le due equazioni otteniamo:

$$ \tag{6}
\begin{align}
(ax_H+by_H+c)-(ax_Q+by_Q+c) &= 0 \\[6pt]
a(x_H-x_Q)+b(y_H-y_Q) &= 0
\end{align}
$$

L'ultima uguaglianza della $(6)$ mostra che il prodotto scalare di $\mathbf{n}=(a,b)$ e $\overrightarrow{QH}$ è nullo, dove $\overrightarrow{QH}$ è pari a:

$$\overrightarrow{QH}=(x_H-x_Q,y_H-y_Q)$$

Il vettore $\mathbf{n}$ è quindi perpendicolare a $\overrightarrow{QH}$ e dunque alla retta $r.$ Poiché $P$ e $H$ appartengono alla perpendicolare a $r$ di direzione $\mathbf{n},$ possiamo individuare un opportuno numero reale $t$ e scrivere:

$$\overrightarrow{PH}=t\mathbf{n} \tag{7}$$

Scriviamo i vettori della $(7)$ in termini delle loro componenti, ottenendo:

$$
\begin{align}
\overrightarrow{PH} &= (x_H-x_P,y_H-y_P) \\[6pt]
t\mathbf{n} &= (ta,tb)
\end{align}
$$

A questo punto, uguagliando le componenti corrispondenti di $\overrightarrow{PH}$ e di $t\mathbf{n}$ otteniamo:

$$ \tag{8}
\begin{align}
x_H-x_P &= ta \\[6pt]
y_H-y_P &= tb
\end{align}
$$

Dalla $(8)$ ricaviamo le coordinate di $H$ che sono date da:

$$ \tag{9}
\begin{align}
x_H &= x_P+ta \\[6pt]
y_H &= y_P+tb
\end{align}
$$

Vediamo adesso come si determina $t$ e per farlo imponiamo che $H$ appartenga a $r.$ Sostituendo nell'equazione $(3)$ della retta $r$ le coordinate di $H$ ricavate nella $(9)$ otteniamo:

$$ \tag{10}
\begin{align}
a(x_P+ta)+b(y_P+tb)+c &= 0 \\[6pt]
t(a^2+b^2) &= -(ax_P+by_P+c)
\end{align}
$$

Poiché $a^2+b^2\gt 0,$ dalla $(10)$ si ricava il valore di $t$:

$$ \tag{11}
\begin{align}
t&=-\frac{ax_P+by_P+c}{a^2+b^2}
\end{align}
$$

Infine, applicando la formula della distanza tra due punti a $P$ e $H$ otteniamo la seguente formula che dimostra appunto la $(4)$:

$$ \tag{12}
\begin{align}
|PH| &= \sqrt{(ta)^2+(tb)^2} \\[6pt]
     &= |t|\sqrt{a^2+b^2} \\[6pt]
     &= \frac{|ax_P+by_P+c|}{\sqrt{a^2+b^2}}
\end{align}
$$

Il punto $H$ che abbiamo determinato nella dimostrazione prende il nome di proiezione ortogonale di $P$ sulla retta $r.$ Vediamo come si esprimono le sue coordinate in funzione di quelle di $P$ e dei coefficienti dell'equazione di $r.$ Se si sostituisce nella $(9)$ il valore di $t$ ottenuto nella $(11)$ otteniamo:

$$ \tag{13}
\begin{align}
x_H &= x_P-a\frac{ax_P+by_P+c}{a^2+b^2} \\[6pt]
y_H &= y_P-b\frac{ax_P+by_P+c}{a^2+b^2}
\end{align}
$$

- - -

Per fare un esempio, consideriamo la seguente retta in forma esplicita:

$$ \tag{14}
\begin{align}
y &= x-1
\end{align}
$$

Vogliamo determinare la distanza del punto $P(4,1)$ dalla $(14)$ e le coordinate della sua proiezione ortogonale $H$ su $r.$ Per applicare la $(4)$ dobbiamo scrivere l'equazione della retta in forma implicita, ottenendo:

$$
\begin{align}
x-y-1 &= 0
\end{align}
$$

In questo modo ricaviamo i coefficienti $a=1,$ $b=-1$ e $c=-1$ e sostituendoli con le coordinate $x_P=4$ e $y_P=1$ nella $(4)$ otteniamo la distanza che è pari a:

$$ \tag{15}
\begin{align}
d &= \frac{|4-1-1|}{\sqrt{1^2+(-1)^2}} =\sqrt{2}
\end{align}
$$

Per determinare le coordinate di $H$ calcoliamo il rapporto che compare nella $(13)$:

$$
\begin{align}
\frac{ax_P+by_P+c}{a^2+b^2} &= \frac{4-1-1}{1^2+(-1)^2} = 1
\end{align}
$$

Sostituendo questo valore nella $(13)$ otteniamo:

$$
\begin{align}
x_H &= 4-1=3 \\[6pt]
y_H &= 1-(-1)=2
\end{align}
$$

Il punto $H(3,2)$ appartiene alla retta $r$ perché, sostituendo $x=3$ e $y=2$ nell'equazione $y=x-1,$ otteniamo $2=3-1,$ ossia $2=2.$

## Distanza tra due rette parallele

Vediamo infine come applicare la $(4)$ al calcolo della distanza tra due rette parallele $r$ e $s.$ Poiché i coefficienti di $x$ e di $y$ nelle due equazioni sono proporzionali, possiamo moltiplicare una delle equazioni per una costante non nulla in modo da ottenere:

$$ \tag{16}
\begin{align}
r&:\ ax+by+c_1=0 \\[6pt]
s&:\ ax+by+c_2=0
\end{align}
$$

Dimostriamo che la distanza di un punto di $r$ da $s$ è indipendente dalla scelta del punto. Scegliamo un punto qualsiasi $P(x_P,y_P)$ su $r.$ Dalla prima equazione della $(16)$ ricaviamo $ax_P+by_P=-c_1.$ Applicando la $(4)$ alla retta $s$ otteniamo:

$$ \tag{17}
\begin{align}
d(P,s) &= \frac{|ax_P+by_P+c_2|}{\sqrt{a^2+b^2}} \\[6pt]
&= \frac{|c_2-c_1|}{\sqrt{a^2+b^2}}
\end{align}
$$

L'ultima espressione della $(17)$ non dipende dalle coordinate di $P$ e ciò dimostra che tutti i punti di $r$ hanno la stessa distanza da $s$ e questa distanza è la distanza tra le due rette.

Riprendiamo la retta $r$ dell'esempio precedente, di equazione:

$$r : x-y-1=0$$

Calcoliamo la sua distanza dalla parallela $s$ che ha la seguente equazione:

$$s : 2x-2y-6=0$$

Per scrivere le due equazioni nella forma $(16)$ dividiamo entrambi i membri dell'equazione di $s$ per $2$ e otteniamo:

$$x-y-3=0$$
Quindi $c_1=-1$ e $c_2=-3$ e dalla $(17)$ segue che:

$$
\begin{align}
d(r,s) &= \frac{|-3-(-1)|}{\sqrt{1^2+(-1)^2}} \\[6pt]
&= \frac{2}{\sqrt{2}}=\sqrt{2}
\end{align}
$$

Poiché il punto $P(4,1)$ appartiene a $s,$ la distanza tra le due rette coincide con la distanza di $P$ da $r$ calcolata nella $(15).$