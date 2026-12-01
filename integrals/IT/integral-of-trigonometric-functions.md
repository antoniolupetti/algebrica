---
title: Integral of Trigonometric Functions
source: https://algebrica.org/integral-of-trigonometric-functions/
license: CC BY-NC 4.0
tags:
  - antiderivative
  - indefinite-integral
  - integration
  - integration-by-substitution
  - power-reduction
  - pythagorean-identity
  - trigonometric-functions
  - trigonometric-identities
---
## Introduzione

Spesso, gli integrali che coinvolgono le funzioni trigonometriche, come seno, coseno, tangente e cotangente, possono risultare decisamente ostici da risolvere. In linea generale (e questo vale per tutti gli integrali) richiedono la conoscenza di alcune tecniche di base che consentono di manipolare la funzione integranda, riducendola a quella di un integrale più facilmente risolvibile. In questa pagina sono illustrati i metodi più comuni per affrontare i casi più diffusi, sufficienti a risolvere gran parte degli integrali di questo tipo.

Prima di tutto, è necessario memorizzare le primitive delle funzioni trigonometriche elementari, poiché costituiscono la base dei passaggi fondamentali. Nella tabella di seguito trovate un riepilogo utile e sintetico.

[class="table-1"]

|     |                                                                                      |
| --- | ------------------------------------------------------------------------------------ |
| 1.  | $$\int \sin x \ dx = -\cos x + c$$                                                   |
| 2.  | $$\int \cos x \ dx = \sin x + c$$                                                    |
| 3.  | $$\int \tan x \ dx = -\ln \mid \cos x \mid + c$$                                     |
| 4.  | $$\int \cot x \ dx = \ln \mid \sin x \mid + c$$                                      |
| 5.  | $$\int \sec x \ dx = \ln \mid \sec x + \tan x \mid + c$$                             |
| 6.  | $$\int \csc x \ dx = \ln \mid \csc x - \cot x  \mid + c$$                            |

[/class]

## Integrali di potenze trigonometriche con $n$ pari

Iniziamo con il caso semplice e anche piuttosto frequente in cui la funzione integranda presenta il seno o il coseno elevati a una potenza intera, ad esempio $\sin^4x,$ e che pertanto non può essere espressa con una primitiva immediata. Questo genere di integrali ha la seguente forma generalizzata:

$$\int \sin^{n} x \ dx \qquad \int \cos^{n} x \ dx \tag{1}$$

Consideriamo per primo il caso in cui l'esponente $n$ è pari. In questa circostanza l'integrale si semplifica riscrivendo i termini trigonometrici al quadrato mediante le formule di riduzione delle potenze che esprimono il seno e il coseno attraverso le seguenti relazioni:

$$\sin^{2} x = \frac{1 - \cos 2x}{2} \tag{2}$$

$$\cos^{2} x = \frac{1 + \cos 2x}{2} \tag{3}$$

Facciamo un esempio applicando la $(3)$ al seguente integrale:

$$\int 2\cos^{4}x \ dx$$

Possiamo riscrivere il coseno della funzione integranda come:

$$
\begin{align}
\cos^4 x &= (\cos^2 x)^2 \\[6pt]
         &= \left(\frac{1+\cos 2x}{2}\right)^2 \\[6pt]
         &= \frac{1}{4}\left(1+2\cos 2x+\cos^2 2x\right) \tag{4}
\end{align}
$$

Applicando la $(3)$ alla $(4)$ otteniamo:

$$
\begin{align}
\cos^4 x &= \frac{1}{4}\left(1+2\cos 2x+\frac{1+\cos 4x}{2}\right) \\[6pt]
         &= \frac{3}{8}+\frac{1}{2}\cos 2x+\frac{1}{8}\cos 4x
\end{align}
$$

A questo punto moltiplichiamo per il fattore $2$ dell'integranda e integriamo termine per termine, ottenendo:

$$
\begin{align}
\int 2\cos^4 x \ dx
  &= \int \left(\frac{3}{4}+\cos 2x+\frac{1}{4}\cos 4x\right) \ dx \\[6pt]
  &= \frac{3}{4}x+\frac{1}{2}\sin 2x+\frac{1}{16}\sin 4x+c
\end{align}
$$

Le formule $(2)$ e $(3)$ permettono anche di confrontare gli integrali definiti di $\sin^2 x$ e $\cos^2 x$ sull'intervallo $[0,\pi].$ Le due espressioni differiscono solo per il segno del termine in $\cos 2x,$ il cui integrale su questo intervallo è nullo:

$$
\begin{align}
\int_0^\pi \cos 2x \ dx
  &= \left[\frac{\sin 2x}{2}\right]_0^\pi \\[6pt]
  &= \frac{\sin 2\pi-\sin 0}{2} = 0
\end{align}
$$

In entrambi i casi rimane il contributo del termine costante:

$$
\begin{align}
\int_0^\pi \sin^2 x \ dx
  &= \frac{1}{2}\int_0^\pi 1 \ dx - \frac{1}{2}\int_0^\pi \cos 2x \ dx = \frac{\pi}{2} \\[6pt]
\int_0^\pi \cos^2 x \ dx
  &= \frac{1}{2}\int_0^\pi 1 \ dx + \frac{1}{2}\int_0^\pi \cos 2x \ dx = \frac{\pi}{2}
\end{align}
$$

## Integrali di potenze trigonometriche con $n$ dispari

Se $n=2k+1$ con $k$ intero non negativo, possiamo separare un fattore $\sin x$ e riscrivere i restanti $2k$ fattori mediante l'identità fondamentale della trigonometria:

$$
\begin{align}
\int \sin^{n} x \ dx &= \int \sin x (\sin^{2}x)^{k} \ dx \\[6pt]
                     &= \int \sin x (1 - \cos^{2}x)^{k} \ dx
\end{align}
$$

A questo punto utilizziamo il metodo di integrazione per sostituzione, ponendo $u = \cos x$ e $du = -\sin x \ dx.$ Otteniamo così l'integrale di un polinomio in $u,$ che si calcola direttamente. Facciamo un altro esempio e proviamo a risolvere il seguente integrale:

$$
\begin{align}
\int \cos^5 x \ dx
  &= \int \cos^4 x \cos x \ dx \\[6pt]
  &= \int (1-\sin^2 x)^2 \cos x \ dx
\end{align}
$$

Poiché $\cos x \ dx$ è il differenziale di $\sin x,$ poniamo $u=\sin x$ e $du=\cos x \ dx,$ ottenendo:

$$
\begin{align}
\int (1-u^2)^2 \ du
  &= \int (1-2u^2+u^4) \ du \\[6pt]
  &= u-\frac{2}{3}u^3+\frac{1}{5}u^5+c \\[6pt]
  &= \sin x-\frac{2}{3}\sin^3 x+\frac{1}{5}\sin^5 x+c
\end{align}
$$

## Prodotti di potenze di seno e coseno

Una situazione più generale si presenta quando seno e coseno compaiono insieme in integrali della forma:

$$\int \sin^{m} x \cos^{n} x \ dx \tag{5}$$

Se $n$ è dispari, separiamo un fattore $\cos x$ e poniamo $u=\sin x.$ Se $m$ è dispari, separiamo un fattore $\sin x$ e poniamo $u=\cos x.$ Quando entrambi gli esponenti sono dispari, entrambe le scelte sono valide. Consideriamo un esempio della forma $(5)$:

$$\int \sin^{2} x \cos^{3} x \ dx$$

Notiamo subito che l'esponente del coseno è dispari, quindi separiamo un fattore $\cos x$ e riscriviamo la potenza pari del coseno in funzione del seno:

$$\int \sin^{2} x \cos^{3} x \ dx = \int \sin^{2} x \cdot \cos^{2} x \cdot \cos x \ dx$$

