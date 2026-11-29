---
title: Geometric Series
source: https://algebrica.org/geometric-series/
license: CC BY-NC 4.0
tags:
  - common-ratio
  - convergence
  - geometric-series
  - series
---
## Definizione di serie geometrica

Una serie geometrica è la somma dei termini di una successione geometrica in cui, a partire dal secondo termine, ogni termine si ottiene moltiplicando il precedente per una costante $r,$ detta ragione. Se indichiamo con $a$ il primo termine e assumiamo $a,r\in\mathbb{R},$ la serie ha la seguente forma:

$$
\sum_{n=0}^{\infty} ar^n = a+ar+ar^2+ar^3+\dots \tag{1}
$$

Nella $(1),$ quando $a=0,$ tutti i suoi termini si annullano e quindi la somma vale zero per ogni $r,$ mentre se $a\ne 0,$ la serie converge se e solo se $|r|\lt 1$ e in tal caso la somma della serie è:

$$\sum_{n=0}^{\infty} ar^n = \frac{a}{1-r} \tag{2}$$

Per ricavare la $(2),$ poniamo $a=1$ nella $(1)$ e calcoliamo la somma parziale $s_n$ dei primi $n+1$ termini, ottenendo:

$$
s_n = \sum_{k=0}^{n} r^k = 1+r+r^2+\dots+r^n \tag{3}
$$

Moltiplicando entrambi i membri della $(3)$ per $r,$ otteniamo

$$
r s_n = r+r^2+\dots+r^n+r^{n+1} \tag{4}
$$

Sottraendo membro a membro la $(4)$ dalla $(3),$ eliminiamo i termini che vanno da $r$ a $r^n$ e otteniamo:

$$(1-r)s_n=1-r^{n+1} \tag{5}$$

Per $r\ne 1,$ dividendo entrambi i membri della $(5)$ per $1-r$ otteniamo la seguente somma parziale:

$$
s_n = \frac{1-r^{n+1}}{1-r} \tag{6}
$$

Nel caso generale della $(1),$ raccogliamo $a$ a fattor comune e applichiamo la $(6)$:

$$
\begin{align}
\sum_{k=0}^{n} ar^k &= a\sum_{k=0}^{n} r^k \notag \\[6pt]
&= a\frac{1-r^{n+1}}{1-r} \tag{7}
\end{align}
$$

Se invece $r=1,$ ciascuno dei primi $n+1$ termini vale $a$ e la loro somma è:

$$s_n = (n+1)a$$

Insieme alla $(7),$ questo risultato determina la somma parziale per ogni ragione $r.$

## Convergenza, divergenza e oscillazione

Le somme parziali della $(1)$ possono convergere a un limite finito, tendere a infinito oppure oscillare senza ammettere limite. Per stabilire quando la serie converge, studiamo il limite delle sue somme parziali al variare di $r.$ Supponiamo per prima cosa che $a\ne 0$ e distinguiamo i seguenti tre casi:

$$
\begin{align}
|r| &\lt 1 \tag{8} \\[6pt]
r &\ge 1 \tag{9} \\[6pt]
r &\le -1 \tag{10}
\end{align}
$$

Nel caso $(8),$ le somme parziali nella $(7)$ tendono a un limite finito in quanto il fattore $r^{n+1}$ tende a zero e pertanto la serie converge alla somma indicata nella $(2)$:

$$
\begin{align}
\sum_{k=0}^{\infty} ar^k
&= \lim_{n\to\infty} a\frac{1-r^{n+1}}{1-r} \notag \\[6pt]
&= \frac{a}{1-r} \notag
\end{align}
$$

Nel caso $(9),$ poiché $r\ge 1,$ tutti i termini hanno come segno quello di $a$ e valore assoluto almeno pari a $|a|,$ perciò il valore assoluto della somma parziale soddisfa la disuguaglianza:

$$|s_n|\ge (n+1)|a|\tag{11}$$

Per la $(11),$ la serie diverge a $+\infty$ quando $a\gt 0$ e a $-\infty$ se $a\lt 0.$

Vediamo ora il caso della $(10)$ che comprende due possibilità. Per $r=-1,$ i termini $a$ e $-a$ si cancellano a coppie, perciò le somme parziali di indice pari valgono $a$ e quelle di indice dispari valgono zero. Quando invece $r\lt -1,$ il fattore $r^{n+1}$ ha segno alternante e cresce indefinitamente in valore assoluto. Dalla $(7)$ segue che, se $a\gt 0,$ le somme parziali di indice pari tendono a $+\infty$ e quelle di indice dispari a $-\infty.$ Se $a\lt 0,$ i due limiti si scambiano. Sia per $r=-1$ sia per $r\lt -1,$ la successione $s_n$ non ha limite e la serie è indeterminata.

Per vedere nella pratica come oscillano le somme parziali quando $r\lt -1,$ poniamo $a=1$ e $r=-2$ nella $(1),$ ottenendo la serie:

