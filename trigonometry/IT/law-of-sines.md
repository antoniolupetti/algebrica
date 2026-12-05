---
title: The Law of Sines
source: https://algebrica.org/law-of-sines/
license: CC BY-NC 4.0
tags:
  - law-of-sines
  - triangle
  - trigonometry
---

## Definizione

Il teorema dei seni afferma che in un triangolo qualsiasi il rapporto tra la lunghezza di un lato e il [seno](../sine-and-cosine/) dell'[angolo](../angles-and-angular-measure/) opposto è lo stesso per tutti e tre i lati. Per un triangolo con lati $a, b, c$ opposti rispettivamente agli angoli $\alpha, \beta, \gamma,$ questo rapporto comune è uguale al doppio del raggio $r$ della [circonferenza](../circumference/) circoscritta:

$$
\frac{a}{\sin \alpha} = \frac{b}{\sin \beta} = \frac{c}{\sin \gamma} = 2r
$$

La quantità $2r$ è il diametro della circonferenza circoscritta, ossia l'unica circonferenza passante per tutti e tre i vertici del triangolo.

![IMG. 1](../svg/the-law-of-sines-1.svg)

Il teorema dei seni è particolarmente utile quando sono noti alcuni lati o angoli di un triangolo e occorre determinare quelli rimanenti, poiché ogni incognita può essere ricavata mediante una semplice proporzione.

Per stabilire l'uguaglianza dei tre rapporti, consideriamo l'altezza $h$ tracciata dal vertice opposto al lato $c$ al lato $c$ stesso. Dalla [definizione nel triangolo rettangolo](../right-triangle-trigonometry/) della funzione seno, applicata agli angoli $\alpha$ e $\beta,$ si ha $\sin(\alpha) = h/b$ e $\sin(\beta) = h/a,$ da cui $b\sin(\alpha) = h = a\sin(\beta).$ Dividendo entrambi i membri per $\sin(\alpha)\sin(\beta)$ si ottiene:

$$
\frac{a}{\sin(\alpha)} = \frac{b}{\sin(\beta)}
$$

Un ragionamento identico applicato all'altezza dal vertice opposto al lato $a$ dà $\sin(\beta) = h'/c$ e $\sin(\gamma) = h'/b,$ quindi:

$$
\frac{b}{\sin(\beta)} = \frac{c}{\sin(\gamma)}
$$

Poiché il primo rapporto è uguale al secondo e il secondo al terzo, tutti e tre sono uguali.

Per capire perché il valore comune sia $2r,$ osserviamo che, quando il triangolo è inscritto nella sua circonferenza circoscritta di raggio $r,$ il teorema dell'angolo alla circonferenza implica che la corda di lunghezza $a$ sottende un angolo al centro di $2\alpha.$ La relazione tra una corda e il raggio della circonferenza dà allora $a = 2r\sin(\alpha),$ da cui $a/\sin(\alpha) = 2r.$ Per simmetria, lo stesso vale per gli altri due lati.

> Il teorema dei seni viene spesso usato insieme al [teorema del coseno](../law-of-cosines/), che fornisce un approccio complementare alla risoluzione dei triangoli quando sono note combinazioni diverse di lati e angoli.

## Esempio 1

Consideriamo un triangolo in cui $\alpha = 40^\circ,$ $\beta = 65^\circ$ e $a = 10.$ Vogliamo determinare la lunghezza del lato $b,$ opposto a $\beta.$ Poiché gli angoli interni di ogni triangolo hanno somma $180^\circ,$ il terzo angolo è $\gamma = 180^\circ - 40^\circ - 65^\circ = 75^\circ.$ Applicando il teorema dei seni alla coppia che coinvolge $a$ e $b$ si ottiene:

$$
\frac{10}{\sin 40^\circ} = \frac{b}{\sin 65^\circ}
$$

Moltiplicando entrambi i membri per $\sin 65^\circ$ si isola $b$:

$$
b = \frac{10 \cdot \sin 65^\circ}{\sin 40^\circ} = \frac{10 \cdot 0.9063}{0.6428} \approx 14.1
$$

La lunghezza del lato $b$ è circa $14.1$ unità.

## Il caso ambiguo

Nella configurazione lato-lato-angolo, in cui sono dati due lati $a$ e $b$ e un angolo $\alpha$ opposto a uno di essi, il teorema dei seni non determina necessariamente un unico triangolo. Isolando $\sin(\beta)$ nella proporzione si ottiene:

$$
\sin(\beta) = \frac{b \sin(\alpha)}{a}
$$

Poiché l'[identità di riduzione](../reduction-formulas-and-reference-angles/) $\sin(\theta) = \sin(180^\circ - \theta)$ vale per ogni $\theta \in (0^\circ, 180^\circ),$ questo valore può corrispondere a due angoli distinti, $\beta$ e $180^\circ - \beta.$ Il fatto che nessuno, uno o entrambi determinino un triangolo valido dipende dalle grandezze relative di $a,$ $b$ e dell'altezza dal vertice opposto a $c.$ Ogni possibile valore di $\beta$ deve quindi essere esaminato singolarmente per verificare che gli angoli risultanti abbiano somma inferiore a $180^\circ$ e che tutti i lati siano positivi.

## Esempio 2

Consideriamo un triangolo in cui $\alpha = 35^\circ,$ $a = 7$ e $b = 10.$ Vogliamo determinare tutti i possibili valori dell'angolo $\beta$ e, per ciascuno, il triangolo corrispondente. Applicando il teorema dei seni per isolare $\sin(\beta)$ si ottiene:

$$
\begin{align}
\sin(\beta) &= \frac{b \sin(\alpha)}{a} \\[6pt]
&= \frac{10 \cdot \sin 35^\circ}{7} \\[6pt]
&= \frac{10 \cdot 0.5736}{7} \\[6pt]
&\approx 0.8194
\end{align}
$$

Poiché $0 < 0.8194 < 1,$ l'equazione $\sin(\beta) = 0.8194$ ammette due soluzioni in $(0^\circ, 180^\circ),$ ottenute dall'[arcoseno](../arcsine-function/) e dal suo angolo supplementare:

$$
\begin{align}
\beta_1 &= \arcsin(0.8194) \approx 55.0^\circ \\[6pt]
\beta_2 &= 180^\circ - 55.0^\circ = 125.0^\circ
\end{align}
$$

Ogni valore deve essere verificato rispetto al vincolo che la somma dei tre angoli sia $180^\circ.$ Per $\beta_1 = 55.0^\circ,$ il terzo angolo è:
$$\gamma_1 = 180^\circ - 35^\circ - 55^\circ = 90^\circ$$

Questo angolo è positivo, perciò il primo triangolo è valido. Per $\beta_2 = 125.0^\circ,$ il terzo angolo è:
$$\gamma_2 = 180^\circ - 35^\circ - 125^\circ = 20^\circ$$

Anche in questo caso il valore è positivo, perciò è valido anche il secondo triangolo. I due triangoli non sono congruenti. Il primo ha angoli $35^\circ, 55^\circ, 90^\circ$ e il secondo ha angoli $35^\circ, 125^\circ, 20^\circ.$

Entrambi sono compatibili con i dati $\alpha = 35^\circ,$ $a = 7,$ $b = 10,$ confermando che due triangoli distinti possono soddisfare le stesse condizioni iniziali.

## Un criterio geometrico per il caso ambiguo

L'analisi algebrica del caso ambiguo può essere affiancata da un criterio geometrico che permette di determinare il numero di triangoli validi prima di effettuare qualsiasi calcolo. Dati l'angolo $\alpha$ e i due lati $a$ e $b,$ la quantità $b \sin(\alpha)$ coincide con l'altezza del triangolo misurata dal vertice opposto al lato $c.$ Il confronto tra questa altezza e la lunghezza di $a$ è sufficiente per prevedere quanti triangoli siano compatibili con i dati.

Si presentano quattro situazioni a seconda della grandezza di $a$ rispetto a $b \sin(\alpha)$ e a $b.$

+ Quando $a < b \sin(\alpha),$ il lato $a$ è troppo corto per raggiungere la base dal vertice di $\alpha$ e non esiste alcun triangolo.
+ Quando $a = b \sin(\alpha),$ il lato $a$ coincide con l'altezza stessa e si ottiene esattamente un triangolo rettangolo con l'angolo retto nel vertice opposto a $c.$
+ Quando $b \sin(\alpha) < a < b,$ il lato $a$ raggiunge la base in due punti distinti e due triangoli non congruenti soddisfano i dati.
+ Quando $a \geq b,$ soltanto una delle due posizioni possibili determina un triangolo geometricamente valido e la configurazione è di nuovo univocamente determinata.