Usando l'identità $\cos^{2}x = 1 - \sin^{2}x,$ l'integrale diventa:

$$\int \sin^{2} x (1 - \sin^{2}x) \cdot \cos x \ dx$$

Il fattore $\cos x \ dx$ è il differenziale di $\sin x,$ quindi poniamo $u = \sin x$ e $du = \cos x \ dx,$ ottenendo l'integrale di un polinomio in $u$:

$$\int u^{2}(1 - u^{2}) \ du = \int (u^{2} - u^{4}) \ du$$

Integrando ciascun termine, abbiamo:

$$\frac{1}{3}u^{3} - \frac{1}{5}u^{5} + c$$

Infine, sostituendo nuovamente $u = \sin x,$ si ha che il nostro integrale è pari a:

$$\frac{1}{3}\sin^{3}x - \frac{1}{5}\sin^{5}x + c$$

Quando entrambi gli esponenti sono pari, possiamo ridurre le potenze con le formule $(2)$ e $(3).$ Consideriamo il seguente integrale:

$$\int \sin^{2}x \cos^{2}x \ dx$$

Qui il prodotto è il quadrato di $\sin x\cos x,$ perciò conviene usare la formula di duplicazione del seno:

$$\sin x \cos x = \frac{1}{2}\sin 2x$$

Elevando al quadrato e applicando la $(2)$ all'angolo $2x,$ otteniamo:

$$
\begin{align}
\sin^{2}x \cos^{2}x &= \frac{1}{4}\sin^{2}2x \\[6pt]
                    &= \frac{1-\cos 4x}{8}
\end{align}
$$

Risolvendo l'integrale ora si ottiene:

$$
\begin{align}
\int \sin^{2}x \cos^{2}x \ dx
  &= \int \frac{1-\cos 4x}{8} \ dx \\[6pt]
  &= \frac{1}{8}\int 1 \ dx - \frac{1}{8}\int \cos 4x \ dx \\[6pt]
  &= \frac{x}{8} - \frac{1}{8}\cdot\frac{\sin 4x}{4} + c \\[6pt]
  &= \frac{x}{8} - \frac{\sin 4x}{32} + c
\end{align}
$$

## Potenze della tangente e della secante

Vediamo adesso come si risolvono alcuni integrali che coinvolgono la tangente. In particolare, per integrare una potenza intera $\tan^n x$ con $n\geq 2,$ dobbiamo cercare di separare un fattore $\tan^2 x$ e riscriverlo mediante l'identità:

$$\tan^2 x = \sec^2 x - 1 \tag{6}$$

Nel caso di $\tan^3 x,$ ad esempio, la $(6)$ dà:

$$\tan^3 x = \tan x\sec^2 x - \tan x$$

Nel primo integrale poniamo $u=\tan x$ e poiché $du=\sec^2 x \ dx,$ il prodotto $\tan x\sec^2 x \ dx$ diventa $u \ du.$ L'integrale quindi diventa:

$$
\begin{align}
\int \tan^3 x \ dx
  &= \int \tan x\sec^2 x \ dx - \int \tan x \ dx \\[6pt]
  &= \int u \ du + \ln|\cos x| \\[6pt]
  &= \frac{u^2}{2} + \ln|\cos x| + c \\[6pt]
  &= \frac{\tan^2 x}{2} + \ln|\cos x| + c
\end{align}
$$

Per $\tan^4 x$ possiamo usare lo stesso procedimento adottato con la $(6)$ ottenendo:

$$
\begin{align}
\int \tan^4 x \ dx
  &= \int \tan^2 x\sec^2 x \ dx - \int \tan^2 x \ dx \\[6pt]
  &= \frac{\tan^3 x}{3} - \int (\sec^2 x-1) \ dx \\[6pt]
  &= \frac{\tan^3 x}{3} - \tan x + x + c
