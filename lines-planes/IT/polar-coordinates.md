---
title: Polar Coordinates
source: https://algebrica.org/polar-coordinates/
license: CC BY-NC 4.0
tags:
  - cartesian-coordinates
  - coordinate-transformation
  - polar-coordinates
  - spherical-coordinates
---
## Descrizione radiale e angolare di un punto

Il [sistema di coordinate cartesiane](../the-cartesian-coordinate-plane/) descrive un punto nel piano proiettandolo su due assi perpendicolari, privilegiando così le direzioni orizzontale e verticale. In molti problemi la distanza da un punto fisso e la direzione rispetto a una semiretta fissa sono descrittori più naturali, e questo conduce al sistema di coordinate polari. Fissiamo nel piano:

+ un punto $O,$ detto polo
+ una semiretta di riferimento con origine in $O,$ detta asse polare
+ un orientamento antiorario

Ogni punto $Q\neq O$ determina una distanza dal polo $\rho=|OQ|$ e un [angolo](../angles-and-angular-measure/) orientato $\theta$ tra l'asse polare e la semiretta $OQ.$ La coppia ordinata $(\rho,\theta)$ è un sistema di coordinate polari per $Q.$ La prima componente $\rho$ è il raggio [vettore](../vectors/), e la seconda componente $\theta$ è l'anomalia.

![IMG. 1](../svg/polar-coordinates-1.svg)

Siano $(x,y)$ le coordinate cartesiane di $Q$ e $(\rho,\theta)$ le sue coordinate polari. Consideriamo il [triangolo rettangolo](../right-triangle-trigonometry/) formato dall'origine $O,$ dal punto $Q$ e dalla sua proiezione sull'asse $x.$ L'ipotenusa è il segmento $OQ$ di lunghezza $\rho,$ e l'angolo nell'origine è $\theta.$ Scomponendo questo segmento nelle componenti orizzontale e verticale mediante il [seno e il coseno](../sine-and-cosine/) di $\theta$ otteniamo:

$$
\begin{align}
x &= \rho\cos\theta \\[6pt]
y &= \rho\sin\theta
\end{align}
$$

Il punto si ricostruisce proiettando su ciascun asse coordinato il segmento di lunghezza $\rho,$ inclinato di un angolo $\theta$ rispetto all'asse polare. Partendo invece dalla descrizione cartesiana di $Q,$ la coordinata radiale si ricava dal [teorema di Pitagora](../pythagorean-theorem/) applicato allo stesso triangolo rettangolo:

$$\rho=\sqrt{x^2+y^2}$$

La quantità $\rho$ è la distanza euclidea del punto dall'origine, indipendente dalla direzione da cui lo si raggiunge.

> Identificando il piano con il piano complesso, la coppia $(\rho,\theta)$ dà la [forma trigonometrica](../complex-numbers-trigonometric-form/) $z=\rho(\cos\theta+i\sin\theta)$ e la [forma esponenziale](../complex-numbers-exponential-form/) $z=\rho e^{i\theta}$ del numero $z=x+iy,$ con $\rho$ modulo e $\theta$ argomento.

## Determinare l'angolo $\theta$

Date le coordinate cartesiane di un punto, ricavare $\rho$ è immediato, mentre ricavare $\theta$ richiede maggiore attenzione, perché le funzioni trigonometriche coinvolte non sono iniettive sull'intera circonferenza e il procedimento diretto mediante la tangente lascia un'ambiguità da risolvere geometricamente. Se $x\neq 0,$ dividiamo la seconda formula di trasformazione per la prima:

$$\frac{y}{x}=\frac{\rho\sin\theta}{\rho\cos\theta}$$

Poiché $\rho>0,$ il fattore $\rho$ si semplifica:

$$\frac{y}{x}=\frac{\sin\theta}{\cos\theta}$$

Per definizione della [funzione tangente](../tangent-function/), otteniamo:

$$\tan\theta=\frac{y}{x}$$

Questa equazione da sola non determina $\theta$ univocamente, perché:

$$\tan\theta=\tan(\theta+\pi)$$

L'angolo corretto si sceglie in base al [quadrante](../unit-circle/) in cui si trova il punto. Il valore di $\theta$ è l'angolo che soddisfa:

$$\cos\theta=\frac{x}{\rho}\qquad\sin\theta=\frac{y}{\rho}$$

Queste due condizioni individuano $\theta$ senza ambiguità, perché i segni di $\cos\theta$ e $\sin\theta$ identificano il quadrante e risolvono l'ambiguità lasciata dalla sola tangente.

Se $Q=O,$ allora $\rho=0.$ La coordinata angolare è in questo caso irrilevante, perché ogni semiretta uscente dal polo passa per l'origine e l'angolo non ha significato geometrico. L'origine si scrive come:

$$O=(0,\theta)\quad\forall\ \theta$$

L'informazione angolare viene meno quando la distanza radiale si annulla.