> L'espressione $b \sin(\alpha)$ va interpretata come l'altezza dal vertice dell'angolo $\alpha$ alla retta contenente il lato $c.$ Questa interpretazione rende facile ricordare il criterio, poiché la questione si riduce a stabilire se $a$ sia minore di questa altezza, uguale a essa, compreso tra essa e $b,$ oppure maggiore di $b.$

- - -

Il criterio è coerente con il secondo esempio discusso sopra. Con $\alpha = 35^\circ$ e $b = 10,$ l'altezza è:

$$
b \sin(\alpha) = 10 \cdot \sin 35^\circ \approx 5.74
$$

Poiché $a = 7$ soddisfa $5.74 < 7 < 10,$ la configurazione rientra nell'intervallo in cui coesistono due triangoli, che è precisamente il risultato ottenuto dall'analisi algebrica.

## Il teorema delle tangenti

Al teorema dei seni si affianca un'identità, nota come teorema delle tangenti, che mette in relazione la differenza e la somma di due lati con la semidifferenza e la semisomma degli angoli opposti. Per un triangolo con lati $a, b$ opposti agli angoli $\alpha, \beta,$ l'identità è:

$$
\frac{a-b}{a+b} = \frac{\tan\left(\frac{\alpha - \beta}{2}\right)}{\tan\left(\frac{\alpha + \beta}{2}\right)}
$$

La derivazione si basa interamente sul teorema dei seni. Dalle relazioni $a = 2r\sin(\alpha)$ e $b = 2r\sin(\beta),$ il fattore $2r$ si semplifica nel rapporto al primo membro, lasciando:

$$
\frac{a-b}{a+b} = \frac{\sin(\alpha) - \sin(\beta)}{\sin(\alpha) + \sin(\beta)}
$$

Applicando al numeratore e al denominatore le [formule di trasformazione da somma a prodotto](../trigonometric-identities/) $\sin(\alpha) \pm \sin(\beta) = 2\sin\left(\frac{\alpha \pm \beta}{2}\right)\cos\left(\frac{\alpha \mp \beta}{2}\right)$ si ottiene:

$$
\frac{\sin(\alpha) - \sin(\beta)}{\sin(\alpha) + \sin(\beta)} = \frac{2\cos\left(\frac{\alpha+\beta}{2}\right)\sin\left(\frac{\alpha-\beta}{2}\right)}{2\sin\left(\frac{\alpha+\beta}{2}\right)\cos\left(\frac{\alpha-\beta}{2}\right)} = \frac{\tan\left(\frac{\alpha-\beta}{2}\right)}{\tan\left(\frac{\alpha+\beta}{2}\right)}
$$

Questa identità è utile quando sono noti due lati e l'angolo compreso $\gamma.$ In tale situazione la somma $\alpha + \beta = 180^\circ - \gamma$ è determinata immediatamente e la semidifferenza $(\alpha - \beta)/2$ si può ricavare dalla formula precedente. Combinando i due valori si ottengono $\alpha$ e $\beta$ senza alcun uso intermedio di arcoseni o arcocoseni.

## Analogo sferico

Il teorema dei seni si estende ai triangoli disegnati sulla superficie di una sfera, i cui lati sono archi di circonferenze massime anziché segmenti rettilinei. Per un triangolo sferico sulla sfera unitaria con lunghezze degli archi $a, b, c$ e angoli opposti $\alpha, \beta, \gamma,$ il teorema dei seni sferico afferma:

$$
\frac{\sin(a)}{\sin(\alpha)} = \frac{\sin(b)}{\sin(\beta)} = \frac{\sin(c)}{\sin(\gamma)}
$$

La differenza strutturale rispetto alla versione piana sta nel ruolo dei lati. Nel contesto euclideo ogni lato entra nella proporzione linearmente, mentre sulla sfera vi entra attraverso il proprio seno. Le due formulazioni coincidono nel limite dei triangoli piccoli, poiché $\sin(x) \approx x$ per $x$ vicino a $0$ e un triangolo sferico sufficientemente piccolo è geometricamente indistinguibile da uno piano.

> Il valore comune dei tre rapporti nel caso sferico non coincide con il diametro di una circonferenza circoscritta, come nel piano, ma con una quantità dipendente dal raggio della sfera. Su una sfera di raggio diverso da $1,$ le lunghezze degli archi devono essere sostituite da $\sin(a/R),$ $\sin(b/R),$ $\sin(c/R),$ dove $R$ è il raggio.