\end{align}
$$

- - -

Nei prodotti di una potenza dispari della tangente e di una potenza intera positiva della secante, conviene separare il fattore $\sec x\tan x$ perché è la derivata di $\sec x.$ La potenza della tangente che rimane ha esponente pari e si può esprimere in funzione della secante mediante la $(6).$ Per esempio:

$$
\begin{align}
\tan^3 x\sec^4 x
  &= \tan^2 x\sec^3 x(\sec x\tan x) \\[6pt]
  &= (\sec^2 x-1)\sec^3 x(\sec x\tan x)
\end{align}
$$

Ponendo $u=\sec x,$ otteniamo $du=\sec x\tan x \ dx,$ mentre il prodotto $(\sec^2 x-1)\sec^3 x$ diventa $(u^2-1)u^3.$ L'integrale quindi diventa:

$$
\begin{align}
\int \tan^3 x\sec^4 x \ dx
  &= \int (u^2-1)u^3 \ du \\[6pt]
  &= \int (u^5-u^3) \ du \\[6pt]
  &= \frac{u^6}{6}-\frac{u^4}{4}+c \\[6pt]
  &= \frac{\sec^6 x}{6}-\frac{\sec^4 x}{4}+c
\end{align}
$$

- - -

Vediamo ora il caso di una potenza della secante che si può riscrivere nel seguente modo:

$$\sec^3 x=\sec x\sec^2 x$$

Il secondo fattore ha per primitiva $\tan x,$ quindi possiamo integrare per parti con $u=\sec x$ e $dv=\sec^2 x \ dx$  e poiché $du=\sec x\tan x \ dx,$ otteniamo:

$$
\begin{align}
\int \sec^3 x \ dx
  &= \sec x\tan x-\int \sec x\tan^2 x \ dx \\[6pt]
  &= \sec x\tan x-\int \sec^3 x \ dx+\int \sec x \ dx
\end{align}
$$

Nella seconda riga abbiamo usato la $(6).$ Sommiamo ora $\int \sec^3 x \ dx$ a entrambi i membri. A sinistra otteniamo il doppio dell'integrale cercato, mentre a destra il termine $-\int \sec^3 x \ dx$ si cancella:

$$2\int \sec^3 x \ dx = \sec x\tan x + \int \sec x \ dx$$

Per calcolare l'integrale della secante poniamo $u=\sec x+\tan x.$ La sua derivata è $\sec x\tan x+\sec^2 x=\sec x(\sec x+\tan x),$ quindi $\sec x \ dx=du/u.$ Ne segue che:

$$\int \sec x \ dx=\int \frac{du}{u}=\ln|\sec x+\tan x|+c$$

Sostituendo questa primitiva e dividendo per due, otteniamo:

$$\int \sec^3 x \ dx=\frac{1}{2}\left(\sec x\tan x+\ln|\sec x+\tan x|\right)+c$$

Per il cubo della cosecante scegliamo $u=\csc x$ e $dv=\csc^2 x \ dx.$ In questo caso $v=-\cot x$ e $du=-\csc x\cot x \ dx.$ Integrando per parti e sostituendo $\cot^2 x=\csc^2 x-1,$ otteniamo:

$$
\begin{align}
\int \csc^3 x \ dx
  &= -\csc x\cot x-\int \csc x\cot^2 x \ dx \\[6pt]
  &= -\csc x\cot x-\int \csc^3 x \ dx+\int \csc x \ dx
\end{align}
$$

Per l'integrale della cosecante scegliamo $u=\csc x-\cot x.$ Poiché $du=\csc x(\csc x-\cot x) \ dx,$ la sua primitiva è $\ln|\csc x-\cot x|.$ Raccogliendo a sinistra i due integrali del cubo e dividendo per due, otteniamo:

$$\int \csc^3 x \ dx=\frac{1}{2}\left(-\csc x\cot x+\ln|\csc x-\cot x|\right)+c$$