## Non unicità della rappresentazione polare

Le coordinate polari non sono uniche. Per ogni intero $k$ abbiamo:

$$(\rho,\theta)=(\rho,\theta+2\pi k)$$

Lo stesso punto geometrico si rappresenta anche cambiando il segno della coordinata radiale e aggiungendo $\pi$ alla coordinata angolare. Invertire il verso del segmento radiale e ruotarlo di mezzo giro lascia invariato l'estremo, quindi:

$$(\rho,\theta)=(-\rho,\theta+\pi)$$

Infinite coppie rappresentano dunque lo stesso punto. Una rappresentazione canonica si ottiene imponendo:

$$\rho\ge 0,\qquad\theta\in[0,2\pi)$$

Questa non unicità deriva dalla simmetria rotazionale del piano, perché gli angoli sono periodici e le direzioni possono essere percorse in versi opposti.

## Esempio 1

Svolgiamo una conversione completa da coordinate cartesiane a coordinate polari. Il punto scelto si trova nel secondo quadrante, dove l'ambiguità della tangente diventa rilevante e deve essere risolta esplicitamente. Consideriamo il punto:

$$(x,y)=(-3,\ \sqrt{3})$$

Calcoliamo prima la coordinata radiale. Applicando la relazione pitagorica otteniamo:

$$\rho=\sqrt{(-3)^2+(\sqrt{3})^2}=\sqrt{9+3}=2\sqrt{3}$$

Calcoliamo poi la coordinata angolare. La tangente di $\theta$ è:

$$\tan\theta=\frac{\sqrt{3}}{-3}=-\frac{\sqrt{3}}{3}$$

Questa [equazione](../equations/) ammette due soluzioni in $[0,2\pi),$ che differiscono di $\pi.$ Per scegliere quella corretta, osserviamo che il punto ha $x<0$ e $y>0,$ quindi appartiene al secondo quadrante. L'angolo coerente con questo quadrante è:

$$\theta=\frac{5\pi}{6}$$

Lo verifichiamo direttamente:

$$\cos\frac{5\pi}{6}=-\frac{\sqrt{3}}{2}<0$$

$$\sin\frac{5\pi}{6}=\frac{1}{2}>0$$

Questi segni coincidono rispettivamente con quelli di $x$ e $y.$ Una rappresentazione polare del punto è:

$$\left(2\sqrt{3},\ \frac{5\pi}{6}\right)$$

## Esempio 2

La conversione da coordinate polari a coordinate cartesiane è più diretta, perché non richiede un'analisi del quadrante. Scegliamo un punto la cui forma polare è semplice ma quella cartesiana non è immediata, così da svolgere il calcolo per intero. Consideriamo il punto dato in coordinate polari da:

$$\left(\sqrt{6},\ \frac{7\pi}{4}\right)$$

L'angolo $\frac{7\pi}{4}$ appartiene al quarto quadrante, poco prima di un giro completo. Applichiamo direttamente le formule di trasformazione:

$$x=\rho\cos\theta=\sqrt{6}\cos\frac{7\pi}{4}$$

Ricordando che $\cos\frac{7\pi}{4}=\frac{\sqrt{2}}{2},$ otteniamo:

$$x=\sqrt{6}\cdot\frac{\sqrt{2}}{2}=\frac{\sqrt{12}}{2}=\frac{2\sqrt{3}}{2}=\sqrt{3}$$

Per la componente verticale otteniamo:

$$y=\rho\sin\theta=\sqrt{6}\sin\frac{7\pi}{4}$$

Poiché $\sin\frac{7\pi}{4}=-\frac{\sqrt{2}}{2},$ lo stesso calcolo dà:

$$y=\sqrt{6}\cdot\left(-\frac{\sqrt{2}}{2}\right)=-\sqrt{3}$$

> L'angolo $\frac{7\pi}{4}$ appartiene al quarto quadrante e può essere scritto come $2\pi-\frac{\pi}{4}.$ Il seno è negativo nel quarto quadrante e ha lo stesso valore assoluto di quello dell'[angolo di riferimento](../reduction-formulas-and-reference-angles/) $\frac{\pi}{4},$ quindi $\sin\frac{7\pi}{4}=-\frac{\sqrt{2}}{2}.$

La rappresentazione cartesiana del punto è:

$$(x,y)=\left(\sqrt{3},\ -\sqrt{3}\right)$$

## Rappresentazione canonica e biiettività

La non unicità delle coordinate polari pone una domanda naturale. Sebbene molte coppie $(\rho,\theta)$ rappresentino lo stesso punto, possiamo scegliere un solo rappresentante privilegiato? Questo è possibile restringendo opportunamente l'intervallo delle coordinate. Consideriamo la corrispondenza $f$ che associa a ogni punto $Q\neq O$ la coppia $(\rho,\theta)$ che soddisfa:

$$\rho>0,\qquad\theta\in[0,2\pi)$$

