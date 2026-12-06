---
title: The Chain Rule
source: https://algebrica.org/chain-rule/
license: CC BY-NC 4.0
tags:
  - chain-rule
  - composite-functions
  - derivatives
  - differentiation-rules
---
## Definizione

La regola della catena è una regola fondamentale del calcolo differenziale che consente di calcolare la derivata di una funzione composta a partire dalle derivate delle funzioni che la compongono. Consideriamo una funzione composta del tipo:

$$y = f(g(x)) \tag{1}$$

Se la funzione $g$ è derivabile in $x$ e la funzione $f$ è derivabile in $g(x),$ allora la funzione composta è derivabile in $x$ e la sua derivata è data dalla seguente formula:

$$
\begin{align}
D[f(g(x))] &= f'(g(x)) \cdot g'(x) \tag{2}
\end{align}
$$

La $(2)$ si può anche esprimere con un'altra notazione, nota come notazione di Leibniz, che si ottiene introducendo una variabile $u = g(x)$ e riscrivendo la $(2)$ come segue:

$$
\begin{align}
\frac{dy}{dx} &= \frac{dy}{du} \cdot \frac{du}{dx} \tag{3}
\end{align}
$$

Vediamo ora di dimostrare la $(2),$ fissando $x$ e ponendo $z = g(x).$ Per $h \neq 0,$ il rapporto incrementale della funzione composta è:

$$
\frac{f(g(x+h))-f(g(x))}{h} \tag{4}
$$

Poniamo $w=g(x+h)$ e poiché $z=g(x),$ il numeratore della $(4)$ è $f(w)-f(z).$ Quando $w \neq z,$ possiamo dividere e moltiplicare per $w-z$ e scrivere la $(4)$ come prodotto dei rapporti incrementali di $f$ e di $g$:

$$
\frac{f(w)-f(z)}{h}
= \frac{f(w)-f(z)}{w-z} \cdot \frac{w-z}{h}
$$

Anche per $h \neq 0$ può accadere che $w=z$ e in questo caso il denominatore $w-z$ si annulla. Definiamo allora una funzione $\varphi$ che per $w \neq z$ coincide con il rapporto incrementale di $f$ e per $w=z$ assume il valore $f'(z),$ a cui tende il rapporto quando $w \to z$:

$$
\begin{align}
\varphi(w) &=
\begin{cases}
\dfrac{f(w)-f(z)}{w-z} & w \neq z \\[6pt]
f'(z) & w = z
\end{cases} \tag{5}
\end{align}
$$

In questo modo abbiamo definito una funzione ausiliaria continua in $z,$ per cui vale:

$$\lim_{w \to z} \varphi(w) = f'(z) = \varphi(z) \tag{6}$$

Per $w \neq z,$ moltiplicando per $w-z$ i due membri della prima uguaglianza nella $(5)$ otteniamo:

$$
\begin{align}
f(w)-f(z) &= \varphi(w)(w-z) \tag{7}
\end{align}
$$

La $(7)$ vale anche per $w=z,$ poiché entrambi i membri si annullano. Possiamo quindi porre $w=g(x+h)$ nella $(7)$ e dividere per $h \neq 0$ ottenendo:

$$\frac{f(g(x+h)) - f(g(x))}{h} = \varphi(g(x+h)) \cdot \frac{g(x+h) - g(x)}{h} \tag{8}$$

Per calcolare il limite del prodotto della $(8)$, osserviamo che $g$ è continua in $x$ perché è derivabile in quel punto, quindi per $h \to 0$ si ha $g(x+h) \to z$ e, per la $(6),$ il primo fattore tende a $f'(z).$ Il secondo tende a $g'(x),$ essendo il rapporto incrementale di $g$ in $x.$ Otteniamo così:

$$
\begin{align}
D[f(g(x))] &= \lim_{h \to 0} \left(\varphi(g(x+h)) \cdot \frac{g(x+h)-g(x)}{h}\right) \notag\\[6pt]
&= f'(z) \cdot g'(x) \notag\\[6pt]
&= f'(g(x)) \cdot g'(x) \tag{9}
\end{align}
$$

L'ultima uguaglianza della $(9)$, in cui abbiamo sostituito $z=g(x),$ conclude la dimostrazione della $(2).$

- - -

Facciamo un esempio pratico, applicando la $(2)$ alla seguente funzione composta per calcolarne la derivata:

$$y = \sin(3x^2 + 2x)$$

L'argomento del seno è la funzione interna $g(x)=3x^2+2x,$ la cui derivata è $g'(x)=6x+2,$ mentre la funzione esterna $f(t)=\sin(t)$ ha derivata $f'(t)=\cos(t).$ A questo punto otteniamo:

$$
\begin{align}
y' &= f'(g(x)) \cdot g'(x) \\[6pt]
   &= (6x+2)\cos(3x^2+2x)
\end{align}
$$

- - -

Applichiamo ora la $(2)$ nella forma di Leibniz $(3)$ alla seguente funzione:

$$y = \ln(x^2+1)$$

Indicando con $u=x^2+1$ l'argomento del logaritmo, scriviamo $y=\ln(u)$ e le derivate che compaiono nella $(3)$ diventano:

$$
\begin{align}
\frac{dy}{du} &= \frac{1}{u} \\[6pt]
\frac{du}{dx} &= 2x
\end{align}
$$

Moltiplicando le due derivate e sostituendo a $u$ la sua espressione in $x,$ otteniamo:

$$
\begin{align}
\frac{dy}{dx} &= \frac{dy}{du}\cdot\frac{du}{dx} \\[6pt]
&= \frac{1}{u}\cdot 2x \\[6pt]
&= \frac{2x}{x^2+1}
\end{align}
$$
## Casi particolari

