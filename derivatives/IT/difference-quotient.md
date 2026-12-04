---
title: Difference Quotient
source: https://algebrica.org/difference-quotient/
license: CC BY-NC 4.0
tags:
  - average-rate-of-change
  - derivatives
  - difference-quotient
  - monotonicity
  - numerical-differentiation
  - secant-line
---
## Definizione

Sia $y = f(x)$ una funzione definita su un intervallo $[a, b]$ e siano $c$ e $c+h$ due numeri reali appartenenti a tale intervallo, con $h \neq 0.$ Il rapporto incrementale di $f$ nel punto $c,$ relativo all'incremento $h,$ è il rapporto tra la variazione della funzione e l'incremento della variabile indipendente e si scrive nel seguente modo:

$$\frac{\Delta y}{\Delta x} = \frac{f(c+h)-f(c)}{h} \tag{1}$$

Indicando le stesse ascisse con $x_0=c$ e $x_1=c+h,$ oppure con $x=c$ e $x+\Delta x=c+h,$ la $(1)$ si può scrivere anche nelle forme equivalenti:

$$
\begin{align}
\frac{\Delta y}{\Delta x} &= \frac{f(x_1)-f(x_0)}{x_1-x_0} \\[6pt]
&= \frac{f(x+\Delta x)-f(x)}{\Delta x}
\end{align}
$$

Per interpretare geometricamente il rapporto della $(1),$ consideriamo due punti del grafico della funzione:

$$
\begin{align}
&A(c, f(c)) \\[6pt]
&B(c+h, f(c+h)) \tag{2}
\end{align}
$$

Dalle coordinate di $A$ e $B$ nella $(2)$ si vede che il rapporto incrementale $(1)$ è il coefficiente angolare della secante $AB.$ Usando le coordinate di $A,$ possiamo quindi scriverne l'equazione:

$$
\begin{align}
y-f(c) &= \frac{f(c+h)-f(c)}{h}(x-c) \tag{3}
\end{align}
$$

![IMG. 1](../svg/difference-quotient-1.svg)

Per $c \in (a,b),$ teniamo fisso $A$ e facciamo tendere $h$ a zero per studiare come varia il coefficiente angolare della secante $(3).$ Se il coefficiente angolare ha limite finito, tale limite è la derivata di $f$ in $c$:

$$
\begin{align}
f'(c) &= \lim_{h \to 0} \frac{f(c+h)-f(c)}{h} \tag{4}
\end{align}
$$

La derivata esprime quindi il tasso di variazione istantaneo di della funzione in un generico punto $c$ e rappresenta il coefficiente angolare della tangente al grafico in $A.$ Dal punto di vista della fisica, il rapporto incrementale $(1)$ permette di descrivere il moto di un corpo lungo una retta. Se indichiamo con $s(t)$ la posizione del corpo all'istante $t,$ si ottiene la velocità media tra $t$ e $t+h$ dividendo lo spostamento al numeratore per il tempo trascorso al denominatore:

$$
\begin{align}
v_{\mathrm{media}} &= \frac{s(t+h)-s(t)}{h} \tag{5}
\end{align}
$$

Se $s$ è derivabile in $t,$ dalla $(4)$ segue che la velocità media $(5)$ tende, per $h \to 0,$ alla velocità istantanea $v(t)=s'(t).$ Consideriamo ad esempio la legge oraria $s(t)=5t^2,$ con $s$ misurata in metri e $t$ in secondi. Poiché $s(2)=20,$ applicando la $(5)$ all'intervallo $[2,2+h]$ si ottiene:

$$
\begin{align}
v_{\mathrm{media}} &= \frac{5(2+h)^2-20}{h} \\[6pt]
&= \frac{20h+5h^2}{h} \\[6pt]
&= 20+5h \tag{6}
\end{align}
$$

Al tendere di $h$ a zero, $20+5h$ tende a $20,$ quindi la velocità istantanea è $v(2)=20\ \mathrm{m/s}.$

## Rapporto incrementale e monotonia

Il rapporto incrementale è legato alla monotonia di una funzione perché il suo segno indica se il valore della funzione aumenta, diminuisce o resta invariato. Consideriamo due punti $x_0$ e $x_1$ di un intervallo $I$ con $x_0 \lt x_1.$ Poiché l'incremento $x_1-x_0$ è positivo, il rapporto incrementale ha lo stesso segno della variazione $f(x_1)-f(x_0)$ e da questo segue che $f$ è crescente in senso lato su $I$ se e solo se, per ogni $x_0,x_1 \in I$ con $x_0 \lt x_1,$ vale la seguente disuguaglianza:

$$
\begin{align}
\frac{f(x_1)-f(x_0)}{x_1-x_0} &\geq 0 \tag{7}
\end{align}
$$

Invertendo il verso della disuguaglianza nella $(7),$ si ottiene il medesimo criterio per le funzioni decrescenti in senso lato. Per fare un esempio, consideriamo la funzione:

$$f(x)=x^3 \tag{8}$$

Il grafico della $(8)$ suggerisce che la funzione sia strettamente crescente su tutto $\mathbb{R}:$

![Grafico della funzione cubica](../svg/difference-quotient-2.svg)

Per verificarlo con il criterio $(7),$ scegliamo $x_0 \lt x_1,$ scomponiamo la differenza di cubi al numeratore e completiamo il quadrato:

$$
\begin{align}
\frac{x_1^3-x_0^3}{x_1-x_0}
&= x_0^2+x_0x_1+x_1^2 \\[6pt]
&= \left(x_0+\frac{x_1}{2}\right)^2+\frac{3}{4}x_1^2 \tag{9}
\end{align}
$$

I due addendi nell'ultima riga della $(9)$ sono non negativi e si annullano contemporaneamente solo quando $x_0=x_1=0.$ Per $x_0 \lt x_1$ il rapporto è dunque positivo e $f$ è strettamente crescente su $\mathbb{R}.$ Vale la pena evidenziare che, per il teorema di Lagrange, se $f$ è continua su $[x_0,x_1]$ e derivabile al suo interno, esiste almeno un punto $\xi \in (x_0,x_1)$ in cui la derivata $f'(\xi)$ coincide con il rapporto incrementale della $(7).$

## Esempi

Vediamo ora un paio di esempi utili per il calcolo del rapporto incrementale. Consideriamo una semplice funzione polinomiale:

$$f(x)=3x^2-x$$

Per questo esempio scegliamo $c=1$ come ascissa di partenza e confrontiamo il valore $f(1)=3\cdot 1^2-1=2$ con il valore della funzione in $1+h.$ Applicando la $(1)$ e sviluppando il quadrato, possiamo raccogliere al numeratore il fattore $h$ e semplificarlo, poiché $h \neq 0,$ ottenendo come rapporto incrementale la seguente espressione:

$$
\begin{align}
\frac{f(1+h)-f(1)}{h}
&= \frac{3(1+h)^2-(1+h)-2}{h} \\[6pt]
&= \frac{h(3h+5)}{h} \\[6pt]
&= 3h+5 \tag{10}
\end{align}
$$

Facciamo un altro esempio considerando la funzione:

$$g(x)=\sqrt{x}$$

Scegliendo il punto $c=4$ si ha $g(4)=2$ e gli incrementi ammissibili soddisfano $h \geq -4$ e $h \neq 0.$ Per far comparire il fattore $h$ al numeratore, moltiplichiamo numeratore e denominatore per il coniugato del numeratore, che è dato dal valore $\sqrt{4+h}+2,$ ottenendo così il rapporto incrementale:

$$
\begin{align}
\frac{g(4+h)-g(4)}{h}
&= \frac{\sqrt{4+h}-2}{h} \\[6pt]
&= \frac{(4+h)-4}{h(\sqrt{4+h}+2)} \\[6pt]
&= \frac{1}{\sqrt{4+h}+2} \tag{11}
\end{align}
$$

Passando al limite per $h \to 0$ nella $(10)$ e nella $(11),$ dalla definizione $(4)$ si ottengono rispettivamente le derivate delle funzioni, pari a $f'(1)=5$ e $g'(4)=1/4.$

- - -

Negli esempi precedenti abbiamo tenuto fisso un punto della secante. Se scegliamo invece due punti del grafico con ascisse $x-h$ e $x+h,$ simmetriche rispetto a $x,$ il coefficiente angolare della secante prende il nome di rapporto incrementale simmetrico. Per ogni $h \neq 0$ tale che entrambe le ascisse appartengano al dominio di $f,$ si ha:

$$
\begin{align}
\frac{f(x+h)-f(x-h)}{(x+h)-(x-h)}
&= \frac{f(x+h)-f(x-h)}{2h} \tag{12}
\end{align}
$$

Quando $f$ è derivabile in $x,$ il limite della $(12)$ per $h \to 0$ è $f'(x).$ Il viceversa è falso, come mostra la funzione valore assoluto $f(x)=|x|,$ il cui grafico presenta un punto angoloso nell'origine. Per ogni $h \neq 0$ il rapporto simmetrico della $(12)$ vale:

$$
\begin{align}
\frac{f(h)-f(-h)}{2h}
&= \frac{|h|-|-h|}{2h}=0 \tag{13}
\end{align}
$$

Il rapporto incrementale ordinario della $(1)$ nell'origine è invece $|h|/h,$ che vale $-1$ per $h \lt 0$ e $1$ per $h \gt 0.$ I due limiti laterali sono diversi, quindi $f'(0)$ non esiste, sebbene il limite della $(13)$ sia zero.

## Approssimazione numerica della derivata

Vediamo ora come si possono approssimare numericamente le derivata quando si conoscono soltanto i valori di una funzione in alcuni punti. Se consideriamo una funzione $f$ derivabile in un punto interno $x$ del dominio, il limite dei rapporti incrementali $(1)$ e $(12)$ quando $h \to 0$ tende in entrambe i casi a $f'(x).$ Se fissiamo un valore di $h,$ le stime possono però dare un diverso valore, approssimando la derivata con una precisione differente. Verifichiamolo ad esempio con la seguente funzione:

$$f(x)=e^x \tag{14}$$

La derivata della $(14)$ in $h=0$ è $f'(0)=1.$ Se cambiamo $h,$ scegliendo $h=0{,}1,$ il rapporto $(1)$ e quello della $(12)$ sono invece diversi e danno rispettivamente:

$$
\begin{align}
\frac{e^{0{,}1}-1}{0{,}1} &\approx 1{,}05171 \\[6pt]
\frac{e^{0{,}1}-e^{-0{,}1}}{0{,}2} &\approx 1{,}00167 \tag{14}
\end{align}
$$

Quindi il valore della $(15)$ ottenuto dal rapporto simmetrico della $(12)$ dà una stima più vicina al valore esatto della derivata, che è pari a $1,$ rispetto alla $(1).$