$$
\sum_{k=0}^{\infty}(-2)^k = 1-2+4-8+16-\dots
$$

Dalla $(7)$ ricaviamo che la somma parziale è data da:

$$s_n=\frac{1-(-2)^{n+1}}{3} \tag{12}$$

Nella $(12),$ le somme di indice pari crescono verso $+\infty$ a partire dai valori $1,3,11,\dots,$ mentre quelle di indice dispari decrescono verso $-\infty$ a partire da $-1,-5,-21,\dots.$ Poiché le due sottosuccessioni hanno limiti diversi, la successione delle somme parziali non ha limite e la serie è indeterminata.

- - -

Facciamo un esempio per calcolare la somma della seguente serie:

$$
S = \sum_{n=0}^{\infty} \frac{3^n+4^n}{5^n} \tag{13}
$$

Per prima cosa scomponiamo il termine generale della $(13)$ nel seguente modo:

$$
\frac{3^n+4^n}{5^n}
= \left(\frac{3}{5}\right)^n + \left(\frac{4}{5}\right)^n
$$

La $(13)$ si può quindi ricondurre a due serie geometriche di primo termine pari a $1$ con ragioni $3/5$ e $4/5$ che soddisfano la $(8)$ e quindi entrambe le serie convergono. Per calcolare $S$ possiamo applicare la $(2)$ a ciascuna serie e, per la linearità dell'operatore della serie, sommare i risultati, ottenendo la somma della serie che converge a $15/2$:

$$
\begin{align}
S &= \sum_{n=0}^{\infty}\left(\frac{3}{5}\right)^n
   + \sum_{n=0}^{\infty}\left(\frac{4}{5}\right)^n \notag \\[6pt]
  &= \frac{1}{1-\frac{3}{5}} + \frac{1}{1-\frac{4}{5}} \notag \\[6pt]
  &= \frac{5}{2}+5 = \frac{15}{2} \notag
\end{align}
$$

## Applicazioni della serie geometrica

La serie geometrica ha alcune applicazioni pratiche. Ad esempio, se consideriamo la ragione $r$ della $(2)$ come una variabile $x,$ la serie geometrica ci dà un primo esempio di una serie di potenze. In generale, una serie di potenze centrata in $x_0$ è una serie della seguente forma:

$$
\sum_{n=0}^{\infty} c_n(x-x_0)^n \tag{14}
$$

Nella $(14)$ quando $x_0=0$ e $c_n=1$ per ogni $n,$ si ottiene la serie geometrica di primo termine $1$ e ragione $x,$ la cui somma per $|x|\lt 1$ è data dalla $(2)$:

$$
\sum_{n=0}^{\infty} x^n = \frac{1}{1-x} \tag{15}
$$

Per la $(8)$ la serie $(15)$ converge nell'intervallo $(-1,1)$ e ha quindi raggio di convergenza $1.$ La serie geometrica è utile perché permette anche di studiare altre serie per confronto. Immaginiamo di avere una serie del tipo:

$$\sum u_n \tag{16}$$

Se da un certo indice in poi $0\le u_n\le Cq^n,$ con $C\gt 0$ e $0\lt q\lt 1,$ la serie $(16)$ converge per confronto con la serie geometrica $\sum Cq^n.$ Su questa maggiorazione si basano i criteri del rapporto e della radice discussi nelle voci dedicate. Se invece i termini $u_n$ sono, da un certo indice in poi, maggiori o uguali a quelli di una geometrica positiva divergente, anche $\sum u_n$ diverge a $+\infty.$

Un'altra applicazione della formula $(2)$ permette di ricavare la frazione generatrice di un decimale periodico, ovvero la frazione ridotta ai minimi termini che rappresenta quel numero. Immaginiamo di avere $0{,}\overline{12}$ per cui il primo blocco $12$ vale dodici centesimi, mentre ogni blocco successivo vale un centesimo del precedente. In termini formali possiamo scrivere il numero periodico con la seguente serie:

$$
0{,}\overline{12} = \frac{12}{100}+\frac{12}{100^2}+\dots
= \sum_{n=1}^{\infty}\frac{12}{100^n} \tag{17}
$$

La serie $(17)$ ha primo termine $12/100$ e ragione $1/100$ e, poiché la ragione soddisfa la condizione $(8),$ possiamo applicare la $(2)$ e ottenere la frazione generatrice che è pari a $4/33$:

$$
\begin{align}
0{,}\overline{12}
&= \frac{12/100}{1-1/100} \notag \\[6pt]
&= \frac{12}{99} = \frac{4}{33} \tag{18}
\end{align}
$$

Se il periodo ha $m$ cifre, ogni ripetizione del blocco sposta le sue cifre di $m$ posizioni verso destra. La serie geometrica che rappresenta la parte periodica ha quindi ragione $10^{-m}.$ La sua somma è razionale per la $(2)$ e resta tale aggiungendo l'eventuale parte non periodica, che ha un numero finito di cifre.