Vediamo adesso alcuni casi particolari, considerando il fatto che se $g$ è derivabile in $x,$ la $(2)$ fornisce le seguenti formule per le funzioni esterne $t^a,$ $e^t$ e $\ln(t)$ che consentono di semplificare i calcoli:

$$
\begin{align}
D\left[(g(x))^a\right] &= a(g(x))^{a-1}g'(x) \tag{10}\\[12pt]
D\left[e^{g(x)}\right] &= e^{g(x)}g'(x) \tag{11}\\[6pt]
D\left[\ln(g(x))\right] &= \frac{g'(x)}{g(x)} \tag{12}
\end{align}
$$

Nella $(10)$ l'esponente $a$ è costante e la funzione $t \mapsto t^a$ deve essere derivabile in $t=g(x).$ La $(12)$ richiede $g(x)\gt 0.$

Consideriamo, per esempio, la seguente funzione:

$$y=(x^3+2)^{50}$$

Per derivarla senza sviluppare la potenza, applichiamo la $(10)$ con $g(x)=x^3+2$ e $a=50$:

$$
\begin{align}
D\left[(x^3+2)^{50}\right] &= 50(x^3+2)^{49}\cdot 3x^2 \notag\\[6pt]
&= 150x^2(x^3+2)^{49} \tag{13}
\end{align}
$$

Anche la radice quadrata è una potenza, con esponente $a=1/2$ e poiché $x^2+1\gt 0$ per ogni $x$ reale, possiamo applicare la $(10)$ su tutto $\mathbb{R},$ ottenendo:

$$
\begin{align}
D\left[\sqrt{x^2+1}\right] &= \frac{1}{2}(x^2+1)^{-1/2}\cdot 2x \notag\\[6pt]
&= \frac{x}{\sqrt{x^2+1}} \tag{14}
\end{align}
$$

Vediamo ora come applicare la $(11)$ alla seguente funzione:

$$y=e^{x^3+2}$$

L'esponente è la funzione interna $g(x)=x^3+2,$ che ha derivata $g'(x)=3x^2.$ La funzione esterna $e^t$ coincide con la propria derivata, quindi per la $(11)$ otteniamo:

$$
\begin{align}
y' &= e^{g(x)}g'(x) \notag\\[6pt]
   &= 3x^2 e^{x^3+2} \tag{15}
\end{align}
$$

Consideriamo infine la seguente funzione: 

$$y=\ln(x^3+2)$$

Il logaritmo è definito per $x^3+2\gt 0,$ ossia per $x\gt -\sqrt[3]{2}.$ Su questo intervallo, applicando la $(12)$ otteniamo:

$$
\begin{align}
y' &= \frac{g'(x)}{g(x)} \notag\\[6pt]
   &= \frac{3x^2}{x^3+2} \tag{16}
\end{align}
$$

- - -

La $(2)$ si può applicare anche quando la funzione interna è a sua volta composta. Vediamo come si procede in questo caso, considerando una funzione di questo tipo:

$$y=f(g(h(x))) \tag{17}$$

Per prima cosa deriviamo la $y$ applicando la $(2)$ prima alla funzione esterna $f,$ poi alla composizione $g(h(x))$ e otteniamo:

$$
\begin{align}
y' &= f'(g(h(x))) \cdot D[g(h(x))] \notag\\[6pt]
   &= f'(g(h(x))) \cdot g'(h(x)) \cdot h'(x) \tag{18}
\end{align}
$$

Nella $(18)$ ogni derivata è calcolata nell'argomento della funzione corrispondente. Ripetendo il procedimento per una composizione di $n$ funzioni, ciascuna derivabile nel proprio argomento, otteniamo:

$$
\begin{align}
D[f_1(f_2(\cdots f_n(x)\cdots))]
&= f_1'(f_2(\cdots f_n(x)\cdots)) \notag\\[6pt]
&\quad {}\cdot f_2'(f_3(\cdots f_n(x)\cdots)) \cdots f_n'(x) \tag{19}
\end{align}
$$

Per esempio, in $y=\sin(e^{3x})$ il seno ha per argomento $e^{3x}$ e l'esponenziale ha per esponente $3x.$ Nella $(18)$ poniamo quindi $f(s)=\sin(s),$ $g(t)=e^t$ e $h(x)=3x,$ ottenendo:

$$
\begin{align}
y' &= \cos(e^{3x}) \cdot e^{3x} \cdot 3 \notag\\[6pt]
   &= 3e^{3x}\cos(e^{3x}) \tag{20}
\end{align}
$$

- - -

Vediamo infine come usare insieme la regola del prodotto e la regola della catena per derivare una funzione del tipo:

$$y=x^2 e^{\sin(x)}$$

Applichiamo prima la regola del prodotto ai due fattori $x^2$ ed $e^{\sin(x)}.$ Useremo poi la regola della catena per calcolare la derivata di $e^{\sin(x)}$ che compare nella $(21)$:

$$
\begin{align}
y' &= 2x e^{\sin(x)} + x^2 D\left[e^{\sin(x)}\right] \tag{21}
\end{align}
$$

Per calcolare la derivata del secondo fattore usiamo la $(11)$ con $g(x)=\sin(x)$ e poiché $g'(x)=\cos(x),$ otteniamo:

$$
\begin{align}
D\left[e^{\sin(x)}\right] &= e^{\sin(x)}\cos(x) \tag{22}
\end{align}
$$

Sostituendo la $(22)$ nella $(21)$ e raccogliendo $xe^{\sin(x)},$ otteniamo:

$$
\begin{align}
y' &= 2xe^{\sin(x)} + x^2 e^{\sin(x)}\cos(x) \notag\\[6pt]
   &= xe^{\sin(x)}(2+x\cos(x)) \tag{23}
\end{align}
$$