Con queste restrizioni, ogni punto del piano privato dell'origine $\mathbb{R}^2\setminus\{O\}$ determina esattamente una coppia di questo tipo, e ogni coppia ammissibile determina esattamente un punto. L'applicazione $f$ è una [biiezione](../inverse-function/) tra il piano privato dell'origine e la striscia semiaperta $(0,+\infty)\times[0,2\pi).$

Per verificare l'iniettività, prendiamo due punti distinti $Q$ e $Q',$ entrambi diversi da $O.$ Ciascuno determina un'unica semiretta uscente dal polo.

+ Se queste semirette sono diverse, formano angoli diversi con l'asse polare, quindi le coordinate angolari sono diverse.
+ Se i due punti appartengono alla stessa semiretta, si trovano a distanze diverse dal polo, quindi le coordinate radiali sono diverse.

In entrambi i casi le coppie associate non possono coincidere.

- - -

L'implicazione inversa si ottiene invertendo la costruzione. Data una coppia qualsiasi $(\rho,\theta)$ con $\rho>0$ e $\theta\in[0,2\pi),$ prendiamo la semiretta che forma l'angolo $\theta$ con l'asse polare e segniamo su di essa il punto a distanza $\rho$ dal polo. Otteniamo così un unico punto $Q\neq O,$ al quale viene associata la coppia iniziale. Non rimane alcuna ambiguità una volta richiesto che $\rho$ sia strettamente positivo.

- - -

L'origine si tratta separatamente. Quando $\rho=0$ ogni semiretta uscente dal polo passa per lo stesso punto, quindi includere l'origine nel dominio farebbe venir meno l'iniettività. Le sue coordinate si scrivono come $(0,\theta)$ per un $\theta$ arbitrario, intendendo che la componente angolare non contiene alcuna informazione geometrica in questo caso degenere.

## Coordinate polari nello spazio

Le coordinate polari si estendono a tre dimensioni mediante una distanza radiale e due parametri angolari. Sia $O$ l'origine di un riferimento cartesiano nello spazio. Per un punto $Q$ di coordinate cartesiane $(x,y,z),$ indichiamo con $\rho$ la distanza euclidea dall'origine:

$$\rho=\sqrt{x^2+y^2+z^2}$$

Per descrivere la direzione di $Q,$ procediamo in due passaggi.

+ Proiettiamo $Q$ ortogonalmente sul piano $XY$ e indichiamo con $\theta$ l'angolo polare di questa proiezione rispetto al semiasse positivo delle $x.$
+ Introduciamo un angolo $\psi,$ misurato dal semiasse positivo delle $z$ al segmento $OQ.$

![IMG. 2](../svg/polar-coordinates-2.svg)

La terna $(\rho,\theta,\psi)$ fornisce una descrizione radiale e angolare del punto nello spazio, dove $\rho$ è la distanza radiale, $\theta$ l'angolo azimutale nel piano $XY$ e $\psi$ l'angolo zenitale misurato dal semiasse positivo delle $z.$ Dalle [relazioni del triangolo rettangolo](../right-triangle-trigonometry/) nella geometria corrispondente otteniamo:

$$
\begin{align}
x &= \rho\sin\psi\cos\theta \\[6pt]
y &= \rho\sin\psi\sin\theta \\[6pt]
z &= \rho\cos\psi
\end{align}
$$

Le coordinate cartesiane si ricavano scomponendo il segmento $OQ$ in una componente verticale di lunghezza $\rho\cos\psi$ e una componente orizzontale di lunghezza $\rho\sin\psi,$ a sua volta scomposta nel piano mediante le relazioni polari piane. Questo sistema di coordinate è adatto ai problemi con simmetria sferica, nei quali la distanza dall'origine conta più dell'allineamento con gli assi coordinati.

## Integrazione in coordinate polari

Le coordinate polari sono utili per l'[integrazione](../definite-integrals/) su regioni piane con simmetria radiale. Quando una regione è descritta dalla distanza dall'origine e dall'ampiezza angolare, le coordinate cartesiane possono nasconderne la struttura. In coordinate polari l'elemento di area non è il prodotto di due differenziali indipendenti. Una piccola regione determinata dalle variazioni $d\rho$ e $d\theta$ ha area:

$$dA=\rho\ d\rho\ d\theta$$

Il fattore aggiuntivo $\rho$ compare perché la lunghezza degli archi di circonferenza cresce proporzionalmente alla distanza dall'origine. Un integrale doppio su una regione $D$ si riscrive come:

$$\iint_D f(x,y)\ dx\ dy=\iint_{D'} f(\rho\cos\theta,\rho\sin\theta)\ \rho\ d\rho\ d\theta$$

Qui $D'$ è la regione corrispondente nel piano $(\rho,\theta).$ Questa trasformazione semplifica i calcoli quando la geometria del problema è espressa in termini radiali.
